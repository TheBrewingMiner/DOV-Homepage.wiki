The ```conditions``` field of an ore vein config can take a direct condition as well as a list of conditions. If this field is provided a list of conditions, all the conditions within the list must pass for the vein to attempt to generate. In other words, a list of conditions is considered as an ```all_of``` (See "Combining Conditions"). You may think of the ```conditions``` field as an extension of the ```vein_toggle```; Both must pass at a position in order for a vein to be eligible to generate.

All conditions are in the namespace ```dynamic_veins``` (e.g. ```dynamic_veins:<type>```). You can also find examples of their use in the "Example Veins" datapacks in the repository here and in the individual repositories. 

_**Note that all fields shown in the conditions below are required unless specified otherwise.**_

# Basic Condition Types

There are four basic condition types that directly translate to a given condition within the world:

## Height Range

Defines a height range, with inclusive bounds, that the vein is allowed to generate in. Expects a vertical anchor for each bound.

```
{
    "type": "dynamic_veins:height_range,
    "min_inclusive": <{ "absolute"/"above_bottom"/"below_top" }>
    "max_inclusive": <{ "absolute"/"above_bottom"/"below_top" }>
}
```

Example: A vein may generate if it is above y level 0 and below four blocks from the world top.
```
{
    "type": "dynamic_veins:height_range,
    "min_inclusive": { "absolute": 0 }
    "max_inclusive": { "below_top": 4 }
}
```

## Always True

Indicates that the vein should generate always as long as the config fits the dimension and vein toggle. This condition has no extra fields.

```
{
    "type": "dynamic_veins:always_true"
}
```

## Biome

Whitelists a specific biome or biomes the vein is allowed to generate in. Expects a biome resource key or list of biome resource keys.

```
{
    "type": "dynamic_veins:biome",
    "biomes": <Either biome or [biome 1, biome 2, ... ]>

}
```

Example 1: The vein is allowed to generate in vanilla deserts.

```
{
    "type": "dynamic_veins:biome",
    "biomes": "minecraft:desert"
}
```  

Example 2: The vein is allowed to generate in soul sand valleys and basalt deltas.
```
{
    "type": "dynamic_veins:biome",
    "biomes": [
        "minecraft:soul_sand_valley",
        "minecraft:basalt_deltas"
    ]
}
```

## Density Threshold

Restricts the vein's eligible positions to the inclusive thresholds of a provided density function.

```
{
    "type": "dynamic_veins:density_threshold",
    "input": <A density function, referenced or inlined>,
    "min_threshold": Optional. Defaults to negative infinity.
    "max_threshold": Optional. Defaults to positive infinity.
}
```

Example 1: Allow the vein to generate when "minecraft:overworld/ridges_folded" is non-negative.
```
{
    "type": "dynamic_veins:density_threshold",
    "input": "minecraft:overworld/ridges_folded",
    "min_threshold": 0.0
}
```

Example 2: Allow the vein to generate when "minecraft:overworld_large_biomes/continents" is within [-0.20, 0.85] at the position.
```
{
    "type": "dynamic_veins:density_threshold",
    "input": "minecraft:overworld_large_biomes/continents",
    "min_threshold": -0.20,
    "max_threshold": 0.85
}
```

Unlike the three density function fields in the config, these are absolutely NOT allowed to be null. An NPE error will be thrown if ```input``` is empty.


# Combining Conditions

To further build on the power the basic conditions give you over the large ore vein generation, there are three logical operation conditions. These allow you to combine simple predicates into more-highly-specified condition trees.

Like the root ```conditions``` field of the vein config, these logical conditions can take one direct condition or lists of them. However, this does not mean that the lists of conditions are treated as an implicit ```all_of```.

## All Of

All conditions specified in this operation must pass. If any fail, the entire thing fails.

```
{
    "type": "dynamic_veins:all_of",
    "conditions" <Either a {} or [{}, ...] >
}
```

Example:
```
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
}
```

## Any Of

If any condition of those specified in this operation passes, the entire operation passes. Otherwise, it fails.

```
{
    "type": "dynamic_veins:any_of",
    "conditions" <Either a {} or [{}, ... ]>
}
```

Example: The vein is allowed to generate in any of the following height ranges: [72, 78], [83, 85], [90, 95].
```
{
    "type": "dynamic_veins:any_of",
    "conditions": [
        {
             "type": "dynamic_veins:height_range",
             "min_inclusive": {
                 "absolute": 72
              },
              "max_inclusive": {
                 "absolute": 78
            }
        },
        {
             "type": "dynamic_veins:height_range",
             "min_inclusive": {
                 "absolute": 83
             },
             "max_inclusive": {
                 "absolute": 85
             }
         },
         {
              "type": "dynamic_veins:height_range",
              "min_inclusive": {
                  "absolute": 90
              },
              "max_inclusive": {
                  "absolute": 95
              }
         }
    ]
}
```

## Not

Inverses the success/failure of the condition specified within this operation. In a list of conditions, if none match, the operation succeeds. If at least one condition passes, then the entire operation fails. This is equivalent to a NOR operation.

```
{
    "type": "dynamic_veins:not",
    "conditions": <{} or [{}, ... ]>
}
```

Example: The vein should not generate within the height range [20, 22].
```
{
    "type": "dynamic_veins:not",
    "conditions": {
        "type": "dynamic_veins:height_range",
        "min_inclusive": { "absolute": 20 },
        "max_inclusive": { "absolute": 22 }
     }
}
```

# Nested Conditions Example

The following is an intentionally unnecessarily complicated condition tree used during testing, found in the example obsidian vein.

Example: The vein will NOT generate within four blocks of the world bottom, and will NOT generate at or above y level 48. If the biome is a vanilla plains biome, the vein may also generate within the height range [76, 84].
```
{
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