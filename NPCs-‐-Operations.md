This page covers all operations related to NPCs in the XML2 Ultimate Patch.
* If setting up a completely new NPC, follow "Setting Up NPC Folders," "Setting Up a `compileInfo.xml` File," and "Modifying NPC Files."
* If converting an NPC from the older X2UP compilers to the new style, follow "Setting Up a `compileInfo.xml` File" and "Converting Old-Style NPCs."
* If updating an existing NPC, follow "Setting Up a `compileInfo.xml` File" (if needed) and "Modifying NPC Files."
* After making any changes to a character, follow "Updating NPC Files."
For examples on all of these operation types, see the page [NPCs - Examples](https://github.com/EthanReed517/XML2-Ultimate-Patch/wiki/NPCs-%E2%80%90-Examples).
* For explanation of which files should be in which folders, see the page [NPCs - Folder Structure](https://github.com/EthanReed517/XML2-Ultimate-Patch/wiki/NPCs-%E2%80%90-Folder-Structure).

# Setting Up NPC Folders
The compiler has built-in functionality to set up an NPC folder for you. This is only needed when first setting up a new NPC. If an NPC already has a folder, this step can be skipped. Here's how to do it:

<details>
<summary>Expand to see steps</summary>

First, a simple overview:
1. To begin, double click on `projectCompiler.exe`.
2. Using the arrow keys, navigate to the option that says "Set Up a New Asset Folder" and press Enter.
3. Using the arrow keys, navigate to the option for "NPC" and press Enter.
4. Press Enter to advance to the setup process.

Each option will tell you what to enter, and it will also validate your answer to ensure that it's formatted correctly. Here's a more in-depth explanation for each question:

1. You'll be asked for the name of the NPC's folder. Type any name that makes sense for the character and then press Enter. The character's name will automatically be capitalized in title case.
If a folder with this name already exists, you will be asked to pick a different name. This process is only needed for new NPCs, not existing characters, so don't continue if the character already has a folder. 
2. Next, you'll be walked through the process of setting up a `compileInfo.xml` file. Proceed below to learn how to do that, then return here. This is done first to establish what consoles the character is on to help set up the appropriate folders.
3. For each console that the character is on, you'll be asked if you want to decompile assets for that console. 
   1. Type Y or Enter to do so, or N to skip this step. There currently isn't an option to do this later, so choose to do this step if the character has files available.
   2. If you choose to do this option, you'll next be given the option to enter a file path. You can copy a path from file explorer and paste it here with right click. The necessary path differs per console:
     * For the PC: 
       1. Enter a path to the PC game files, or a mod's extracted files. Press Enter after entering it.
       2. The program will confirm that a `packages\generated\characters` folder exists in this path. If not, you'll be asked to re-enter the file path.
       3. The program will search for any packages using the NPC's internal name and number, as well as the `(internal name)_xml.pkgb` package. If a character has [standard variants](https://github.com/EthanReed517/XML2-Ultimate-Patch/wiki/NPCs-%E2%80%90-Variant-Information), their variant packages will be searched for.
       4. Each package will be decompiled and searched through. The files in the package will be located and then copied to the NPC's folder in the X2UP.
       5. All packages will also be copied to the character's folder in the X2UP.
     * For other consoles:
       1. Get all fb packages for the NPC (including any [standard variants](https://github.com/EthanReed517/XML2-Ultimate-Patch/wiki/NPCs-%E2%80%90-Variant-Information)) from `packages\generated\characters` in `assetsfb.wad` and place them in a folder somewhere.
         * Pick only the packages for a single NPC or for a set of NPCs that are standard variants. This is any `(internal name)_(skin number).fb`, `(internal name)_(skin number)_nc.fb`, and `(internal name)_xml.fb` files (if applicable). Do not pick any map packages. If there are special variants, set them up separately in a different folder.
       2. Enter the path to this folder in the program and then press Enter.
       3. The program will verify that there are `.fb` files in the entered folder. If not, you'll be asked to enter the path again.
       4. Each package will be extracted. All files will be copied to the NPC's folder in the X2UP, and so will the .xml files for the package.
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
The `compileInfo.xml` file is an important file for the compiler process, as it tells the compiler lots of important information about the NPC. Here's how to set one up (which includes creating a new one and updating an existing one:

<details>
<summary>Expand to see steps</summary>

There are several ways to get to this process:
* Setting up a new `compileInfo.xml` file:
   * Through menu options:
     1. To begin, double click on `projectCompiler.exe`.
     2. Using the arrow keys, navigate to the option that says "Set Up a compileInfo.xml file" and press Enter.
     3. Using the arrow keys, navigate to the option for "NPC" and press Enter.
     4. Using the arrow keys, navigate through the list of characters to one who doesn't have a `compileInfo.xml` file yet and press Enter.
   * After setting up a new character folder:
     1. Follow the steps in the above section titled "Setting Up NPC Folders" to get to this point.
* Updating an existing `compileInfo.xml` file:
   * Through menu options:
     1. To begin, double click on `projectCompiler.exe`.
     2. Using the arrow keys, navigate to the option that says "Set Up a compileInfo.xml file" and press Enter.
     3. Using the arrow keys, navigate to the option for "NPC" and press Enter.
     4. Using the arrow keys, navigate through the list of characters to one who already has a `compileInfo.xml` file yet and press Enter.
   * If errors are detected during validation. This is checked during the file update process, which is also called during the compilation process.

When creating a new `compileInfo.xml` file, you'll be walked through all available settings. When updating an existing `compileInfo.xml` file, you'll be given the option to pick which settings you want to change only when choosing the option through the main menu. Both methods of updating a `compileInfo.xml` file will force you to re-enter settings that are incorrect.

Each option will tell you what to enter, and it will also validate your answer to ensure that it's formatted correctly. Here's a more in-depth explanation for each question:

1. First, you'll be given the option to pick the consoles that the character uses. This list can be navigated with the arrow keys. Press the Space button to select an option, and then Enter after you've picked all the options that you want for the character.
2. Unlike playable characters, you will not be asked about mods for NPCs; all NPCs are automatically assumed to be in the X2UP.
3. Next, it will ask if the NPC has any [standard variants](https://github.com/EthanReed517/XML2-Ultimate-Patch/wiki/NPCs-%E2%80%90-Variant-Information). If yes, type Y. If no, type N. Only type Y if there are _stanard_ variants, not special variants.
4. You'll next be asked for some basic characteristics for the character.
   * The internal name is the character's name used within the game files. This is the value for `name = ` in the herostat, and is also the name used on their pacakges. Enter just the name with nothing else.
     * If there are standard variants, then enter the part of the internal name that is common to all variants, without the underscore or final letter (i.e., for `anubite_a`, `anubite_b`, and `anubite_c`, you'd enter `anubite`.
   * The NPC's skin number. Enter just the skin number, without any folder or extension.
     * If there are variants, then enter the skin number of the first (`_a`) variant. 
5. The remaining character information that's asked is optional. If it applies to the NPC, type Y for yes, then fill out the information. If it doesn't apply to the NPC, type N for No, and it will be skipped.
   * The name of the powerstyle file for the NPC. Enter just the powerstyle name with the `ps_` prefix, no folders, and no file extension.
   * The name of the talents file for the NPC. Enter just the talents file name with no folders or file extensions.
   * The name of the NPC's effects folder. Enter just the name of the folder, without the `effects\char` folders before it or anything else.
   * The name of the NPC's sound file. Enter just the sound file name, with no folders, no `_m` or `_v` suffix, and no file extension.
6. If you picked that the character has standard variants, you'll now be asked about which standard variants the character has.
   * You'll be asked if the character has an `_a`, `_b`, `_c`, and `_d` variant. For each, type Y for Yes or N for No as applicable.
   * For each standard variant that the character has, you'll be asked for their skin number. Enter just the skin number, without any folders or extensions. 
7. You'll next be asked if the character has any files that aren't modified and don't need to be included in the PC build of the game.
   * This is necessary because consoles must include all files for a character in their packages, but the PC doesn't need that, and we don't want to clog the PC release with files that are the same as the base game.
   * For each unmodified file, you'll be asked for the full relative file path for the file in the game, including the game's folders and file extensions.
   * After entering each file, you'll be asked if you want to enter another. You can enter as many files here as needed.
8. You'll next be asked if the character shares any files with a [special variant](https://github.com/EthanReed517/XML2-Ultimate-Patch/wiki/NPCs-%E2%80%90-Variant-Information). If this is the main version of the NPC, then type Y for Yes. If this is a secondary version, or there are no special variants, then type N for no.
   * For example, between Apocalypse, Apocalypse Dummy, and Apocalypse Dumb, Apocalypse is the main version. Between Anubite and Apocalypse Anubite, Anubite is the main version.
   * This is used because all special variants must now be stored separately from the playable characters, and this feature allows shared files to be copied between the special variants.
   * For each special variant, you'll first be asked to enter the name of the NPC's folder. If there is already a folder set up for this NPC, enter that name. If the NPC doesn't have a folder yet, enter the name that the NPC's folder will have.
   * Next, you'll be asked about the path to the shared file. Enter the full relative file path for the file in the game, including the game's folders and file extensions.
   * If the file is a skin, conversation portrait, or 3D head, you'll be asked if the number is different for the special variant. If this is the case, then the type Y for Yes, and then the updated name of the file without folders or extensions. If this is not the case, type N for No, and the file will use the same number for the NPC. Generally, special variants do not have different numbers for the same file.
   * After each file, you'll be given the option to enter an additional file. Enter as many as needed.
   * After each NPC, you'll be given the option to enter additional NPCs. Enter as many as needed.
9. Finally, you'll be asked which maps the character is in. 
   * First you'll be asked if the character is in any maps. Press Y for yes and N for No.
   * Next, enter the name of the first map that the character appears in.
   * If the character has variants, you'll be asked which variant is in the map. If multiple variants are in the same map, just enter the map name multiple times, and choose a different variant each time.
   * Next, you'll have the option to pick how the character is used in the map.
     * "(character) appears physically in this map and has a conversation": choose this option if the character appears physically in the map and is also part of a conversation. Most option, this is used by bosses and allies.
     * "(character) only appears physically in this map": choose this option if the character appears physically in the map but is not part of a conversation. Most often, minion characters have this option.
     * "(character) only appears in conversations in this map": choose this option if the character appears in a conversation in this map, but does not appear physically. Most often, this is for NPCs without a skin (such as the menu NPC), or for NPCs that are contacting you over a radio or similar.
10. If any files from the old compiler are detected, you'll be given the option to update them. See "Converting Old Style NPCs," below, for more information on this.

</details>

# Converting Old Style NPCs
If a character was set up with the old style compiler that used a series of batch files, their files can be updated to the new style. There are 4 parts to this:
1. Setting up a new NPC folder for any special variants. See "Setting Up NPC Folders", above, for more information. 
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
   * If the NPC's internal name is detected in the `.fb.cfg` file's name, then it will be assumed to be a package for that NPC. You'll have the option to transcribe it to the new format, or to skip it. 
     * Press Y or Enter to transcribe, or N to skip.
     * There's not much reason to skip, as the file isn't useful in the old format.
   * If the character's internal name is _not_ detected in the `.fb.cfg` file's name, then it will be assumed to be a package for a special variant. You'll have 3 options:
     * It is an NPC package. It will be reconfigured and sent to an NPC folder.
       * This option should be picked almost every time, as these files are generally needed, but need to be in the correct format and folder to be useful. 
       * If you pick this option, you'll be asked about the NPC's folder name. Be sure to pick the correct name, as the folder will be created if it doesn't exist.
     * It's an unneeded package. It will be deleted.
       * It's rare that this option will be needed, as most `.fb.cfg` files are needed.
     * Skip the package.
       * It's also rare that this option should be used, as the old format is no longer used.
3. You'll then be asked about the data files.
   * For the codex and review_paths entries, you'll be asked if you want to update the name to the new format. There's no reason to say No, as the old naming convention won't work anymore.
   * For the npcstat entries, it will check if the NPC's internal name is in the npcstat entry. 
     * If the NPC's internal name is found in the npcstat entry, you'll be asked about updating the name to the new format. There's no reason to say No, as the old naming convention won't work anymore. 
     * If the NPC's internal name is _not_ found in the npcstat entry, you'll be asked if you want to send the entry to another NPC's folder. Once again, there's no reason to say No, as the file is useless to the main NPC. After pressing Y, you can enter the name of an NPC folder to send the file to.

</details><details>
<summary>Expand to see steps for moving NPC files</summary>

After an NPC's old format files have been reconfigured, the special variants of the NPC will now have separate folders. As such, the special variant's files no longer need to be in the same folder as the main NPC. As such, each file should be moved to the special variant's folder using the same folder structure. See [NPCs - Folder Structure](https://github.com/EthanReed517/XML2-Ultimate-Patch/wiki/NPCs-%E2%80%90-Folder-Structure) for more information.

</details>

# Modifying NPC Files
Modifying NPC files refers to adding, replacing, or removing a character's files. This is something that can be done at any point in the development process, from initial folder creation all the way up to release. 

<details>
<summary>Expand to see steps</summary>

* When adding files, be sure to add them to the appropriate place per the [NPCs - Folder Structuer](https://github.com/EthanReed517/XML2-Ultimate-Patch/wiki/NPCs-%E2%80%90-Folder-Structure) page. 
   * Be sure to keep in mind console-specific requirements. 
* Data files should always stay decompiled rather than compiled. The [NPCs - Folder Structuer](https://github.com/EthanReed517/XML2-Ultimate-Patch/wiki/NPCs-%E2%80%90-Folder-Structure) page indicates which extension should be used.
* If any information in the `compileInfo.xml` file changes (consoles, mods, basic info, variants, maps, files that are unmodified on the PC, or shared NPC files), be sure to update the information in the file accordingly. See "Setting Up a `compileInfo.xml` File", above, for more information.
* After making changes to files, it's a good idea to update the NPC's files. See "Updating NPC Files," below, for more information.

</details>

# Updating NPC Files
Updating NPC files refers specifically to sending the files out to their appropriate destinations. It's also used to check the validity of the NPC files. Here's how to do it:

<details>
<summary>Expand to see steps</summary>

1. Start projectCompiler.exe and navigate to the "Update Files" menu option.
2. Press Enter on this menu option, and then the update process will begin. It will go through all files that are able to be updated. 
   * If any errors are detected, you'll be notified, and you'll have the ability to address them.
   * This step will also check to ensure that all effect textures used in an NPC's effects are present in either the permanent package or in the character's personal packages. If there are any textures that aren't accounted for, you'll be notified of them. No action is needed at that point, but the effect textures should be added to the appropriate place before release.
3. Once all updating is complete, you'll be notified as well.

</details>