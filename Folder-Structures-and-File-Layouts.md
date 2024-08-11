# Playable Characters
Character files can be found in the `1. Playable Characters` folder. Each character will have their own folder there, named after themselves. Usually, it's just their display name, unless there are multiple variants of the character (such as `Cable` for the main version of Cable, and `Cable - PSP` for the original PSP version of Cable). These folders are created using the built-in folder creation tool of `projectCompiler.exe`. NPC-specific files will not be stored in the playable character folders, but files shared between the NPC and playable characters can be.

This is what the structure should be within each character folder:

<details>
<summary>Expand to see summary</summary>

* `1. Base Assets`
   * `1. Data Entries`: The character's herostat entry named `herostat.txt`. If applicable, the character's codex, dangerroom, items, and review_paths entries named `codex.json`, `dangerroom.json`, `items.json`, and `review_paths.json` respectively.
   * `2. Bonus Comic Covers`: if applicable, bonus comic covers that are compatible with the PC and Xbox, each in their own sub-folder with a preview image and a descriptive text file.
   * `2. Bonus Features`: if applicable, bonus features that are compatible with the most number of consoles (refer to main versions of the assets to see which consoles should go here), each in their own sub-folder with a preview image and descriptive text file.
   * `2. Bonus Loading Screens`: if applicable, bonus loading screens that are compatible with the PC and Xbox, each in their own sub-folder with a preview image and a descriptive text file.
   * `3. No Cel Shade Assets`
     * `actors`: the no cel shade main skins for the PC, PS2, and Xbox. If applicable, no cel shade skin swaps for the PC and Xbox.
     * `models`: if applicable, any models without cel shading used by the character in their respective sub-folders. This should be the one compatible with the most consoles, usually either PC and Xbox (usually default models) or PC, PS2, and Xbox (usually custom models). If the model doesn't have a version with cel shading, the version without cel shading goes in the main `models` folder rather than here.
   * `actors`: the animations for all 5 consoles, as well as the main skins for the PC, PS2, and Xbox. If applicable, skin swaps for the PC and Xbox.
   * `data`
     * `entities`: the character's entities file decompiled to JSON, with the file extension `.xmlb.json` (if applicable)
     * `fightstyles`: the character's unique moveset file decompiled to JSON, with the file extension `.xmlb.json` (if applicable)
     * `powerstyles`: the character's powerstyle file decompiled to JSON, with the file extension `.engb.json`
     * `talents`: the character's talents file decompiled to JSON, with the file extension `.engb.json`
   * `effects`
     * `char`
       * (character's effects folder - should only be one): all effects used by the character decompiled to JSON, with the file extension `.xmlb.json`
   * `hud`: the character's conversation portraits that are compatible with the PC, GameCube, PS2, and Xbox.
   * `models`: if applicable, any models used by the character in their respective sub-folders. This should be the one compatible with the most consoles, usually either PC and Xbox (usually default models) or PC, PS2, and Xbox (usually custom models). If the model doesn't have a version with cel shading, the version without cel shading goes here.
   * `textures`: if the character is not in the X2UP and has an effect textures not found in the permanent package, they'll be placed here. This should be the version compatible with the PC and Xbox.
     * `comic`: if applicable, the character's comic cover that is compatible with PC and Xbox
     * `loading`: if applicable, the character's loading screens that are compatible with the PC and Xbox
     * `ui`: the character's icons1 and icons2 files that are compatible with all consoles except for the PSP.
   * `ui`
     * `hud`
       * `characters`: the character's 3D heads that are compatible with the PC, PS2, and Xbox
     * `models`
       * `characters`: the character's character select portrait that is compatible with the PC, GameCube, PS2, and Xbox.
* `2. Default Assets - GameCube`
   * `2. Bonus Comic Covers`: if applicable, bonus comic covers that are compatible with the GameCube, each in their own sub-folder with a preview image and a descriptive text file.
   * `2. Bonus Features`: if applicable, bonus features that are compatible with the GameCube (refer to other assets in the `2. Default Assets - GameCube` folder to see what types could go here), each in their own sub-folder with a preview image and descriptive text file.
   * `2. Bonus Loading Screens`: if applicable, bonus loading screens that are compatible with the GameCube, each in their own sub-folder with a preview image and a descriptive text file.
   * `3. No Cel Shade Assets`
     * `actors`: the no cel shade main skins for the GameCube. If applicable, no cel shade skin swaps for the GameCube.
     * `models`: if applicable, any models without cel shading used by the character in their respective sub-folders. This should be the one compatible with the GameCube. If the model doesn't have a version with cel shading, the version without cel shading should go in the main model folder rather than here.
   * `actors`: the main skins for the GameCube. If applicable, skin swaps for the GameCube.
   * `models`: if applicable, any models used by the character in their respective sub-folders. This should be the one compatible with the GameCube. If the model doesn't have a version with cel shading, the version without cel shading goes here.
   * `textures`: if the character is not in the X2UP and has an effect textures not found in the permanent package, they'll be placed here. This should be the version compatible with the GameCube.
     * `comic`: if applicable, the character's comic cover that is compatible with GameCube
     * `loading`: if applicable, the character's loading screens that are compatible with the GameCube
   * `ui`
     * `hud`
       * `characters`: the character's 3D heads that are compatible with the GameCube
* `2. Default Assets - PC`
   * `packages`
     * `generated`
       * `characters`: the character's PC packages decompiled to XML format, with the file extension `.pkgb.xml`. These are automatically generated from the console packages by the compiler when files are updated.
* `2. Default Assets - PS2`
   * `2. Bonus Comic Covers`: if applicable, bonus comic covers that are compatible with the PS2, each in their own sub-folder with a preview image and a descriptive text file.
   * `2. Bonus Features`: if applicable, bonus features that are compatible with the PS2(refer to other assets in the `2. Default Assets - PS2` folder to see what types could go here), each in their own sub-folder with a preview image and descriptive text file.
   * `2. Bonus Loading Screens`: if applicable, bonus loading screens that are compatible with the PS2, each in their own sub-folder with a preview image and a descriptive text file.
   * `3. No Cel Shade Assets`
     * `actors`: If applicable, no cel shade skin swaps for the PS2.
     * `models`: if applicable, any models without cel shading used by the character in their respective sub-folders. This should be the one compatible with the PS2. If the model doesn't have a version with cel shading, the version without cel shading should go in the main model folder rather than here.
   * `actors`: If applicable, skin swaps for the PS2.
   * `models`: if applicable, any models used by the character in their respective sub-folders. This should be the one compatible with the PS2 (usually default models). If the model doesn't have a version with cel shading, the version without cel shading goes here.
   * `textures`: if the character is not in the X2UP and has an effect textures not found in the permanent package, they'll be placed here. This should be the version compatible with the PS2.
     * `comic`: if applicable, the character's comic cover that is compatible with PS2
     * `loading`: if applicable, the character's loading screens that are compatible with the PS2
* `2. Default Assets - PSP`
   * `2. Bonus Comic Covers`: if applicable, bonus comic covers that are compatible with the PSP, each in their own sub-folder with a preview image and a descriptive text file.
   * `2. Bonus Features`: if applicable, bonus features that are compatible with the PSP (refer to other assets in the `2. Default Assets - PSP` folder to see what types could go here), each in their own sub-folder with a preview image and descriptive text file.
   * `2. Bonus Loading Screens`: if applicable, bonus loading screens that are compatible with the PSP, each in their own sub-folder with a preview image and a descriptive text file.
   * `actors`: the main skins for the PSP. If applicable, skin swaps for the PSP. PSP skins will not use cel shading.
   * `models`: if applicable, any models used by the character in their respective sub-folders. This should be the one compatible with the PSP. PSP models will not use cel shading.
   * `textures`: if the character is not in the X2UP and has an effect textures not found in the permanent package, they'll be placed here. This should be the version compatible with the PSP.
     * `comic`: if applicable, the character's comic cover that is compatible with PSP
     * `loading`: if applicable, the character's loading screens that are compatible with the PSP
     * `ui`: the character's icons1 files that is compatible with the PSP.
   * `ui`
     * `hud`
       * `characters`: the character's 3D heads that are compatible with the PSP
     * `models`
       * `characters`: the character's character select portrait that is compatible with the PSP
* `2. Default Assets - Xbox`: Generally, there are no files here for playable characters, as the Xbox files are all the same as the PC or common files, so they'll be found in `1. Base Assets`
* `compileInfo.xml`: the informational file for the compiler. This is created and updated using `projectCompiler.exe`.
* `(name)_(primary skin number).fb.xml`: The combat package for the character's primary skin for consoles in raven-formats XML package format. This package will reference the animation file, skin file, talents file, conversation portrait, both icon files, 3D head, skin swap (if applicable), entities file (if applicable), unique moveset (if applicable), power models (if applicable), and textures not in the permanent package (if applicable).
* `(name)_(primary skin number)_nc.fb.xml`: The non-combat package for the character's primary skin for consoles in raven-formats XML package format. This package will reference the animation file, skin file, talents file, conversation portrait, both icon files, 3D head, unique moveset (if applicable), power models (if referenced in the herostat to be used in non-combat areas or the character select screen), and textures not in the permanent package (if applicable and used in effects referenced in the herostat)
* `(name)_xml.fb.xml`: The _xml package for the character. This package will reference the talents file, entities (if applicable), and unique moveset (if applicable).

</details>