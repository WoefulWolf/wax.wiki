WAX allows modders to add new items to the game.

A starting template config file for adding a new item can be found in `NieRAutomata/wax/item_info/template/` as `template.json`.

Modders can add multiple new items using a single JSON file, or have multiple.

It is important to know that JSON config files are loaded alphabetically, from top to bottom. So a single file (or multiple) adding multiple items with the same `unique_id`, will be overwritten in that order. E.g. you have 2 item files; `a_item.json` & `b_item.json`. Both files declare an items to be added with `unique_id` 969. Only the last item in `b_item.json` with that `unique_id` will be loaded into the game.

<p align='center'>
  :no_entry_sign: Currently, WAX only supports items of id_type: 0 :no_entry_sign:
</p>

## ItemInfo JSON Format
```json
[
  {
    "unique_id": 0,
    "obj_id": "",
    "max_num": 0,
    "name": "",
    "no_trash": false,
    "die_discard": false,
    "id_type": 0,
    "category": 0,
    "state_0_buy": 0,
    "state_0_sell": 0,
    "state_1_buy": 0,
    "state_1_sell": 0,
    "state_2_buy": 0,
    "state_2_sell": 0
  }
]
```
As you can see, the ItemInfo JSON files all contain an array, denoted by the initial opening `[` and final `]`.

The array contains ItemInfo objects, their data contained within the `{`curly braces`}`, and objects are separated by `,`.

The fields and values inside the ItemInfo object contain all the data:
* `unique_id` is an unsigned 32-bit integer used throughout the game to identify the item, make sure to make it something unique.
* `obj_id` is a string value, storing the underlying object used for the item. For pretty much all items besides weapons, this should be set to `it0000`.
* `max_num` is an unsigned 32-bit integer used to limit the maximum number of this item may be held in the player inventory at any given time.
* `name` is a string value, storing the item's name, and primarily referenced in [ShopInfo](https://github.com/WoefulWolf/wax/wiki/ShopInfo) files.
* `no_trash` is a boolean (true/false) value, indicating if the item can be dropped/destroyed by the player.
* `die_discard` is a boolean (true/false) value, indicating if the item should be dropped by the player upon death (this is unused in-game).
* `id_type` is a signed 32-bit integer value storing the type of the item. Currently WAX only supports `id_type 0`.
* `category` is a signed 32-bit integer value storing the category of the item. Some categories include:

| Category | Items |
| ------------- | ------------- |
| 0  | Recoveries  |
| 1  | Consumable Buffs |
| 2  | More Consumable Buffs |
| 4  | Ingredients |
| 6  | Key Items |
| 7  | Fish |
* `state_#_buy` is a signed 32-bit integer value storing the buy cost of this item during the game stage. See the 3 game stages below.
* `state_#_sell` is a signed 32-bit integer value storing the sell cost of this item during the game stage. See the 3 game stages below.

| State | Name|
| ------------- | ------------- |
| 0  | Default |
| 1  | Route/B |
| 2  | Route/C |

### ItemInfo examples from the base game
Small Recovery:
```json
{
  "unique_id": 0,
  "obj_id": "it0000",
  "max_num": 99,
  "name": "item_rec_S",
  "no_trash": false,
  "die_discard": false,
  "id_type": 0,
  "category": 0,
  "state_0_buy": 100,
  "state_0_sell": 50,
  "state_1_buy": 150,
  "state_1_sell": 75,
  "state_2_buy": 300,
  "state_2_sell": 150
}
```
Lunar Tear:
```json
{
  "unique_id": 992,
  "obj_id": "it0000",
  "max_num": 1,
  "name": "item_uq_floralDecoration",
  "no_trash": true,
  "die_discard": false,
  "id_type": 0,
  "category": 6,
  "state_0_buy": 20000,
  "state_0_sell": 10000,
  "state_1_buy": 20000,
  "state_1_sell": 10000,
  "state_2_buy": 20000,
  "state_2_sell": 10000
}
```