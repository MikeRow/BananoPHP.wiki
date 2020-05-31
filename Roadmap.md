## Thinked features

- **RPC 2.0**

  Support for lib and ncm (with Nano V22.0)

- **IPC**

  Support for lib and ncm (with Nano V22.0)

- **pipcm**

  CLI manager for [Pippin](https://github.com/appditto/pippin_nano_wallet)


## Discarded features

- **Light Wallet**

  [Pippin](https://github.com/appditto/pippin_nano_wallet) is already a working solution and has been developed to be very fast and light

- **HTTP Callback**

  WebSocket is a better solution

- **WebSocket**

  Since WebSocket usage is pretty custom in each situation, there is no need to develop any class or implementation. For integration, I suggest [Textalk/websocket-php](https://github.com/Textalk/websocket-php) repository