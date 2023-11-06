## Bracket Handler

```zenscript
val ingotIron as HiiragiPart = <part:ingot:iron>
```

## HiiragiPart

- `HiiragiPart` extends `IOreDictEntry`, so you can
  - use `HiiragiPart` as `IOreDictEntry` or `IIngredient`
  - call `IOreDictEntry` or `IIngredient` methods from `HiiragiPart`

Import:
```
ragi_materials.part.HiiragiPart
```

| ZenProperty             | Description |
| :---------------------- | :---------- |
| HiiragiShape shape      |             |
| HiiragiMateial material |             |

| ZenMethod                                                       | Description                                                                              |
| :-------------------------------------------------------------- | :--------------------------------------------------------------------------------------- |
| @Nullable static HiiragiPart fromOreDict(IOreDictEntry oreDict) | Converts `IOreDictEntry` into `HiiragiPart`, returns null when a matching part not found |
| IItemStack[] getIItemStacks(int count)                          | Returns `IItemStack` array with a matching part, along with given count                  |
| int getScale()                                                  | Returns `shape.getScale(material)`                                                       |
| string getTranslatedName()                                      | Returns `shape.getTranslatedName(material)`                                              |

## PartDictionary

Import:
```
ragi_materials.part.PartDictionary
```

| ZenMethod                                                          | Description                                                         |
| :----------------------------------------------------------------- | :------------------------------------------------------------------ |
| static void register(IItemStack stack, HiiragiPart part)           | Links given part with the stack if the stack is not linked any part |
| static bool contains(IItmStack stack)                              | Returns if the stack is linked with any part                        |
| @Nullable static HiiragiPart getPart(IItemStack stack)             | Returns part linked to given stack                                  |
| static bool hasStack(HiiragiPart part)                             | Returns if the part is linked with stack                            |
| @Nullable static IItemStack getStack(HiiragiPart part, int count)  | Returns the first `IItemStack` linked to given part                 |
| static IItemStack[] getStacks(HiiragiPart part, int count)         | Returns `IItemStack` array linked to given part                     |
| static bool hasStack(HiiragiShape shape)                           | Returns if the shape is linked with any stack                       |
| static IItemStack[] getStacks(HiiragiShape shape, int count)       | Returns `IItemStack` array linked to given shape                    |
| static bool hasStack(HiiragiMaterial material)                     | Returns if the material is linked with any stack                    |
| static IItemStack[] getStacks(HiiragiMaterial mateiral, int count) | Returns `IItemStack` array linked to given material                 |
