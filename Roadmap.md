## Planned features


- NanoTools
  - validate an account
  - get public key from an account
  - get account from a pubblic key
  - get public key from private key
  - sign a block
  - generate a seed
  - generate a key pair
  - generate a key pair from a seed (with indexing)
  - generate a work
  - check a signature
  - check a work
  - generate a universal block (send,receive,open,change)
- Light wallet
- Light wallet CLI manager
- RPC 2.0 support (lib,ncm)
- IPC support (lib,ncm)

## Discarded features

- HTTP Callback

WebSocket is a better solution

- WebSocket

Since usage is pretty custom in each situation, I've decided to don't develop any class or ncm implementation<br/>
If you are looking for an easy way to implement a WebSocket client for PHP I suggest [Textalk/websocket-php](https://github.com/Textalk/websocket-php) repository