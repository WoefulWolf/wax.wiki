WAX allows modders to add/remove or modify hairspray items and their colors.

Modifying existing, base game hairsprays can be done by modifying the `base.json` config file in `NieRAutomata/wax/hairsprays/`.

Modders can isolate their mods by creating new JSON config files in `NieRAutomata/wax/hairsprays/` which can add new hairsprays to the game.

It is important to know that JSON config files are loaded alphabetically, from top to bottom. So a single file (or multiple) adding multiple hairsprays with the same `hairspray_id`, will be overwritten in that order. E.g. you have 2 hairspray files; `a_hairspray.json` & `b_hairspray.json`. Both files declare hairsprays to be added with `hairspray_id` `1f`. Only the last hairspray in `b_hairspray.json` with that `hairspray_id` will be loaded into the game.

<p align='center'>
  :fire: Hairspray files are hot-reloaded for your convenience, changes can be seen immediately in-game. :fire:
</p>

## Hairspray JSON Format
```json
[
  {
    "item_name": "",
    "item_id": 0,
    "hairspray_id": "0",
    "color": {
      "r": 1.0,
      "g": 1.0,
      "b": 1.0,
      "a": 1.0
    }
  }
]
```
As you can see, the Hairspray JSON files all contain an array, denoted by the initial opening `[` and final `]`.

The array contains Hairspray objects, their data contained within the `{`curly braces`}`, and objects are separated by `,`.

The fields and values inside the Hairspray object contain all the data:
* `item_name` is a string value, storing the name of the hairspray for easy reference, this does not change anything in-game and is only included for conveniently identifying this hairspray.
* `item_id` is an unsigned 32-bit integer storing the item as to which this hairspray object references to, this should match the `unique_id` of the item found in [ItemInfo](https://github.com/WoefulWolf/wax/wiki/ItemInfo).
* `hairspray_id` as a single byte, hexadecimal string used to uniquely identify this hairspray. This should only be a value between `0` and `ff`.
* `color` is a 4 field object, storing the RGBA color of this hairspray. Each RGBA value is 32-bit floating value. These values can go above `1.0`, resulting in emissive properties.

**I highly recommend modders to take a look at the `base.json` config file in `NieRAutomata/wax/hairsprays/` for an example config of every hairspray in the game.**