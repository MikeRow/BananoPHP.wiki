## Thinked features

- RPC 2.0 (lib,ncm) with Nano V22.0
- IPC (lib,ncm) with Nano V22.0
- increase NanoTools::work() performances using php-blake2

## Discarded features

#### HTTP Callback

WebSocket is a better solution

#### WebSocket

Since WebSocket usage is pretty custom in each situation, I won't develop any class or implementation<br/>
For integration, I suggest [Textalk/websocket-php](https://github.com/Textalk/websocket-php) repository