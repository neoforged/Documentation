---
description: How to add your own fluids.
sidebar_position: 1
---
# Fluids

In vanilla Minecraft, the two fluids - water and lava - are special types of [blocks][block] that can spread to neighboring blocks over a certain distance. They are generally not solid, and [entities][entity] can enter and "swim" in them.

In modded Minecraft, especially in many tech mods, fluids also take on the role of recipe ingredients. This is possible because fluids exist in a separate registry and are only added to the world using fluid blocks, essentially meaning that fluids can be seen in complete independence from blocks.

This article covers how to add your own fluids. For the in-world component of the fluid system, see [In-World Fluids][inworld]. For using fluids in a recipe context, see [Fluids in Recipes][recipes].

:::warning
Due to vanilla only having two fluids, and those fluids having a lot of special-casing, some of the systems in this category are very hacky and - due to a lot of edge cases that cannot be reasonably caught in testing - may not always work correctly. If you find a bug with fluids, please reach out to us on [Discord][discord], or open an issue on [GitHub][github].
:::

## Creating Fluids

Similar to [`Block`s][block], there is only ever one of each `Fluid` in the game. Due to this, a fluid should only ever be instantiated once, and that is during [registration]. Once the fluid is registered, you can then use the registered reference as needed.

```java
public static final DeferredRegister<Fluid> FLUIDS =
    DeferredRegister.create(Registries.FLUID, ExampleMod.MOD_ID);
```

### `Fluid` and `FlowingFluid`

`Fluid` is the base class that all fluids extend, mostly in the form of abstract methods, to determine its behavior, physics, and properties. Generally, a fluid can be split into two states: source and flowing. A fluid's source state typically indicates a 'still' fluid at its maximum block height. A flowing state, meanwhile, indicates a moving fluid, lowering in height the further away it is from the source, until coming to a stop.

`FlowingFluid` implements most of these abstract methods to provide basic behavior and physics, with only a few key properties left for a subclass to provide:

| Method                 | Description                                                                                                     |
|:----------------------:|:---------------------------------------------------------------------------------------------------------------|
| `canConvertToSource`   | When `true`, allows a flowing to be converted to a source state if there are two horizontally adjacent sources with a solid or fluid of the same type beneath. |
| `getSlopeFindDistance` | The number of blocks to horizontally search for a slope (air at one below the fluid Y) to determine fluid spread direction.                      |
| `getDropOff`           | How much to decrease the flowing state level by when spreading the fluid horizontally.                                                                                                   |
| `canBeReplacedWith`    | Whether the 'other' fluid can replace this fluid when placed from the given direction.                                                                                                      |
| `getTickDelay`         | The tick rate of the fluid, or how often to run `Fluid#tick`.                   |
| `createLegacyBlock`    | Sets the `BlockState` that represents the current `FluidState`.                   |

:::note
All fluid objects extend `FlowingFluid`. While you can extend `Fluid` itself, the number of calls that assume the fluid is a `FlowingFluid` makes patching much more complicated than simply extending the subclass.
:::

NeoForge provides the `BaseFlowingFluid` class that implements the above methods with the water fluid values except for `createLegacyBlock`, which uses the supplied block passed through the constructor.

### Fluid Properties

All fluids also take in a `Fluid.Properties`, which provide some basic metadata on how the fluid behaves. This includes:

- `descriptionId`: Sets the translation key of the fluid when viewing the fluid in certain context (e.g., viewing through the WAILA (What Am I Looking At?) mod).
- `sound`: The sound to play when performing a certain action.
- `fallDistanceMultiplier`: A scalar multiplied to the fall distance of an entity when touching the fluid.
- `canDrown`: If entities can drown in the fluid.
- `lightEmission`: Sets the light emission of the fluid, which must be a value between 0 and 15.

:::tip
See `Fluid.Properties` and `FluidPropertiesExtension` / `ExtendedFluidProperties` for a full list of properties. There are also some [tags in `FluidTags` / `Fluids.Tags`][tags] and [data maps][datamap] that determine some properties.

