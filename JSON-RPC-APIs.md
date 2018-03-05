JSON is a lightweight data-interchange format. It can represent numbers, strings, ordered sequences of values, and collections of name/value pairs.

[JSON-RPC](http://www.jsonrpc.org/specification) is a stateless, light-weight remote procedure call (RPC) protocol. Primarily this specification defines several data structures and the rules around their processing. It is transport agnostic in that the concepts can be used within the same process, over sockets, over HTTP, or in many various message passing environments. It uses JSON ([RFC 4627](http://www.ietf.org/rfc/rfc4627.txt)) as the data format.

To make plasma wallet or app work, one can communicate with a local node through RPC calls like web3.js + Ethereum Node.

**JSON-RPC Endpoint**

```
http://localhost:8080
```

When you start the node, it will automatically start the client.

```bash
$ npm run authorized-dev

# OR

$ npm run dev
```

## JSON-RPC methods

* [plasma_getLatestBlockNumber](#plasma_getlatestblocknumber)
* [plasma_getLatestBlock](#plasma_getlatestblock)
* [plasma_getBlockByNumber](#plasma_getblockbynumber)
* [plasma_getBlockByHash](#plasma_getblockbyhash)
* [plasma_sendTx](#plasma_sendtx)
* [plasma_getTxByHash](#plasma_gettxbyhash)
* [plasma_getUTXOs](#plasma_getutxos)
* [plasma_getMerkleProof](#plasma_getmerkleproof)

## JSON RPC API Reference

### plasma_getLatestBlockNumber

Get latest plasma block number

**Parameters**

None

**Returns**

`Integer` - The current block number


**Example**

```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"plasma_getLatestBlockNumber","params":[],"id":67}'

// Result
{
  "id":67,
  "jsonrpc":"2.0",
  "result": 7
}
```

### plasma_getLatestBlock

Get latest plasma block

**Parameters**

None

**Returns**

`Object` - A block object, or null when no latest block was found:

* `number` - `QUANTITY` - block number
* `hash` - `DATA` - 32 bytes - hash of the block
* `header` - `Object` - a header object
     - `number` - `DATA` - block number
     - `root` - `DATA` - 32 bytes - root of the block - fixed merkle root (current depth: 16) of transaction hashes
* `transactions` - `Array of Objects` - list of transactions - check [getTxByHash](#getTxByHash) for transaction object structure 

**Example**

```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"plasma_getLatestBlock","params":[],"id":67}'

// Result
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": {
        "number": 7,
        "hash": "0xd82e49df8e077be27e3e15e471a50c2d7a52235b3d31ed40af9326aeb1bfb478",
        "header": {
            "number": "0x07",
            "root": "0xf3227a90177afac4b31ee3120d6e4fdfdf500f8496fa7256786404570e16a741"
        },
        "transactions": [
            {
                "blknum1": "0x",
                "txindex1": "0x",
                "oindex1": "0x",
                "blknum2": "0x",
                "txindex2": "0x",
                "oindex2": "0x",
                "newowner1": "0x9fb29aac15b9a4b7f17c3385939b007540f4d791",
                "amount1": "0x0000000000000000000000000000000000000000000000000de0b6b3a7640000",
                "newowner2": "0x0000000000000000000000000000000000000000",
                "amount2": "0x",
                "fee": "0x",
                "sig1": "0x0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
                "sig2": "0x0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000"
            }
        ]
    }
}
```

### plasma_getBlockByNumber

Get plasma block object by number

**Parameters**

1. QUANTITY - integer of a block number

```
params: [
   7
]
```

**Returns**

See [plasma_getBlockByNumber](#plasma_getblockbynumber)

**Example**

```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"plasma_getBlockByNumber","params":[7],"id":67}'
```

**Result**

See [plasma_getBlockByNumber](#plasma_getblockbynumber)

### plasma_getBlockByHash

Get plasma block by block hash

**Parameters**

1. DATA, 32 Bytes - hash or root of a transaction

```
params: [
   "0xd82e49df8e077be27e3e15e471a50c2d7a52235b3d31ed40af9326aeb1bfb478"
]
```

**Returns**

See [plasma_getBlockByNumber](#plasma_getblockbynumber)

**Example**

```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"plasma_getBlockByHash","params":["0xd82e49df8e077be27e3e15e471a50c2d7a52235b3d31ed40af9326aeb1bfb478"],"id":67}'
```

**Result**

See [plasma_getBlockByNumber](#plasma_getblockbynumber)

### plasma_sendTx

Submit new transaction to plasma chain

**parameters**

`DATA` - signed raw transaction

```
params: [
    "0xf8d9018080808080949fb29aac15b9a4b7f17...00000000000000000000000000000000"
]
```

**Returns**

`DATA`, 32 bytes - hash of transaction if successfully submitted. `0 bytes` ("0x") upon the failure.

**Example**

```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"plasma_sendTx","params":["0xf8d9018080808080949fb29aac15b9a4b7f17...00000000000000000000000000000000"],"id":67}'

// result
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": "0xf3227a90177afac4b31ee3120d6e4fdfdf500f8496fa7256123404570e16a741"
}
```

### plasma_getTxByHash

Get transaction by hash

**Parameters**

1. DATA, 32 Bytes - hash of a transaction

```
params: [
   "0xd82e49df8e077be27e3e15e471a50c2d7a52235b3d31ed40af9326aeb1bfb478"
]
```

**Returns**

- `Object` - a transaction object or `null` if transaction doesn't exist
    - `blknum1` - `DATA`, 32 bytes - block number for input 1
    - `txindex1` - `DATA`, 32 bytes - transaction index for input 1
    - `oindex1` - `DATA`, 32 bytes - output index for input 1
    - `blknum2` - `DATA`, 32 bytes - block number for input 2
    - `txindex2` - `DATA`, 32 bytes - transaction index for input 2
    - `oindex2` - `DATA`, 32 bytes - output index for input 2
    - `newowner1` - `DATA`, 20 bytes - address of a new owner 1
    - `amount1` - `DATA`, 32 bytes - amount of output 1
    - `newowner2` - `DATA`, 20 bytes - address of a new owner 2
    - `amount2` - `DATA`, 32 bytes - amount of output 2
    - `fee` - `DATA`, 32 bytes - fee of a transaction
    - `sig1` - `DATA`, 65 bytes - signature for UTXO input 1
    - `sig2` - `DATA`, 65 bytes - signature for UTXO input 2

**Example**

```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"plasma_getBlockByHash","params":["0xd82e49df8e077be27e3e15e471a50c2d7a52235b3d31ed40af9326aeb1bfb478"],"id":67}'


// Result
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": {
        "blknum1": "0x0000000000000000000000000000000000000000000000000000000000000001",
        "txindex1": "0x0000000000000000000000000000000000000000000000000000000000000000",
        "oindex1": "0x0000000000000000000000000000000000000000000000000000000000000000",
        "blknum2": "0x",
        "txindex2": "0x",
        "oindex2": "0x",
        "newowner1": "0x96c42c56fdb78294f96b0cfa33c92bed7d75f96a",
        "amount1": "0x0000000000000000000000000000000000000000000000000de0b6b3a7640000",
        "newowner2": "0x0000000000000000000000000000000000000000",
        "amount2": "0x",
        "fee": "0x",
        "sig1": "0xfe1703db3dbb7b8b3ec788ff0b2560029fa3d19633b2d68c1a69ddd87f183f2141102b0201e73c463ae5555c61837bb14f49ebf64b669f7e2df5ce3ebb6b624500",
        "sig2": "0x0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000"
    }
}
```

### plasma_getUTXOs

Get UTXOs by given address 

**Parameters**

`DATA`, 20 bytes - address

```
params: ['0x9fb29aac15b9a4b7f17c3385939b007540f4d791']
```

**Results**

- `Array of UTXOs` - list of UTXO objects

Here is the structure for UTXO:

* `blockNumber` - `DATA`, 32 bytes - block number of an UTXO
* `txIndex` - `DATA`, 32 bytes - transaction index of an UTXO
* `outputIndex` - `DATA`, 32 bytes - output index of an UTXO
* `tx` - a transaction object, see [plasma_getTxByHash](#plasma_gettxbyhash)

**Example**

```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"plasma_getUTXOs","params":["0x9fb29aac15b9a4b7f17c3385939b007540f4d791"],"id":1}'

// Result
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": [
        {
            "blockNumber": "0x0000000000000000000000000000000000000000000000000000000000000004",
            "txIndex": "0x0000000000000000000000000000000000000000000000000000000000000000",
            "outputIndex": "0x0000000000000000000000000000000000000000000000000000000000000000",
            "tx": {
                "blknum1": "0x",
                "txindex1": "0x",
                "oindex1": "0x",
                "blknum2": "0x",
                "txindex2": "0x",
                "oindex2": "0x",
                "newowner1": "0x9fb29aac15b9a4b7f17c3385939b007540f4d791",
                "amount1": "0x0000000000000000000000000000000000000000000000000de0b6b3a7640000",
                "newowner2": "0x0000000000000000000000000000000000000000",
                "amount2": "0x",
                "fee": "0x",
                "sig1": "0x0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
                "sig2": "0x0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000"
            }
        },
        {
            "blockNumber": "0x0000000000000000000000000000000000000000000000000000000000000005",
            "txIndex": "0x0000000000000000000000000000000000000000000000000000000000000000",
            "outputIndex": "0x0000000000000000000000000000000000000000000000000000000000000000",
            "tx": {
                "blknum1": "0x",
                "txindex1": "0x",
                "oindex1": "0x",
                "blknum2": "0x",
                "txindex2": "0x",
                "oindex2": "0x",
                "newowner1": "0x9fb29aac15b9a4b7f17c3385939b007540f4d791",
                "amount1": "0x0000000000000000000000000000000000000000000000000de0b6b3a7640000",
                "newowner2": "0x0000000000000000000000000000000000000000",
                "amount2": "0x",
                "fee": "0x",
                "sig1": "0x0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
                "sig2": "0x0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000"
            }
        }
    ]
}
```

### plasma_getMerkleProof

Get Merkle proof with block number and transaction index. One can generate their own if they have block data.

**Parameters**

- `blockNumber` - `QUANTITY` - block number
- `txIndex` - `QUANTITY` - transaction index in given block

```
params: [2, 0]
```

**Results**

- `root` - `DATA`, 32 bytes - root of the block
- `leaf` - `DATA`, 32 bytes - value - `sha3` value for tx bytes`
- `proof` - `DATA` - merkle proof of given block number and transaction index

**Example**

```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"plasma_getMerkleProof","params":[2, 0],"id":1}'

// Result
{
    "id": 1,
    "jsonrpc": "2.0",
    "result": {
        "root": "0xf3227a90177afac4b31ee3120d6e4fdfdf500f8496fa7256786404570e16a741",
        "leaf": "0x0a9a6a27a99326deb30f75a4406c1deb752cdc1927fa9e7a4530d8905f3db015",
        "proof": "0x00000000000000000000000000000000000000000000000000000....a60e7e1460a7299e3c6342a579626d2"
    }
}
```