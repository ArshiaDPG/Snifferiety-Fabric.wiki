Welcome to the Snifferiety wiki!

### Adding new drops through code.
You simply type

`SnifferSeedRegistry.register(ITEM, WEIGHT);`

or `SnifferSeedRegistry.register(40, Items.APPLE, Items.CACTUS, etc.);`

### Adding new drops through the loot table.
You will need to go to `data\snifferiety\loot_tables\gameplay` and add the custom item into the `sniffer_seeds.json` file (Note that this will override the original and any other mod's attempt at using this method. It is best to use this method only when making modpacks).

Each entry requires a "seed" and "weight" value, just like adding through code.

An example seen below:

`{
  "entries": [
    {
      "seed": "minecraft:torchflower_seeds",
      "weight": 7
    },
	{
      "seed": "minecraft:apple",
      "weight": 12
    }
  ]
}`

The above example adds the torchflower with a weight of 7, as well as apples with a weight of 12.

### Whitelists

As of version 1.2.0 it is possible to make seeds drop only on certain blocks. (Please note that it is currently not possible to do this through the loot table.)
You may use the `registerWhiteListable` method to do this, as seen below:

`SnifferSeedRegistry.registerWhiteListable(Items.CACTUS, 60, BlockTags.SAND);`

or `SnifferSeedRegistry.registerWhiteListable(60, BlockTags.SAND, Items.CACTUS, etc.);`

The method is very similar to the normal registry, however it has an extra parameter which takes in a block tag that consists of all blocks you'd like whitelisted.