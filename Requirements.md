# Technical Requirements
## Architectures
Client Publish() -> Server Broadcast()
P2P adds unnecessary complexiety...

## Client
* Publish() to client
* Connects to server
* Server identifies client on the client's addresses

## Server:
* Join
* Leave
* Broadcast
* Maintains a list of connected clients to broadcast

## Logical Clock:
### Vector clock
* Need to also remove index when client leaves, adds complexity
### Lamport timestamp
* Single clock that will keep newly joined clients up to speed
* Each server message sent is its own event. So broadcasting to 9 clients will increment lamport timestamp by 9.