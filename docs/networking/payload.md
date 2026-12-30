---
sidebar_position: 1
---
# Payloads

Payloads are a way to send arbitrary data between the client and the server.

## Creating a Payload

Let's say we want to send the following data:

```java
public record MyData(String name, int age) {}
```

To do so, our data object can implement `CustomPacketPayload` to define a payload to send and receive this data. The payload must implement the `type` method, which returns a unique identifier. We must also create a [`StreamCodec`][streamcodec] to read and write the data across the network.

```java
public record MyData(String name, int age) implements CustomPacketPayload {
    
    public static final CustomPacketPayload.Type<MyData> TYPE = new CustomPacketPayload.Type<>(Identifier.fromNamespaceAndPath("mymod", "my_data"));

    // Each pair of elements defines the stream codec of the element to encode/decode and the getter for the element to encode
    // 'name' will be encoded and decoded as a string
    // 'age' will be encoded and decoded as an integer
    // The final parameter takes in the previous parameters in the order they are provided to construct the payload object
    public static final StreamCodec<ByteBuf, MyData> STREAM_CODEC = StreamCodec.composite(
        ByteBufCodecs.STRING_UTF8, MyData::name,
        ByteBufCodecs.VAR_INT, MyData::age,
        MyData::new
    );
    
    @Override
    public CustomPacketPayload.Type<? extends CustomPacketPayload> type() {
        return TYPE;
    }
}
```

## Registering a Payload

Payloads are registered using the `PayloadRegistrar` from the `RegisterPayloadHandlersEvent` on the [mod event bus][event].

```java
@SubscribeEvent // on the mod event bus
public static void register(RegisterPayloadHandlersEvent event) {
    // Sets the current network version
    final PayloadRegistrar registrar = event.registrar("1");
}
```

How the payload is registered depends on its usecase.

The first part of the registration method indicates what phase the payload can be used for:

| If the Method Starts With | Used During                                                                             |
|:-------------------------:|:----------------------------------------------------------------------------------------|
| `play*`                   | Play phase while within a world                                                         |
| `configuration*`          | Configuration phase when joining a world, used for [configuration tasks][configuration] |
| `common*`                 | Both play and configuration phase                                                       |

The second part of the registration method indicates what direction the payload can be sent. If the payload is sent to the server, then its handler is registered as the last parameter of the method. If the payload is sent to the client, then the payload handler will need to be registered via `RegisterClientPayloadHandlersEvent`, passing in the payload type and the handler.

Each registration method can be broken into what phase the payload can be used for, and in which direction (logical server or client) the packet can be sent.

| If the Method Ends With | Payload Direction  |
|:-----------------------:|:------------------:|
| `*ToServer`             | Client -> Server   |
| `*ToClient`             | Server -> Client   |
| `*Bidirectional`        | Client \<-> Server |

For example, if registering a payload to be sent during gameplay in either direction:

```java
// In some common event class

@SubscribeEvent // on the mod event bus
public static void register(RegisterPayloadHandlersEvent event) {
    final PayloadRegistrar registrar = event.registrar("1");

    // Registers the payload to be sent either to the logical server
    // or client during the play phase of the game.
    registrar.playBidirectional(
        // The unique identifier of the payload.
        MyData.TYPE,
        // The serializer for the payload.
        MyData.STREAM_CODEC,
        // The handler of the payload when received by the server.
        // Handled on the main server thread.
        ServerPayloadHandler::handleDataOnMain
    );
}

// In some client-only event class

@SubscribeEvent // on the mod event bus only on the physical client
public static void register(RegisterClientPayloadHandlersEvent event) {
    // Registers a payload handler when received on the client.
    event.register(
        // The unique identifier of the payload.
        MyData.TYPE,
        // The handler of the payload when received by the client.
        // Handled on the main client thread.
        ClientPayloadHandler::handleDataOnMain
    );
}
```

:::note
The client payload handler has its own event `RegisterClientPayloadHandlersEvent` to protect against code reaching across both logical and physical [sides].
:::

## Handling a Payload

Payloads are handled using an `IPayloadHandler`, taking in the payload object and the `IPayloadContext`. In our example above, these are what `ServerPayloadHandler::handleDataOnMain` and `ClientPayloadHandler::handleDataOnMain` represent, just in different contexts (i.e., on the logical server and client, respectively).

```java
// The client payload handler.
// The server payload handler would exactly the same, except with a different
// class name and (potentially) handler implementation.
public class ClientPayloadHandler {
    
    public static void handleDataOnMain(final MyData data, final IPayloadContext context) {
        // Do something with the data, on the main thread.
        blah(data.age());
    }
}
```

