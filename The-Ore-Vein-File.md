The following will cover all the fields for a large ore vein object, and whether they are required or not for the game to parse.

# Config

- ```ore```: **Required**. Takes a resource key or a block state provider. This is the main block (i.e. copper ore or deepslate iron ore) of the vein.

- ```secondary_ore```: **Required**. Takes a resource key or a block state provider. This is what would be the raw ore block in vanilla veins.

- ```secondary_ore_chance```: _Optional_, defaults to 0.02. The percentage chance that ```secondary_ore``` is placed instead of ```ore```.

- ```filler_block```: **Required**. Takes a resource key or a block state provider. In vanilla, this is the stone type of the vein (i.e, tuff for iron veins, granite for copper veins).

- ```vein_toggle```: _Optional_, defaults to ```noise_router```'s vein toggle and threshold of [-1, 1]. Used to determine which vein is "active" at a position. **See "Density Function Arguments."**

- ```vein_ridged```: _Optional_, defaults to ```noise_router```'s ```vein_ridged```. Used to shape the vein. Takes a density function, either referenced or inlined.

- ```vein_gap```: _Optional_, defaults to ```noise_router```'s ```vein_gap```. Used to create gaps between the ores (place ```filler_block```). Takes a density function, either referenced or inlined.

- ```vein_settings```: _Optional_; Defaults shown below. This is used to tune the constants of the vein computation for making decisions of what block to place.
    - ```min_ore_richness```: _Optional_, defaults to 0.1. The minimum chance of ```ore``` placing when eligible.
    - ```max_ore_richness```: _Optional_, defaults to 0.3. The maximum chance of ```ore``` placing when eligible.
    - ```min_richness_threshold```: _Optional_, defaults to 0.4. The minimum threshold for vein block placement and "ore richness."
    - ```max_richness_threshold```: _Optional_, defaults to 0.6. The maximum threshold for "ore_richness."
        - The above four are used in a clamped map. That is, they are linearly mapped like so: (```min_ore_richness```, ```min_richness_threshold```) -> (```max_ore_richness```, ```max_richness_threshold```). This is used with the absolute of ```vein_toggle``` and compared to a random float to determine whether to place an ore or not.
    - ```vein_solidness```: _Optional_, defaults to 0.7. Used to skip block placement if a random float is larger than its value.
    - ```skip_ore_threshold```: _Optional_, defaults to -0.3. If ```vein_gap```'s value at a position is less than or equal to this value, neither ```ore``` nor ```secondary_ore``` will be placed.
    - ```edge_roundoff_begin```: _Optional_, defaults to 20. The distance from the bottom and top y levels at which the vein starts to "fade" out.
    - ```max_edge_roundoff```: _Optional_, defaults to 0.2. The penalty against the absolute of ```vein_toggle``` as the y level reaches the top/bottom bounds.
- ```dimension```: _Optional_, defaults to "minecraft:overworld." Takes a resource key or list of resource keys of dimensions. Determines which dimensions the vein is allowed to generate in.
- ```conditions```: _Optional_, defaults to a height range of [world bottom + 4, world top - 4]. Takes a single condition or list of conditions. **See Conditions page**.

## Density Function Arguments

The fields ```vein_toggle```, ```vein_ridged```, and ```vein_gap``` all can take either a density function (either referenced or inlined) or a "density threshold" object. If provided with a density function, it will default to a density threshold object (see below) with the provided density function as input and thresholds [-1, 1].

Despite the fact that ```vein_ridged``` and ```vein_gap``` _can_ take a density threshold and is treated internally as such, it is actually unnecessary. Truthfully, only a density function will suffice for those two fields. They are only used for shaping the vein, and the thresholds are completely unnecessary for those fields.

The thresholds _are_ necessary for ```vein_toggle```, since this field is tested according to the thresholds to determine if the vein is allowed to generate at a position.

The format of a density threshold object is:  
```
{  
    "input": <A density function (referenced or inline)>. If none is provided, it will be null*.
    "min_threshold": Optional; defaults to negative infinity. The minimum inclusive threshold for this object.
    "max_threshold": Optional; defaults to positive infinity. The maximum inclusive threshold for this object.
}
```

*Note that null inputs are allowed ONLY for the three fields listed above. If the input is null in a "density_threshold" condition (See Conditions page), an error will be thrown!