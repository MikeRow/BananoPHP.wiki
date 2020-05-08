## Thinked features

- lib
  - RPC 2.0
  - IPC
  - NanoTools
    - add Blocks() class
    - add more php-blake2, php-ed25519 functions
    - increase work() performances
- ncm
  - real-time status monitor
  - RPC 2.0
  - IPC
- nco
  - parallel SSH connections
- liwa (PHP light wallet for Nano)
  - CLI commands
  - script-includable class

## Discarded features

- HTTP Callback

WebSocket is a better solution

- WebSocket

Since WebSocket usage is pretty custom in each situation, I won't develop any class or implementation<br/>
For integration, I suggest [Textalk/websocket-php](https://github.com/Textalk/websocket-php) repository