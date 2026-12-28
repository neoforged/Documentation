---
sidebar_position: 1
---
# Registries

Registration is the process of taking the objects of a mod (such as [items][item], [blocks][block], entities, etc.) and making them known to the game. Registering things is important, as without registration the game will simply not know about these objects, which will cause unexplainable behaviors and crashes.

A registry is, simply put, a wrapper around a map that maps registry names (read on) to registered objects, often called registry entries. Registry names must be unique within the same registry, but the same registry name may be present in multiple registries. The most common example for this are blocks (in the `BLOCKS` registry) that have an item form with the same registry name (in the `ITEMS` registry).

Every registered object has a unique name, called its registry name. The name is represented as an [`Identifier`][identifier]. For example, the registry name of the dirt block is `minecraft:dirt`, and the registry name of the zombie is `minecraft:zombie`. Modded objects will of course not use the `minecraft` namespace; their mod id will be used instead.

## Vanilla vs. Modded

To understand some of the design decisions that were made in NeoForge's registry system, we will first look at how Minecraft does this. We will use the block registry as an example, as most other registries work the same way.

Registries generally register [singletons][singleton]. This means that all registry entries exist exactly once. For example, all stone blocks you see throughout the game are actually the same stone block, displayed many times. If you need the stone block, you can get it by referencing the registered block instance.

Minecraft registers all blocks in the `Blocks` class. Through the `register` method, `Registry#register()` is called, with the block registry at `BuiltInRegistries.BLOCK` being the first parameter. After all blocks are registered, Minecraft performs various checks based on the list of blocks, for example the self check that verifies that all blocks have a model loaded.

The main reason all of this works is that `Blocks` is classloaded early enough by Minecraft. Mods are not automatically classloaded by Minecraft, and thus workarounds are needed.

## Methods for Registering

NeoForge offers two ways to register objects: the `DeferredRegister` class, and the `RegisterEvent`. Note that the former is a wrapper around the latter, and is recommended in order to prevent mistakes.

### `DeferredRegister`

We begin by creating our `DeferredRegister`:

```java
// In ExampleBlocksClass.
public static final DeferredRegister<Block> BLOCKS = DeferredRegister.create(
        // The registry key we want to use.
        // Minecraft's registries can be found in Registries, NeoForge's registries can be found in NeoForgeRegistries.Keys.
        // Mods may also add their own registries, refer to the individual mod's documentation or source code for where to find them.
        Registries.BLOCK,
        // Our mod id.
        ExampleMod.MOD_ID
);
```

We can then add our registry entries as static final fields using one of the following methods (see [the article on Blocks][block] for what parameters to add in `new Block()`):

```java
public static final DeferredHolder<Block, Block> EXAMPLE_BLOCK_1 = BLOCKS.register(
        // Our registry name.
        "example_block",
        // A supplier of the object we want to register.
        () -> new Block(...)
);

public static final DeferredHolder<Block, SlabBlock> EXAMPLE_BLOCK_2 = BLOCKS.register(
        // Our registry name.
        "example_block",
        // A function creating the object we want to register
        // given its registry name as a Identifier.
        registryName -> new SlabBlock(...)
);
```

The class `DeferredHolder<R, T extends R>` holds our object. The type parameter `R` is the type of the registry we are registering to (in our case `Block`). The type parameter `T` is the type of our supplier. Since we directly register a `Block` in the first example, we provide `Block` as the second parameter. If we were to register an object of a subclass of `Block`, for example `SlabBlock` (as shown in the second example), we would provide `SlabBlock` here instead.

`DeferredHolder<R, T extends R>` is a subclass of `Supplier<T>`. To get our registered object when we need it, we can call `DeferredHolder#get()`. The fact that `DeferredHolder` extends `Supplier` also allows us to use `Supplier` as the type of our field. That way, the above code block becomes the following:

```java
public static final Supplier<Block> EXAMPLE_BLOCK_1 = BLOCKS.register(
        // Our registry name.
        "example_block",
        // A supplier of the object we want to register.
        () -> new Block(...)
);

public static final Supplier<SlabBlock> EXAMPLE_BLOCK_2 = BLOCKS.register(
        // Our registry name.
        "example_block",
        // A function creating the object we want to register
        // given its registry name as a Identifier.
        registryName -> new SlabBlock(...)
);
```

