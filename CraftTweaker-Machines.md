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

## Large Machine recipe
Some Large machine have there own RecipeMap because of reasons.<br/>

Large RecipeMap:
* LARGE_CHEMICAL_RECIPES (large_chemical_reactor)
* LARGE_MIXER_RECIPES (large_mixer)
* LARGE_FORGE_HAMMER_RECIPES (large_forge_hammer)

```
import mods.gregtech.recipe.RecipeMap;
import mods.gtadditions.recipe.LargeRecipeMap;

val largemixer = RecipeMap.getByName("large_mixer");
```

LargeRecipeMap is exactly the same as default RecipeMap from GTCE. The only things is a new method called `dupeForSmall()`, it will duplicate large recipe for small machine (that will avoid you to create 2 recipes one for small machine, one for large machine). **Keep in mind: you can only duplicate recipe if and only if the recipe is compatible with small recipe**.<br/>
For example, large mixer has 9 item slots instead of 4 from small mixer, so, a duplicate recipe with more than 4 items will crash your file.

```
largemixer.recipeBuilder()
.inputs([<ore:dustTin>, <ore:dustIron>])
.outputs(<ore:dustTinAlloy>.firstItem * 2)
.duration(200)
.EUt(8)
.dupeForSmall()
.buildAndRegister();

```