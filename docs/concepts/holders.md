# Holders and Holder Sets

[Datapack registries][registries] load their entries when a world is opened. For example, a biome modifier can refer to biomes from the biome registry. Its codec determines which registry to look in and how to decode the reference.

## Holders

A `Holder<T>` wraps a value of type `T`. A `Holder.Reference<T>` points to a registered value by its resource key. A `Holder.Direct<T>` wraps a value without a registry key. A codec that supports inline values can decode an inline definition as a direct holder. In code, call `Holder#value` to retrieve the wrapped value.

## Holder Sets

A `HolderSet<T>` selects multiple holders from one registry. A `HolderSet.Named<T>` represents the entries in a [tag][tags]. A `HolderSet.Direct<T>` stores holders explicitly. A direct set can contain references to registered values.

For example, the `biomes` field of an [add-features biome modifier][biomemodifier] accepts a holder set. Each of the following values can be used for that field:

```json5
// A single registered biome.
"minecraft:plains"
```

```json5
// An explicit list of registered biomes.
["minecraft:plains", "minecraft:sunflower_plains"]
```

```json5
// A named holder set backed by a biome tag.
"#minecraft:is_forest"
```

Some holder-set codecs require an array for explicit entries, even for a single entry. Check the field's format before using the single-entry form.

## NeoForge Holder Set Types

NeoForge provides additional holder set types. The examples below are values for the `biomes` field and use built-in biome IDs and tags. Each input set uses the same registry as the outer set.

### Intersection

`neoforge:and` selects entries present in every set in its `values` array.

```json5
{
    "type": "neoforge:and",
    "values": [
        // Start with the biomes in the forest tag.
        "#minecraft:is_forest",
        // Narrow that selection to these biomes.
        ["minecraft:forest", "minecraft:birch_forest"]
    ]
}
```

### Union

`neoforge:or` selects entries present in at least one set in its `values` array. The selection below includes the forest tag and also includes plains.

```json5
{
    "type": "neoforge:or",
    "values": ["#minecraft:is_forest", ["minecraft:plains"]]
}
```

### Complement

`neoforge:not` selects every entry in the registry outside the set in its `value` field. This example excludes the forest tag from the entire biome registry. To exclude an entry from a smaller selection, use a `neoforge:not` set as one of the inputs to `neoforge:and`.

```json5
{
    "type": "neoforge:not",
    "value": "#minecraft:is_forest"
}
```

### All Entries

`neoforge:any` selects every entry in the registry. It takes no input fields.

```json5
{
    "type": "neoforge:any"
}
```

[biomemodifier]: ../worldgen/biomemodifier.md#add-features
[registries]: registries.md#datapack-registries
[tags]: ../resources/server/tags.md