`DeferredHolder<R, T extends R>` is also a subclass of `Holder.Reference<R>`, so the above code block could also be represented like so:

```java
public static final Holder<Block> EXAMPLE_BLOCK_1 = BLOCKS.register(
        // Our registry name.
        "example_block",
        // A supplier of the object we want to register.
        () -> new Block(...)
);

public static final Holder<Block> EXAMPLE_BLOCK_2 = BLOCKS.register(
        // Our registry name.
        "example_block",
        // A function creating the object we want to register
        // given its registry name as a Identifier.
        registryName -> new SlabBlock(...)
);
```

:::note
Be aware that a few places explicitly require a `Holder`, `Supplier`, or `DeferredHolder`; so, it is best to change the field type as necessary.
:::

Finally, since the entire system is a wrapper around registry events, we need to tell the `DeferredRegister` to attach itself to the registry events as needed:

```java
// This is our mod constructor.
public ExampleMod(IEventBus modBus) {
    //highlight-next-line
    ExampleBlocksClass.BLOCKS.register(modBus);
    // Other stuff here.
}
```

:::info
There are specialized variants of `DeferredRegister`s for blocks, items, and data components that provide helper methods: [`DeferredRegister.Blocks`][defregblocks], [`DeferredRegister.Items`][defregitems], [`DeferredRegister.DataComponents`][defregcomp], and [`DeferredRegister.Entities`][defregentity] respectively.
:::

### `RegisterEvent`

`RegisterEvent` is the second way to register objects. This [event][event] is fired for each registry, after the mod constructors (since those are where `DeferredRegister`s register their internal event handlers) and before the loading of configs. `RegisterEvent` is fired on the mod event bus.

```java
@SubscribeEvent // on the mod event bus
public static void register(RegisterEvent event) {
    event.register(
            // This is the registry key of the registry.
            // Get these from Registries for vanilla registries,
            // or from NeoForgeRegistries.Keys for NeoForge registries.
            Registries.BLOCK,
            // Register your objects here.
            registry -> {
                registry.register(Identifier.fromNamespaceAndPath(MOD_ID, "example_block_1"), new Block(...));
                registry.register(Identifier.fromNamespaceAndPath(MOD_ID, "example_block_2"), new Block(...));
                registry.register(Identifier.fromNamespaceAndPath(MOD_ID, "example_block_3"), new Block(...));
            }
    );
}
```

## Querying Registries

Sometimes, you will find yourself in situations where you want to get a registered object by a given id. Or, you want to get the id of a certain registered object. Since registries are basically maps of ids (`Identifier`s) to distinct objects, i.e. a reversible map, both of these operations work:

```java
BuiltInRegistries.BLOCK.getValue(Identifier.fromNamespaceAndPath("minecraft", "dirt")); // returns the dirt block
BuiltInRegistries.BLOCK.getKey(Blocks.DIRT); // returns the resource location "minecraft:dirt"

// Assume that ExampleBlocksClass.EXAMPLE_BLOCK is a Supplier<Block> with the id "yourmodid:example_block"
BuiltInRegistries.BLOCK.getValue(Identifier.fromNamespaceAndPath("yourmodid", "example_block")); // returns the example block
BuiltInRegistries.BLOCK.getKey(ExampleBlocksClass.EXAMPLE_BLOCK.get()); // returns the resource location "yourmodid:example_block"
```

If you just want to check for the presence of an object, this is also possible, though only with keys:

```java
BuiltInRegistries.BLOCK.containsKey(Identifier.fromNamespaceAndPath("minecraft", "dirt")); // true
BuiltInRegistries.BLOCK.containsKey(Identifier.fromNamespaceAndPath("create", "brass_ingot")); // true only if Create is installed
```

As the last example shows, this is possible with any mod id, and thus a perfect way to check if a certain item from another mod exists.

