WAX allows modders to add/remove or modify outfit items and their visible meshes for each character.

Modifying existing, base game outfits can be done by modifying the `base.json` config file in `NieRAutomata/wax/outfits/`.

Modders can isolate their mods by creating new JSON config files in `NieRAutomata/wax/outfits/` which can add new outfits to the game.

It is important to know that JSON config files are loaded alphabetically, from top to bottom. So a single file (or multiple) adding multiple outfits with the same `outfit_id`, will be overwritten in that order. E.g. you have 2 outfit files; `a_outfit.json` & `b_outfit.json`. Both files declare outfits to be added with `outfit_id` 250. Only the last outfit in `b_outfit.json` with that `outfit_id` will be loaded into the game.

<p align='center'>
  :fire: Outfit JSON files are hot-reloaded for your convenience, changes can be seen immediately in-game. :fire:
</p>

## Outfit JSON Format
```json
{
  "pl_2b_outfits": [
    {
      "item_id:" 0,
      "outfit_id": 0,
      "outfit_name": "",
      "meshes": [],
      "broken_meshes": [],
      "non_broken_meshes": [],
      "self_destruct_show_meshes": [],
      "self_destruct_hide_meshes": [],
      "eyemask_meshes": [],
      "non_eyemask_meshes": [],
      "combat_meshes": [],
      "non_combat_meshes": [],
      "hairspray_meshes": [],
      "effects": []
    }
  ],
  "pl_9s_outfits": [
    {
      "item_id:" 0,
      "outfit_id": 0,
      "outfit_name": "",
      "meshes": [],
      "prologue_meshes": [],
      "holy_meshes": [],
      "no_right_meshes": [],
      "tower_meshes": [],
      "self_destruct_show_meshes": [],
      "self_destruct_hide_meshes": [],
      "eyemask_meshes": [],
      "non_eyemask_meshes": [],
      "combat_meshes": [],
      "non_combat_meshes": [],
      "hairspray_meshes": [],
      "effects": []
    }
  ],
  "pl_a2_outfits": [
    {
      "item_id:" 0,
      "outfit_id": 0,
      "outfit_name": "",
      "meshes": [],
      "self_destruct_show_meshes": [],
      "self_destruct_hide_meshes": [],
      "combat_meshes": [],
      "non_combat_meshes": [],
      "wig_meshes": [],
      "hairspray_meshes": [],
      "effects": []
    }
  ]
}
```

<p align='center'>
  :warning: The following descriptions might contain minor spoilers. :warning:
</p>

