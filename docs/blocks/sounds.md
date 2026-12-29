---
sidebar_position: 2
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Block Sound Sets

Blocks play different [sounds] depending on if they are placed, hit, or broken. They also play sounds depending on whether an entity steps or falls onto them. This collection of sounds is known as a `BlockSoundSet`.

`BlockSoundSet`s are [datapack registry objects defined on the world layer][datareg]. As such, unlike most properties, blocks take in a `ResourceKey` pointing to the sound set used via `BlockBehaviour.Properties#sound`. The `ResourceKey` is then resolved whenever a [`SoundEvent`][soundevent] from the set is requested, played at the `BlockSoundSet#volume` and `pitch`, with some modification from the caller. If a `SoundEvent` is not provided for one of the block interactions, no sound is played.

Callers obtain the `BlockSoundSet` from the `BlockBehaviour` through three steps:

- `#getSounds()` retrieves the optional-wrapped `ResourceKey` stored on the block.
- `#getSoundsAsHolder` resolves the `ResourceKey` when present to its `Holder`-wrapped sound set.
- `#getSounds(LevelReader)` obtains the `BlockSoundSet` from the `Holder` when present; otherwise, returning `BlockSoundSet#EMPTY`, which plays no sound.

NeoForge provides a block extension for `#getSounds()` that takes in the `BlockState`, the `LevelReader` the block is in, its `BlockPos`, and the `Entity` that interacted with the block, or `null` if there was none. This method is called through the block state extension methods `IBlockStateExtension#getSoundsKey`, `getSoundsAsHolder`, and `getSounds`, respectively.

## Creating a Sound Set

As a [world datapack registry][datareg], `BlockSoundSet`s can be [data generated][datagen]:

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
// In data/examplemod/block_sound_set/example_sound_set.json
{
    // The volume (as a percentage) the sounds should be played at.
    // This can be a value between [0.00001, 10].
    // Defaults to 1.
    "volume": 0.75,
    // The pitch (where each power of two represents an octave) the
    // sounds should be played at.
    // This can be a value between [0.00001, 2].
    // Defaults to 1.
    "pitch": 0.95,

    // The sounds to play for the block.
    // This can either directly list the `SoundEvent`s, or provide
    // a `BlockSoundCollection`.
    // Vanilla uses the `BlockSoundCollection` to standardize the
    // identifiers of the `SoundEvent`s, then mapping them to their
    // holder-wrapped registry objects.

    // The sound to play when the block is broken.
    // Can be a reference or an inlined `SoundEvent.`
    "break_sound": "examplemod:block.example_sound_set.break",
    // The sound to play when an entity lands on the block.
    // Can be a reference or an inlined `SoundEvent.`
    "fall_sound": "examplemod:block.example_sound_set.fall",
    // The sound to play when the block is hit by an entity.
    // Can be a reference or an inlined `SoundEvent.`
    "hit_sound": "examplemod:block.example_sound_set.hit",
    // The sound to play when the block is placed.
    // Can be a reference or an inlined `SoundEvent.`
    "place_sound": "examplemod:block.example_sound_set.place",
    // The sound to play when the block is stepped on by an entity.
    // Can be a reference or an inlined `SoundEvent.`
    "step_sound": "examplemod:block.example_sound_set.step"
}
```

</TabItem>

<TabItem value="datagen" label="Datagen">

```java
// The resource key of our sound set.
public static final ResourceKey<BlockSoundSet> EXAMPLE_SOUND_SET = ResourceKey.create(
    Registries.BLOCK_SOUND_SET,
    Identifier.fromNamespaceAndPath(MOD_ID, "example_sound_set")
);

@SubscribeEvent // on the mod event bus
public static void gatherRegistryEntries(GatherDataRegistryEntriesEvent event) {
    event.add(
        Registries.BLOCK_SOUND_SET,
        bootstrap -> {
            bootstrap.register(
                // The resource key of our sound set.
                EXAMPLE_SOUND_SET,
                // The registered sound set.
                new BlockSoundSet(
                    // The volume (as a percentage) the sounds should be played at.
                    // This can be a value between [0.00001, 10].
                    // Defaults to 1.
                    0.75f,
                    // The pitch (where each power of two represents an octave) the
                    // sounds should be played at.
                    // This can be a value between [0.00001, 2].
                    // Defaults to 1.
                    0.95f,
                    // The sounds to play for the block.
                    // This can either directly list the `SoundEvent`s, or provide
                    // a `BlockSoundCollection`.
                    // Vanilla uses the `BlockSoundCollection` to standardize the
                    // identifiers of the `SoundEvent`s, then mapping them to their
                    // holder-wrapped registry objects.
                    EXAMPLE_SOUND_COLLECITON
                )
            );
        }
    );
}
```

</TabItem>
</Tabs>

:::note

While `SoundEvent`s do not need to be registered (as they can be inlined), it is generally good practice to [register all sounds][soundevent] used by your block, indicating that the sound should be present:

```java
// See the sound docs for registering a single `SoundEvent`.
// This example will register a `BlockSoundCollection`.
public static final DeferredRegister<SoundEvent> SOUND_EVENTS =
    DeferredRegister.create(Registries.SOUND_EVENT, "examplemod");

public static final BlockSoundCollection<Optional<Holder<SoundEvent>>> EXAMPLE_SOUND_COLLECITON =
    // Create the identifiers for the `BlockSoundSet`.
    BlockSoundCollection.createIdsForBlockSoundSet(EXAMPLE_SOUND_SET)
        // Then map the identifiers to the registered sound event.
        // The sound events will be named '<namespace>:block.<path>.<sound_set_interaction>'.
        // For this example, that would be 'examplemod:block.example_sound_set.<sound_set_interaction>'.
        .map(id -> Optional.of(SOUND_EVENTS.register(id.getPath(), SoundEvent::createVariableRangeEvent)));
```

:::

[datagen]: ../concepts/registries.md#data-generation-for-datapack-registries
[datareg]: ../concepts/registries.md#datapack-registries
[soundevent]: ../resources/client/sounds.md#creating-soundevents
[sounds]: ../resources/client/sounds.md
