WAX allows modders to add/remove or modify accessories items, their effects and visible meshes for each character. WAX also allows players to equip multiple accessories at the same time!

Modifying existing, base game accessories can be done by modifying the `base.json` config file in `NieRAutomata/wax/accessories/`.

Modders can isolate their mods by creating new JSON config files in `NieRAutomata/wax/accessories/` which can add new accessories to the game.

It is important to know that JSON config files are loaded alphabetically, from top to bottom. So a single file (or multiple) adding multiple accessories with the same `accessory_id`, will be overwritten in that order. E.g. you have 2 accessory files; `a_accessory.json` & `b_accessory.json`. Both files declare accessories to be added with `accessory_id` `250`. Only the last accessory in `b_accessory.json` with that `accessory_id` will be loaded into the game.

<p align='center'>
  :fire: Accessory files are hot-reloaded for your convenience, visual changes can be seen by re-equipping the accessory. Effects are applied immediately. :fire:
</p>

## Accessory JSON Format
```json
[
  {
    "item_name": "",
    "item_id": 0,
    "accessory_id": 0,
    "filename": "",
    "mesh_names_2b": [],
    "mesh_names_9s": [],
    "mesh_names_a2": [],
    "effects": []
  }
]
```
* `item_name` is a string value, storing the name of the accessory for easy reference, this does not change anything in-game and is only included for conveniently identifying this accessory.
* `item_id` is a signed 32-bit integer storing the item as to which this accessory object references to, this should match the `unique_id` of the item found in [ItemInfo](https://github.com/WoefulWolf/wax/wiki/ItemInfo).
* `accessory_id` is an unsigned 32-bit integer used to uniquely identify this accessory. Keep it unique!
* `filename` is the filename of the accessory model data to load. This can be `null` if the accessory doesn't have any model data tied to it, for example `item_uq_noGoggles` (Camouflage Goggles) doesn't have any model data, it just has the `HideEyemask` effect.
* `mesh_names_2b` is an array of string values, containing the names of meshes, from the model data, that should be visible when the accessory is equipped by 2B.
* `mesh_names_9s` is an array of string values, containing the names of meshes, from the model data, that should be visible when the accessory is equipped by 9S.
* `mesh_names_a2` is an array of string values, containing the names of meshes, from the model data, that should be visible when the accessory is equipped by A2.
* `effects` is an array of either string or object values. These effects are applied to the character whilst the accessory is equipped. For more information on effects, see the [effects list](#effects-list) section below.

**I highly recommend modders to take a look at the `base.json` config file in `NieRAutomata/wax/accessories/` for an example config of every accessory in the game.**

## Effects List

### HideEyemask
```json
"HideEyemask"
```
Whilst this accessory is equipped, it hides the eyemask of the player.

### BlockExperienceGain
```json
"BlockExperienceGain"
```
Whilst this accessory is equipped, the player does not gain any experience.

### A2Wig
```json
"A2Wig"
```
Whilst this accessory is equipped by A2, it displays her long hair.

### Taunt
```json
"Taunt"
```
Whilst this accessory is equipped, all enemies are taunted (as if through A2 taunt or Pod light spam). Affected by taunt plugin chips' multipliers.

### HackingLevelIncrease
```json
{
  "HackingLevelIncrease": 30
}
```
Whilst this accessory is equipped, it increases the level of enemies hacked by the integer value specified.

### GoldGainMultiplier
```json
{
  "GoldGainMultiplier": 2.0
}
```
Whilst this accessory is equipped, it multiplies the amount of gold the player earns by the amount specified.

### ElectricImmunity
```json
"ElectricImmunity"
```
Whilst this accessory is equipped, electrical attacks against the player is nullified. Similar to a **Volt-Proof Salve**.

### MeleeAttackMultiplier
```json
{
  "MeleeAttackMultiplier": 2.0
}
```
Whilst this accessory is equipped, it multiplies the outgoing melee damage the player does by the amount specified.

### RangedAttackMultiplier
```json
{
  "RangedAttackMultiplier": 2.0
}
```
Whilst this accessory is equipped, it multiplies the outgoing ranged damage the player does by the amount specified.

### MeleeDamageTakenReduction
```json
{
  "MeleeDamageTakenReduction": 0.5
}
```
Whilst this accessory is equipped, it reduces the amount of incoming melee damage the player receives by the amount specified as a percentage. Negative values are permitted to increase the amount of damage the player receives.

### RangedDamageTakenReduction
```json
{
  "RangedDamageTakenReduction": 0.5
}
```
Whilst this accessory is equipped, it reduces the amount of incoming ranged damage the player receives by the amount specified as a percentage. Negative values are permitted to increase the amount of damage the player receives.

### CooldownReduction
```json
{
  "CooldownReduction": 0.5
}
```
Whilst this accessory is equipped, it reduces the cooldown time of pod programs by the amount specified as a percentage. Negative values are permitted to increase the cooldown time of pod programs.

### StaggerImmunity
```json
"StaggerImmunity"
```
Whilst this accessory is equipped, the player cannot be staggered. Similar to an **Impact Bracer**.

### MovementSpeedMultiplier
```json
{
  "MovementSpeedMultiplier": 2.0
}
```
Whilst this accessory is equipped, it multiplies the movement speed of the player by the amount specified.

### ShowPl2BMesh
```json
{
  "ShowPl2BMesh": "MeshName"
}
```
Whilst this accessory is equipped, irrespective of currently equipped outfit, the mesh in the 2B's model data, matching the specified mesh name string, will be visible.

### HidePl2BMesh
```json
{
  "HidePl2BMesh": "MeshName"
}
```
Whilst this accessory is equipped, irrespective of currently equipped outfit, the mesh in the 2B's model data, matching the specified mesh name string, will be be hidden.

### ShowPl9SMesh
```json
{
  "ShowPl9SMesh": "MeshName"
}
```
Same as [ShowPl2BMesh](#showpl2bmesh), but for 9S.

### HidePl9SMesh
```json
{
  "HidePl9SMesh": "MeshName"
}
```
Same as [HidePl2BMesh](#hidepl2bmesh), but for 9S.

### ShowPlA2Mesh
```json
{
  "ShowPlA2Mesh": "MeshName"
}
```
Same as [ShowPl2BMesh](#showpl2bmesh), but for A2.

### HidePlA2Mesh
```json
{
  "HidePlA2Mesh": "MeshName"
}
```
Same as [HidePl2BMesh](#hidepl2bmesh), but for A2.

### ShowPlA2WigMesh
```json
{
  "ShowPlA2WigMesh": "MeshName"
}
```
Whilst this accessory is equipped, irrespective of currently equipped outfit, the mesh in the A2's wig model data (`pl010e` short hair), matching the specified mesh name string, will be visible.

### HidePlA2WigMesh
```json
{
  "HidePlA2WigMesh": "MeshName"
}
```
Whilst this accessory is equipped, irrespective of currently equipped outfit, the mesh in the A2's wig model data (`pl010e` short hair), matching the specified mesh name string, will be be hidden.

### ShowPl2BOutfitMesh
```json
{
  "ShowPl2BOutfitMesh": [
    0,
    "MeshName"
  ]
}
```
Whilst this accessory is equipped, if the currently equipped outfit's `outfit_id` matches the number specified, the mesh, in 2B's model data, matching the specified mesh name string, will be visible.

### HidePl2BOutfitMesh
```json
{
  "HidePl2BOutfitMesh": [
    0,
    "MeshName"
  ]
}
```
Whilst this accessory is equipped, if the currently equipped outfit's `outfit_id` matches the number specified, the mesh, in 2B's model data, matching the specified mesh name string, will be hidden.

### ShowPl9SOutfitMesh
```json
{
  "ShowPl9SOutfitMesh": [
    0,
    "MeshName"
  ]
}
```
Same as [ShowPl2BOutfitMesh](#showpl2boutfitmesh), but for 9S.

### HidePl9SOutfitMesh
```json
{
  "HidePl9SOutfitMesh": [
    0,
    "MeshName"
  ]
}
```
Same as [HidePl2BOutfitMesh](#hidepl2boutfitmesh), but for 9S.

### ShowPlA2OutfitMesh
```json
{
  "ShowPlA2OutfitMesh": [
    0,
    "MeshName"
  ]
}
```
Same as [ShowPl2BOutfitMesh](#showpl2boutfitmesh), but for A2.

### HidePlA2OutfitMesh
```json
{
  "HidePlA2OutfitMesh": [
    0,
    "MeshName"
  ]
}
```
Same as [HidePl2BOutfitMesh](#hidepl2boutfitmesh), but for A2.

### ShowPlA2WigOutfitMesh
```json
{
  "ShowPlA2WigOutfitMesh": [
    0,
    "MeshName"
  ]
}
```
Whilst this accessory is equipped, if the currently equipped outfit's `outfit_id` matches the number specified, the mesh, in A2's wig model data (`pl010e` short hair), matching the specified mesh name string, will be visible.

### HidePlA2WigOutfitMesh
```json
{
  "HidePlA2WigOutfitMesh": [
    0,
    "MeshName"
  ]
}
```
Whilst this accessory is equipped, if the currently equipped outfit's `outfit_id` matches the number specified, the mesh, in A2's model data (`pl010e` short hair), matching the specified mesh name string, will be hidden.