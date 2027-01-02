import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Built-In Data Maps

NeoForge provides various built-in [data maps][datamap] for common use cases, replacing hardcoded vanilla fields. Vanilla values are shipped by data map files in NeoForge, so there is no functional difference to the player.

## `neoforge:acceptable_villager_distances`

Allows configuring the maximum block distance that villagers will notice an entity, as a replacement for `VillagerHostilesSensor.ACCEPTABLE_DISTANCE_FROM_HOSTILES`. This data map is located at `neoforge/data_maps/entity_type/acceptable_villager_distances.json`, and its objects have the following structure:

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
{
    // The maximum block distance that a villager will detect this entity as hostile.
    "acceptable_villager_distance": 4.0
}
```

</TabItem>

<TabItem value="datagen" label="Datagen">

```java
new AcceptableVillagerDistance(
    // The maximum block distance that a villager will detect this entity as hostile.
    4f
);
```

</TabItem>
</Tabs>

Example:

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
{
    "values": {
        // Villagers will detect a blaze as hostile if it is within 4 blocks of its position.
        "minecraft:blaze": {
            "acceptable_villager_distance": 4.0
        }
    }
}
```

</TabItem>

<TabItem value="datagen" label="Datagen">

```java
// Within `DataMapProvider#gather`.
this.builder(NeoForgeDataMaps.ACCEPTABLE_VILLAGER_DISTANCES)
    // Villagers will detect a blaze as hostile if it is within 4 blocks of its position.
    .add(
        EntityTypes.BLAZE.builtInRegistryHolder(),
        new AcceptableVillagerDistance(4f)
    );
