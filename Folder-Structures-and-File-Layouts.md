# Packages

## Differences Between the `.fb.cfg` and `.fb.xml` File Structure
The console packages are now compiled with the Raven-Formats FB tools instead of the NR FB tools (FBBuilder and FBExtractor). As such, the format is now a bit different to capture that information. Instead of cfg files, the packages are now xml files. The same information is in these files, it's just written a bit differently.

<details>
<summary>Expand to see summary</summary>

* Since the new files are `.xml` files, they are in XML format. That means that everything is now contained within an XML root, so there needs to be a line at the beginning and end for this root.
   * The first line is always `<packagedef>`
   * The last line is always `</packagedef>`
* The lines in between contain the file information for the package, just like the old cfg files. It's just formatted a bit differently.
   * In the `.cfg` file, the lines were formatted `(file path) (file path) (file type)`
     * An example is `actors/0101.igb actors/0101.igb actorskin`
   * In the `.xml` file, the lines are formatted `<(file type) filename="(file path)" />`
     * An example is `<actorskin filename="actors/0101.igb" />`
     * In the `.xml` file, the file lines should have four spaces/an indent at the start of them for visual clarity.

To compare, here's `cyclops_0101_nc.fb.cfg`:
```
actors/0101.igb actors/0101.igb actorskin
actors/01_cyclops.igb actors/01_cyclops.igb actoranimdb
data/talents/cyclops.engb data/talents/cyclops.engb xml_talents
hud/hud_head_0101.igb hud/hud_head_0101.igb model
textures/ui/cyclops_icons1.igb textures/ui/cyclops_icons1.igb texture
textures/ui/cyclops_icons2.igb textures/ui/cyclops_icons2.igb texture
ui/hud/characters/0101.igb ui/hud/characters/0101.igb model
```

And here's `cyclops_0101_nc.fb.xml`:
```xml
<packagedef>
    <actorskin filename="actors/0101.igb" />
    <actoranimdb filename="actors/01_cyclops.igb" />
    <xml_talents filename="data/talents/cyclops.engb" />
    <model filename="hud/hud_head_0101.igb" />
    <texture filename="textures/ui/cyclops_icons1.igb" />
    <texture filename="textures/ui/cyclops_icons2.igb" />
    <model filename="ui/hud/characters/0101.igb" />
</packagedef>
```

All file names should include the full path, with folders and extensions, to allow for proper compilation on consoles.

Some smaller added benefits of this change are the ability to use XML syntax highlighting, and also the fact that the file path only needs to be entered once instead of twice.

</details>

# Playable Characters
Character files can be found in the `1. Playable Characters` folder. Each character will have their own folder there, named after themselves. Usually, it's just their display name, unless there are multiple variants of the character (such as `Cable` for the main version of Cable, and `Cable - PSP` for the original PSP version of Cable). These folders are created using the built-in folder creation tool of `projectCompiler.exe`. 

