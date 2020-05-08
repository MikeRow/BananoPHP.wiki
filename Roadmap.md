## Thinked features

- lib
  - RPC 2.0
  - IPC
  - NanoTools
    - add class to generate a block (send, receive, open, change)
    - add more functions using [php-blake2](https://github.com/strawbrary/php-blake2), [php-ed25519](https://github.com/encedo/php-ed25519-ext)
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