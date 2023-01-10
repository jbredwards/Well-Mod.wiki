# Basics #
When first launching the game, an empty config option for `Data` will generate. Here you can specify different arguments for the well under different conditions.
By default, it should look something like this:
```
data={Data:[]}
```
Inside these brackets, you can specify different fluids and generation rates for specific altitudes, biomes, and biome tags. Here is an example:
```
{Data:[
{MinTicks:50,MaxTicks:60,Fluid:{FluidName:"lava",Amount:1000},Biomes:["forest","plains"],BiomeTags:["nether"]},
{MinTicks:20,MaxTicks:120,Fluid:{FluidName:"crude_oil",Amount:500},Biomes:["desert"],BiomeTags:["sandy","ocean"]}
]}
```

In this example, a bucket of lava generates each 50 to 60 ticks in forests, plains, and any type of Nether biome; while half a bucket of crude oil (from any mod that adds such a fluid) generates each 20 to 120 ticks (because oil is more RNG that lava of course!) in deserts and any "sandy" or ocean type of biome.

# Arguments #
* **MinTicks** and **MaxTicks** delimit the random number of ticks between fluid generation. Set to the same number for a constant supply.
* **Fluid** generates a FluidStack using the same system forge uses (FluidStack.loadFluidStackFromNBT) which you need to specify in `FluidName`. You can get this using external mods like [CraftTweaker](https://www.curseforge.com/minecraft/mc-mods/crafttweaker). You also need to specify the amount in milibuckets of fluid (1000 mb is 1 bucket)
* **Biomes** (optional) specifies the biome registry names this fluid can generate in
* **BiomeTags** (optional) specifies the biomes registered to a forge `BiomeDictionary.Type` this fluid can generate in all. These are specified below.

## Biome tags ##
These are registered by vanilla and specific mods on their own. You have to find them yourself, but most of the time they are self-evident.
* `HOT`
* `COLD`
* `SPARSE`
* `DENSE`
* `WET`
* `DRY`
* `SAVANNA`
* `CONIFEROUS`
* `JUNGLE`
* `SPOOKY`
* `DEAD`
* `LUSH`
* `NETHER`
* `END`
* `MUSHROOM`
* `MAGICAL`
* `RARE`
* `OCEAN`
* `RIVER`
* `WATER`
* `MESA`
* `FOREST`
* `PLAINS`
* `MOUNTAIN`
* `HILLS`
* `SWAMP`
* `SANDY`
* `SNOWY`
* `WASTELAND`
* `BEACH`
* `VOID`