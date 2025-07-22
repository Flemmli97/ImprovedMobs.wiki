Placeholder work in progress.


For now here is an example config for mob overrides:

```json
{
  "type": "minecraft:zombie",
  "attributes": {
    "replace_config": true,
    "value": {
      "additional": {},
      "attributes": {
        "minecraft:generic.max_health": {
          "operation": "add_value",
          "value": "100"
        }
      }
    }
  },
  "breakable_blocks": {
    "replace_config": false,
    "value": []
  },
  "features": [
    "ATTRIBUTES"
  ]
}
```