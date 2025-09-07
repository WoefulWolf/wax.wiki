## Mod Load Order
It is important to know that mod directories inside `/wax/mods/` are loaded alphabetically. So config files inside a mod folder named `a-mod` will before those in `b-mod`, meaning `b-mod` configs will overwrite any conflicting `a-mod` configs. For example with accessory mods, if both mods declare accessories to be added with `accessory_id` `250`. Only the accessory in `b-mod` with that `accessory_id` will be loaded into the game. (Multiple config files inside the same directory also get loaded alphabetically). 

## MiscTex Files For WAX Added Items
Normally for modifying an item's thumbnail image, one places the appropriate DAT/DTT files in `NieRAutomata/data/misctex/` with the base filenames of `misctex_item_thumb_###.dat/dtt` (with `###` being the item's id, from `item_info`).

However, with new item's added through WAX, the game had to be patched to load DAT/DTT files in the same directory, but with the base filename of `misctex_wax_###.dat/dat`. This conveniently also differentiates WAX item asset files from normal ones.