Finally, we can also iterate over all entries in a registry, either over the keys or over the entries (entries use the Java `Map.Entry` type):

```java
for (Identifier id : BuiltInRegistries.BLOCK.keySet()) {
    // ...
}
for (Map.Entry<ResourceKey<Block>, Block> entry : BuiltInRegistries.BLOCK.entrySet()) {
    // ...
}
```

:::note
Query operations always use vanilla `Registry`s, not `DeferredRegister`s. This is because `DeferredRegister`s are merely registration utilities.
:::

:::danger
Query operations are only safe to use after registration has finished. **DO NOT QUERY REGISTRIES WHILE REGISTRATION IS STILL ONGOING!**
:::

## Custom Registries

Custom registries allow you to specify additional systems that addon mods for your mod may want to plug into. For example, if your mod were to add spells, you could make the spells a registry and thus allow other mods to add spells to your mod, without you having to do anything else. It also allows you to do some things, such as syncing the entries, automatically.

Let's start by creating the [registry key][resourcekey] and the registry itself:

```java
// We use spells as an example for the registry here, without any details about what a spell actually is (as it doesn't matter).
// Of course, all mentions of spells can and should be replaced with whatever your registry actually is.
public static final ResourceKey<Registry<Spell>> SPELL_REGISTRY_KEY = ResourceKey.createRegistryKey(Identifier.fromNamespaceAndPath("yourmodid", "spells"));
public static final Registry<Spell> SPELL_REGISTRY = new RegistryBuilder<>(SPELL_REGISTRY_KEY)
        // If you want to enable integer id syncing, for networking.
        // These should only be used in networking contexts, for example in packets or purely networking-related NBT data.
        .sync(true)
        // The default key. Similar to minecraft:air for blocks. This is optional.
        .defaultKey(Identifier.fromNamespaceAndPath("yourmodid", "empty"))
        // Effectively limits the max count. Generally discouraged, but may make sense in settings such as networking.
        .maxId(256)
        // Build the registry.
        .create();
```

Then, tell the game that the registry exists by registering them to the root registry in `NewRegistryEvent`:

```java
@SubscribeEvent // on the mod event bus
public static void registerRegistries(NewRegistryEvent event) {
    event.register(SPELL_REGISTRY);
}
```

You can now register new registry contents like with any other registry, through both `DeferredRegister` and `RegisterEvent`:

```java
public static final DeferredRegister<Spell> SPELLS = DeferredRegister.create(SPELL_REGISTRY, "yourmodid");
public static final Supplier<Spell> EXAMPLE_SPELL = SPELLS.register("example_spell", () -> new Spell(...));

// Alternatively:
@SubscribeEvent // on the mod event bus
public static void register(RegisterEvent event) {
    event.register(SPELL_REGISTRY_KEY, registry -> {
        registry.register(Identifier.fromNamespaceAndPath("yourmodid", "example_spell"), () -> new Spell(...));
    });
}
```

## Client Registries

A client registry is a special kind of registry that are only available on the [physical client][side]. Using client registries function almost identically to the common registries explained above, with a few differences described below.

Registration once again happens through either `DeferredRegister` or the `RegisterEvent`:

```java
// In ExampleDebugScreenEntriesClass.
public static final DeferredRegister<DebugScreenEntry> DEBUG_SCREEN_ENTRIES =
    DeferredRegister.create(
        // The registry key we want to use.
        // Minecraft's registries can be found in ClientRegistries, NeoForge's registries can be found in NeoForgeClientRegistries.Keys.
        // Mods may also add their own registries, refer to the individual mod's documentation or source code for where to find them.
        ClientRegistries.DEBUG_SCREEN_ENTRY,
        // Our mod id.
        ExampleMod.MOD_ID
    );

public static final Supplier<DebugScreenEntry> EXAMPLE_DEBUG_ENTRY = DEBUG_SCREEN_ENTRIES.register(
    // Our registry name.
    "example_debug_entry",
    // A supplier of the object we want to register.
    () -> (displayer, serverOrClientLevel, clientChunk, serverChunk) -> {
        // ...
    }
);

// Alternatively:
@SubscribeEvent // on the mod event bus only on the physical client
public static void register(RegisterEvent event) {
    event.register(
            // This is the registry key of the registry.
            // Get these from ClientRegistries for vanilla registries,
            // or from NeoForgeClientRegistries.Keys for NeoForge registries.
            ClientRegistries.DEBUG_SCREEN_ENTRY,
            // Register your objects here.
            registry -> {
                registry.register(
                    Identifier.fromNamespaceAndPath(MOD_ID, "example_debug_entry"),
                    (displayer, serverOrClientLevel, clientChunk, serverChunk) -> {
                        // ...
                    }
                );
            }
    );
}
```

