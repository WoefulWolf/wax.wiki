WAX allows modders to add or remove items from the inventory of shops, or even create new shops all together.

Modifying existing, base game shops can be done by modifying the `base.json` config file in `NieRAutomata/wax/shop_info/`.

Modders can isolate their mods by creating new JSON config files in `NieRAutomata/wax/shop_info/` which either add items to existing shops, or add new shops themselves.

It is important to know that JSON config files are loaded **alphabetically**, so multiple files making changes to the same shop, will be added in that order. E.g. you have 3 shop files; `a_shop.json`, `b_shop.json` & `c_shop.json`. All three files declare an item to be added to shop `shop_Supermarket` state 0. These 3 items will appear in the shop according to the order of the shop files; `a_shop.json`'s item first, `b_shop.json`'s second, etc.

<p align='center'>
  :fire: ShopInfo files are hot-reloaded for your convenience every time you open a shop in-game. :fire:
</p>

## ShopInfo JSON File Format
```json
[
  {
    "shop_name": "",
    "shop_id": -1,
    "state_0_name": "",
    "state_1_name": "",
    "state_2_name": "",
    "state_3_name": "",
    "state_4_name": "",
    "state_5_name": "",
    "state_6_name": "",
    "state_0_items": [],
    "state_1_items": [],
    "state_2_items": [],
    "state_3_items": [],
    "state_4_items": [],
    "state_5_items": [],
    "state_6_items": []
  }
]
```

As you can see, the ShopInfo JSON files all contain an array, denoted by the initial opening `[` and final `]`.

The array contains ShopInfo objects, their data contained within the `{`curly braces`}`, and objects are separated by `,`.

The fields and values inside the ShopInfo object contain all the data:

* `shop_name` is a string value, which is used to identify the shop in game scripts.
* `shop_id` is a signed integer value which use isn't exactly known, but make it something unique if you are adding a new shop.
* `state_#_name` are all string values, which is used by the game when looking up what contents to place in the shop during which game states, it is recommended to keep it in the `Shop/#` format seen in the `base.json` config file.
* `state_#_items` are all arrays of string values, containing the item names of items to be sold in the shop during that game state. 
For example an array containing the strings of
```json
"state_0_items": [
  "item_rec_S",
  "item_rec_M",
  "item_rec_L"
],
```
will result in a shop selling Small, Medium and Large Recoveries during state 0.


**I highly recommend modders to take a look at the `base.json` config file in `NieRAutomata/wax/shop_info/` for an example config of every shop in the game.**