WAX allows modders to inject DDS texture files into their game, replacing originals. These texture files follow the same hash name based injection scheme as SpecialK, making previous SpecialK-only texture mods compatible.

Be aware, WAX's texture injection conflicts with SpecialK, preventing the game from launching. If you wish to use SpecialK with WAX, you need to disable texture injection.
This can be done by setting `patch_textures` to `false` in `NieRAutomata/wax/config.json`.

Modders can isolate their textures by adding their files in `NieRAutomata/wax/mods/<your_mod>/textures/`
Any structure of sub-directories in the `textures` directory is also permitted, to allow for better possible organization.

## Obtaining Hashes Of Textures You Want To Replace
Modders can use the console command `hash_dds <path>` to obtain information about a game texture they want to replace (Make sure to add the launch parameter `--alloc-console` to your game to enable the console).
The `<path>` parameter can either be the path to a single DDS file, or it can be the path to a directory containing any amount of DDS files.

_Tip: You can drag-and-drop files/directories from File Explorer into the console window to automatically paste their path. So simply type `hash_dds `, drag-and-drop your file/directory into the console window, and press enter._

_Common Pitfall: Make sure to get the hash of the **original, unmodified** DDS file from the game or mod you want to replace, **not** the hash of the DDS file you want to **replace with**._