WAX allows modders to add/remove or modify model entity behaviors.

Behaviors can be viewed as any functionality of an entity. Without a behavior, a model entity will just be a static prop.

Modifying existing, base game model entity behaviours can be done by modifying the `base.json` config file in `NieRAutomata/wax/behaviors/`.

Modders can isolate their mods by creating new JSON config files in `NieRAutomata/wax/behaviors/` to add behaviours to their mod's model entities, or to overwrite other's existing behaviours.

It is important to know that JSON config files are loaded alphabetically, from top to bottom. So a single file (or multiple) adding multiple behaviors with the same `object_id`, will be overwritten in that order. E.g. you have 2 behavior files; `a_behavior.json` & `b_behavior.json`. Both files declare behaviors to be added to `object_id` `c0610`. Only the last behavior in `b_behavior.json` with that `object_id` will be loaded into the game. (Note: Wildcard `object_id`s will always be loaded at the very end, with lowest priority. Read further to understand more.).

<p align='center'>
  :fire: Behaviour files are hot-reloaded for your convenience, however changes can only be seen after entities are reloaded, which in most instances requires reloading a save or returning to the main menu. :fire:
</p>

## Behaviour JSON Format
```json
[
  {
    "object_id": "",
    "behavior": "",
    "group_id": 0
  }
]
```

As you can see, the Behaviour JSON files all contain an array, denoted by the initial opening `[` and final `]`.

The array contains Behavior objects, their data contained within the `{`curly braces`}`, and objects are separated by `,`.

The fields and values inside the Behaviour object contain all the data:
* `object_id` is a 5 digit hexadecimal string, referencing the filename of the model entity this behavior maps to. The first digit prefix is mapped from filename prefix (see [the mapping table](https://github.com/WoefulWolf/wax/wiki/Filename-Prefix-to-Object-Id-Prefix)). The `object_id` string also supports `*` wildcards for mapping multiple `object_id`s to the same Behavior using a single object. Wildcard `object_id`s always have the lowest priority when being loaded.
* `behavior` is a string, selecting the behavior for the given model entity matching this object. It has to match an existing behavior from the list.
* `group_id` is a signed 32-bit integer, which current use isn't exactly known. For most cases I recommend just copying the `group_id` of another model entity with the same behavior in `base.json`.

**I highly recommend modders to take a look at the `base.json` config file in `NieRAutomata/wax/behaviors/` for an example config of every model entity behavior in the game.**

## Behaviors List
```

```