```

</TabItem>
</Tabs>

## `neoforge:block_transform_appenders`

Allows for appending additional `BlockTransformer.BlockTransformData` to a `BlockTransformer` registered in the world datapack registry. Entries provided in different packs will be merged into one list. This data map is located at `neoforge/data_maps/block_transformer/block_transform_appenders.json`, and its objects have the following structure:

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
// A list of transformer entries to add.
[
    {
        // The provider indicating what the clicked block should
        // be transformed to.
        // Can either be a reference (e.g., `minecraft:flower_flower_forest`),
        // or an inlined object.
        "block_state_provider": "minecraft:diamond_block",
        // Whether the item should be shrunk by 1 when used.
        // Defaults to 'true'.
        "consume_on_use": false,
        // A list of directions that, when clicking the block,
        // will not attempt to apply this transformer.
        // Defaults to an empty list.
        "disallowed_faces": [
            "down"
        ],
        // The strategy to use when dropping any loot provided
        // during the transformation process.
        // Can either be 'clicked_face' or 'from_middle'.
        // Defaults to 'from_middle'.
        "drop_strategy": "clicked_face",
        // If this item can take damage, the amount of damage
        // to apply to the item when applying the transformer.
        // Defaults to '0'.
        "item_damage_per_use": 100,
        // A loot table identifier containing the loot to drop
        // when applying this transformer. This will drop any
        // time the transformer is applied.
        // Defaults to nothing, which will not drop any additional items.
        "loot": "minecraft:till/rooted_dirt",
        // The particle to display when applying the transformer.
        // Can either be 'none', 'scrape', 'wax_on', or 'wax_off'.
        // Defaults to 'none'.
        "particle": "scrape",
        // The sound to play when applying the transformer.
        // Defaults to nothing, which will play no sound.
        "sound": "minecraft:item.shovel.flatten",
        // The transformation mechanism to use when applying the transformer.
        // This field is functionally a hard code for handling special cases
        // when transforming a copper chest.
        // Can either be 'single_block' or 'copper_chest'.
        // Defaults to 'single_block'.
        "transform_type": "single_block",
        // When 'true', calls `BlockBehavior#updateShape` on the transformed
        // block to apply any neighbor changes.
        // Defaults to 'true'.
        "update_from_neighbors": false
    }
]
```

</TabItem>

<TabItem value="datagen" label="Datagen">

```java
new BlockTransformAppender(
    // A list of transformer entries to add.
    List.of(
        BlockTransformer.BlockTransformData.builder(
            // The provider indicating what the clicked block should
            // be transformed to.
            // Can either be a reference (e.g., `minecraft:flower_flower_forest`),
            // or an inlined object.
            BlockStateProvider.of(Blocks.DIAMOND_BLOCK)
        )
        // Whether the item should be shrunk by 1 when used.
        // Defaults to 'true'.
        .consumeOnUse(true)
        // A list of directions that, when clicking the block,
        // will not attempt to apply this transformer.
        // Defaults to an empty list.
        .disallowedFaces(List.of(Direction.DOWN))
        // The strategy to use when dropping any loot provided
        // during the transformation process.
        // Can either be 'CLICKED_FACE' or 'FROM_MIDDLE'.
        // Defaults to 'FROM_MIDDLE'.
        .dropStrategy(BlockTransformer.DropStrategy.CLICKED_FACE)
        // If this item can take damage, the amount of damage
        // to apply to the item when applying the transformer.
        // Defaults to '0'.
        .itemDamagePerUse(100)
        // A loot table identifier containing the loot to drop
        // when applying this transformer. This will drop any
        // time the transformer is applied.
        // Defaults to nothing, which will not drop any additional items.
        .loot(BuiltInLootTables.TILL_ROOTED_DIRT)
        // The particle to display when applying the transformer.
        // Can either be 'NONE', 'SCRAPE', 'WAX_ON', or 'WAX_OFF'.
        // Defaults to 'NONE'.
        .particle(BlockTransformer.TransformParticle.SCRAPE)
        // The sound to play when applying the transformer.
        // Defaults to nothing, which will play no sound.
        .sound(SoundEvents.SHOVEL_FLATTEN)
        // The transformation mechanism to use when applying the transformer.
        // This field is functionally a hard code for handling special cases
        // when transforming a copper chest.
        // Can either be 'SINGLE_BLOCK' or 'COPPER_CHEST'.
        // Defaults to 'SINGLE_BLOCK'.
        .transformType(BlockTransformer.TransformType.SINGLE_BLOCK)
        // When 'true', calls `BlockBehavior#updateShape` on the transformed
        // block to apply any neighbor changes.
        // Defaults to 'true'.
        .updateFromNeighbors(false)
        .build()
    )
);
```

</TabItem>
</Tabs>

Example:

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
{
    "values": {
        // Adds an transformer entry when using a shovel to 'flatten'
        // a block, turning it into a diamond block.
        "minecraft:shovel": [
            {
                "block_state_provider": "minecraft:diamond_block",
                "consume_on_use": false,
                "disallowed_faces": [
                    "down"
                ],
                "drop_strategy": "clicked_face",
                "item_damage_per_use": 100,
                "loot": "minecraft:till/rooted_dirt",
                "particle": "scrape",
                "sound": "minecraft:item.shovel.flatten",
                "transform_type": "single_block",
                "update_from_neighbors": false
            }
        ]
    }
}
```

</TabItem>

<TabItem value="datagen" label="Datagen">

```java
// Within `DataMapProvider#gather`.
this.builder(NeoForgeDataMaps.BLOCK_TRANSFORM_APPENDERS)
    // Adds an transformer entry when using a shovel to 'flatten'
    // a block, turning it into a diamond block.
    .add(
        BlockTransformers.SHOVEL,
        new BlockTransformAppender(
            List.of(
                BlockTransformer.BlockTransformData.builder(
                    BlockStateProvider.of(Blocks.DIAMOND_BLOCK)
                )
                .consumeOnUse(true)
                .disallowedFaces(List.of(Direction.DOWN))
                .dropStrategy(BlockTransformer.DropStrategy.CLICKED_FACE)
                .itemDamagePerUse(100)
                .loot(BuiltInLootTables.TILL_ROOTED_DIRT)
                .particle(BlockTransformer.TransformParticle.SCRAPE)
                .sound(SoundEvents.SHOVEL_FLATTEN)
                .transformType(BlockTransformer.TransformType.SINGLE_BLOCK)
                .updateFromNeighbors(false)
                .build()
            )
        )
    );
