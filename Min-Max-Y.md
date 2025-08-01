As you might have extrapolated from previous pages or are familiar with, the large ore vein calculations take into account a vertical height range. In vanilla Minecraft, this height range is the minimum and maximum y levels that a vein is allowed to generate within. Notice that height ranges are only ever defined by height range conditions, which the JSON file does not require you to use (Recall that if the ```conditions``` field is empty in a vein config, it defaults to a height range condition of [world bottom + 4, world top - 4]). Height range conditions are both implicitly and explicitly the height range used in vein calculations. From hereon, "generation height range" will refer to the height range used in vein calculation (ultimately used to calculate the vertical "fade" of the vein).

# Generation Height Range

One or multiple height range conditions may be defined in a vein's conditions list. DOV will scan the conditions list and compile all the height ranges it finds into a list. The height range conditions in this list are then tested against the position the vein is attempting to generate at. There are three potential outcomes of this process:

- One matching height range is found for the current position. This height range will be the generation height range.
- More than one height range matches the current position. DOV will combine these height ranges into one, and then use that for the generation height range.
- No matching height range is found. A default will be used ([world bottom + 4, world top - 4]).

Consider the following:
Let us say that this is the ONLY height range condition for a given vein config.
```
{
    "type": "dynamic_veins:height_range",
    "min_inclusive": { "absolute": -20 },
    "max_inclusive": { "absolute":  34 }
}

```
Therefore, the generation height range will be [-20, 34].

Say we have:
```
"conditions": [
   ...
    {
        "type": "dynamic_veins:height_range",
        "min_inclusive": { "absolute": -20 },
        "max_inclusive": { "absolute":  34 }
    },
    {
        "type": "dynamic_veins:height_range",
        "min_inclusive": { "absolute": 50 },
        "max_inclusive": { "absolute": 94 }
    }
   ...
]
```
These two height range conditions are distinct; they have no overlap. If the vein is attempting to generate, say, at y level 0, its generation height range is [-20, 34]. In contrast, if it is attempting to generate at, say, y level 67, its generation height range is [50, 94]. If the vein attempts to generate outside of either of these height ranges, it will fail, therefore there is no need to even consider the height ranges for a valid generation range.

Now let's take a look at overlapping conditions.
```
"conditions": [
   ...
    {
        "type": "dynamic_veins:height_range",
        "min_inclusive": { "absolute": -14 },
        "max_inclusive": { "absolute":  67 }
    },
    {
        "type": "dynamic_veins:height_range",
        "min_inclusive": { "absolute": 45 },
        "max_inclusive": { "absolute": 94 }
    }
   ...
]
```
The same logic still applies, but there is more nuance in this scenario. Here, we have:  
- Individual ranges:
  - [-14, 67]
  - [ 45, 94]
- With an overlap:
  - [45, 67]

Again, depending on which y level the vein is attempting to generate at, different decisions will be made. If the vein attempts to generate at a y level within either range but _outside_ that overlapping interval, the individual range will be the generation height range. However, if the y level is within the overlapping range, DOV will instead combine the two individual height ranges into a larger one— in this case: [-14, 94]. Many overlapping height ranges will be combined like so.

## Nested Height Ranges

A limitation of this system is that height ranges in ```any_of``` or ```all_of``` conditions are not prevented from being combined if multiple matching height ranges are found, which might not match what you intuitively understand when reading condition trees with nested conditions. In other words, all height range conditions in the conditions list will be taken into account, regardless of logical combinations with other conditions, such as biome or density thresholds.

This system also handles ```not``` conditions properly. When a height range condition is within a ```not```, DOV will invert the range before testing against the y level of the vein's generation attempt. This also works for multiple height ranges within a ```not```.  
For example:
```
{
  "type": "dynamic_veins:not",
  "conditions": [
    {
      "type": "dynamic_veins:height_range",
      "min_inclusive": {
        "above_bottom": 0
      },
      "max_inclusive": {
        "above_bottom": 4
      }
    },
    {
      "type": "dynamic_veins:height_range",
      "min_inclusive": {
        "absolute": 48
      },
      "max_inclusive": {
        "below_top": 0
      }
    }
  ]
}
``` 
As you may expect, this resolves to a valid height range of [world bottom + 4, 48]. Because this essentially resolved down to one height range, the generation height range is simply that.

Now let us look at the conditions list of the example obsidian vein in its entirety:

```
"conditions": {
    "type": "dynamic_veins:not",
    "conditions": {
      "type": "dynamic_veins:not",
      "conditions": [
        {
          "type": "dynamic_veins:any_of",
          "conditions": [
            {
              "type": "dynamic_veins:all_of",
              "conditions": [
                {
                  "type": "dynamic_veins:height_range",
                  "min_inclusive": {
                    "absolute": 76
                  },
                  "max_inclusive": {
                    "absolute": 84
                  }
                },
                {
                  "type": "dynamic_veins:biome",
                  "biomes": "minecraft:plains"
                }
              ]
            },
            {
              "type": "dynamic_veins:not",
              "conditions": [
                {
                  "type": "dynamic_veins:height_range",
                  "min_inclusive": {
                    "above_bottom": 0
                  },
                  "max_inclusive": {
                    "above_bottom": 4
                  }
                },
                {
                  "type": "dynamic_veins:height_range",
                  "min_inclusive": {
                    "absolute": 48
                  },
                  "max_inclusive": {
                    "below_top": 0
                  }
                }
              ]
            }
          ]
        }
      ]
    }
  }
```
Here, in addition to what was shown previously, there are now a total of three height ranges, all of which are nested in arbitrary ```not``` conditions. The first inner height range— the one that is tied with the biome condition— is inverted twice. The first inversion resolves to two height ranges: [world bottom, 75] and [85, world top]. The second inversion correctly handles these two and finds the height range not covered by them: the original [76, 84]. The same logic applies to the next ```not```, which we already covered in the previous example. The two outer ```not```s cancel out, leading to the vein to have valid height ranges [world bottom + 4, 48] and [76, 84]. Both of these are mutually exclusive, and therefore the generational height range will be either one or the other.

You can extend this behavior to all branches of the conditions tree and find all the height ranges that can and ever will be considered. If any of the resolved height ranges overlap, you know that veins within that particular overlapping range may have merged height ranges as their generational height range.

# Implications

The big takeaway from this section is that the relationship between generation height and height conditions is more nuanced than it might first appear. The actual consequence of overlapping height ranges is that the "fading out" of the vein relative to the y levels may not be as you might have expected. In other words, this only affects the richness settings of the vein. It does not affect at what y levels the vein will generate, because the valid height ranges to generate in are determined by the ```conditions``` first and foremost.

If you absolutely want self-contained veins in different height ranges, you should either define mutually exclusive height ranges within the ```conditions``` tree, or define multiple vein configs for different heights.