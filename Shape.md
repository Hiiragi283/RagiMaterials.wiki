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

| ZenMethod                                                                | Description                               |
| :----------------------------------------------------------------------- | :---------------------------------------- |
| static int getIngotScale(HiiragiMaterial material)                       |                                           |
| static void setIngotScale(HiiragiMaterial material, int scale)           |                                           |
| static int getBlockMultiplier(HiiragiMaterial material)                  |                                           |
| static void setBlockMultiplier(HiiragiMaterial material, int multiplier) |                                           |
| static int getBlockScale(HiiragiMaterial material)                       |                                           |
| int getIngotCount(HiiragiMaterial material)                              |                                           |
| int getScale(HiiragiMaterial material)                                   |                                           |
| HiiragiShape addAlternativeName(string... name)                          |                                           |
| IItemStack getIItemStack(HiiragiMaterial material, int count)            | Returns Material Item with given material |
| IItemStack[] getIItemStack(int count)                                    |                                           |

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

**MUST BE LOADED IN `#loader ragi_materials`!**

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

});
```