Make sure that whatever registration method you use is only on the physical client:

```java
//highlight-next-line
@Mod(value = ExampleMod.MOD_ID, dist = Dist.CLIENT)
public class ExampleModClient {

    // This is our mod constructor.
    public ExampleModClient(IEventBus modBus) {
        ExampleDebugScreenEntriesClass.DEBUG_SCREEN_ENTRIES.register(modBus);
        // Other stuff here.
    }
}
```

### Dependent Registration

Some client registries have entries that are dependent on ones from a common registry, requiring the names of both objects to match (e.g., `ClientRegistries#BLOCK_ENTITY_RENDERER` must match an entry within `Registries#BLOCK_ENTITY_TYPE`). In these instances, `DependentDeferredRegister`, an extension of `DeferredRegister` can be used to `#register` an entry using the common registry object's `Holder`:

```java
public static final DependentDeferredRegister<BlockEntityType<?>, BlockEntityRendererProvider<?, ?>> BLOCK_ENTITY_RENDERERS =
    DependentDeferredRegister.createDependent(
        // The client registry key we want to use.
        ClientRegistries.BLOCK_ENTITY_RENDERER,
        // Our mod id.
        ExampleMod.MOD_ID
    );

// Assume there exists some registered `DeferredHolder<BlockEntityType<?>, BlockEntityType<ExampleBlockEntity>>` EXAMPLE_BLOCK_ENTITY_TYPE.
// `DeferredHolder` is provided over `Holder` as the `BlockEntity` subclass
// requires the actual object type.
// Assume there exists some `ExampleBlockEntityRenderer extends BlockEntityRenderer<ExampleBlockEntity, ExampleRenderState>`.
public static final Holder<BlockEntityRendererProvider<?, ?>> EXAMPLE_BLOCK_ENTITY_RENDERER =
    BLOCK_ENTITY_RENDERERS.register(
        // The common `Holder`-wrapped registry object to get the name from.
        EXAMPLE_BLOCK_ENTITY_TYPE,
        // The supplier or function of the object we want to register.
        (Supplier<BlockEntityRendererProvider<ExampleBlockEntity, ExampleRenderState>>) () -> ExampleBlockEntityRenderer::new
    );
```

`DependentDeferredRegister`s must also be registered to attach itself to the registry events as needed.

### Custom Client Registries

Creating a custom client registry is almost exactly the same process as creating a regular custom registry, with two key differences.

When creating the [registry key][resourcekey], the root registry name should refer to `ClientRegistries#ROOT_REGISTRY_NAME`:

```java
// In some client-only class.
// Assume there is a class `SpellRenderer`.
public static final ResourceKey<Registry<SpellRenderer>> SPELL_RENDERER_REGISTRY_KEY = ResourceKey.createRegistryKey(
    // The root of the registry.
    ClientRegistries.ROOT_REGISTRY_NAME
    // The name of your registry.
    Identifier.fromNamespaceAndPath("yourmodid", "spell_renderer")
);
public static final Registry<ClientObject> SPELL_RENDERER_REGISTRY = new RegistryBuilder<>(SPELL_RENDERER_REGISTRY_KEY)
        .defaultKey(Identifier.fromNamespaceAndPath("yourmodid", "empty"))
        .maxId(256)
        .create();
```

Then, tell the game that the registry exists by registering them to the root client registry in `NewClientRegistryEvent`:

