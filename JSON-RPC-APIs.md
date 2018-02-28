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

* [getLatestBlockNumber](#getLatestBlockNumber)
* [getLatestBlock](#getLatestBlock)
* [getBlockByNumber](#getBlockByNumber)
* [getBlockByHash](#getBlockByHash)
* [sendTx](#sendTx)
* [getTxByHash](#getTxByHash)
* [getUTXOs](#getUTXOs)
* [getMerkleProof](#getMerkleProof)

## JSON RPC API Reference

### getLatestBlockNumber

Get latest plasma block number

**Parameters**

None

**Returns**

`Integer` - The current block number


**Example**

```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"getLatestBlockNumber","params":[],"id":67}'

// Result
{
  "id":67,
  "jsonrpc":"2.0",
  "result": 7
}
```

### getLatestBlock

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
curl -X POST --data '{"jsonrpc":"2.0","method":"getLatestBlock","params":[],"id":67}'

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

### getBlockByNumber

Get plasma block object by number

**Parameters**

1. QUANTITY - integer of a block number

```
params: [
   7
]
```

**Returns**

See [getBlockByNumber](#getBlockByNumber)

**Example**

```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"getBlockByNumber","params":[7],"id":67}'
```

**Result**

See [getBlockByNumber](#getBlockByNumber)

### getBlockByHash

Get plasma block by block hash

**Parameters**

1. DATA, 32 Bytes - hash or root of a transaction

```
params: [
   "0xd82e49df8e077be27e3e15e471a50c2d7a52235b3d31ed40af9326aeb1bfb478"
]
```

**Returns**

See [getBlockByNumber](#getBlockByNumber)

**Example**

```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"getBlockByHash","params":["0xd82e49df8e077be27e3e15e471a50c2d7a52235b3d31ed40af9326aeb1bfb478"],"id":67}'
```

**Result**

See [getBlockByNumber](#getBlockByNumber)