## Folder Structure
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
   * `actors`: the animations for all 5 consoles, as well as the main skins for the PC, PS2, and Xbox. Each character should have skins for all 9 slots, even if not all slots are used. Empty slots can be duplicates of the first skin. If applicable, skin swaps for the PC and Xbox.
   * `data`
     * `entities`: the character's entities file decompiled to JSON, with the file extension `.xmlb.json` (if applicable)
     * `fightstyles`: the character's unique moveset file decompiled to JSON, with the file extension `.xmlb.json` (if applicable)
     * `powerstyles`: the character's powerstyle file decompiled to JSON, with the file extension `.engb.json`
     * `talents`: the character's talents file decompiled to JSON, with the file extension `.engb.json`
   * `effects`
     * `char`
       * (character's effects folder - should only be one): all effects used by the character decompiled to JSON, with the file extension `.xmlb.json`
   * `hud`: the character's conversation portraits that are compatible with the PC, GameCube, PS2, and Xbox. Each character should have portraits for all 9 skins, even if not all skin slots are used. Empty slots can be duplicates of the first portrait.
   * `models`: if applicable, any models used by the character in their respective sub-folders. This should be the one compatible with the most consoles, usually either PC and Xbox (usually default models) or PC, PS2, and Xbox (usually custom models). If the model doesn't have a version with cel shading, the version without cel shading goes here.
   * `textures`: if the character is not in the X2UP and has an effect textures not found in the permanent package, they'll be placed here. This should be the version compatible with the PC and Xbox.
     * `comic`: if applicable, the character's comic cover that is compatible with PC and Xbox
     * `loading`: if applicable, the character's loading screens that are compatible with the PC and Xbox
     * `ui`: the character's icons1 and icons2 files that are compatible with all consoles except for the PSP.
   * `ui`
     * `hud`
       * `characters`: the character's 3D heads that are compatible with the PC, PS2, and Xbox. Each character should have 3D heads for all 9 skins, even if not all skin slots are used. Empty slots can be duplicates of the first 3D head.
     * `models`
       * `characters`: the character's character select portrait that is compatible with the PC, GameCube, PS2, and Xbox.
* `2. Default Assets - GameCube`
   * `2. Bonus Comic Covers`: if applicable, bonus comic covers that are compatible with the GameCube, each in their own sub-folder with a preview image and a descriptive text file.
   * `2. Bonus Features`: if applicable, bonus features that are compatible with the GameCube (refer to other assets in the `2. Default Assets - GameCube` folder to see what types could go here), each in their own sub-folder with a preview image and descriptive text file.
   * `2. Bonus Loading Screens`: if applicable, bonus loading screens that are compatible with the GameCube, each in their own sub-folder with a preview image and a descriptive text file.
   * `3. No Cel Shade Assets`
     * `actors`: the no cel shade main skins for the GameCube. Each character should have skins for all 9 slots, even if not all slots are used. Empty slots can be duplicates of the first skin. If applicable, no cel shade skin swaps for the GameCube.
     * `models`: if applicable, any models without cel shading used by the character in their respective sub-folders. This should be the one compatible with the GameCube. If the model doesn't have a version with cel shading, the version without cel shading should go in the main model folder rather than here.
   * `actors`: the main skins for the GameCube. If applicable, skin swaps for the GameCube.
   * `models`: if applicable, any models used by the character in their respective sub-folders. This should be the one compatible with the GameCube. If the model doesn't have a version with cel shading, the version without cel shading goes here.
   * `textures`: if the character is not in the X2UP and has an effect textures not found in the permanent package, they'll be placed here. This should be the version compatible with the GameCube.
     * `comic`: if applicable, the character's comic cover that is compatible with GameCube
     * `loading`: if applicable, the character's loading screens that are compatible with the GameCube
   * `ui`
     * `hud`
       * `characters`: the character's 3D heads that are compatible with the GameCube. Each character should have 3D heads for all 9 skins, even if not all skin slots are used. Empty slots can be duplicates of the first 3D head.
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
   * `actors`: the main skins for the PSP. Each character should have skins for all 9 slots, even if not all slots are used. Empty slots can be duplicates of the first skin. If applicable, skin swaps for the PSP. PSP skins will not use cel shading.
   * `hud`: the character's conversation portraits that are compatible with the PSP. Each character should have portraits for all 9 skins, even if not all skin slots are used. Empty slots can be duplicates of the first portrait.
   * `models`: if applicable, any models used by the character in their respective sub-folders. This should be the one compatible with the PSP. PSP models will not use cel shading.
   * `textures`: if the character is not in the X2UP and has an effect textures not found in the permanent package, they'll be placed here. This should be the version compatible with the PSP.
     * `comic`: if applicable, the character's comic cover that is compatible with PSP
     * `loading`: if applicable, the character's loading screens that are compatible with the PSP
     * `ui`: the character's icons1 files that is compatible with the PSP.
   * `ui`
     * `hud`
       * `characters`: the character's 3D heads that are compatible with the PSP. Each character should have 3D heads for all 9 skins, even if not all skin slots are used. Empty slots can be duplicates of the first 3D head.
     * `models`
       * `characters`: the character's character select portrait that is compatible with the PSP
* `2. Default Assets - Xbox`: Generally, there are no files here for playable characters, as the Xbox files are all the same as the PC or common files, so they'll be found in `1. Base Assets`
* `compileInfo.xml`: the informational file for the compiler. This is created and updated using `projectCompiler.exe`.
* `(name)_(primary skin number).fb.xml`: The combat package for the character's primary skin for consoles in raven-formats XML package format. This package will reference the animation file, skin file, talents file, conversation portrait, both icon files, 3D head, skin swap (if applicable), entities file (if applicable), unique moveset (if applicable), power models (if applicable), and textures not in the permanent package (if applicable). All files should be referenced by their full in-game file path.
* `(name)_(primary skin number)_nc.fb.xml`: The non-combat package for the character's primary skin for consoles in raven-formats XML package format. This package will reference the animation file, skin file, talents file, conversation portrait, both icon files, 3D head, unique moveset (if applicable), power models (if referenced in the herostat to be used in non-combat areas or the character select screen), and textures not in the permanent package (if applicable and used in effects referenced in the herostat). All files should be referenced by their full in-game file path.
* `(name)_xml.fb.xml`: The _xml package for the character. This package will reference the talents file, entities (if applicable), and unique moveset (if applicable). All files should be referenced by their full in-game file path.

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
* Data entries for the playable character now use generic names: `herostat.txt`, `codex.json`, `dangerroom.json`, `items.json`, and `review_paths.json`, rather than names with the character's name. These will be automatically reconfigured by the new compiler.
* Files for NPCs of playable characters are now stored in the NPC's folder rather than the playable characters folders.
   * The npcstat entries and packages will automatically be reconfigured and moved by the new compiler.
   * All other files must be moved manually.

</details>

# NPCs
Character files can be found in the `2. NPCs` folder. Each unique NPC has their own folder. [NPCs with variants](https://github.com/EthanReed517/XML2-Ultimate-Patch/wiki/NPC-Variant-Information) can be in a folder together. These folders are created using the built-in folder creation tool of `projectCompiler.exe`. 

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