**Note:** This node has been implemented as Proof of Authority. Adding staking (as part of Proof of stake) will be easy to implement with some minor changes.

There are two kinds of modes in plasma node/client:

1. Normal mode
2. Authorized mode - Same as the normal node, except - it's allowed to submit a block to root chain. By default, node works in `normal` mode. A user must configure authorized mode explicitly.

Each mode implements chain sync mechanism, block validation, and client for plasma wallet and other end-users.

### Plasma chain specifications

A node must have the latest valid chain to perform validations for incoming new blocks and pending transactions.

The latest block will be determined by `currentChildBlock` and  `childChain[currentChildBlock].root`  from root chain contract, irrespective of the mode.

```javascript
uint256 public currentChildBlock;
mapping(uint256 => ChildBlock) public childChain;

struct ChildBlock {
    bytes32 root;
    uint256 createdAt;
}
```

Each node must listen to latest block, submitted root, and validate it using following rules:

-  Each transaction in the latest block must be validate by following rules: 
    -  Each input of tx must be valid with valid signature and not spent before.
    -  It must match the sum of the denominations of the inputs to the sum of the denominations of the outputs plus the fees
    -  UTXO (Unspent tx output) is not exited or in the process of it, by checking`exitIds[inputExitId] == 0` (for each input) from root contract

       ```
       inputExitId = blockNumber * 1000000000 + txIndex * 10000 + outputIndex
       ```

- Block root must be valid merkle root of tx hashes, with fixed merkle root with depth of 16.

    Transaction hash can be calculated by following method - 
   
   ```javascript
   txHash = keccak256(rlpHash, sig1, sig2)
   ```
   where `sig1` & `sig2` are input signatures, and `rlpHash` is sha3 hash of RLP encoded transaction bytes (excluding signatures).
   

If the submitted root is not valid root for the latest block, every one must exit plasma chain immediately.

### Sync implementation

Current sync implementation uses node socket APIs to connect with peers. As there is no network discovery implemented yet, one can configure pre-defined peers to connect to while booting the node.

Once pre-defined peers get connected, one get request list of peers for more connections.

This implementation has multiple processes (in the node, we are using event loops for simplicity for now):

- syncs new blocks if the node goes down for some time or to boot newer node
- syncs pending transactions
- checks in-active connections, reconnections and clean up

Important to note here that on following conditions, everyone on plasma chain must start the process of exit:

- new child block is not created even if having valid non-empty transaction pool
- on submission of invalid block
- on creating invalid deposit transaction

### Inter-node communication

Node's socket implementation is used to communicate between plasma nodes.

Messages are passed between nodes to stay consistent with the data. The receiver responds to messages played over sockets by triggering an appropriate event and possibly responding with a message.

Each type of message has pre-defined specification:

```js
{
    type: string, // message type
    from: string, // sender's identification in format of `host:port`
    data: null, object, array or RLP encoded data
}
```

Here are types of a message used in the current implementation:

- REQ:BLOCKS
  
  It's used to request new blocks from peers. The receiver fetches block 5 blocks from given block `fromBlock` and responds with blocks array with `RES:BLOCKS` message to the sender.

  ```js
  {
     type: 'REQ:BLOCKS',
     from: '192.0.0.1:8081',
     data: {
         fromBlock: 14 // request blocks from block number 14
     }
  }
  ```
  
- RES:BLOCKS

  This type of a message is used to respond to `REQ:BLOCKS` messages. The receiver parses received blocks, validates them, and add them to the chain.

  ```js
  {
     type: 'RES:BLOCKS',
     from: '192.0.0.1:8081',
     data: [
       <RLP encoded block 14>,
       ...
       ...
     ]
  }
  ```

- RES:PEERS

   It's used to request to get the list of known peers from a targeted peer. The receiver responds the peer list with `REQ:PEERS` message to the sender.

  ```js
  {
     type: 'RES:PEERS',
     from: '192.0.0.1:8081',
     data: {}
  }
  ```

- REQ:PEERS
    
  This is used to respond to `REQ:PEERS` messages. The receiver initializes connections with them if not already connected.

  ```js
  {
     type: 'REQ:PEERS',
     from: '192.0.0.1:8081',
     data: [
        '192.0.0.2:8081',
        '192.0.0.3:8081',
        ....
     ]
  }
  ```

- TX:ADD

  This message is important for transaction pool. Whenever a node receives new transactions, it processes them and finally, broadcasts them using `TX:ADD` messages.

  The receiver parses received transaction bytes `txBytes`, validates the transaction and adds into transaction pool.

  Note that each transaction is added and mapped with transaction hash into transaction pool just to avoid duplications.

  ```js
  {
     type: 'TX:ADD',
     from: '192.0.0.1:8081',
     data: <RLP encoded transaction>
  }
  ```

- PING

  The receiver responds this message by providing its own identity. It's used to establish the connection with the normal handshake.

```js
  {
     type: 'PING',
     from: '192.0.0.1:8081',
     data: null
  }
  ```

### Persistent data storage

This implementation needs persistent storage to store blockchain data, like blocks, transactions, UTXOs, and pending transactions. Currently, it is using [level db](https://github.com/Level/level) for the same.

Some meta information is also stored in DB, like latest block and block details. It helps chain to sync faster, better, and efficiently. 