For example, `FluidTags#SWIMMABLE` determines if an entity can swim in the fluid.
:::

## Registering Fluids

Fluids can be [registered][registration] like any other registry object:

```java
public static final DeferredHolder<Fluid, BaseFlowingFluid> MOLTEN_IRON_FLUID =
    FLUIDS.register(
        // The registry name of the fluid.
        "molten_iron",
        // The factory for the fluid, accepting a `Fluid.Properties`.
        // Since we are using NeoForge's `BaseFlowingFluid`, we must
        // also supply a block, which is discussed in the 'In-World Fluids'
        // section.
        id -> new BaseFlowingFluid(
            Fluid.Properties.of()
                .descriptionId(Util.makeDescriptionId("fluid", id))
                // Sets the sounds for our fluid. Some of these are
                // only relevant if the fluid has an associated bucket
                // item, which we will look at later.

                // If no sound action is specified, then the sound maps
                // to when picking up the fluid in a bucket.
                .sound(SoundEvents.BUCKET_FILL_LAVA)
                .sound(SoundActions.BUCKET_EMPTY, SoundEvents.BUCKET_EMPTY_LAVA)
                // We cannot swim or drown in molten iron.
                .canDrown(false)
                // We want molten iron to slightly glow.
                .lightEmission(5),
            // We will set the liquid block to null for right now.
            // It will be further discussed in the 'In-World Fluids'
            // section.
            null
        )
    );
```

## Resources

While our fluid now exists, we aren't done yet: we still need to add the resource files for the fluid. This consists of the model, textures, and a translation.

Let's start with the model. This is done by creating a `FluidModel.Unbaked` and registering it to a fluid sin a [client-only][sides] [mod bus][modbus] [event handler][events]:

```java
@SubscribeEvent // on the mod event bus only on the physical client
public static void registerFluidModels(RegisterFluidModelsEvent event) {
    event.register(
        // Supplier of the fluid to attach the model to.
        MOLTEN_IRON_FLUID,
        // The unbaked fluid model.
        new FluidModel.Unbaked(
            // The still, flowing, and overlay texture materials.
            new Material(Identifier.fromNamespaceAndPath(ExampleMod.MOD_ID, "block/molten_iron_still")),
            new Material(Identifier.fromNamespaceAndPath(ExampleMod.MOD_ID, "block/molten_iron_flowing")),
            // The overlay material is nullable, so when `null`, no
            // overlay will be displayed. Overlays are only used for
            // in-world fluids, so if you don't have an in-world fluid,
            // it should always be null.
            new Material(Identifier.fromNamespaceAndPath(ExampleMod.MOD_ID, "block/molten_iron_overlay")),
            // The source used to tint the fluid textures. When `null`, no
            // tint is applied. See below for more info.
            null,
            // A custom renderer for the fluid. If `null`, uses the
            // default `FluidRenderer`.
            null
        )
    );
}
```

Next are the texture files. When creating your assets, it is recommended to use the vanilla water or lava texture as a basis. This is especially important with flowing fluids as they use what is effectively a 2x2 texture that is sampled by the flowing fluid renderer. The texture files must be named and placed as follows (where `examplemod` is your mod id):

- `assets/examplemod/textures/block/molten_iron_still.png` for the still texture,
- `assets/examplemod/textures/block/molten_iron_flowing.png` for the flowing texture, and
- `assets/examplemod/textures/block/molten_iron_overlay.png` for the overlay texture (if applicable).

:::warning
These paths match the relative paths we passed into `RegisterFluidModelsEvent#register`. You can place the files elsewhere, but you will need to adjust the paths in the renderer as well.

Fluid textures live in the block atlas. As such, they should be located in a `textures/block` folder.
:::

Most fluids are animated, so they will also need an accompanying `.png.mcmeta` file for each texture. Again, you can base these off the vanilla files. For more information, see the article on [animated textures][textures].

