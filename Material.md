## Backet Handler

```zenscript
    val steel as HiiragiMaterial = <material:steel>
```

## HiiragiMaterial

Import:
```
ragi_materials.material.HiiragiMaterial
```

| ZenProperty           | Description                              |
| :-------------------- | :--------------------------------------- |
| string name           | Used for Ore Dictionary Name             |
| int index             | Used for metadata                        |
| int color             | Determines the material color            |
| string formula        | Determines the material formula          |
| double molar          | Determines the molar mass of material    |
| int tempBoil          | Determines the boiling point of material |
| int tempMelt          | Determines the melting point of material |
| string translationKey | Format: `hiiragi_material.%s`            |

| ZenGetter                                    | Description                                      |
| :------------------------------------------- | :----------------------------------------------- |
| string translatedName                        | Translated name of the material                  |
| @Nullable ILiquidDefinition liquidDefinition | Returns `ILiquidDefinition` with a matching name |

| ZenMethod                                                      | Description                                                                 |
| :------------------------------------------------------------- | :-------------------------------------------------------------------------- |
| HiiragiMaterial addBracket(function(string) as string func)    | Returns copy of the material with modified formula                          |
| string getOreDictName()                                        | Ex. stainless_steel -> StainlessSteel                                       |
| bool hasFluid()                                                | Returns if the material has fluid                                           |
| bool hasFormula()                                              | Returns if the material has formula, false when ""                          |
| bool hasItemStack()                                            | Returns if the material has ItemStack                                       |
| bool hasItemStack(HiiragiShape shape)                          | Returns if the material has ItemStack with given shape                      |
| bool hasMolar()                                                | Returns if the molar mass is larger than 0.0                                |
| bool hasTempBoil()                                             | Returns if the boiling point is larger than 0                               |
| bool hasTempMelt()                                             | Returns if the boiling point is larger than 0                               |
| bool isGem()                                                   | Returns if the type of material is gem                                      |
| bool isMetal()                                                 | Returns if the type of material is metal                                    |
| bool isFluid()                                                 | Returns if the state of material is liquid or gas                           |
| bool isGas()                                                   | Returns if the state of material is gas                                     |
| bool isLiquid()                                                | Returns if the state of material is liquid                                  |
| bool isSolid()                                                 | Returns if the state of material is solid                                   |
| void addAlternativeName(string... name)                        | Adds alternative names: Ex. Aluminum for Aluminium                          |
| HiiragiMaterial setSmelted(HiiragiMaterial smelted, int count) | Sets the material when smelted and dust/ingot/gem count                     |
| HiiragiMaterial setBlockMultiplier(int multiplier)             | Sets the ingot/gem count required to craft block                            |
| HiiragiMaterial setIngotScale(int scale)                       | Sets the fluid amount per ingot/gem                                         |
| @Nullable ILiquidStack getILiquidStack(int amount)             | Returns `ILiquidStack` with a matching name, along with given amount        |
| IItemStack[] getIItemStacks(int count)                         | Returns `IItemStack` array with a matching material, along with given count |
| HiiragiPart getPart(HiiragiShape shape)                        | Returns `HiiragiPart` with given shape                                      |

## MaterialBuilder

Import:
```
ragi_materials.material.MaterialBuilder
```

| ZenProperty           |         Default          | Description                                                   |
| :-------------------- | :----------------------: | :------------------------------------------------------------ |
| string name           |            -             | Used for Ore Dictionary Name, **MUST BE UNIQUE!**             |
| int index             |            -             | Used for metadata, **MUST BE IN 1-32767 AND NOT DUPLICATED!** |
| int color             |         0xFFFFFF         | Determines the material color                                 |
| string formula        |            ""            | Determines the material formula                               |
| bool hasBucket        |           true           | Determines whether to generate fluid bucket                   |
| bool hasFluid         |           true           | Determines whether to generate material fluid                 |
| bool hasFluidBlock    |          false           | Determines whether to generate fluid block                    |
| double molar          |           0.0            | Determines the molar mass of material                         |
| int tempBoil          |            0             | Determines the boiling point of material                      |
| int tempMelt          |            0             | Determines the melting point of material                      |
| string translationKey | "hiiragi_material.$name" |                                                               |

## MaterialFactory

**MUST BE LOADED IN `#loader ragi_materials`!**

Import:
```
ragi_materials.material.MaterialFactory
```

| ZenMethod                                                                          | Description |
| :--------------------------------------------------------------------------------- | :---------- |
| static void createMaterial(string name, int index, function(MaterialBuilder) init) |             |

### Example

```zenscript
MaterialFactory.createMaterial("infinity", 30000, function(builder as MaterialBuilder) {
    builder.color = 0xFFFFFF;
});
```
