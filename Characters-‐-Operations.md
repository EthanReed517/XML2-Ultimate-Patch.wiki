This page covers all operations related to characters in the XML2 Ultimate Patch.
* If setting up a completely new character, follow "Setting Up Character Folders," "Setting Up a `compileInfo.xml` File," and "Modifying Character Files."
* If converting a character from the older X2UP compilers to the new style, follow "Setting Up a `compileInfo.xml` File" and "Converting Old-Style Characters."
* If updating an existing character, follow "Setting Up a `compileInfo.xml` File" (if needed) and "Modifying Character Files."
* After making any changes to a character, follow "Updating Character Files."
* If compiling an individual character mod for release, follow "Compiling Individual Characters."
For examples on all of these operation types, see the page [Characters - Examples](https://github.com/EthanReed517/XML2-Ultimate-Patch/wiki/Characters-%E2%80%90-Examples).
* For explanation of which files should be in which folders, see the page [Characters - Folder Structure](https://github.com/EthanReed517/XML2-Ultimate-Patch/wiki/Characters-%E2%80%90-Folder-Structure).

# Setting Up Character Folders
The compiler has built-in functionality to set up a character folder for you. This is only needed when first setting up a new character. If a character already has a folder, this step can be skipped. Here's how to do it:

<details>
<summary>Expand to see steps</summary>

First, a simple overview:
1. To begin, double click on `projectCompiler.exe`.
2. Using the arrow keys, navigate to the option that says "Set Up a New Asset Folder" and press Enter.
3. Using the arrow keys, navigate to the option for "Playable Character" and press Enter.
4. Press Enter to advance to the setup process.

Each option will tell you what to enter, and it will also validate your answer to ensure that it's formatted correctly. Here's a more in-depth explanation for each question:

1. You'll be asked for the name of the character's folder. Type any name that makes sense for the character and then press Enter. Usually, this is the display name for the character, unless a specific descriptor is needed. The character's name will automatically be capitalized in title case.
If a folder with this name already exists, you will be asked to pick a different name. This process is only needed for new characters, not existing characters, so don't continue if the character already has a folder. 
   * Magneto's could be "Magneto."
   * Beast, despite his internal name being "Beast_Hero," could have his folder simply called "Beast," because playable character folders are separate from NPC folders.
   * The PSP-exclusive version of Cable could be called "Cable (PSP)" to make him distinct from the main version of Cable that will ship with the base game.
2. Next, you'll be walked through the process of setting up a `compileInfo.xml` file. Proceed below to learn how to do that, then return here. This is done first to establish what consoles the character is on to help set up the appropriate folders.
3. For each console that the character is on, you'll be asked if you want to decompile assets for that console. 
   1. Type Y or Enter to do so, or N to skip this step. There currently isn't an option to do this later, so choose to do this step if the character has files available.
   2. If you choose to do this option, you'll next be given the option to enter a file path. You can copy a path from file explorer and paste it here with right click. The necessary path differs per console:
     * For the PC: 
       1. Enter a path to the PC game files, or a mod's extracted files. Press Enter after entering it.
       2. The program will confirm that a `packages\generated\characters` folder exists in this path. If not, you'll be asked to re-enter the file path.
       3. The program will search for any packages using the character's internal name and number, as well as the `(internal name)_xml.pkgb` package.
       4. Each package will be decompiled and searched through. The files in the package will be located and then copied to the character's folder in the X2UP.
       5. All packages will also be copied to the character's folder in the X2UP.
     * For other consoles:
       1. Get all fb packages for the playable character from `packages\generated\characters` in `assetsfb.wad` and place them in a folder somewhere.
         * Pick only the playable character packages. This is any `(internal name)_(skin number).fb`, `(internal name)_(skin number)_nc.fb`, and `(internal name)_xml.fb` files. Do not pick any NPC or map packages.
       2. Enter the path to this folder in the program and then press Enter.
       3. The program will verify that there are `.fb` files in the entered folder. If not, you'll be asked to enter the path again.
       4. Each package will be extracted. All files will be copied to the character's folder in the X2UP, and so will the .xml files for the package.
     * For PC and consoles, after all files have been copied, the data files will all be decompiled.
   3. After all files have been copied over and decompiled, the data files will be moved to the `1. Base Assets` folder.
     * If no console assets were decompiled, this step is skipped.
     * If assets for only one console were decompiled, then that console is automatically picked.
     * If assets for multiple consoles were decompiled, then you will be given the option for which console to use as the source for data files.
       * If you pick a specific console, then those files will be moved to the `1. Base Assets` folder, and all others will be deleted.
       * If you choose to skip this step, all data files will be kept, allowing you to evaluate them yourself and pick which to use later.
   4. Next, you'll be given the option to create empty data file entries for the character. Press Y or Enter to do so, or N to skip.
     * This is recommended, as it will give you the file with the correct name and format.
     * Only skip this step if the character will not have a data entry of that type.

</details>

# Setting Up a `compileInfo.xml` File
The `compileInfo.xml` file is an important file for the compiler process, as it tells the compiler lots of important information about the character. Here's how to set one up (which includes creating a new one and updating an existing one:

<details>
<summary>Expand to see steps</summary>

There are several ways to get to this process:
* Setting up a new `compileInfo.xml` file:
   * Through menu options:
     1. To begin, double click on `projectCompiler.exe`.
     2. Using the arrow keys, navigate to the option that says "Set Up a compileInfo.xml file" and press Enter.
     3. Using the arrow keys, navigate to the option for "Playable Character" and press Enter.
     4. Using the arrow keys, navigate through the list of characters to one who doesn't have a `compileInfo.xml` file yet and press Enter.
   * After setting up a new character folder:
     1. Follow the steps in the above section titled "Setting Up Character Folders" to get to this point.
* Updating an existing `compileInfo.xml` file:
   * Through menu options:
     1. To begin, double click on `projectCompiler.exe`.
     2. Using the arrow keys, navigate to the option that says "Set Up a compileInfo.xml file" and press Enter.
     3. Using the arrow keys, navigate to the option for "Playable Character" and press Enter.
     4. Using the arrow keys, navigate through the list of characters to one who already has a `compileInfo.xml` file yet and press Enter.
   * If errors are detected during validation. This is checked during the file update process, which is also called during the compilation process.

When creating a new `compileInfo.xml` file, you'll be walked through all available settings. When updating an existing `compileInfo.xml` file, you'll be given the option to pick which settings you want to change only when choosing the option through the main menu. Both methods of updating a `compileInfo.xml` file will force you to re-enter settings that are incorrect.

Each option will tell you what to enter, and it will also validate your answer to ensure that it's formatted correctly. Here's a more in-depth explanation for each question:

1. First, you'll be given the option to pick the consoles that the character uses. This list can be navigated with the arrow keys. Press the Space button to select an option, and then Enter after you've picked all the options that you want for the character.
2. Next, you'll be asked which mod the character is a part of. Navigate with arrow keys and use Enter to select.
   * If the character is part of the main release of the X2UP (18 base characters, 2 PC-exclusives, 4 PSP-exclusives, 5 XML1 characters, and Dazzler), pick that they are part of the X2UP.
   * If the character is part of a package mod (AXE, BHE, or MUE), pick that option.
     * You can then pick which package mod(s) the character is part of using the arrow keys to navigate, space bar to select, and Enter to confirm.
     * A character can be part of multiple package mods, but if they're in the X2UP, the package mods don't need to be listed for them, because their files will be released with the X2UP.
   * If the character is being developed in the X2UP work space to take advantage of the tools and collaboration but isn't in the X2UP or any package mods, mark them as as an individual mod.
     * Individual mods can only be compiled by themselves and will not be compiled with the X2UP or a package mod.
     * If a character is part of the X2UP or a package mod, they should not be marked as an individual mod, since they can't be part of the X2UP or package mod. Any character can be compiled individually, even if they're not marked as an individual mod.
3. You'll next be asked for some basic characteristics for the character.
   * The internal name is the character's name used within the game files. This is the value for `name = ` in the herostat, and is also the name used on their pacakges. Enter just the name with nothing else.
   * The name for the character's herostat entry. This can be any name for the character that will be descriptive for their herostat entry when released alongside the relevant mod or to be added to OpenHeroSelect. Enter just the name with nothing else.
     * Magneto's value for this could be "Magneto."
     * Jean Grey's value for this could be "Jean Grey" despite her internal name being `phoenix`, because "Jean Grey" is the name she's associated with.
     * Beast's value for this could be "Beast" despite his internal name being `beast_hero`, because "Beast" is his character's name.
     * The PSP-specific version of Cable could be "Cable (PSP)" to make it clear that he's different from the main version of Cable.
   * The name of the powerstyle file for the character. Enter just the powerstyle name with the `ps_` prefix, no folders, and no file extension.
   * The name of the talents file for the character. Enter just the talents file name with no folders or file extensions.
   * The name of the character's effects folder. Enter just the name of the folder, without the `effects\char` folders before it or anything else.
   * The name of the character's sound file. Enter just the sound file name, with no folders, no `_m` or `_v` suffix, and no file extension.
   * Whether or not the character has a comic cover. Type Y if they do, or N or Enter if they don't.
     * If they do, you can then enter the name of the comic cover. Enter just the file name with no folders or extensions. 
4. You'll next be asked about skin information for the character.
   * For each skin, you'll be asked for the skin number. Enter the 4 or 5 digit number with no folder or extension.
   * You'll be asked to provide numbers for all 9 skins. This is to properly set up all packages for the character. After the first skin, you'll be given the option to pick if the skin is in the herostat or not. The first skin is always in the herostat.
5. You'll next be asked if the character uses any loading screens. Pick the number of loading screens for the character between 0 and 3.
   * If the character has loading screens, you'll be given the option to enter each number. Enter just the 4 or 5 digit number, without any folders or file extensions.
6. You'll next be asked if the character has any skin-specific files. A skin-specific file is a file that is different for each skin. It's only possible to use them for consoles, because they can be swapped out in the .fb packages. An example is Cyclops's visor bolton or Emma Frost's skin swaps. If the character does have these, type Y for Yes. Otherwise, type N or Enter for No. A character can have as many skin-specific files as needed.
   * For each skin-specific file, you'll be asked for the full relative file path for the file in the game, including the game's folders and file extensions.
     * For Cyclops's visor bolton, you'd enter `models\bolton\cyclops_visor.igb`.
     * For Emma Frost's diamond skin swap, you'd enter `actors\9010.igb`.
   * After entering the path to the file, you'll be asked for the name of this file for the 2nd through 9th skins. Don't include any folders or file extensions.
     * For Cyclops's visor bolton, you'd enter `cyclops_visor02`, `cyclops_visor03`, `cyclops_visor04`, etc.
     * For Emma Frost's diamond skin swap, you'd enter `9010_9002`, `9010_9003`, `9010_9004`, etc.
   * After each skin-specific file is filled out, you will have the option to enter any additional ones if needed.
7. You'll next be asked if the character has any files that aren't modified and don't need to be included in the PC build of the game.
   * This is necessary because consoles must include all files for a character in their packages, but the PC doesn't need that, and we don't want to clog the PC release with files that are the same as the base game.
   * For each unmodified file, you'll be asked for the full relative file path for the file in the game, including the game's folders and file extensions.
   * After entering each file, you'll be asked if you want to enter another. You can enter as many files here as needed.
8. You'll next be asked if the character shares any files with an NPC.
   * This is used because all NPCs must now be stored separately from the playable characters, and this feature allows shared files to be copied to the NPCs.
   * For each shared NPC, you'll first be asked to enter the name of the NPC's folder. If there is already a folder set up for this NPC, enter that name. If the NPC doesn't have a folder yet, enter the name that the NPC's folder will have.
   * Next, you'll be asked about the path to the shared file. Enter the full relative file path for the file in the game, including the game's folders and file extensions.
   * If the file is a skin, conversation portrait, or 3D head, you'll be asked if the number is different for the NPC. If this is the case, then the type Y for Yes, and then the updated name of the file without folders or extensions. If this is not the case, type N for No, and the file will use the same number for the NPC.
   * After each file, you'll be given the option to enter an additional file. Enter as many as needed.
   * After each NPC, you'll be given the option to enter additional NPCs. Enter as many as needed.
9. If any files from the old compiler are detected, you'll be given the option to update them. See "Converting Old Style Characters," below, for more information on this.

</details>

# Converting Old Style Characters
If a character was set up with the old style compiler that used a series of batch files, their files can be updated to the new style. There are 4 parts to this:
1. If a character has NPC files in their folder, you can set up a folder for their NPC where the files will go. See [NPCs - Operations](https://github.com/EthanReed517/XML2-Ultimate-Patch/wiki/NPCs-%E2%80%90-Operations) for more information. 
2. Setting up the `compileInfo.xml` file.
   * This is covered above, in "Setting Up a `compileInfo.xml` File."
3. Removing old compiler files.
   * This is mentioned at the end of "Setting Up a `compileInfo.xml` File" and will occur at the end of the process to set up a `compileInfo.xml` file. The steps will be explained below.
4. Moving NPC files.
   * This will also be covered below.

<details>
<summary>Expand to see steps for removing old compiler files</summary>

This process begins after the creation of the `compileInfo.xml` file, after the message that says "compileInfo.xml file created." Each step only occurs if the relevant file is detected. If the file doesn't exist, the file will be skipped.
1. You'll first be asked about old compiler files: `compile.bat`, `compile.ini`, `PCUnmodified.cfg`, `specialCompile.bat`, `update.bat`, `updateMaps.cfg`, and the `0. Simple Compilers` folder.
   * For each, you'll be asked if the file should be removed. Type Y or Enter for yes, or N for no. These files are no longer used, and all information from them should now be contained in the `compileInfo.xml` file, so there's no need to keep them around.
2. You'll then be asked about the `.fb.cfg` files.
   * If the character's internal name is detected in the `.fb.cfg` file's name, then it will be assumed to be a package for that playable character. You'll have the option to transcribe it to the new format, or to skip it. 
     * Press Y or Enter to transcribe, or N to skip.
     * There's not much reason to skip, as the file isn't useful in the old format.
   * If the character's internal name is _not_ detected in the `.fb.cfg` file's name, then it will be assumed to be a package for an NPC. You'll have 3 options:
     * It is an NPC package. It will be reconfigured and sent to an NPC folder.
       * This option should be picked almost every time, as these files are generally needed, but need to be in the correct format and folder to be useful. 
       * If you pick this option, you'll be asked about the NPC's folder name. Be sure to pick the correct name, as the folder will be created if it doesn't exist.
     * It's an unneeded package. It will be deleted.
       * It's rare that this option will be needed, as most `.fb.cfg` files are needed.
     * Skip the package.
       * It's also rare that this option should be used, as the old format is no longer used.
3. You'll then be asked about the data files.
   * For the codex, dangerroom, items, herostat, and review_paths entries, you'll be asked if you want to update the name to the new format. There's no reason to say No, as the old naming convention won't work anymore.
   * For the npcstat entries, you'll be asked if you want to send the entry to the NPC's folder. Once again, there's no reason to say No, as the file is useless to the playable character. After pressing Y, you can enter the name of an NPC folder to send the file to.

</details>

<details>
<summary>Expand to see steps for moving NPC files</summary>

After a character's old format files have been reconfigured, the NPC versions of the character will now have separate folders. As such, the NPC's files no longer need to be in the same folder as the playable character. As such, each file should be moved to the NPC's folder using the same folder structure. See [NPCs - Folder Structure](https://github.com/EthanReed517/XML2-Ultimate-Patch/wiki/NPCs-%E2%80%90-Folder-Structure) for more information.

</details>

# Modifying Character Files
Modifying character files refers to adding, replacing, or removing a character's files. This is something that can be done at any point in the development process, from initial folder creation all the way up to release. 

<details>
<summary>Expand to see steps</summary>

* When adding files, be sure to add them to the appropriate place per the [Folder Structure and File Layout for Characters](https://github.com/EthanReed517/XML2-Ultimate-Patch/wiki/Folder-Structures-and-File-Layouts#playable-characters) page. 
   * Be sure to keep in mind console-specific requirements. 
* Data files should always stay decompiled rather than compiled. The [Folder Structure and File Layout for Characters](https://github.com/EthanReed517/XML2-Ultimate-Patch/wiki/Folder-Structures-and-File-Layouts#playable-characters) page indicates which extension should be used.
* If any information in the `compileInfo.xml` file changes (consoles, mods, basic info, skins, loading screens, skin-specific files, files that are unmodified on the PC, or shared NPC files), be sure to update the information in the file accordingly. See "Setting Up a `compileInfo.xml` File", above, for more information.
* After making changes to files, it's a good idea to update the character's files. See "Updating Character Files," below, for more information.

</details>

# Updating Character Files
Updating character files refers specifically to sending the files out to their appropriate destinations. Here's how to do it:

<details>
<summary>Expand to see steps</summary>

1. Start projectCompiler.exe and navigate to the "Update Files" menu option.
2. Press Enter on this menu option, and then the update process will begin. It will go through all files that are able to be updated. 
   * If any errors are detected, you'll be notified, and you'll have the ability to address them.
   * This step will also check to ensure that all effect textures used in a character's effects are present in either the permanent package or in the character's personal packages. If there are any textures that aren't accounted for, you'll be notified of them. No action is needed at that point, but the effect textures should be added to the appropriate place before release.
3. Once all updating is complete, you'll be notified as well.

</details>

# Compiling Individual Characters
Any character, regardless of which mod they're a part of (X2UP, package mods, or just an individual character) can be compiled for an individual release. Here's how to do it.

<details>
<summary>Expand to see steps</summary>

1. First, make sure that all files that you want for the character are present in their files and are set up the way you want them.
2. Start `projectCompiler.exe`.
3. Using the arrow keys, navigate to the menu option that says "Compile a Specific Character" and press Enter.
4. Using the arrow keys, navigate through the list of characters to find the character that you want. Press Enter to pick them.
5. Pick the console that you want to compile the character for. Only the consoles that are in the character's compileInfo.xml file will be shown. Use the arrow keys to navigate through the options, and press Enter to proceed.
6. If any errors are detected, the program will announce them. Otherwise, the program will say that the character was successfully compiled. You can press Enter to dismiss the message.
7. Using the arrow keys, navigate to the "Exit" option of the main menu and press Enter to close the program.
8. The compiled files will be in the `0. Ready Files` folder of the X2UP's main folder.

</details>