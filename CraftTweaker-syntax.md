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

### Remove recipe by output

This mod also adds a method to remove all recipes from a specific recipe map by outputs. It can be accessed via `mods.gtadditions.recipe.Utils.removeRecipeByOutput(RecipeMap recipeMap, IItemStack[] outputs, ILiquidStack[] fluidOutputs, boolean useAmounts)`

Putting useAmounts to false will ignore the amounts of the item- and fluidstacks used as parameters and match all recipes without respect to the amounts.

Here is an example script removing the recipes resulting in 2 Iron Rods in the Extruder.
```
import mods.gtadditions.recipe.Utils;
import mods.gregtech.recipe.RecipeMaps;

val extruder = mods.gregtech.recipe.RecipeMap.getByName("extruder");

mods.gtadditions.recipe.Utils.removeRecipeByOutput(extruder, [<gregtech:meta_item_1:14033> * 2], [], true);
```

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



## Add mystical flower 
```
#loader gregtech
import mods.gtadditions.mystical.Crop;
import mods.gregtech.material.MaterialRegistry;

val conductiveIron = MaterialRegistry.createIngotMaterial(600, "conductive_iron", 0xf7b29b, "shiny", 2);
conductiveIron.addFlags(["GENERATE_PLATE","GENERATE_GEAR"]);

Crop.addCrop(conductiveIron, 4);
```

## Adding custom stone types

```#loader gregtech
import mods.gtadditions.recipe.Utils;

mods.gtadditions.recipe.Utils.registerStoneType("net.minecraft.init.Blocks", "DIAMOND_BLOCK", 14, "pickaxe", "diamond_block");
```

The method `registerStoneType(String className, String fieldName, int id, String tool, String name)` takes 5 inputs, the name of the class where the block is declared, the name of the field, the ID of the stone type in the stone type registry, the tool and the internal name of the stone type.

This is a fairly advanced method and if you need any help ask hjae#7876 in the Gregicality discord. If you were to register a stone type and at some point remove it this **WILL CORRUPT** your world. Finding the class where the block is declared isn't that complicated in most cases. I will give two examples.

In the code example I am using the Diamond Block as the base and it is declared in the Minecraft sourcefile Blocks.java. If we look at the source of it we see that it is packaged under `net.minecraft.init`
![](https://i.imgur.com/MHscURr.png)
This means that the final name of the class will be `net.minecraft.init.Blocks`. If we scroll down in this file and look for where the Diamond Block is declared we find

![](https://i.imgur.com/X2ywg8m.png)

We can see that `DIAMOND_BLOCK` is our field name.

The available IDs for stone types are 14-127. 0-13 are taken by GTCE and the internal stone type registry has a limit on 128 types.

The tool string can be "pickaxe", "shovel" etc. I'm not entirely sure the exact range of the tools that you're able to put there but "pickaxe" and "shovel" should cover pretty much every need. If you have any questions about this again contact hjae#7876 in the Gregicality discord.

The internal name isn't that important and really it's most important use is that the texture you want to use has to named whatever you put in. In my example my texture was called `diamond_block.png`. This file has to be located in `resources\gtadditions\blocks`.

### Another example

For example if I wanted to add the block Umberstone added by the Erebus mod as a stone type I would locate the Erebus [source](https://github.com/vadis365/TheErebus), then locate the [class](https://github.com/vadis365/TheErebus/blob/mc1.12/src/main/java/erebus/ModBlocks.java) where the blocks are registered, in most cases it should be called something along the lines of ModBlocks. Next, we look at the source and find the class name

![](https://i.imgur.com/Jjkpqpo.png)

From this we see that `erebus.ModBlocks` is our class name. Next we locate where the Umberstone block is defined.

![](https://i.imgur.com/pDm8tZU.png)

From this we can see that our field name is `UMBERSTONE`.

Next we have to find the texture to be able to allow GTCE code to use it to make ores. Hopefully I'll be able to find a consistent way of finding the texture but for now this will have to do. Block textures should always be located in `resources\assets\modname\textures\blocks\`. In this case we find the file at

![](https://i.imgur.com/ysUZqtR.png)