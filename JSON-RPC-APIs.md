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

### JSON-RPC methods