```

</TabItem>
</Tabs>

## `neoforge:flammable`

Allows a block to catch and be destroyed by fire, as a replacement for `FireBlock#igniteOdds` and `burnOdds`. This data map is located at `neoforge/data_maps/block/flammable.json`, and its objects have the following structure:

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
{
    // The likelihood of the block catching fire.
    // Typical values are:
    // - 60 for instant ignition
    // - 30 for easy ignition
    // - 15 for medium ignition
    // -  5 for hard ignition
    "ignite_odds": 60,
    // The likelihood of the block to be destroyed by the fire.
    // Typical values are:
    // - 100 for instant burning
    // -  60 for easy to burn
    // -  20 for medium to burn
    // -   5 for hard to burn
    "burn_odds": 100
}
```

</TabItem>

<TabItem value="datagen" label="Datagen">

```java
new Flammable(
    // The likelihood of the block catching fire.
    // Typical values are:
    // - `FireBlock#IGNITE_INSTANT` for instant ignition
    // - `FireBlock#IGNITE_EASY` for easy ignition
    // - `FireBlock#IGNITE_MEDIUM` for medium ignition
    // - `FireBlock#IGNITE_HARD` for hard ignition
    FireBlock.IGNITE_INSTANT,
    // The likelihood of the block to be destroyed by the fire.
    // Typical values are:
    // - `FireBlock#BURN_INSTANT` for instant burning
    // - `FireBlock#BURN_EASY` for easy to burn
    // - `FireBlock#BURN_MEDIUM` for medium to burn
    // - `FireBlock#BURN_HARD` for hard to burn
    FireBlock.BURN_INSTANT
);
```

</TabItem>
</Tabs>

Example:

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
{
    "values": {
        // Makes a diamond block ignite and burn away almost instantly.
        "minecraft:diamond_block": {
            "ignite_odds": 60,
            "burn_odds": 100
        }
    }
}
```

</TabItem>

<TabItem value="datagen" label="Datagen">

```java
// Within `DataMapProvider#gather`.
this.builder(NeoForgeDataMaps.FLAMMABLE)
    // Makes a diamond block ignite and burn away almost instantly.
    .add(
        Blocks.DIAMOND_BLOCK.builtInRegistryHolder(),
        new Flammable(
            FireBlock.IGNITE_INSTANT,
            FireBlock.BURN_INSTANT
        )
    );
```

</TabItem>
</Tabs>


:::info
NeoForge additionally adds `IBlockExtension#getIgniteOdds` and `getBurnOdds` to be overridden for blocks that rely on the level context, which will take priority over this data map, depending on the implementation.
:::

## `neoforge:fluid_temperatures`

Provides a data-driven method for specifying the temperature of a fluid. This data map is located at `neoforge/data_maps/fluid/fluid_temperatures.json`, and its objects have the following structure:

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
{
    // The temperature of the fluid, in kelvin.
    // For reference:
    // - Water: 300
    // - Lava: 1300
    "temperature": 275
}
```

</TabItem>

<TabItem value="datagen" label="Datagen">

```java
new FluidTemperature(
    // The temperature of the fluid, in kelvin.
    // For reference:
    // - Water: `FluidTemperature#WATER_TEMPERATURE`
    // - Lava: `FluidTemperature#LAVA_TEMPERATURE`
    275
);
```

</TabItem>
</Tabs>

Example:

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
{
    "values": {
        // Sets the temperature of the milk fluid.
        "neoforge:milk": {
            "temperature": 275
        }
    }
}
```