### Handler Threads

By default, the payload is handled on the main server or main client thread, respectively. This is generally fine for most tasks; however, if the handled payload is performing resource intensive computations, then the payload should be partially handled on the network thread, rather than blocking the main thread. 

How this is set depends on what side the payload is handled on. For serverbound connections, this is done by setting the `HandlerThread` of the `PayloadRegistrar` to `HandlerThread#NETWORK` via `PayloadRegistrar#executesOn`. For clientbound connections, the `HandlerThread` can be passed into `RegisterClientPayloadHandlersEvent#register`.

```java
// In some common event class

@SubscribeEvent // on the mod event bus
public static void register(RegisterPayloadHandlersEvent event) {
    final PayloadRegistrar registrar = event.registrar("1")
        // All subsequent payloads will register on the network thread
        .executesOn(HandlerThread.NETWORK); 

    registrar.playBidirectional(
        MyData.TYPE,
        MyData.STREAM_CODEC,
        // Handled on the network thread.
        ServerPayloadHandler::handleDataOnNetwork
    );
}

// In some client-only event class

@SubscribeEvent // on the mod event bus only on the physical client
public static void register(RegisterClientPayloadHandlersEvent event) {
    event.register(
        MyData.TYPE,
        // Payload handler will be invoked on the network thread.
        HandlerThread.NETWORK,
        ClientPayloadHandler::handleDataOnNetwork
    );
}
```

:::note
All payloads registered after an `executesOn` call will retain the same thread execution location until `executesOn` is called again.

```java
PayloadRegistrar registrar = event.registrar("1");

registrar.playBidirectional(...); // On the main thread
registrar.playBidirectional(...); // On the main thread

// Configuration methods modify the state of the registrar
// by creating a new instance, so the change needs to be
/// updated by storing the result.
registrar = registrar.executesOn(HandlerThread.NETWORK);

registrar.playBidirectional(...); // On the network thread
registrar.playBidirectional(...); // On the network thread

registrar = registrar.executesOn(HandlerThread.MAIN);

registrar.playBidirectional(...); // On the main thread
registrar.playBidirectional(...); // On the main thread
```
:::

Payloads handled on the network thread can `IPayloadContext#enqueueWork` to run on the main game thread depending on what information is required for the task. Enqueued work returns a `CompletableFuture` either containing `Void` if a `Runnable` was provided, or the returned value for a `Supplier`.

```java
// The client payload handler.
// The server payload handler would exactly the same, except with a different
// class name and (potentially) handler implementation.
public class ClientPayloadHandler {
    
    public static void handleDataOnNetwork(final MyData data, final IPayloadContext context) {
        // Do something with the data, on the network thread.
        blah(data.name());
        
        // Do something with the data, on the main thread.
        context.enqueueWork(() -> {
            blah(data.age());
        })
        .exceptionally(e -> {
            // Handle exceptions thrown for work done on the main thread.
            context.disconnect(Component.translatable("my_mod.networking.failed", e.getMessage()));
            return null;
        });
    }
}
```

:::warning
If the exception within the `CompletableFuture` is not handled, then it will be swallowed. **You will not be notified that an exception was thrown.**
:::

## Sending Payloads

`CustomPacketPayload`s are sent across the network using vanilla's packet system by wrapping the payload via `ServerboundCustomPayloadPacket` when sending to the server, or `ClientboundCustomPayloadPacket` when sending to the client. Payloads sent to the client can only contain at most 1 MiB of data. Payloads to the server can only contain at most 32 KiB. 

All payloads are sent via `Connection#send` with some level of abstraction; however, it is generally inconvenient to directly call these methods (e.g., sending payloads to multiple players matching a given condition). As such, NeoForge provides `PacketDistributor` and `ClientPacketDistributor`, which contain helpers to send payloads to the client and server, respectively, in certain scenarios.

```java
/* ON THE CLIENT */

// Send payload to server
ClientPacketDistributor.sendToServer(new MyData(...));

/* ON THE SERVER */

// Send to one player (ServerPlayer serverPlayer)
PacketDistributor.sendToPlayer(serverPlayer, new MyData(...));

// Send to all players tracking this chunk (ServerLevel serverLevel, ChunkPos chunkPos)
PacketDistributor.sendToPlayersTrackingChunk(serverLevel, chunkPos, new MyData(...));

// Send to all connected players
PacketDistributor.sendToAllPlayers(new MyData(...));
```

See the `PacketDistributor` and `ClientPacketDistributor` classes for additional methods.

[configuration]: configuration-tasks.md
[event]: ../concepts/events.md
[sides]: ../concepts/sides.md
[streamcodec]: streamcodecs.md
