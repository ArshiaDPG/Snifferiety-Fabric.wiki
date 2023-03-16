Welcome to the Snifferiety wiki!

### Adding new drops through code.
As of 1.3.0 the system for registering new seeds has been completely changed.
Now, you will need a **SeedProperties** instance. This defines the weight of the drop as well as allowing for custom whitelists and blacklists to be defined.

Some examples:

`SnifferSeedRegistry.register(Blocks.CACTUS, new SeedProperties(70, SeedProperties.NOTHING, BlockTags.SAND));`

The above example makes the sniffer dig up a cactus item from blocks in the sand tag, and as no whitelist is defined, then it will only check if the block is sand.

`SnifferSeedRegistry.register(Items.IRON_NUGGET, new SeedProperties(70, BlockTags.SAND, BlockTags.SHOVEL_MINEABLE));`

The above example makes it possible for sniffers to dig up iron nuggets from any block that uses shovels as its mineable tool, but also filters through sand blocks.

### Adding new drops through datapacks

You can also add blacklists and whitelists with the loot table (If you want the vanilla values, simply use the values from the example. Not including the whitelist and blacklist parameters will cause it to not register):

`{
   "entries":[
      {
         "seed": "minecraft:torchflower_seeds",
         "weight": 70,
         "whitelist": "minecraft:sniffer_diggable_block",
         "blacklist": "snifferiety:nothing"
      }
   ]
}`

The above example adds the torchflower with a weight of 70, whitelist of sniffer_diggable_block, and blacklist of nothing.


A few things to remember:
* Blacklists and whitelists use tags, you can use any tag you want, even your own custom ones.
* If only a blacklist is defined, then the seeds will drop from the default sniffer digging tag by default.
* Making both the whitelist and blacklist tag will cause the seed to not register at all (This can be used to remove already existing drops through datapacks).