</TabItem>

<TabItem value="datagen" label="Datagen">

```java
// Within `DataMapProvider#gather`.
this.builder(NeoForgeDataMaps.FLUID_TEMPERATURES)
    // Sets the temperature of the milk fluid.
    .add(
        NeoForgeMod.MILK,
        new FluidTemperature(275)
    );
```

</TabItem>
</Tabs>

## `neoforge:monster_room_mobs`

Allows configuring the mobs that may appear in the mob spawner in a monster room, as a replacement for `MonsterRoomFeature#MOBS` (which is ignored). This data map is located at `neoforge/data_maps/entity_type/monster_room_mobs.json`, and its objects have the following structure:

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
{
    // The weight of this mob, relative to other mobs in the datamap.
    "weight": 100
}
```

</TabItem>

<TabItem value="datagen" label="Datagen">

```java
new MonsterRoomMob(
    // The weight of this mob, relative to other mobs in the datamap.
    100
);
```

</TabItem>
</Tabs>

Example:

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
{
    "values": {
        // Make squids appear in monster room spawners with a weight of 100.
        "minecraft:squid": {
            "weight": 100
        }
    }
}
```

</TabItem>

<TabItem value="datagen" label="Datagen">

```java
// Within `DataMapProvider#gather`.
this.builder(NeoForgeDataMaps.MONSTER_ROOM_MOBS)
    // Make squids appear in monster room spawners with a weight of 100.
    .add(
        EntityTypes.SQUID.builtInRegistryHolder(),
        new MonsterRoomMob(100)
    );
```

</TabItem>
</Tabs>

## `neoforge:oxidizables`

Allows configuring oxidation stages, as a replacement for `WeatheringCopper#NEXT_BY_BLOCK` (which is ignored). This data map is also used to generate a block transformer (for scraping with an axe). This data map is located at `neoforge/data_maps/block/oxidizables.json`, and its objects have the following structure:

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
{
    // The block this block will turn into once oxidized.
    "next_oxidation_stage": "examplemod:oxidized_block",
    // When 'true', generates a `BlockTransformer.BlockTransformData` added
    // to the 'minecraft:axe' block transformer for scraping off.
    // Defaults to 'true'.
    "generate_block_transform": true
}
```

</TabItem>

<TabItem value="datagen" label="Datagen">

```java
new Oxidizable(
    // The block this block will turn into once oxidized.
    ExampleBlocks.OXIDIZED_BLOCK.get(),
    // When 'true', generates a `BlockTransformer.BlockTransformData` added
    // to the 'minecraft:axe' block transformer for scraping off.
    // Defaults to 'true'.
    true
);
```

</TabItem>
</Tabs>

Example:

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
{
    "values": {
        "examplemod:custom_copper": {
            // Make a custom copper block oxidize into custom oxidized copper.
            "next_oxidation_stage": "examplemod:custom_oxidized_copper",
            "generate_block_transform": true
        }
    }
}
```

</TabItem>

<TabItem value="datagen" label="Datagen">

```java
// Within `DataMapProvider#gather`.
this.builder(NeoForgeDataMaps.OXIDIZABLES)
    // Make a custom copper block oxidize into custom oxidized copper.
    .add(
        ExampleBlocks.CUSTOM_COPPER,
        new Oxidizable(ExampleBlocks.CUSTOM_OXIDIZED_COPPER.get(), true)
    );
