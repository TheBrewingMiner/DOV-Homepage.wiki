The following will cover all the fields for a large ore vein object, and whether they are required or not for the game to parse.

# Config

- ```ore```: **Required**. Takes a resource key or a block state provider. This is the main block (i.e. copper ore or deepslate iron ore) of the vein.

- ```secondary_ore```: **Required**. Takes a resource key or a block state provider. This is what would be the raw ore block in vanilla veins.

- ```secondary_ore_chance```: _Optional_, defaults to 0.02. The percentage chance that ```secondary_ore``` is placed instead of ```ore```.

- ```filler_block```: **Required**. Takes a resource key or a block state provider. In vanilla, this is the stone type of the vein (i.e, tuff for iron veins, granite for copper veins).

- ```vein_toggle```: _Optional_, defaults to ```noise_router```'s vein toggle and threshold of [-1, 1]. Used to determine which vein is "active" at a position. **See "Density Function Arguments."**

- ```vein_ridged```: _Optional_, defaults to ```noise_router```'s vein ridged and threshold of [-1, 1]. Used to shape the vein. **See "Density Function Arguments."**

- ```vein_gap```: _Optional_, defaults to ```noise_router```'s vein gap and threshold of [-1, 1]. Used to create gaps between the ores (place ```filler_block```). **See "Density Function Arguments."**