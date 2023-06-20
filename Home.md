Welcome to the Snifferiety wiki!

### Adding new drops through code.
As of 1.3.0 the system for registering new seeds has been completely changed.
Now, you will need a **SeedProperties** instance. This defines the weight of the drop as well as allowing for custom whitelists and blacklists for blocks to be defined.

Some examples:

`SnifferSeedRegistry.register(Blocks.CACTUS, new SeedProperties(70, SeedProperties.NOTHING, BlockTags.SAND));`

The above example makes the sniffer dig up a cactus item from blocks in the sand tag, and as no whitelist is defined, then it will only check if the block is not sand.

`SnifferSeedRegistry.register(Items.IRON_NUGGET, new SeedProperties(70, BlockTags.SAND, BlockTags.SHOVEL_MINEABLE));`

The above example makes it possible for sniffers to dig up iron nuggets from any block that uses shovels as its mineable tool, but also filters through sand blocks.

### Biome Filters.
Should be pretty self explanatory, whitelists and blacklists can allow you to control which biomes your seed item can be dug up in.
Examples for adding a whitelist and blacklist can be seen below:

'SnifferSeedRegistry.registerBiomeWhitelist(Items.APPLE, BiomeTags.IS_JUNGLE);'
        
'SnifferSeedRegistry.registerBiomeBlacklist(Items.APPLE, BiomeTags.ALLOWS_SURFACE_SLIME_SPAWNS);'

### Adding new drops through datapacks

You can also add blacklists and whitelists with the loot table ("seed" is the only required field, not including a value will cause it to register as the default value, or in the case of blacklists/whitelists will cause it to not have the filter.):

'{
   "entries":[
      {
         "seed":"minecraft:cherry_sapling",
         "weight":60,
         "block_whitelist":"minecraft:sniffer_diggable_block",
         "block_blacklist":"minecraft:sand",
         "biome_whitelist":"c:forest",
         "biome_blacklist":"c:climate_dry"
      }
   ]
}'

The above example adds the cherry sapling with a weight of 60, whitelist of sniffer_diggable_block, and blacklist of sand.
It will also only be found in biomes that are in the fabric common tag c:forest, and not in the tag c:climate_dry.


A few things to remember:
* Blacklists and whitelists use tags, you can use any tag you want, even your own custom ones.
* If a whitelist is not defined, then the seeds will use the vanilla sniffer_diggable_block tag as a whitelist.
* You can use an empty tag for the whitelist to make it not be dug up at all, which is useful for overriding vanilla values. Using the snifferiety:nothing tag will allow the sniffers to dig the seed up from any block.