```

</TabItem>
</Tabs>

:::note
Custom blocks must implement `WeatheringCopper` and call `changeOverTime` in `randomTick` to oxidize naturally, or they can use a subclass like `WeatheringCopperFullBlock`.
:::

## `neoforge:parrot_imitations`

Allows configuring the sounds produced by parrots when they want to imitate a mob, as a replacement for `Parrot#MOB_SOUND_MAP` (which is now ignored). This data map is located at `neoforge/data_maps/entity_type/parrot_imitations.json`, and its objects have the following structure:

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
{
    // The ID of the sound that parrots will produce when imitating the mob.
    "sound": "minecraft:entity.parrot.imitate.creeper"
}
```

</TabItem>

<TabItem value="datagen" label="Datagen">

```java
new ParrotImitation(
    // The ID of the sound that parrots will produce when imitating the mob.
    SoundEvents.PARROT_IMITATE_CREEPER
);
```

</TabItem>
</Tabs>

Example:

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
{
    "values": {
        // Make parrots produce the ambient cave sound when imitating allays.
        "minecraft:allay": {
            "sound": "minecraft:ambient.cave"
        }
    }
}
```

</TabItem>

<TabItem value="datagen" label="Datagen">

```java
// Within `DataMapProvider#gather`.
this.builder(NeoForgeDataMaps.PARROT_IMITATIONS)
    // Make parrots produce the ambient cave sound when imitating allays.
    .add(
        EntityTypes.ALLAY.builtInRegistryHolder(),
        new ParrotImitation(SoundEvents.AMBIENT_CAVE.value())
    );
```

</TabItem>
</Tabs>

## `neoforge:raid_hero_gifts`

Allows configuring the gift that a villager with a certain `VillagerProfession` may gift you if you stop the raid, as a replacement for `GiveGiftToHero#GIFTS` (which is ignored). This data map is located at `neoforge/data_maps/villager_profession/raid_hero_gifts.json`, and its objects have the following structure:

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
{
    // The ID of the loot table that a villager profession will hand out after a raid.
    "loot_table": "minecraft:gameplay/hero_of_the_village/armorer_gift"
}
```

</TabItem>

<TabItem value="datagen" label="Datagen">

```java
new RaidHeroGift(
    // The ID of the loot table that a villager profession will hand out after a raid.
    BuiltInLootTables.ARMORER_GIFT
);
```

</TabItem>
</Tabs>

Example:

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
{
    "values": {
        "minecraft:armorer": {
            // Make armorers give the raid hero the armorer gift loot table.
            "loot_table": "minecraft:gameplay/hero_of_the_village/armorer_gift"
        }
    }
}
```

</TabItem>

<TabItem value="datagen" label="Datagen">

```java
// Within `DataMapProvider#gather`.
this.builder(NeoForgeDataMaps.RAID_HERO_GIFTS)
    // Make armorers give the raid hero the armorer gift loot table.
    .add(
        VillagerProfession.ARMORER,
        new RaidHeroGift(BuiltInLootTables.ARMORER_GIFT)
    );