```java
@SubscribeEvent // on the mod event bus only on the physical client
public static void registerRegistries(NewClientRegistryEvent event) {
    event.register(SPELL_RENDERER_REGISTRY);
}
```

:::warning
Any client registries that set `RegistryBuilder#sync` to `true` will throw an `IllegalArgumentException`.
:::

If the client registry's entries should depend on the existence of a common registry's objects, then a `ClientRegistryCallback` should be added via `RegistryBuilder#callback`:

```java
public static final Registry<ClientObject> SPELL_RENDERER_REGISTRY = new RegistryBuilder<>(SPELL_RENDERER_REGISTRY_KEY)
        .defaultKey(Identifier.fromNamespaceAndPath("yourmodid", "empty"))
        .maxId(256)
        // Add the registry callback.
        .callback(new ClientRegistryCallback<>(
            // The common registry to check object names against.
            SPELL_REGISTRY,
            // The mapping validator to run when the registry is frozen.
            // Can either be a runnable, or a consumer that takes in both
            // registries. An exception should be thrown if the validator fails.
            (commonRegistry, clientRegistry) -> {
                // ...
            }
        ))
        .create();
```

With that, you can now register new registry contents like with any other registry, through both `DeferredRegister` (or `DependentDeferredRegister`) and `RegisterEvent`.

## Datapack Registries

A datapack registry (also known as a dynamic registry) is a special kind of registry that loads data from [datapack][datapack] JSONs (hence the name) for a world, instead of loading them when the game starts. There are two types of datapack registries: world registries loaded when the world loads, and reloadable registries loaded whenever `MinecraftServer#reloadResources` is called (e.g., at world load, changing datapacks, running the `/reload` command). Default datapack registries include worldgen for world registries, and recipes, loot tables, and advancements for reloadable registries.

