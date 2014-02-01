The _**radierl**_ project provides a RADIUS protocol stack application.

The stack handles receiving UDP packets on sockets, silently discarding packets with invalid RADIUS Code or Length, starting a process to handle the transaction and calling the stack user's defined handler.  The transaction handler then responds directly to retransmitted requests without calling the user's handler again.

# Process Communication
The basics of the process communication is depicted below.  A radius_server process handles all packets received from the socket.  The radius_server process sends valid requests to a radius_fsm process which handles all requests in a transaction.  The radius_fsm process sends responses directly to the socket.

![process diagram](https://raw.github.com/vances/radierl/master/doc/messages.png)

# Process Supervision
The overall supervision of the stack and user's application is depicted below.

![supervison diagram](https://raw.github.com/vances/radierl/master/examples/doc/supervision.png)

# Callback Modules

## Initialization
When the radius_server starts it calls Module:init/2 to initialize the callback handler.

![init diagram](https://raw.github.com/vances/radierl/master/examples/doc/callbacks-init.png)

## Handling Requests
The radius_fsm transaction handler process calls the Module:request/3 callback function when a request is first received.  The result should be a RADIUS response packet, as returned by radius:codec/1.

![request diagram](https://raw.github.com/vances/radierl/master/examples/doc/callbacks-request.png)

## Termination
The radius_server process calls the Module:terminate/1 callback function when it is about to shutdown.

![terminate diagram](https://raw.github.com/vances/radierl/master/examples/doc/callbacks-terminate.png)
