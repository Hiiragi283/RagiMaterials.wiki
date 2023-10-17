# Material Properties

|   Field Name    |        Class        | Variable |       Default Value        |                                 description                                 |
| :-------------: | :-----------------: | :------: | :------------------------: | :-------------------------------------------------------------------------: |
|      name       |       String        |    No    |             -              |              used for primal ore dict name, **must be unique**              |
|      index      |         Int         |    No    |             -              |             used for material item metadata, **must be unique**             |
|      color      |         Int         |   Yes    |         `0xFFFFFF`         |                                                                             |
|     formula     |       String        |   Yes    |             ""             |                                                                             |
|      molar      |       Double        |   Yes    |           `0.0`            |    if less than 0.0, this material is considered to have no molar mass.     |
|    shapeType    |  HiiragiShapeType   |   Yes    |         `INTERNAL`         |                                                                             |
|    tempBoil     |         Int         |   Yes    |            `0`             | if less than 0, this material is considered to have no boiling temperature. |
|    tempMelt     |         Int         |   Yes    |            `0`             | if less than 0, this material is considered to have no melting temperature. |
| translationKey  |       String        |   Yes    | "hiiragi_material.${name}" |                                                                             |
|   oreDictAlt    | MutableList<String> |    No    |     `mutableListOf()`      |                                                                             |
|   fluidBlock    |  (Fluid) -> Block?  |   Yes    |         `{ null }`         |                                                                             |
|  fluidSupplier  |    () -> Fluid?     |   Yes    | `{ MaterialFluid(this) }`  |                                                                             |
| machineProperty |  MachineProperty?   |   Yes    |            null            |                                                                             |
