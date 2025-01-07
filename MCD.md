WAX allows modders to add or modify MCD localization strings in the game.

A starting template config file for adding a new MCD message can be found in `NieRAutomata/wax/mcd/template/` as `template.json`.

It is important to know that JSON config files are loaded alphabetically, from top to bottom. So a single file (or multiple) adding multiple MCD messages with the same `event_name` (in the same `filename` and `locale`), will be overwritten in that order. E.g. you have 2 item files; `a_mcd.json` & `b_mcd.json`. Both files declare a message to be added to `messcore.mcd` with `event_name` `CORE_ITEM_NAME_445`. Only the last message in `b_mcd.json` with that `event_name` will be loaded into the game.

## MCD JSON Format
```json
[
  {
    "filename": "",
    "messages": [
      {
        "event_name": "",
        "locale": "",
        "font_id": 0,
        "paragraphs": [
          [
            "",
            ""
          ],
          [
            "",
            ""
          ]
        ]
      }
    ]
  }
]
```
* `filename` is a string value, referencing the base game MCD file where the new messages will be added into, or existing messages patched. This requires some knowledge of the game, but in most cases (such as item names and descriptions) this will be `messcore.mcd`.
* `messages` is an array of message objects for the specified file, each containing the following data:
  * `event_name` is a string value, which contains the name of the event which will have new messages added or modified. Please find some example `event_name` values below at [Example Event Names](#example-event-names).
  * `locale` is a string value, which contains the 2 letter locale code for which this message will be. The list of locales found in the NieR:Automata engine can be found below at [Locales](#locales).
  * `font_id` is an unsigned 16-bit integer, referencing the id of the font to be used from `filename`, for most messages in `messcore.mcd` such as item names and descriptions, one can use `36` for the standard `us` locale alphanumeric font used in NieR:Automata.
  * `paragraphs` is an array of paragraphs, which themselves are just arrays containing strings for each line. See the example below:

```json
"paragraphs": [
  [
    "This is line 1 of paragraph 1",
    "This is line 2 of paragraph 1"
  ],
  [
    "This is line 1 of paragraph 2",
    "This is line 2 of paragraph 2"
  ]
]
```


## Locales

| Locale Code | Language |
| ------------- | ------------- |
| jp | Japanese |
| us | English (United States) |
| gb | **[Unused in Steam Edition]** _but probably English (United Kingdom)_ |
| de | German |
| fr | French |
| es | Spanish |
| it | Italian |
| pt | **[Unused in Steam Edition]** _but probably Portuguese_ |
| fc | **[Unused in Steam Edition]** _and unknown_ |
| el | **[Unused in Steam Edition]** _but maybe Greek?_ |
| cn | **[Unused in Steam Edition]** _but probably Chinese (Simplified)_ |
| tw | **[Unused in Steam Edition]** _but probably Chinese (Traditional)_ |
| kr | **[Unused in Steam Edition]** _but probably Korean_ |

## Example Event Names
### WAX Specific Event Names
`WAX_ITEM_NAME_###`: The name of an item added using WAX, replace `###` with the item's `unique_id` of the item found in [ItemInfo](https://github.com/WoefulWolf/wax/wiki/ItemInfo).

`WAX_ITEM_HELP_###`: The description of an item added using WAX, replace `###` with the item's `unique_id` of the item found in [ItemInfo](https://github.com/WoefulWolf/wax/wiki/ItemInfo).

### General Game Event Names
`CORE_ITEM_NAME_###`: The name of an item found in the base game, replace `###` with the item's id.

`CORE_ITEM_HELP_###`: The description of an item found in the base game, replace `###` with the item's id.