Datapack registries allow their contents to be specified in JSON files. This means that no code (other than [datagen][datagen] if you don't want to write the JSON files yourself) is necessary. Every datapack registry has a [`Codec`][codec] associated with it, which is used for serialization, and each registry's id determines its datapack path:

- Minecraft's datapack registries use the format `data/yourmodid/registrypath` (for example `data/yourmodid/worldgen/biome`, where `worldgen/biome` is the registry path).
- All other datapack registries (NeoForge or modded) use the format `data/yourmodid/registrynamespace/registrypath` (for example `data/yourmodid/neoforge/biome_modifier`, where `neoforge` is the registry namespace and `biome_modifier` is the registry path).

Datapack registries can be obtained from a `RegistryAccess`. This `RegistryAccess` can be retrieved by calling `ServerLevel#registryAccess()` if on the server, or `Minecraft.getInstance().getConnection()#registryAccess()` if on the client (the latter only works if you are actually connected to a world, as otherwise the connection will be null). The result of these calls can then be used like any other registry to get specific elements, or to iterate over the contents.

### Custom Datapack Registries

Custom datapack registries do not require a `Registry` to be constructed. Instead, they just need a registry key and at least one [`Codec`][codec] to (de-)serialize its contents. You must also decide whether the registry should be added to the world or reloadable layer:

```java
// Assume we have the following classes:
// - WorldRegistryObject with CODEC being a `Codec<WorldRegistryObject>`
// - ReloadableRegistryObject with CODEC being a `Codec<ReloadableRegistryObject>`

// Create the resource keys for the datapack registries.
public static final ResourceKey<Registry<WorldRegistryObject>> WORLD_REGISTRY_OBJECT_KEY =
    ResourceKey.createRegistryKey(Identifier.fromNamespaceAndPath("yourmodid", "world_registry_object"));
public static final ResourceKey<Registry<ReloadableRegistryObject>> RELOADABLE_REGISTRY_OBJECT_KEY =
    ResourceKey.createRegistryKey(Identifier.fromNamespaceAndPath("yourmodid", "reloadable_registry_object"));

@SubscribeEvent // on the mod event bus
public static void registerDatapackRegistries(NewDatapackRegistryEvent event) {
    // World registries can be created using one of the `NewDatapackRegistryEvent#worldRegistry`
    // methods. The default `worldRegistry` methods take in the registry key, the codec for the
    // registry contents, and optionally a network codec to sync the datapack registry entries
    // to the client. If additional configuration is required, then a consumer to the `DatapackRegistryBuilder`
    // can be passed in instead, where the above parameters are set via `key`, `codec`, and
    // `networkCodec`, respectively.

    // A consumer which configures the constructed datapack registry via the `DatapackRegistryBuilder`.
    event.worldRegistry(
        datapackBuilder -> datapackBuilder
            // The registry key. Must be set or an exception is thrown.
            .key(WORLD_REGISTRY_OBJECT_KEY)
            // The codec of the registry contents. Must be set or an exception is thrown.
            .codec(WorldRegistryObject.CODEC)
            // The network codec of the registry contents. Often identical to the normal codec.
            // May be a reduced variant of the normal codec that omits data that is not needed on the client.
            // May be null. If null, registry entries will not be synced to the client at all.
            // May be omitted, which is functionally identical to passing null (a method overload
            // with two parameters is called that passes null to the normal three parameter method).
            // Throws an `IllegalArgumentException` if set for a reloadable datapack registry.
            .networkCodec(WorldRegistryObject.CODEC)
            // Validates the contents of the datapack registry after all registries are loaded. A consume taking in
            // the constructed `Registry`, and a map of `ResourceKey`s to `Exception`s indicating the found loading
            // errors. If an error is flagged by the validator, then a `ReportedException` is thrown with the errors
            // printed to the log.
            .validator((registry, loadingErrors) -> {
                // Write any loading errors to the map.
                for (ResourceKey<WorldRegistryObject> key : registry.registryKeySet()) {
                    if (key.identifier().getPath().equals("error")) {
                        loadingErrors.put(key, new IllegalArgumentException("Error entry found."));
                    }
                }
            })
            // A consumer which configures the `RegistryBuilder`.
            .configurator(
                registryBuilder -> registryBuilder.maxId(256)
            )
    );

    // Reloadable registries can be created using one of the `NewDatapackRegistryEvent#reloadableRegistry`
    // methods. The default `reloadableRegistry` method takes in the registry key and codec for the
    // registry contents. If additional configuration is required, then a consumer to the `DatapackRegistryBuilder`
    // can be passed in instead, where the above parameters are set via `key`, `codec`, respectively.
    event.reloadableRegistry(
        // The registry key.
        RELOADABLE_REGISTRY_OBJECT_KEY,
        // The codec of the registry contents.
        ReloadableRegistryObject.CODEC
    );
}
```

:::warning
World registries that are synced to the logical client will only have their `RegistryBuilder` configured and entries validated on the logical server. The configurator and validator are replaced with a no-op on the logical client.
:::

### Data Generation for Datapack Registries

Since writing JSON files by hand is both tedious and error-prone, NeoForge provides a method to gather and [generate the data][datagenindex] for you. This works for both built-in and your own datapack registries.

Datapack registry entries are gathered through a `GlobalDatapackRegistryGatherer` for your mod id, either provided through the subclass `GatherDataRegistryEntriesEvent` for the main datapack entries, or through `GatherDataEvent#subpack` for packs added via `AddPackFindersEvent`. Generally, you will be adding your entries via `GatherDataRegistryEntriesEvent` on the [mod event bus][event].

:::note
While registry entries gathered during `GatherDataRegistryEntriesEvent` can be used anywhere in data generation, entries gathered via `GatherDataEvent#subpack` are only accessible within that subpack. If your entry should be accessible within the main data generator, then add it via `GatherDataRegistryEntriesEvent` instead.
:::

`GlobalDatapackRegistryGatherer` gathers entries through its `DatapackRegistryGatherer` superinterface via the `#add` methods. These methods are analogous to those provided by the wrapped `RegistrySetBuilder`.