Finally, the translations. The translation key used by fluids is defined by `IFluidExtension#descriptionId()`. The `LanguageProvider` wraps around this via `#add(Fluid, String)` or `#addFluid` for supplied instances:

```java
// In your LanguageProvider
@Override
protected void addTranslations() {
    // Since `DeferredHolder<Fluid, BaseFlowingFluid>` implements
    // Supplier<? extends Fluid>, we can use `addFluid` for our
    // registered fluid.
    this.addFluid(MOLTEN_IRON_FLUID, "Molten Iron");
}
```

For more information, see [I18n and L10n/Datagen][i18n].

## Fluid Tint Sources

_See also: [Tinting][tinting]_

Like blocks, fluids can be tinted. In vanilla, water does this, while lava does not. NeoForge patches this system to enable mod support. All related logic goes through the `FluidTintSource` interface. In a simple implementation, it only overrides `#color()`:

```java
// If possible, we want to use a singleton.
public final class MoltenIronTintSource implements FluidTintSource {
    public static final MoltenIronTintSource INSTANCE = new MoltenIronTintSource();
    
    private MoltenIronTintSource() {}

    @Override
    public int color(FluidState state) {
        // Return whatever color you want here. The value is in ARGB format.
        // Make sure that you include a proper alpha value, otherwise the
        // rendering will be invisible.

        // An opaque, black tint.
        return 0xff000000;
    }
}
```

Once we have our tint source, we use it in the `RegisterFluidModelsEvent` like so:

```java
@SubscribeEvent // on the mod event bus only on the physical client
private static void registerFluidModels(RegisterFluidModelsEvent event) {
    event.register(
        // Supplier of the fluid to attach the model to.
        MOLTEN_IRON_FLUID,
        // The unbaked fluid model.
        new FluidModel.Unbaked(
            new Material(Identifier.fromNamespaceAndPath(ExampleMod.MOD_ID, "block/molten_iron_still")),
            new Material(Identifier.fromNamespaceAndPath(ExampleMod.MOD_ID, "block/molten_iron_flowing")),
            new Material(Identifier.fromNamespaceAndPath(ExampleMod.MOD_ID, "block/molten_iron_overlay")),
            // Our tint source instance here.
            MoltenIronTintSource.INSTANCE,
            null
        )
    );
}
```

:::tip
If the implementation only overrides `#color(FluidState)`, you can also use a functional interface lambda instead of a singleton class.
:::

For more complex behavior, `FluidTintSource` provides additional context methods, which defer to `#color(FluidState)` by default:

- `colorInWorld(FluidState fluidState, BlockState blockState, BlockAndTintGetter level, BlockPos pos)` - A position-sensitive method used when displaying the fluid in-world. Water uses this for biome-dependent colors.
- `colorAsStack(<TypedInstance<Fluid> & DataComponentGetter> stack)` - A stack-sensitive method, which can be used for e.g. [data component][datacomponent]-sensitive tinting. Unused in vanilla. NeoForge uses this within their `FluidContentsTint` for tinting the [bucket item model][bucket] based on the stored `FluidStack`.

In addition, `FluidTintSource` extends `BlockTintSource`, which means all the `BlockState`-sensitive methods are available as well.

[block]: ../blocks/index.md
[bucket]: ../resources/client/models/items.md#dynamic-fluid-container
[datacomponent]: ../items/datacomponents.md
[datamap]: ../resources/server/datamaps/builtin.md#neoforgefluid_temperatures
[discord]: https://discord.neoforged.net/
[entity]: ../entities/index.md
[events]: ../concepts/events.md
[github]: https://github.com/neoforged/NeoForge/issues
[i18n]: ../resources/client/i18n.md#datagen
[inworld]: inworld.md
[modbus]: ../concepts/events.md#event-buses
[recipes]: recipes.md
[registration]: ../concepts/registries.md#methods-for-registering
[sides]: ../concepts/sides.md
[tags]: ../resources/server/tags.md
[textures]: ../resources/client/textures.md#animated-textures
[tinting]: ../resources/client/models/index.md#tinting
