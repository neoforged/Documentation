---
sidebar_position: 3
---
# Configuration Tasks

Vanilla's network protocol has a specific where the server can configure the client before the player joins the world known as the configuration phase. For example, vanilla uses this to synchronize registries or send a custom resource pack from the server to the client.

Mods can also use this phase to configure the client.

## Creating a Configuration Task

A configuration task can be created by implementing `ICustomConfigurationTask`. This interface has two methods which must be implemented: `#run`, which is invoked when the configuration is executed; and `type`, which returns the unique identifier of the configuration task:

```java
// An example configuration task.
public record MyConfigurationTask() implements ICustomConfigurationTask {
    public static final ConfigurationTask.Type TYPE = new ConfigurationTask.Type(Identifier.fromNamespaceAndPath("mymod", "my_task"));
    
    @Override
    public void run(final Consumer<CustomPacketPayload> sender) {
        // Runs when this configuration is invoked.
        // Assumes that `MyData` is a clientbound `CustomPacketPayload`.
        final MyData payload = new MyData();

        // Sends the payload to the client.
        sender.accept(payload);

        // ...
    }

    @Override
    public ConfigurationTask.Type type() {
        // Returns the identifier of the task.
        return TYPE;
    }
}
```

## Acknowledging a Configuration Task

Once a configuration task is executed on the server, the server needs to know when the next configuration task can be executed. This is handled by acknowledging the execution of said task has been completed.

:::warning
When the configuration task is not acknowledged, the server will wait forever, and the client will never join the game. So, it is important to always acknowledge the completion of a configuration task, unless the client has disconnected because the task failed as determined by the implementer.
:::

There are two primary methods of achieving this:

### Capture the Server Listener

When the client does not need to acknowledge the configuration task, then the `ServerConfigurationPacketListener` can be captured to acknowledge the completion on the server side via `#finishCurrentTask`.

```java
public record MyConfigurationTask(ServerConfigurationPacketListener listener) implements ICustomConfigurationTask {
    public static final ConfigurationTask.Type TYPE = new ConfigurationTask.Type(Identifier.fromNamespaceAndPath("mymod", "my_task"));
    
    @Override
    public void run(final Consumer<CustomPacketPayload> sender) {
        final MyData payload = new MyData();
        sender.accept(payload);

        // Acknowledge that this task has completed.
        this.listener().finishCurrentTask(this.type());
    }

    @Override
    public ConfigurationTask.Type type() {
        return TYPE;
    }
}
```

The `ServerConfigurationPacketListener` can be obtained when [registering] the configuration task.

:::note
As the completion of the configuration task is acknowledged without input from the client, the server will not wait for the client to properly process any sent payloads before executing the next task.
:::

### After Client Configuration

When the client needs to acknowledge the completion of a configuration task (i.e. the server should wait for the client to finish processing), then the client should send a [payload] to the server after the clientbound payload has been processed.

A payload sent as acknowledgement to the server may look something like so:

```java
// An example of an serverbound payload that is sent from the client.
public record AckPayload() implements CustomPacketPayload {
    public static final CustomPacketPayload.Type<AckPayload> TYPE = new CustomPacketPayload.Type<>(Identifier.fromNamespaceAndPath("mymod", "ack"));
    // Unit codec with no data to write.
    public static final StreamCodec<ByteBuf, AckPayload> STREAM_CODEC = StreamCodec.unit(new AckPayload());

    @Override
    public CustomPacketPayload.Type<? extends CustomPacketPayload> type() {
        return TYPE;
    }
}
```

Then, the payload sent from the server configuration task is handled using the client hander:

```java
// A client handler for the MyData payload sent from the configuration
// task on the server.
// If the handler is executed on `HandlerThread#NETWORK`:
public void onMyDataNetwork(MyData payload, IPayloadContext context) {
    context.enqueueWork(() -> {
        // Perform any work on the main client thread.
        blah(data.name());
    })
    .exceptionally(e -> {
        // If an exception is thrown while executing the enqueued work, disconnect the client.
        context.disconnect(Component.translatable("my_mod.configuration.failed", e.getMessage()));
        return null;
    })
    .thenAccept(v -> {
        // Send the acknowledgment packet to the server if no exception was thrown.
        context.reply(new AckPayload());
    });
}

// Alternatively, if the handler is executed on `HandlerThread#MAIN`:
public void onMyDataMain(MyData payload, IPayloadContext context) {
    // Perform any work on the main client thread. 
    boolean success = blah(data.name());

    // Handle any disconnects before sending the reply packet.
    // If you expect your work to throw an exception, it should be
    // properly caught in a try-catch statement.
    if (!success) {
        context.disconnect(Component.translatable("my_mod.configuration.failed", e.getMessage()));
        return;
    }

    // Send the acknowledgment packet to the server if the client was not disconnected.
    context.reply(new AckPayload());
}
```

Finally, the server receives the acknowledgement payload from the client and marks the task as completed:

```java
// A server handler for the AckPayload payload sent from the client
// handler.
public void onAck(AckPayload payload, IPayloadContext context) {
    // It does not matter which thread the payload is on for this
    // example as `finishCurrentTask` is scheduled to run on the
    // main server thread.
    context.finishCurrentTask(MyConfigurationTask.TYPE);
}
```

## Registering a Configuration Task

For the configuration task to be executed, it must be registered to the configuration phase via the `RegisterConfigurationTasksEvent` on the mod event bus:

```java
@SubscribeEvent // on the mod event bus
public static void register(final RegisterConfigurationTasksEvent event) {
    // Usually if acknowledging the task by capturing the server listener.
    // event.register(new MyConfigurationTask(event.getListener()));

    // Usually if acknowledging the task after the client has finished configuration.
    // There is rarely a need to take in the `ServerConfigurationPacketListener` if
    // not acknowledging during configuration execution.
    event.register(new MyConfigurationTask());
}
```

:::note
Any payloads used during the configuration task must be [registered][payloadreg] to the `ConnectionProtocol#CONFIGURATION`. This is done using the `PayloadRegistrar#configuration*` methods. The `common*` methods can also be used if the payload is also used during gameplay.
:::

[payload]: payload.md
[payloadreg]: payload.md#registering-payloads
[registering]: #registering-a-configuration-task
