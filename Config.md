Placeholder work in progress.


## Mob specific overrides

Starting with 1.14.0 you can now define various mob specific configs via a datapack.

For that create a json file under `data/<namespace>/improvedmobs/entity_configs` 

Using that you can define following:
* What features an entity type should have
* Optional: List of breakable blocks
* Optional: Attributes based on difficulty

If you are using code (and thus have access to datagen) you can use the generator `EntityOverridesProvider` to make those jsons.

Otherwise the schema is as follows:

```jsonc
{
  "type": "string", // The entity type
  "attributes": {
    "replace_config": true, // If true will use the values defined below ONLY. Otherwise combines with it. Attributes defined here take precedence
    "value": {
      "additional": {
        "name": "expression" // Valid names are: MAGIC_RESISTANCE, PROJECTILE_DAMAGE_MULTIPLIER, EXPLOSION_DAMAGE_MULTIPLIER. This is here because attributes are not server side only
      },
      "attributes": {
        "attribute": {
          "operation": "string", // Operations include add_value, add_multiplied_base, add_multiplied_total
          "value": "expression"
        }
      }
    }
  },
  "breakable_blocks": {
    "replace_config": true, // If true replaces the config values. Otherwise combines them
    "value": [] // Either a tag or list of blocks
  },
  "features": [] // List of enabled features. Optional. If not present defaults to the config
}
```

`expression`: A math expression to calculate the value.  
`type`: This can either be a tag, the id of an entity type, or a mod id

Example applying to vanilla zombies:

```jsonc
{
  "type": "minecraft:zombie",
  "attributes": {
    "replace_config": true,
    "value": {
      "additional": {},
      "attributes": {
        "minecraft:generic.max_health": {
          "operation": "add_value",
          "value": "100" // Zombies have 100 health more than vanilla always 
        }
      }
    }
  },
  "breakable_blocks": {
    "replace_config": false,
    "value": []
  },
  "features": [
    "ATTRIBUTES" // Only have attribute feature enabled and nothing else
  ]
}
```