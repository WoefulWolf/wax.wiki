WAX allows modders to override certain files loaded by the game.

Modders can isolate their overrides by adding their files in `NieRAutomata/wax/mods/<your_mod>/overrides/`

Currently, the only supported file types are `.mcd`, `.tmd`, `.bxm` and `.bin`, and only by specific game systems.

## Useful Notes On Specific Overrides
### BXM
Currently, the only BXM files that has overriding implemented, are physics BXM files (`####_clh.bxm`, `####_clp.bxm` or `####_clw.bxm`).
Additionally, physics BXM override files for currently loaded player characters are hot-reloaded instantly; this mean you can modify the physics files of your character mod live, and see the changes every time the BXM is saved (Be sure to enable "Inactive Play" in game settings so hot-reloading can happen even if the game window isn't focussed).

### BIN
Currently, the only BXM files that has overriding implemented, are BIN Ruby script files (`####_scp.bin`).
Be careful with the naming schemes of these BIN Ruby script files, they do not match those commonly exported from F-SERVO exactly; you need to omit the `r##_` or similar prefix. For example, one script found in the Resistance Camp area is exported as `r110_7a562cb9_scp.bin` by F-SERVO, however, for it to be found and overridden in the game, it needs to be renamed to `7a562cb9_scp.bin`.
Overridden scripts can only be reloaded when they are loaded, usually when entering an area or loading a save. Thus, to reload a overridden BIN Ruby script you have modified without restarting the game, you will need to fast travel away and back, or reload your save.