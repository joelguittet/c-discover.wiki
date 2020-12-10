# Architecture of the library

The purpose of this page is to present briefly the global architecture of the c-discover library. This can be useful to understand the implementation, use it to port the library to another language...

## Architecture

The following schema illustrates how the library is implemented.

![Architecture](https://github.com/joelguittet/c-discover/wiki/images/architecture.png)

### discover

The `discover` part contains the exposed functions of the API to bind and send data. The purpose of this layer is to handle the nodes transmitting a discovery "hello" message. "added" and "removed" callbacks are provided to inform the application when a new node is discovered and when a node disappears.

Two threads are used:
- A "hello" thread used to periodically transmit an advertisement "hello" message;
- A "check" thread used to periodically check the presence of the nodes.

### sock

The `sock` layer perform socket creation, binding, send and receive operations.

It is mainly build using some threads:
- A "listener" thread for each port bound (server configuration);
- A "messenger" thread created for each message received. The thread terminates itself after the treatment of the message;
- A "sender"  thread created for each message to send. The thread terminates itself after the treatment of the message.