```java
@SubscribeEvent // on the mod event bus
public static void gatherRegistryEntries(GatherDataRegistryEntriesEvent event) {
    // All methods within the `DatapackRegistryGatherer` (which `GatherDataRegistryEntriesEvent`
    // extends) are chainable.
    event.add(
        // This overload of `add` is for adding entries to a single registry.

        // The registry key to add the entries to.
        Registries.FEATURE,
        // The bootstrap to register the entries. A consumer taking in the `BootstrapContext`.
        bootstrap -> {
            // Register features through the bootstrap context (see below).
        }
    ).add(Registries.PLACED_FEATURE, bootstrap -> {
         // Register placed features through the bootstrap context (see below).
    }).add(
        // This overload of `add` is for adding entries to multiple registries at the same time.
        // For example, recipes add a recipe and an advancement.
        // Entries gathered via this method must all belong to the same registry layer (i.e., world, reloadable).
        
        // The bootstrap configuration used to register the entries.
        new MultiRegistryBootstrap() {
            @Override
            public Set<ResourceKey<? extends Registry<?>>> requestedRegistries() {
                // Returns the set of registries that are being registered to.
                return Set.of(Registries.RECIPE, Registries.ADVANCEMENT);
            }

            @Override
            public void run(MultiRegistryBootstrap.BootstrapGetter registries) {
                // Get the bootstrap contexts of the registries to register entries to.
                BootstrapContext<Recipe<?>> recipeRegistrar = registries.get(Registries.RECIPE);
                BootstrapContext<Advancement> advancementRegistrar = registries.get(Registries.ADVANCEMENT);

                // Register registry entries through the bootstrap context (see below).
            }
        }
    );
}
```

The `BootstrapContext` is what we actually use to register our objects. To register an object, we call `#register`, like so:

```java
// The resource key of our object.
public static final ResourceKey<Feature> EXAMPLE_FEATURE = ResourceKey.create(
    Registries.FEATURE,
    Identifier.fromNamespaceAndPath(MOD_ID, "example_feature")
);

@SubscribeEvent // on the mod event bus
public static void gatherRegistryEntries(GatherDataRegistryEntriesEvent event) {
    event.add(
        Registries.FEATURE,
        bootstrap -> {
            bootstrap.register(
                // The resource key of our feature.
                EXAMPLE_FEATURE,
                // The actual feature object.
                new OreFeature(/*...*/),
                // An optional varargs of conditions that determine whether the
                // registry entry should be loaded from its JSON file.
                NeoForgeConditions.modLoaded(MOD_ID)
            );
        }
    ).add(Registries.PLACED_FEATURE, bootstrap -> {
        // ...
    });
}
```

The `BootstrapContext` can also be used to lookup entries from another registry if needed:

```java
// The resource keys of our objects.
public static final ResourceKey<Feature> EXAMPLE_FEATURE = ResourceKey.create(
    Registries.FEATURE,
    Identifier.fromNamespaceAndPath(MOD_ID, "example_feature")
);
public static final ResourceKey<PlacedFeature> EXAMPLE_PLACED_FEATURE = ResourceKey.create(
    Registries.PLACED_FEATURE,
    Identifier.fromNamespaceAndPath(MOD_ID, "example_placed_feature")
);

@SubscribeEvent // on the mod event bus
public static void gatherRegistryEntries(GatherDataRegistryEntriesEvent event) {
    event.add(Registries.FEATURE, bootstrap -> {
        bootstrap.register(EXAMPLE_FEATURE, /*...*/);
    }).add(Registries.PLACED_FEATURE, bootstrap -> {
        // Get the other registry lookup.
        HolderGetter<Feature> otherRegistry = bootstrap.lookup(Registries.FEATURE);
        bootstrap.register(EXAMPLE_PLACED_FEATURE, new PlacedFeature(
            // Get the registered feature.
            otherRegistry.getOrThrow(EXAMPLE_FEATURE),
            // The modifiers that determine how the feature is placed.
            List.of() // - Replace with whatever your placement modifiers are
        ))
    });
}
```

#### Generating Entries Outside Your Mod Id

By default, only the datapack registry entries for mods added via [`--mod`][datagencli] have their JSON files generated. This is because datapack registry entries should only be generated within the mod's namespace to indicate that these entries are from your mod.

