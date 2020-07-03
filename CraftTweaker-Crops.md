## Add mystical flower 
```
#loader gregtech
import mods.gtadditions.mystical.Crop;
import mods.gregtech.material.MaterialRegistry;

val conductiveIron = MaterialRegistry.createIngotMaterial(600, "conductive_iron", 0xf7b29b, "shiny", 2);
conductiveIron.addFlags(["GENERATE_PLATE","GENERATE_GEAR"]);

Crop.addCrop(conductiveIron, 4);
```