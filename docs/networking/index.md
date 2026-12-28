# Networking

Communication between servers and clients is the backbone of a successful mod implementation.

There are two primary goals in network communication:

1. Making sure the client view is "in sync" with the server view
    - The flower at coordinates (X, Y, Z) just grew
1. Giving the client a way to tell the server that something has changed about the player
    - The player pressed a key

The most common way to accomplish these goals is to pass messages between the client and the server. These messages will usually be structured, containing data in a particular arrangement, for easy sending and receiving.

NeoForge provides this method of communication through vanilla's network protocol system built on top of [netty] by registering [configuration tasks][configtasks] and [payloads] with their serializers and handlers.

[configtasks]: configuration-tasks.md
[netty]: https://netty.io "Netty Website"
[payloads]: payload.md "Registering custom Payloads"