```

</TabItem>
</Tabs>

## `neoforge:transformables`

Allows for appending a `BlockTransformer.BlockTransformData`s to `BlockTransformer`s by their `ResourceKey` for the given block. Entries provided in different packs will be merged into one map. This data map is located at `neoforge/data_maps/block/transformables.json`, and its objects have the following structure:

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
// Can either be a list of "transformer", "transform_data" pairs,
// or a map of transformer keys to the transform data object.
[
    {
        // The block transformer to add the entry to.
        "transformer": "minecraft:shovel",
        // The transform data.
        "transform_data": {
            // The provider indicating what the clicked block should
            // be transformed to.
            // Can either be a reference (e.g., `minecraft:flower_flower_forest`),
            // or an inlined object.
            "block_state_provider": "minecraft:diamond_block",
            // Whether the item should be shrunk by 1 when used.
            // Defaults to 'true'.
            "consume_on_use": false,
            // A list of directions that, when clicking the block,
            // will not attempt to apply this transformer.
            // Defaults to an empty list.
            "disallowed_faces": [
                "down"
            ],
            // The strategy to use when dropping any loot provided
            // during the transformation process.
            // Can either be 'clicked_face' or 'from_middle'.
            // Defaults to 'from_middle'.
            "drop_strategy": "clicked_face",
            // If this item can take damage, the amount of damage
            // to apply to the item when applying the transformer.
            // Defaults to '0'.
            "item_damage_per_use": 100,
            // A loot table identifier containing the loot to drop
            // when applying this transformer. This will drop any
            // time the transformer is applied.
            // Defaults to nothing, which will not drop any additional items.
            "loot": "minecraft:till/rooted_dirt",
            // The particle to display when applying the transformer.
            // Can either be 'none', 'scrape', 'wax_on', or 'wax_off'.
            // Defaults to 'none'.
            "particle": "scrape",
            // The sound to play when applying the transformer.
            // Defaults to nothing, which will play no sound.
            "sound": "minecraft:item.shovel.flatten",
            // The transformation mechanism to use when applying the transformer.
            // This field is functionally a hard code for handling special cases
            // when transforming a copper chest.
            // Can either be 'single_block' or 'copper_chest'.
            // Defaults to 'single_block'.
            "transform_type": "single_block",
            // When 'true', calls `BlockBehavior#updateShape` on the transformed
            // block to apply any neighbor changes.
            // Defaults to 'true'.
            "update_from_neighbors": false
        }
    }
]
```

</TabItem>

<TabItem value="datagen" label="Datagen">

```java
new Transformable(
    // A map of transformer keys to the transform data object.
    Map.of(
        // The block transformer to add the entry to.
        BlockTransformers.SHOVEL,
        // The transform data.
        BlockTransformer.BlockTransformData.builder(
            // The provider indicating what the clicked block should
            // be transformed to.
            // Can either be a reference (e.g., `minecraft:flower_flower_forest`),
            // or an inlined object.
            BlockStateProvider.of(Blocks.DIAMOND_BLOCK)
        )
        // Whether the item should be shrunk by 1 when used.
        // Defaults to 'true'.
        .consumeOnUse(true)
        // A list of directions that, when clicking the block,
        // will not attempt to apply this transformer.
        // Defaults to an empty list.
        .disallowedFaces(List.of(Direction.DOWN))
        // The strategy to use when dropping any loot provided
        // during the transformation process.
        // Can either be 'CLICKED_FACE' or 'FROM_MIDDLE'.
        // Defaults to 'FROM_MIDDLE'.
        .dropStrategy(BlockTransformer.DropStrategy.CLICKED_FACE)
        // If this item can take damage, the amount of damage
        // to apply to the item when applying the transformer.
        // Defaults to '0'.
        .itemDamagePerUse(100)
        // A loot table identifier containing the loot to drop
        // when applying this transformer. This will drop any
        // time the transformer is applied.
        // Defaults to nothing, which will not drop any additional items.
        .loot(BuiltInLootTables.TILL_ROOTED_DIRT)
        // The particle to display when applying the transformer.
        // Can either be 'NONE', 'SCRAPE', 'WAX_ON', or 'WAX_OFF'.
        // Defaults to 'NONE'.
        .particle(BlockTransformer.TransformParticle.SCRAPE)
        // The sound to play when applying the transformer.
        // Defaults to nothing, which will play no sound.
        .sound(SoundEvents.SHOVEL_FLATTEN)
        // The transformation mechanism to use when applying the transformer.
        // This field is functionally a hard code for handling special cases
        // when transforming a copper chest.
        // Can either be 'SINGLE_BLOCK' or 'COPPER_CHEST'.
        // Defaults to 'SINGLE_BLOCK'.
        .transformType(BlockTransformer.TransformType.SINGLE_BLOCK)
        // When 'true', calls `BlockBehavior#updateShape` on the transformed
        // block to apply any neighbor changes.
        // Defaults to 'true'.
        .updateFromNeighbors(false)
        .build()
    )
);
```

</TabItem>
</Tabs>

Example:

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
{
    "values": {
        // Adds a transformer that converts dirt to a diamond block when
        // 'flattened' by a shovel.
        "minecraft:dirt": [
            {
                "transformer": "minecraft:shovel",
                "transform_data": {
                    "block_state_provider": "minecraft:diamond_block",
                    "consume_on_use": false,
                    "disallowed_faces": [
                        "down"
                    ],
                    "drop_strategy": "clicked_face",
                    "item_damage_per_use": 100,
                    "loot": "minecraft:till/rooted_dirt",
                    "particle": "scrape",
                    "sound": "minecraft:item.shovel.flatten",
                    "transform_type": "single_block",
                    "update_from_neighbors": false
                }
            }
        ]
    }
}
```

