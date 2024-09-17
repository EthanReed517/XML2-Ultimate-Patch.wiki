NPC files can be found in the `2. NPCs` folder. Each unique NPC has their own folder. [NPCs with standard variants](https://github.com/EthanReed517/XML2-Ultimate-Patch/wiki/NPC-Variant-Information) can be in a folder together. These folders are created using the built-in folder creation tool of `projectCompiler.exe`. 

## Folder Structure
This is what the structure should be within each character folder:

<details>
<summary>Expand to see summary</summary>

* `1. Base Assets`
   * `1. Data Entries`: The character's npcstat entry named `npcstat.json`, or the variant npcstat entries (as applicable) named `npcstat_a.json`, `npcstat_b.json`, `npcstat_c.json`, and `npcstat_d.json`. If applicable, the character's codex and review_paths entries named `codex.json` and `review_paths.json` respectively.
   * `2. Bonus Features`: if applicable, bonus features that are compatible with the most number of consoles (refer to main versions of the assets to see which consoles should go here), each in their own sub-folder with a preview image and descriptive text file.
   * `3. No Cel Shade Assets`
     * `actors`: the no cel shade main skins for the PC, PS2, and Xbox.
     * `models`: if applicable, any models without cel shading used by the character in their respective sub-folders. This should be the one compatible with the most consoles, usually either PC and Xbox (usually default models) or PC, PS2, and Xbox (usually custom models). If the model doesn't have a version with cel shading, the version without cel shading goes in the main `models` folder rather than here.
   * `actors`: the animations for all 5 consoles, as well as the main skins for the PC, PS2, and Xbox. 
   * `data`
     * `entities`: the character's entities file decompiled to JSON, with the file extension `.xmlb.json` (if applicable)
     * `fightstyles`: the character's unique moveset file decompiled to JSON, with the file extension `.xmlb.json` (if applicable)
     * `powerstyles`: the character's powerstyle file decompiled to JSON, with the file extension `.engb.json`
     * `talents`: the character's talents file decompiled to JSON, with the file extension `.engb.json` (if applicable)
   * `effects`
     * `char`
       * (character's effects folder - should only be one): all effects used by the character decompiled to JSON, with the file extension `.xmlb.json`
   * `hud`: the character's conversation portraits that are compatible with the PC, GameCube, PS2, and Xbox. There should be one conversation portrait for each main skin. If unique portraits don't exist, they can be duplicates of the first one.
   * `models`: if applicable, any models used by the character in their respective sub-folders. This should be the one compatible with the most consoles, usually either PC and Xbox (usually default models) or PC, PS2, and Xbox (usually custom models). If the model doesn't have a version with cel shading, the version without cel shading goes here.
   * `textures`: should be empty
   * `ui`
     * `hud`
       * `characters`: the character's 3D heads that are compatible with the PC, PS2, and Xbox. There should be one 3D head for each main skin. If unique 3D heads don't exist, they can be duplicates of the first one.
* `2. Default Assets - GameCube`
   * `2. Bonus Features`: if applicable, bonus features that are compatible with the GameCube (refer to other assets in the `2. Default Assets - GameCube` folder to see what types could go here), each in their own sub-folder with a preview image and descriptive text file.
   * `3. No Cel Shade Assets`
     * `actors`: the no cel shade main skins for the GameCube.
     * `models`: if applicable, any models without cel shading used by the character in their respective sub-folders. This should be the one compatible with the GameCube. If the model doesn't have a version with cel shading, the version without cel shading should go in the main model folder rather than here.
   * `actors`: the main skins for the GameCube.
   * `models`: if applicable, any models used by the character in their respective sub-folders. This should be the one compatible with the GameCube. If the model doesn't have a version with cel shading, the version without cel shading goes here.
   * `ui`
     * `hud`
       * `characters`: the character's 3D heads that are compatible with the GameCube. There should be one 3D head for each main skin. If unique 3D heads don't exist, they can be duplicates of the first one.
* `2. Default Assets - PC`
   * `packages`
     * `generated`
       * `characters`: the character's PC packages decompiled to XML format, with the file extension `.pkgb.xml`. These are automatically generated from the console packages by the compiler when files are updated.
* `2. Default Assets - PS2`
   * `2. Bonus Features`: if applicable, bonus features that are compatible with the PS2(refer to other assets in the `2. Default Assets - PS2` folder to see what types could go here), each in their own sub-folder with a preview image and descriptive text file.
   * `3. No Cel Shade Assets`
     * `models`: if applicable, any models without cel shading used by the character in their respective sub-folders. This should be the one compatible with the PS2. If the model doesn't have a version with cel shading, the version without cel shading should go in the main model folder rather than here.
   * `models`: if applicable, any models used by the character in their respective sub-folders. This should be the one compatible with the PS2 (usually default models). If the model doesn't have a version with cel shading, the version without cel shading goes here.
* `2. Default Assets - PSP`
   * `2. Bonus Features`: if applicable, bonus features that are compatible with the PSP (refer to other assets in the `2. Default Assets - PSP` folder to see what types could go here), each in their own sub-folder with a preview image and descriptive text file.
   * `actors`: the main skins for the PSP. 
   * `hud`: the character's conversation portraits that are compatible with the PSP. There should be one conversation portrait for each main skin. If unique portraits don't exist, they can be duplicates of the first one.
   * `models`: if applicable, any models used by the character in their respective sub-folders. This should be the one compatible with the PSP. PSP models will not use cel shading.
   * `textures`: if the character is not in the X2UP and has an effect textures not found in the permanent package, they'll be placed here. This should be the version compatible with the PSP.
     * `comic`: if applicable, the character's comic cover that is compatible with PSP
     * `loading`: if applicable, the character's loading screens that are compatible with the PSP
     * `ui`: the character's icons1 files that is compatible with the PSP.
   * `ui`
     * `hud`
       * `characters`: the character's 3D heads that are compatible with the PSP. There should be one 3D head for each main skin. If unique 3D heads don't exist, they can be duplicates of the first one.
* `2. Default Assets - Xbox`: Generally, there are no files here for NPCs, as the Xbox files are all the same as the PC or common files, so they'll be found in `1. Base Assets`
* `compileInfo.xml`: the informational file for the compiler. This is created and updated using `projectCompiler.exe`.
* `(name)_(primary skin number).fb.xml`: The combat package for the character's primary skin for consoles in raven-formats XML package format. This package will reference the animation file, skin file, conversation portrait, 3D head, mutant/leader skin (if applicable), entities file (if applicable), unique moveset (if applicable), talents file (if applicable), and power models (if applicable). All files should be referenced by their full in-game file path. If a character has standard variants, there should be one of these for each variant.
* `(name)_(primary skin number)_nc.fb.xml`: The non-combat package for the character's primary skin for consoles in raven-formats XML package format. This package will reference the animation file, skin file, conversation portrait, 3D head, mutant/leader skin (if applicable), unique moveset (if applicable), and talents file (if applicable). All files should be referenced by their full in-game file path. If a character has standard variants, there should be one of these for each variant.
* `(name)_xml.fb.xml`: The _xml package for the character. Only needed if the character reappears in multiple maps (reference default files to determine if this is necessary). This package will reference the talents file (if applicable), entities (if applicable), and unique moveset (if applicable). All files should be referenced by their full in-game file path. If a character has standard variants, there should be one of these for each variant.

</details>

## Differences Between New and Old Folder Structure
The folder structure has changed slightly between the current compiler and the older batch-based compiler. Here's what's different:

<details>
<summary>Expand to see differences</summary>

* Instead of using `compile.bat`, `compile.ini`, `PCunmodified.cfg`, `specialCompile.bat`, `update.bat`, and `updateMaps.cfg`, all compiler information is in `compileInfo.xml`, which is a file set up by the new compiler. The old files will automatically be removed by the new compiler when updating files.
* The `0. Simple Compilers` folder is no longer used, and neither are any of the files in this folder. These will automatically be removed by the new compiler when updating files.
* The console package files are now in the main folder instead of the `1. Base Assets` folder. They are now `.fb.xml` files instead of `.fb.cfg` files, since the new compiler uses an integrated fb compiler rather from Raven-Formats than the old fbBuilder. These will automatically be moved and reconfigured by the new compiler when updating files.
* The PC packages in `2. Default Assets - PC\packages\generated\characters` are now in `.xml` format instead of `.json` format. This is to make it easier to convert from the console's `.fb.xml` files. These will automatically be reconfigured by the new compiler.
* PSP-specific animations are no longer needed, as the PSP can use animations from the other consoles. Only one animation set is now needed.
* Data entries for the NPCs now use generic names: `npcstat.json` (or `npcstat_a.json`, `npcstat_b.json`, `npcstat_c.json`, and `npcstat_d.json`, if applicable), `codex.json` and `review_paths.json`, rather than names with the character's name. These will be automatically reconfigured by the new compiler.
* Files for [NPCs with standard variants](https://github.com/EthanReed517/XML2-Ultimate-Patch/wiki/NPC-Variant-Information) can be in a folder together, but special variants should be in separate folders. 

</details>