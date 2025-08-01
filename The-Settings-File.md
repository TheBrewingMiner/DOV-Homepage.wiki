# Settings

This is the file that should be overridden rather than be made as a new instance. Its first and foremost purpose is to allow the user to disable the vanilla large ore veins if desired, and allow or disallow other veins to potentially take their place if there is overlap in their definitions.

The settings file contains three main fields:  
- ```vanilla_veins_enabled```: _Optional_, defaults to true.
- ```vanilla_priority```: _Optional_, defaults to true.
- ```shuffle_source```: **Required**. Takes a density function, referenced or inlined.

# The Shuffling System

Dynamic Ore Veins considers all large ore vein definitions as a list of veins to choose from. It then evaluates, from first to last, the dimension, the vein toggle, and the conditions of each vein. The first vein that succeeds in all these checks is the one to be placed at a position. To resolve conflicts between multiple veins vying for the same positions and to avoid internal logical bias towards some, the list of veins are shuffled. When enabled, vanilla large ore veins will always be evaluated first, unless ```vanilla_priority``` is set to false.

While the purpose of the shuffling system is to resolve overlapping vein conflicts, it is NOT meant to be a cure-all solution. While it can enable some leniency in how each vein is defined, it is not recommended to define veins with the same conditions unless explicitly desired.

## Shuffle Source

To provide multiple different evaluation orders for the vein list, The randomness used in shuffling the list is seeded by ```shuffle_source```. The ```shuffle_source``` density function is sampled at a given position, and then floored to provide discrete regions. The default provided by ```dynamic_veins:shuffle_source``` is a simple scaled noise density function. The noise itself can be viewed here: [Misode](https://misode.github.io/worldgen/noise/?share=J5ufj6NZBz). This field will accept any valid density function, though remember that it will ALWAYS be floored. If you do not intend to use a different function when overriding the settings, use ```dynamic_veins:shuffle_source```.

# Debug Settings

The debugging statements themselves are not optimized for general use, and design-wise, are outdated. However, they are still accessible to you through the settings file, like so:

```
{
"vanilla_veins_enabled": true,
...
"debug": {
    "height_range": false,
    "shuffled_list": false,
    "vein_success": false
  }
}
``` 

The debug field is optional, and defaults to what is shown above. In addition, each individual field is optional and defaults to false.

When set to true:  
- ```height_range```: Prints the height range of the vein being placed that the system finds (See Min/Max Y page). Prints for _every_ block that a vein qualifies for.
- ```shuffled_list```: Prints the shuffled vein list and settings information (vanilla veins and their priority), as well as the values used for the shuffling seed.
- ```vein_success```: Prints a success message for _every_ vein block placed, as well as the position of the success.