Welcome to the Snifferiety wiki!

### Adding new drops through code.
You simply type
`SnifferSeedRegistry.register(ITEM, WEIGHT);`.

### Adding new drops through the loot table.
You will need to go to `data\snifferiety\loot_tables\gameplay` and add the custom item into the `sniffer_seeds.json` file.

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

The above example adds the torchflower with the default weight of 7, as well as apples with a weight of 12.