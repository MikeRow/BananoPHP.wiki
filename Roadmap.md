## Thinked features

### lib

- RPC 2.0
- IPC
- NanoTools
  - add class to generate blocks: send, receive, open, change
  - increase work() performances

### ncm

- RPC 2.0
- IPC

### nco

- parallel SSH connections


## Discarded features

### HTTP Callback

WebSocket is a better solution

### WebSocket

Since WebSocket usage is pretty custom in each situation, I won't develop any class or implementation<br/>
For integration, I suggest [Textalk/websocket-php](https://github.com/Textalk/websocket-php) repository