* `pl_2b_outfits` is an array of 2B outfit objects, each containing the following data:
  * `item_id` is a signed 32-bit integer storing the item as to which this outfit object references to, this should match the `unique_id` of the item found in [ItemInfo](https://github.com/WoefulWolf/wax/wiki/ItemInfo). The only exception is where this value is `null` and the `outfit_id` 0, then this outfit references 2B's base outfit (displayed when no outfit item is equipped).
  * `outfit_id` is an unsigned 32-bit integer used to uniquely identify this outfit. Keep it unique!
  * `outfit_name` is a string value, storing the name of the outfit for easy reference, this does not change anything in-game and is only included for conveniently identifying this outfit.
  * `meshes` is an array of string values, containing the names of meshes that are visible at all time and in all states of the character when this outfit is equipped.
  * `broken_meshes` is an array of string values, containing the names of meshes that are visible during 2B's "broken" state (end of A).
  * `non_broken_meshes` is an array of string values, containing the names of meshes that are visible when 2B is not in the "broken" state.
  * `self_destruct_show_meshes` is an array of string values, containing the names of meshes that are visible when 2B is in the "self-destruct" state.
  * `self_destruct_hide_meshes` is an array of string values, containing the names of meshes that are hidden when 2B is in the "self-destruct" state.
  * `eyemask_meshes` is an array of string values, containing the names of meshes that are visible when 2B's eyemask should be shown (e.g. when Camouflage Goggles are NOT equipped and most stages of the game).
  * `non_eyemask_meshes` is an array of string values, containing the names of meshes that are visible when 2B's eyemask should be hidden (e.g. when Camouflage Goggles are equipped and certain scripted moments in the game).
  * `combat_meshes` is an array of string values, containing the names of meshes that are visible when 2B is in combat (e.g. during attacks).
  * `non_combat_meshes` is an array of string values, containing the names of meshes that are visible when 2B is out of combat (e.g. during most normal gameplay).
  * `hairspray_meshes` is an array of string values, containing the names of meshes that are affected by the color changing effect when using hairspray items.
  * `effects` is an array of either string or object values. These effects are applied to the character when the outfit is equipped, or continuously whilst equipped. Much like the `effects` field of [Accessories](https://github.com/WoefulWolf/wax/wiki/Accessories). For more information on outfit effects, see the [effects list](#effects-list) section below.

* `pl_9s_outfits` is an array of 9S outfit objects, each containing the following data:
  * `item_id` is a signed 32-bit integer storing the item as to which this outfit object references to, this should match the `unique_id` of the item found in [ItemInfo](https://github.com/WoefulWolf/wax/wiki/ItemInfo). The only exception is where this value is `null` and the `outfit_id` 0, then this outfit references 9S's base outfit (displayed when no outfit item is equipped).
  * `outfit_id` is an unsigned 32-bit integer used to uniquely identify this outfit. Keep it unique!
  * `outfit_name` is a string value, storing the name of the outfit for easy reference, this does not change anything in-game and is only included for conveniently identifying this outfit.
  * `meshes` is an array of string values, containing the names of meshes that are visible at normal game states when this outfit is equipped.
  * `prologue_meshes` is an array of string values, containing the names of meshes that are visible in prologue when 9S is in his heavily damaged state.
  * `holy_meshes` is an array of string values, containing the names of meshes that are visible in when 9S is full of holes (I legit can't find the actual point in the game where this state is used, but it exists in the files).
  * `no_right_meshes` is an array of string values, containing the names of meshes that are visible when 9S loses his right arm.
  * `tower_meshes` is an array of string values, containing the names of meshes that are visible when 9S is in the tower and "acquires" a certain hand.
  * `self_destruct_show_meshes` is an array of string values, containing the names of meshes that are visible when 9S is in the "self-destruct" state.
  * `self_destruct_hide_meshes` is an array of string values, containing the names of meshes that are hidden when 9S is in the "self-destruct" state.
  * `eyemask_meshes` is an array of string values, containing the names of meshes that are visible when 9S's eyemask should be shown (e.g. when Camouflage Goggles are NOT equipped and most stages of the game).
  * `non_eyemask_meshes` is an array of string values, containing the names of meshes that are visible when 9S's eyemask should be hidden (e.g. when Camouflage Goggles are equipped and certain scripted moments in the game).
  * `combat_meshes` is an array of string values, containing the names of meshes that are visible when 9S is in combat (e.g. during attacks).
  * `non_combat_meshes` is an array of string values, containing the names of meshes that are visible when 9S is out of combat (e.g. during most normal gameplay).
  * `hairspray_meshes` is an array of string values, containing the names of meshes that are affected by the color changing effect when using hairspray items.
  * `effects` is an array of either string or object values. These effects are applied to the character when the outfit is equipped, or continuously whilst equipped. Much like the `effects` field of [Accessories](https://github.com/WoefulWolf/wax/wiki/Accessories). For more information on outfit effects, see the [effects list](#effects-list) section below.

* `pl_a2_outfits` is an array of A2 outfit objects, each containing the following data:
  * `item_id` is a signed 32-bit integer storing the item as to which this outfit object references to, this should match the `unique_id` of the item found in [ItemInfo](https://github.com/WoefulWolf/wax/wiki/ItemInfo). The only exception is where this value is `null` and the `outfit_id` 0, then this outfit references 9S's base outfit (displayed when no outfit item is equipped).
  * `outfit_id` is an unsigned 32-bit integer used to uniquely identify this outfit. Keep it unique!
  * `outfit_name` is a string value, storing the name of the outfit for easy reference, this does not change anything in-game and is only included for conveniently identifying this outfit.
  * `meshes` is an array of string values, containing the names of meshes that are visible at all time and in all states of the character when this outfit is equipped.
  * `self_destruct_show_meshes` is an array of string values, containing the names of meshes that are visible when A2 is in the "self-destruct" state.
  * `self_destruct_hide_meshes` is an array of string values, containing the names of meshes that are hidden when A2 is in the "self-destruct" state.
  * `combat_meshes` is an array of string values, containing the names of meshes that are visible when A2 is in combat (e.g. during attacks).
  * `non_combat_meshes` is an array of string values, containing the names of meshes that are visible when A2 is out of combat (e.g. during most normal gameplay).
  * `wig_meshes` is an array of string values, containing the names of meshes that are hidden when A2's wig accessory is not equipped (do note, that in the game's code, the concept of the wig is inverted as to what one would normally think. A2's long hair is by default **VISIBLE** but made **HIDDEN** when the wig unequipped).
  * `hairspray_meshes` is an array of string values, containing the names of meshes that are affected by the color changing effect when using hairspray items.
  * `effects` is an array of either string or object values. These effects are applied to the character when the outfit is equipped, or continuously whilst equipped. Much like the `effects` field of [Accessories](https://github.com/WoefulWolf/wax/wiki/Accessories). For more information on outfit effects, see the [effects list](#effects-list) section below.

**I highly recommend modders to take a look at the `base.json` config file in `NieRAutomata/wax/outfits/` for an example config of every outfit in the game.**

## Effects List

### UseHairSpray
```json
{
  "UseHairSpray": 0
}
```
When this outfit is equipped, it emulates the player "using" a hairspray item with the matching `hairspray_id` value specified. See [Hairsprays](https://github.com/WoefulWolf/wax/wiki/Hairsprays).