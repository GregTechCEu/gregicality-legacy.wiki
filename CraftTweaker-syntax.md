This mod adds expands on the amount of machines in Gregtech and adds large variants of the others. Almost all of the machines added by this mod can be used in Crafttweaker recipes. For basic GTCE CraftTweaker syntax please see [this](https://docs.blamejared.com/1.12/en/Mods/GregTechCE/GregTechCE) link.

Most machines can be accessed using `mods.gregtech.recipe.RecipeMap.findByName()`.

Here are the recipe maps that this mod registers:
* cluster_mill
* assembly_line
* mass_fab
* replicator
* cracker_unit
* circuit_assembler
* electric_sieve
* attractor
* large_chemical_reactor
* chemical_dehydrator
* chemical_plant
* large_mixer
* blast_alloy
* large_forge_hammer
* simple_ore_washer
* nuclear_reactor
* decay_chamber
* nuclear_breeder

There are also 2 fuel recipe maps added:
* rocket_fuel
* naquadah_reactor

As we can see only a few of the large machines currently have their own individual recipe maps. These can be used to register recipes that can not be processed in a singleblock variant of the machine.

This mod also adds a method to remove all recipes from a specific recipe map by outputs. It can be accessed via `mods.gtadditions.recipe.Utils.removeRecipeByOutput(RecipeMap recipeMap, IItemStack[] outputs, ILiquidStack[] fluidOutputs, boolean useAmounts)`

Putting useAmounts to false will ignore the amounts of the item- and fluidstacks used as parameters and match all recipes without respect to the amounts.

Here is an example script removing the recipes resulting in 2 Iron Rods in the Extruder.
```
import mods.gtadditions.recipe.Utils;
import mods.gregtech.recipe.RecipeMaps;

val extruder = mods.gregtech.recipe.RecipeMap.getByName("extruder");

mods.gtadditions.recipe.Utils.removeRecipeByOutput(extruder, [<gregtech:meta_item_1:14033> * 2], [], true);
```

## Add mystical flower 
```
#loader gregtech
import mods.gtadditions.mystical.Crop;
import mods.gregtech.material.MaterialRegistry;

val conductiveIron = MaterialRegistry.createIngotMaterial(600, "conductive_iron", 0xf7b29b, "shiny", 2);
conductiveIron.addFlags(["GENERATE_PLATE","GENERATE_GEAR"]);

Crop.addCrop(conductiveIron, 4);
```