</TabItem>

<TabItem value="datagen" label="Datagen">

```java
// Within `DataMapProvider#gather`.
this.builder(NeoForgeDataMaps.TRANSFORMABLES)
    // Adds a transformer that converts dirt to a diamond block when
    // 'flattened' by a shovel.
    .add(
        Blocks.DIRT.builtInRegistryHolder(),
        new Transformable(
            Map.of(
                BlockTransformers.SHOVEL,
                BlockTransformer.BlockTransformData.builder(
                    BlockStateProvider.of(Blocks.DIAMOND_BLOCK)
                )
                .consumeOnUse(true)
                .disallowedFaces(List.of(Direction.DOWN))
                .dropStrategy(BlockTransformer.DropStrategy.CLICKED_FACE)
                .itemDamagePerUse(100)
                .loot(BuiltInLootTables.TILL_ROOTED_DIRT)
                .particle(BlockTransformer.TransformParticle.SCRAPE)
                .sound(SoundEvents.SHOVEL_FLATTEN)
                .transformType(BlockTransformer.TransformType.SINGLE_BLOCK)
                .updateFromNeighbors(false)
                .build()
            )
        )
    );
```

</TabItem>
</Tabs>

## `neoforge:vibration_frequencies`

Allows configuring the sculk vibration frequencies emitted by game events, as a replacement for `VibrationSystem#VIBRATION_FREQUENCY_FOR_EVENT` (which is ignored). This data map is located at `neoforge/data_maps/game_event/vibration_frequencies.json`, and its objects have the following structure:

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
{
    // An integer between 1 and 15 (inclusive) that indicates the vibration frequency of the event.
    "frequency": 2
}
```

</TabItem>

<TabItem value="datagen" label="Datagen">

```java
new VibrationFrequency(
    // An integer between 1 and 15 (inclusive) that indicates the vibration frequency of the event.
    2
);
```

</TabItem>
</Tabs>

Example:

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
{
    "values": {
        // Make the splash in water game event vibrate on the second frequency.
        "minecraft:splash": {
            "frequency": 2
        }
    }
}
```

</TabItem>

<TabItem value="datagen" label="Datagen">

```java
// Within `DataMapProvider#gather`.
this.builder(NeoForgeDataMaps.VIBRATION_FREQUENCIES)
    // Make the splash in water game event vibrate on the second frequency.
    .add(
        GameEvent.SPLASH,
        new VibrationFrequency(2)
    );
```

</TabItem>
</Tabs>

## `neoforge:villager_compostables`

Allows configuring whether farmer villagers can compost the time, as a replacement for `WorkAtComposter.COMPOSTABLE_ITEMS` (which is ignored). This data map is located at `neoforge/data_maps/item/villager_compostables.json`, and its objects have the following structure:

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
{
    // Whether farmer villagers can compost this item.
    // Defaults to 'false'.
    "can_villager_compost": false
}
```

</TabItem>

<TabItem value="datagen" label="Datagen">

```java
new VillagerCompostable(
    // Whether farmer villagers can compost this item.
    // Defaults to 'false'.
    false
);
```

</TabItem>
</Tabs>