However, there are some scenarios where a mod may want to generate entries outside of their mod id (e.g., multi-project workspaces). In these instances, entries can be generated for other mod ids using `GlobalDatapackRegistryGatherer#gatherFor`, then chaining the entries to generate.

```java
// The resource keys of our objects.
public static final ResourceKey<Feature> EXAMPLE_FEATURE = ResourceKey.create(
    Registries.FEATURE,
    Identifier.fromNamespaceAndPath(MOD_ID, "example_feature")
);
public static final ResourceKey<Feature> OTHER_FEATURE = ResourceKey.create(
    Registries.FEATURE,
    Identifier.fromNamespaceAndPath("othermod", "other_feature")
);

@SubscribeEvent // on the mod event bus
public static void gatherRegistryEntries(GatherDataRegistryEntriesEvent event) {
    // Entries added here will only be generated for the associated mod id.
    event.add(Registries.FEATURE, bootstrap -> {
        bootstrap.register(EXAMPLE_FEATURE, /*...*/);
    });

    // Entries added here will be generated for any specified mod ids.
    // In this case, only generate entries with the "othermod" id.
    // Entries from other registrars can still be referenced in either call.
    event.gatherFor("othermod")
        .add(Registries.FEATURE, bootstrap -> {
            bootstrap.register(OTHER_FEATURE, /*...*/);
        }
    );
}
```

:::warning
`GlobalDatapackRegistryGatherer#gatherFor` should not be used to register entries to the `minecraft` namespace unless you are planning to override an existing entry. All vanilla providers are patched to allow generation within your mod's namespace. Refer to the documentation on each provider to learn about any additional requirements.
:::

## Registry Aliases

Sometimes, mods may choose to update the identifier of a registered object in a later version of a mod. Aliases are a feature of the registry system to maintain and update these links to the associated registry objects in the world's data. As the name implies, an alias provides a link between the original identifier and the new one. 

:::note
Aliases should be kept for the lifetime of the mod as references are only updated if the associated data is loaded into the game.
:::

Aliases can be added through `DeferredRegister#addAlias` or directly via `Registry#addAlias` during the `RegisterEvent` on the [mod event bus][event]:

```java
public static final DeferredRegister<Block> BLOCKS = DeferredRegister.create(
    Registries.BLOCK, ExampleMod.MOD_ID
);
// As a non-returning method, the call must be in some block.
static {
    BLOCKS.addAlias(
        // The original name of the registry entry.
        Identifier.fromNamespaceAndPath(MOD_ID, "original_name"),
        // The new name of the registry entry.
        Identifier.fromNamespaceAndPath(MOD_ID, "new_name")
    );
}

// Alternatively:
@SubscribeEvent // on the mod event bus
public static void register(RegisterEvent event) {
    // Make sure the aliases are only added for the associated registry.
    if (event.getRegistryKey().equals(Registries.BLOCK)) {
        // Add the alias.
        event.getRegistry().addAlias(
            // The original name of the registry entry.
            Identifier.fromNamespaceAndPath(MOD_ID, "original_name"),
            // The new name of the registry entry.
            Identifier.fromNamespaceAndPath(MOD_ID, "new_name")
        );
    }
}
```

:::warning
The original identifier should not be registered to a new object. An identifier associated with a registered object takes priority over an alias, overwriting the link.
:::

[block]: ../blocks/index.md
[codec]: ../datastorage/codecs.md
[datagen]: #data-generation-for-datapack-registries
[datagencli]: ../resources/index.md#command-line-arguments
[datagenindex]: ../resources/index.md#data-generation
[datapack]: ../resources/index.md#data
[defregblocks]: ../blocks/index.md#deferredregisterblocks-helpers
[defregcomp]: ../items/datacomponents.md#creating-custom-data-components
[defregentity]: ../entities/index.md#entitytype
[defregitems]: ../items/index.md#deferredregisteritems
[event]: events.md
[item]: ../items/index.md
[identifier]: ../misc/identifier.md
[resourcekey]: ../misc/identifier.md#resourcekeys
[side]: sides.md
[singleton]: https://en.wikipedia.org/wiki/Singleton_pattern
