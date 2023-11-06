## Bracket Handler

```zenscript
val ingot as HiiragiShape = <shape:ingot>
```

## HiiragiShape

Import:
```
ragi_materials.shape.HiiragiShape
```

| ZenProperty | Description                    |
| :---------- | :----------------------------- |
| string name | Used for Ore Dictionary Prefix |

| ZenMethod                                                                | Description                                                              |
| :----------------------------------------------------------------------- | :----------------------------------------------------------------------- |
| static int getIngotScale(HiiragiMaterial material)                       | Gets the fluid amount per ingot/gem with given material                  |
| static void setIngotScale(HiiragiMaterial material, int scale)           | Sets the fluid amount per ingot/gem with given material                  |
| static int getBlockMultiplier(HiiragiMaterial material)                  | Gets the ingot/gem count required to craft block with given material     |
| static void setBlockMultiplier(HiiragiMaterial material, int multiplier) | Sets the ingot/gem count required to craft block with given material     |
| static int getBlockScale(HiiragiMaterial material)                       | Gets the fluid amount per block with given material                      |
| int getIngotCount(HiiragiMaterial material)                              | Returns `getScale(material) / getIngotScale(material)`                   |
| int getScale(HiiragiMaterial material)                                   | Returns fluid amount with given material                                 |
| HiiragiShape addAlternativeName(string... name)                          | Adds alternative names: Ex. rod for stick                                |
| IItemStack getIItemStack(HiiragiMaterial material, int count)            | Returns Material Item with given material                                |
| IItemStack[] getIItemStack(int count)                                    | Returns `IItemStack` array with a matching shape, along with given count |

## ShapeBuilder

Import:
```
ragi_materials.shape.ShapeBuilder
```

| ZenProperty                         |              Default               | Description                                                      |
| :---------------------------------- | :--------------------------------: | :--------------------------------------------------------------- |
| string name                         |                 -                  | Used for Ore Dictionary Prefix, **MUST BE UNIQUE!**              |
| MaterialScaleFunction scaleFunction |  `HiiragiMaterial material -> 0`   | Returns fluid amount with given material                         |
| MaterialPredicate itemPredicate     | `HiiragiMaterial material -> true` | Determines whether to generate Material Item with given material |

## ShapeFactory

- **MUST BE LOADED IN `#loader ragi_materials`!**

Import:
```
ragi_materials.shape.ShapeFactory
```

| ZenMethod                                                         | Description |
| :---------------------------------------------------------------- | :---------- |
| static void createShape(string name, function(ShapeBuilder) init) |             |

### Example

```zenscript
ShapeFactory.createShape("cube", function(builder as ShapeBuilder) {
    builder.scaleFunction = function(material as HiiragiMaterial) {
        return HiiragiShape.getIngotScale(material) * 4;
    };
    builder.itemPredicate = function(material as HiiragiMaterial) {
        return material.isMetal();
    };
});
```