Example:

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
{
    "values": {
        // Allows a farmer villager to compost an acacia log, provided
        // it has the `minecraft:compostable` data component.
        "minecraft:acacia_log": {
            "can_villager_compost": true
        }
    }
}
```

</TabItem>

<TabItem value="datagen" label="Datagen">

```java
// Within `DataMapProvider#gather`.
this.builder(NeoForgeDataMaps.VILLAGER_COMPOSTABLES)
    // Allows a farmer villager to compost an acacia log, provided
    // it has the `minecraft:compostable` data component.
    .add(
        Items.ACACIA_LOG.builtInRegistryHolder(),
        new VillagerCompostable(true)
    );
```

</TabItem>
</Tabs>

:::note
An item is only compostable if it has the [`DataComponents#COMPOSTABLE` data component][datacomponent].
:::

## `neoforge:villager_types`

Allows configuring the villager type that will spawn based on the biome, as a replacement for `VillagerType#BY_BIOME`. This data map is located at `neoforge/data_maps/worldgen/biome/villager_types.json`, and its objects have the following structure:

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
{
    // The villager type that will spawn in this biome.
    // If no villager type is specified for a biome, then `minecraft:plains` will be used.
    "villager_type": "minecraft:desert"
}
```

</TabItem>

<TabItem value="datagen" label="Datagen">

```java
new BiomeVillagerType(
    // The villager type that will spawn in this biome.
    // If no villager type is specified for a biome, then `minecraft:plains` will be used.
    VillagerType.DESERT
);
```

</TabItem>
</Tabs>

Example:

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
{
    "values": {
        // Make desert villagers spawn in the jungle biome.
        "minecraft:jungle": {
            "villager_type": "minecraft:desert"
        }
    }
}
```

</TabItem>

<TabItem value="datagen" label="Datagen">

```java
// Within `DataMapProvider#gather`.
this.builder(NeoForgeDataMaps.VILLAGER_TYPES)
    // Make desert villagers spawn in the jungle biome.
    .add(
        Biomes.JUNGLE,
        new BiomeVillagerType(VillagerType.DESERT)
    );
```

</TabItem>
</Tabs>

## `neoforge:waxables`

Allows configuring the block a block will turn into when waxed (right clicked with a honeycomb), as a replacement for `HoneycombItem#WAXABLES`. This data map is also used to generate a block transformer (for scraping with an axe). This data map is located at `neoforge/data_maps/block/waxables.json`, and its objects have the following structure:

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
{
    // The waxed variant of this block.
    "waxed": "minecraft:iron_block",
    // When 'true', generates a `BlockTransformer.BlockTransformData` added
    // to the 'minecraft:axe' block transformer for waxing off.
    // Defaults to 'true'.
    "generate_block_transform": true
}
```

</TabItem>

<TabItem value="datagen" label="Datagen">

```java
new Waxable(
    // The waxed variant of this block.
    Blocks.IRON_BLOCK,
    // When 'true', generates a `BlockTransformer.BlockTransformData` added
    // to the 'minecraft:axe' block transformer for waxing off.
    // Defaults to 'true'.
    true
);
```

</TabItem>
</Tabs>

Example:

<Tabs>
<TabItem value="json" label="JSON" default>

```json5
{
    "values": {
        // Make gold blocks turn into iron blocks once waxed.
        "minecraft:gold_block": {
            "waxed": "minecraft:iron_block",
            "generate_block_transform": true
        }
    }
}
```

</TabItem>

<TabItem value="datagen" label="Datagen">

```java
// Within `DataMapProvider#gather`.
this.builder(NeoForgeDataMaps.OXIDIZABLES)
    // Make gold blocks turn into iron blocks once waxed.
    .add(
        Blocks.GOLD_BLOCK.builtInRegistryHolder(),
        new Waxable(Blocks.IRON_BLOCK, true)
    );
```

</TabItem>
</Tabs>

[datacomponent]: ../../../items/datacomponents.md
[datamap]: index.md
