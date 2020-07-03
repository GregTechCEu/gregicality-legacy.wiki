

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

