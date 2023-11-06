## Expansions

- **MUST BE LOADED IN `#loader ragi_materials`!**

```zenscript
import ragi_materials.event.MaterialBuildEvent;
import ragi_materials.event.ShapeBuildEvent;
import ragi_materials.material.MaterialBuilder;
import ragi_materials.shape.ShapeBuilder;

events.onShapeBuild(function(event as ShapeBuildEvent) {
    val builder as ShapeBuilder = event.builder();
});

events.onMaterialBuild(function(event as MaterialBuildEvent) {
    val builder as MaterialBuilder = event.builder();
});
```
