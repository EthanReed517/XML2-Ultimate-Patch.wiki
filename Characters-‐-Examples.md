This page contains examples of different types of character operations for the X2UP. For details on how each operation works, see the page [Characters](https://github.com/EthanReed517/XML2-Ultimate-Patch/wiki/Characters). For explanation of which files should be in which folders, see the page [Folder Structures and File Layouts](https://github.com/EthanReed517/XML2-Ultimate-Patch/wiki/Folder-Structures-and-File-Layouts).

# Setting Up a New Character
## Default Character
This example will walk through how to set up a brand new folder for a playable character. All default characters have already been set up, so this example won't be needed for the X2UP, but I'm providing it just in case a character ever needs to be restarted. I'll use Cyclops to demonstrate how to do this.

<details>
<summary>Expand to see steps</summary>

1. First, prepare the files for upload.
   1. To begin, create a temporary folder where the console assets can be stored. I'll call it `Cyclops - Console Assets`, although the name doesn't really matter. Create a sub-folder for each console.
   ![](https://c.l3n.co/i/SeFYo3.png)
   2. For each console, take the character packages from `packages\generated\characters` in `assetsfb.wad` for that console and put them in the console-specific folder. Only put the playable character packages and no NPC packages. For Cyclops, I'll put every `cyclops_(skin number).fb` and `cyclops_(skin number)_nc.fb` package, as well as `cyclops_xml.fb`. The GameCube packages are shown, but I did this for all 4 consoles.
   ![](https://a.l3n.co/i/SeFu80.png)
2. Next, begin the setup and upload process. 
   1. Launch `projectCompiler.exe` and navigate to the "Set Up a New Asset Folder" option.
   ![](https://a.l3n.co/i/SeUtnC.png)
   2. Choose the "Playable Character" option.
   ![](https://b.l3n.co/i/SeUTTz.png)
   3. After dismissing the prompt, the first option is to enter the name of the character folder. For that, I'll enter "Cyclops," since that's the best descriptive name for the character. 
   ![](https://c.l3n.co/i/SeUJsr.png)
   4. The next question is which consoles the character is on. Cyclops is on all of the game's consoles, so I'll pick them all by navigating with the arrow keys, pressing Space on each to highlight them, and then Enter after all 5 are highlighted.
   ![](https://b.l3n.co/i/SeU9A3.png)
   5. Next, it will ask about decompiling and copying the PC assets. Cyclops has default PC assets, so I'll type Y for Yes.
   ![](https://c.l3n.co/i/SeU3OM.png)
   6. The next option asks for the path to the PC files or a character mod. Cyclops is in the base PC game, so I'll enter the path to my PC game files. This can be done by typing, or by copying the path from file explorer and right clicking to paste.
   ![](https://a.l3n.co/i/SeU4cQ.png)
   7. Next, I'll be asked to enter Cyclops's internal name to find the packages. In this case, it's "cyclops."
   ![](https://b.l3n.co/i/SeU7se.png)
   8. I'll also be asked for his character number. In this case, it's "01."
   ![](https://c.l3n.co/i/SeUODk.png)
   9. All of Cyclops's assets from the packages will be copied from the game and put into the `2. Default Assets - PC` folder in Cyclops's character folder. All data files will be decompiled to `.json` except for packages, will will be decompiled to `.xml` (to match with the console package format).
   ![](https://a.l3n.co/i/SeUlAx.png)
   10. I'll next be asked about decompiling and copying the assets for each console. Cyclops has assets for each, so I'll type Y for Yes. The process is the same for each console, so I'll only show one. 
   ![](https://b.l3n.co/i/SeUDDo.png)
   11. For each console, I'll be asked for the path to the .fb packages. I'll enter the path to the folder that I set up earlier. 
   ![](https://a.l3n.co/i/SeUPW9.png)
   12. Each of the packages from that console will be decompiled. The files will be copied to the `2. Default Assets - (Console Name)` folder in Cyclops's character folder. All data files will be decompiled to `.json`. Package `.xml` files will be included as well. Language-specific data files will all be deleted automatically. 
   ![](https://a.l3n.co/i/SeUFvv.png)
   13. After repeating this process for the remaining consoles, I'll be asked which console I want to use as the source for the data files, if any. If I wanted, I could skip this step so that I could look at them myself. However, I'm sure that they're the same for all consoles, so I'll use the PC files as the source.
   ![](https://a.l3n.co/i/SeUGNr.png)
   14. The PC data files will be moved to the `1. Base Assets` folder (except for the packages, which are only used on the PC). The data files for all other consoles will be deleted.
   ![](https://b.l3n.co/i/SeUhWF.png)
   15. The next questions will ask about creating empty data entries. This is recommended for any data files that the character will be in, since it will create the file with the right name and extension. Cyclops will have a codex, dangerroom, items, herostat, and review_paths file, so I answer Y to all of them. 
   ![](https://a.l3n.co/i/SecZrQ.png)
   16. The last message will state that the character doesn't have a `compileInfo.xml` file and that it will be created next. I press Enter to proceed.
   ![](https://a.l3n.co/i/Sec1ik.png)
3. With the files uploaded, the compileInfo.xml file can now be set up.
   1. The first question is which consoles the character is on. This question was already asked before, but it was easiest to ask it again to ensure that nothing was missed. Cyclops is on all of the game's consoles, so I'll pick them all by navigating with the arrow keys, pressing Space on each to highlight them, and then Enter after all 5 are highlighted.
   ![](https://a.l3n.co/i/SecdPi.png)
   2. Next, I'll be asked mod Cyclops is a part of. Cyclops is in the X2UP and the AXE. However, these menu options are separate. This is because the X2UP is required for the AXE, and Cyclops's files will be in the X2UP already, so it's redundant to have him be in the AXE as well. His herostat can still be set up in the AXE when the herostat files are set up. As such, I'll pick the X2UP. 
   ![](https://c.l3n.co/i/Secmd9.png)
   3. Next, I'll be asked about various basic information about Cyclops.
     * Cyclops's internal name is "cyclops."
     * The name of Cyclops's herostat entry will be "Cyclops," since that's his character name and how the users will identify him.
     * Cyclops's powerstyle file is called "ps_cyclops."
     * Cyclops's talents entry is called "cyclops."
     * Cyclops's effects folder is called "cyclop."
     * Cyclops's sound file is called "cyclop."
     * Cyclops does have a comic cover, and it's called "cyclops_cov"
   ![](https://a.l3n.co/i/Sec3av.png)
   4. Next, I'll be asked about skins. Cyclops's skins are 0101, 0102, 0103, 0104, 0105, 0106, 0107, 0108, and 0109. All 9 are in his herostat. 
   ![](https://b.l3n.co/i/SecndF.png)
   5. Cyclops has 3 loading screens: 0101, 0102, and 0103.
   ![](https://a.l3n.co/i/SecvM3.png)
   6. I'll next be asked about skin-specific files.
     * Cyclops has a skin-specific file: his visor bolton. I type Y for Yes because he does. 
     ![](https://c.l3n.co/i/SecNtM.png)
     * I enter the full path to the main skin-specific file, including folders and file extensions: `models\bolton\cyclops_visor.igb`. This is the file that will be used on the PC build for all skins and for the main skin on consoles.
     ![](https://b.l3n.co/i/SecfPa.png)
     * For each remaining skin, I just enter the file name, without folders or file extensions. 
     ![](https://c.l3n.co/i/SecUje.png)
     * Cyclops has no other skin-specific files, so I type N for No when I'm asked if there are any others. 
     ![](https://b.l3n.co/i/Seccqk.png)
   7. I'll next be asked if Cyclops has any files that aren't modified and can be excluded from the PC build. 
     * Cyclops does, so I'll type Y for Yes. 
     ![](https://a.l3n.co/i/SeXKok.png)
     * I'll enter the full path to each file, including folders and extensions. Cyclops has two: his animations (`actors\01_cyclops.igb`) and his trap model (`models\powers\cyclops_pylon.igb`). Between the first and second file, I'll type Y for Yes to go to the second one.
     ![](https://c.l3n.co/i/SeX72x.png)
     * After the last one, I'll type N for No, since he has no other unmodified files.
     ![](https://a.l3n.co/i/SeXOJH.png)
   8. I'll be asked if Cyclops shares any files with an NPC.
     * Cyclops does share files with one NPC: Simple Cyclops (cyclopssimple), his hub NPC variant. He does have two other NPC variants (Sinister Cyclops/sin_cyc and MoCap Cyclops/cyclops_mc), but they don't have any shared files with the playable version of Cyclops.
     ![](https://a.l3n.co/i/Sebf9k.png)
     * The NPC's folder name is "Simple Cyclops," since that's a good descriptor of him.
     ![](https://b.l3n.co/i/SebUGH.png)
     * Cyclops shares 3 files with this NPC: his skin (`actors\0101.igb`), his conversation portrait (`hud\hud_head_0101.igb`), and his 3D head (`ui\hud\characters\0101.igb`). Between each, I type Y for Yes to add another file.
     ![](https://c.l3n.co/i/SebwXK.png)
     * After the last file, I'll type N for No, because there are no other files shared with this NPC.
     ![](https://c.l3n.co/i/Sew29o.png)
     * Then, I'll type N for No again, because Cyclops doesn't share files with any other NPCs.
     ![](https://a.l3n.co/i/SewAa2.png)
   9. Lastly, I'll get an announcement that the `compileInfo.xml` file was created, and that I can press Enter to return to the main menu. The process is now complete!
   ![](https://c.l3n.co/i/Sewcq7.png)

</details>

## Custom Character
This guide will show how to set up a new folder for a custom character. I'll use Captain America for this example. He's already been set up, but he's a convenient example because I know which files he's going to use, so it will help me explain things more easily. Since he's already been set up, it's not necessary to set him up again, but this example will help show how custom characters do get set up.

<details>
<summary>Expand to see steps</summary>

1. Captain America has no XML2 assets, so there's no need to prep any assets before setting up his folder. You can immediately begin the folder setup process. 
   1. Launch `projectCompiler.exe` and navigate to the "Set Up a New Asset Folder" option.
   2. Choose the "Playable Character" option.
   3. After dismissing the prompt, the first option is to enter the name of the character folder. For that, I'll enter "Captain America," since that's the best descriptive name for the character. 
   4. The next question is which consoles the character is on. Captain America is only going to be on the PC, so I'll pick just the PC by navigating with the arrow keys, pressing Space on PC to select it, and then Enter after it's highlighted.
   5. Next, it will ask about decompiling and copying the PC assets. Captain America doesn't have default PC assets, so I'll type N for No.
   6. The next questions will ask about creating empty data entries. This is recommended for any data files that the character will be in, since it will create the file with the right name and extension. Captain America is just going to have a herostat and review_paths entry to start, so I answer Y to those questions only.
   7. The last message will state that the character doesn't have a `compileInfo.xml` file and that it will be created next. I press Enter to proceed.
2. With the files uploaded, the compileInfo.xml file can now be set up.
   1. The first question is which consoles the character is on. This question was already asked before, but it was easiest to ask it again to ensure that nothing was missed. Captain America is only going to be on the PC, so I'll pick just the PC by navigating with the arrow keys, pressing Space on PC to select it, and then Enter after it's highlighted.
   2. Next, I'll be asked mod Captain America is a part of. He will be in the MUE, which is a package mod. As such, I'll pick the option that says that he's in a package mod. When presented with the list, I'll navigate through it with the arrow keys and pick the MUE with the space bar, then press Enter to proceed. 
   3. Next, I'll be asked about various basic information about Daredevil.
     * His internal name is "captainamerica."
     * The name of his herostat entry will be "Captain America," since that's his character name and how the users will identify him.
     * His powerstyle file is called "ps_captainamerica."
     * His talents entry is called "captainamerica."
     * His effects folder is called "captam."
     * His sound file is called "captam."
     * He does not have a comic cover currently, so I'll type N for No. This can be updated later if he gets a comic cover.
   4. Next, I'll be asked about skins. His skins are 17601, 17602, 17603, 17604, 17605, 17606, 17607, 17608, and 17609. All 9 will be in the herostat, so I'll answer those questions accordingly.
   5. He has 3 loading screens: 17601, 17602, and 17603.
   6. I'll next be asked about skin-specific files. Since Captain America is on the PC only, he doesn't benefit from skin-specific files, so I'll type N for No here. If he was on consoles, he could have skin-specific shield models. If his release ever gets extended to the consoles, this information can be changed later.
   7. I'll next be asked if he has any files that aren't modified and can be excluded from the PC build. He doesn't, because all his files will be new, so I'll type N for No. 
     * If he was going to be on consoles in addition to PC, and he had any skins that were not in the herostat, then I could enter the skin, portrait, and 3D head file names for that skin so that they would be skipped from the PC release. Consoles need all 9 skins to have files, even if they're not in the herostat, in order to fill out the packages.
   8. I'll be asked if he shares any files with an NPC. He doesn't, so I'll type N for No.
   9. Lastly, I'll get an announcement that the `compileInfo.xml` file was created, and that I can press Enter to return to the main menu. The process is now complete!

</details>

# Converting a Character from the Old X2UP Compiler Format
## Default Character
Cyclops was previously set up in the X2UP when the old compiler format was used. These steps will show how to convert him to work in the new format.

<details>
<summary>Expand to see steps</summary>

1. Cyclops already has a character folder, so there's no need to use the feature to set up a new character folder. Instead, start `projectCompiler.exe` and go to "Set up a compileInfo.xml file."
2. Cyclops is a playable character, so pick the "Playable Character" option.
3. Navigate though the list to Cyclops's name, and then pick him. The program will state that there isn't a compileInfo.xml file for Cyclops, and that you will be walked through the creation process.
   1. The first question is which consoles the character is on. Cyclops is on all of the game's consoles, so I'll pick them all by navigating with the arrow keys, pressing Space on each to highlight them, and then Enter after all 5 are highlighted.
   ![](https://a.l3n.co/i/SecdPi.png)
   2. Next, I'll be asked mod Cyclops is a part of. Cyclops is in the X2UP and the AXE. However, these menu options are separate. This is because the X2UP is required for the AXE, and Cyclops's files will be in the X2UP already, so it's redundant to have him be in the AXE as well. His herostat can still be set up in the AXE when the herostat files are set up. As such, I'll pick the X2UP. 
   ![](https://c.l3n.co/i/Secmd9.png)
   3. Next, I'll be asked about various basic information about Cyclops.
     * Cyclops's internal name is "cyclops."
     * The name of Cyclops's herostat entry will be "Cyclops," since that's his character name and how the users will identify him.
     * Cyclops's powerstyle file is called "ps_cyclops."
     * Cyclops's talents entry is called "cyclops."
     * Cyclops's effects folder is called "cyclop."
     * Cyclops's sound file is called "cyclop."
     * Cyclops does have a comic cover, and it's called "cyclops_cov"
   ![](https://a.l3n.co/i/Sec3av.png)
   4. Next, I'll be asked about skins. Cyclops's skins are 0101, 0102, 0103, 0104, 0105, 0106, 0107, 0108, and 0109. All 9 are in his herostat. 
   ![](https://b.l3n.co/i/SecndF.png)
   5. Cyclops has 3 loading screens: 0101, 0102, and 0103.
   ![](https://a.l3n.co/i/SecvM3.png)
   6. I'll next be asked about skin-specific files.
     * Cyclops has a skin-specific file: his visor bolton. I type Y for Yes because he does. 
     ![](https://c.l3n.co/i/SecNtM.png)
     * I enter the full path to the main skin-specific file, including folders and file extensions: `models\bolton\cyclops_visor.igb`. This is the file that will be used on the PC build for all skins and for the main skin on consoles.
     ![](https://b.l3n.co/i/SecfPa.png)
     * For each remaining skin, I just enter the file name, without folders or file extensions. 
     ![](https://c.l3n.co/i/SecUje.png)
     * Cyclops has no other skin-specific files, so I type N for No when I'm asked if there are any others. 
     ![](https://b.l3n.co/i/Seccqk.png)
   7. I'll next be asked if Cyclops has any files that aren't modified and can be excluded from the PC build. 
     * Cyclops does, so I'll type Y for Yes. 
     ![](https://a.l3n.co/i/SeXKok.png)
     * I'll enter the full path to each file, including folders and extensions. Cyclops has two: his animations (`actors\01_cyclops.igb`) and his trap model (`models\powers\cyclops_pylon.igb`). Between the first and second file, I'll type Y for Yes to go to the second one.
     ![](https://c.l3n.co/i/SeX72x.png)
     * After the last one, I'll type N for No, since he has no other unmodified files.
     ![](https://a.l3n.co/i/SeXOJH.png)
   8. I'll be asked if Cyclops shares any files with an NPC.
     * Cyclops does share files with one NPC: Simple Cyclops (cyclopssimple), his hub NPC variant. He does have two other NPC variants (Sinister Cyclops/sin_cyc and MoCap Cyclops/cyclops_mc), but they don't have any shared files with the playable version of Cyclops.
     ![](https://a.l3n.co/i/Sebf9k.png)
     * The NPC's folder name is "Simple Cyclops," since that's a good descriptor of him.
     ![](https://b.l3n.co/i/SebUGH.png)
     * Cyclops shares 3 files with this NPC: his skin (`actors\0101.igb`), his conversation portrait (`hud\hud_head_0101.igb`), and his 3D head (`ui\hud\characters\0101.igb`). Between each, I type Y for Yes to add another file.
     ![](https://c.l3n.co/i/SebwXK.png)
     * After the last file, I'll type N for No, because there are no other files shared with this NPC.
     ![](https://c.l3n.co/i/Sew29o.png)
     * Then, I'll type N for No again, because Cyclops doesn't share files with any other NPCs.
     ![](https://a.l3n.co/i/SewAa2.png)
   9. Lastly, I'll get an announcement that the `compileInfo.xml` file was created, and that I can press Enter to return to the main menu. 
4. However, Cyclops has some old format files from the old compiler. The program will automatically detect these and help you resolve them.
   1. First, I'll be asked about the old compiler files: `compile.bat`, `compile.ini`, `PCUnmodified.cfg`, `specialCompile.bat`, `update.bat`, `updateMaps.cfg`, and the `0. Simple Compilers` folder. For each, I'll be asked to confirm if they can be removed. None of them are needed anymore, so I'll type Y for Yes on all of them.
   2. Next, I'll be asked about the old .fb.cfg files. 
     * The program now uses the Raven-Formats FB tools, which use .xml files to define the packages. The program will help you reconfigure them.
     * The program can detect between playable character and NPC packages based on whether or not the character's internal name is in the package name.
     * If a character package is detected, you'll simply be asked whether or not you want the package to be reconfigured. Since all of Cyclops's character packages are still needed, I'll choose the option for this each time. The alternative is to ignore it, which is not recommended.
     * If an NPC package is detected, you'll have the option to reconfigure it and send it to an NPC folder, delete it, or ignore it. Reconfiguring is recommended, since the packages are still needed. After picking to reconfigure, you'll be given the option to enter the name of an NPC folder. For each of Cyclops's NPCs, I'll pick a descriptive name. For CyclopsSimple, I'll put "Simple Cyclops", which also lines up with the NPC folder name I entered into his `compileInfo.xml` file. For Cyclops_MC, I'll put "MoCap Cyclops." For Sin_Cyc, I'll put "Sinister Cyclops."
   3. Lastly, I'll be asked about renaming Cyclops's data files. This is necessary so that the compiler will recognize the files. 
     * For the playable character data entries, it's a simple yes or no question. I'll pick yes for all of them.
     * For npcstat entries, I'll be given the option to pick an NPC folder to send the entry to after renaming it. I'll pick the relevant folders from before: "Simple Cyclops" for CyclopsSimple, "MoCap Cyclops" for Cyclops_MC, and "Sinister Cyclops" for Sin_Cyc.
5. Once the compiler operations are done, I can close `projectCompiler.exe`.
6. Next, I'll delete any animation files from `2. Default Assets - PSP\actors`, since we now know that the PSP can use the same animations as all other consoles.
7. Additionally, I'll delete all packages from `2. Default Assets - PC\packages\generated\characters`, since they'll be remade automatically in the updated format when I run the updater. This will also clear out the NPC packages, which will be separately updated in their NPC folders. 
7. Finally, all that's left is to move NPC files to their respective NPC folders. 
   * I moved the following files from `1. Playable Characters\Cyclops` to `2. NPCs\MoCap Cyclops`:
     * `1. Base Assets\actors\200_cyclops.igb`
     * `1. Base Assets\actors\20012.igb`
     * If it existed, `2. Default Assets - GameCube\actors\20012.igb`.
     * `2. Default Assets - PSP\actors\20012.igb`
   * I moved the following files from `1. Playable Characters\Cyclops` to `2. NPCs\Simple Cyclops`:
     * `1. Base Assets\actors\128_civilian_male.igb`.
     * All other files (skin, HUD, and 3D head) will be copied over when the updater is run, since they're the files that are shared between the playable character and NPC.
   * I moved the following files from `1. Playable Characters\Cyclops` to `2. NPCs\Sinister Cyclops`:
     * `1. Base Assets\actors\01_sin_cyclops.igb`
     * `1. Base Assets\actors\0100.igb`
     * `1. Base Assets\data\powerstyles\ps_sin_cyclops.xmlb.json`
     * All files in `1. Base Assets\effects\char\sincyc`
     * `1. Base Assets\hud\hud_head_0100.igb`
     * `1. Base Assets\ui\hud\characters\0100.igb`
     * If it existed, `2. Default Assets - GameCube\actors\0100.igb`
     * If it existed, `2. Default Assets - GameCube\hud\hud_head_0100.igb`
     * If it existed, `2. Default Assets - GameCube\ui\hud\characters\0100.igb`
     * `2. Default Assets - PSP\actors\0100.igb`
     * `2. Default Assets - PSP\hud\hud_head_0100.igb`
     * `2. Default Assets - PSP\ui\hud\characters\0100.igb`

Once the files are all set up, they can be updated accordingly.
1. Start `projectCompiler.exe` and navigate to the "Update Files" menu option.
2. Press Enter on this menu option, and then the update process will begin. It will go through all files that are able to be updated. If any errors are detected, you'll be notified. Once all updating is complete, you'll be notified as well. 

</details>

# Modifying a Character
## Developing a new character.
This example will show how to work on a custom character from scratch after their folder has been set up. This will focus on the file layout rather than the actual intricacies of creating a character, as that's too complicated for this tutorial. I won't use a specific character for this example, because I would basically just be listing out a bunch of files and their destinations. Instead, I'll provide a more general overview of the process and which functions are used within it. If a more detailed tutorial is needed, I can build one out.

<details>
<summary>Expand to see steps</summary>

1. The first thing that you can do when developing a new character is start adding files to them. This can be done in any order, and files can always be added and updated as development goes on. To be able to test a character in-game, you basically only need a skin and packages (I think).
   * Rather than going through the list of all files that a character uses and stating where they should go, I'll instead provide a link to the [Folder Structure and File Layout for Characters](https://github.com/EthanReed517/XML2-Ultimate-Patch/wiki/Folder-Structures-and-File-Layouts#playable-characters), which has detailed information about which file types should go where.
   * Some things to note:
     * All data files should be decompiled to JSON. Anything in the `data` folder should have a `.engb.json` extension, and anything in the `effects` folder should have a `.xmlb.json` extension.
     * PC packages do not need to be created manually; they will be automatically created from the console's `.fb.xml` files.
     * If a character is on consoles, they should have files (skin, portrait, 3D head) for all 9 skins, regardless of how many are in the herostat. If the skin isn't in the herostat, then it can just be a duplicate of the primary skin. This is because the console packages must have files in them. The compiler will skip over these files for the PC release, so no extra files make it in.
2. If something changes in the `compileInfo.xml` file, it needs to be updated. Manually editing the file isn't a good idea, because it could mess up the formatting. Instead, it can be editing using the functionality in `projectCompiler.exe`.
   1. Launch `projectCompiler.exe` and navigate to the "Set up a compileInfo.xml file" option.
   2. This is for a playable character, so pick the "Playable Character" option.
   3. Navigate through to pick the character, in this case Captain America.
   4. The next prompt will say that the character already has a compileInfo.xml file set up and ask if I want to update it. Type Y for Yes. Then dismiss the prompt to continue.
   5. The program will display all of his existing settings, giving the option to update them if needed. For anything that needs to be updated, press Y for Yes and then re-enter the information to be current. If it doesn't need to be updated, type N for No.
   6. After all the updates are complete, it will go back to the main menu. You can now exit the program, since the updates are done!
3. Once the files are all set up, they can be updated accordingly.
   1. Start `projectCompiler.exe` and navigate to the "Update Files" menu option.
   2. Press Enter on this menu option, and then the update process will begin. It will go through all files that are able to be updated. If any errors are detected, you'll be notified. Once all updating is complete, you'll be notified as well.

</details>

## Setting Up Freshly Extracted Console Assets
This example will show how to reconfigure a default character after their folder has been set up and their assets have been extracted. All default characters have already been extracted and set up, so this example won't be needed for the X2UP. However, I'm providing this as an example just in case a character ever has to get restarted. I'll use the Cyclops files from "Setting Up a New Character/Default Character" to show this example.

<details>
<summary>Expand to see steps</summary>

After setting up a new character from console assets, there are several things that can be taken care of. Many files can be rearranged to omit duplicates, and some other files can be removed to make room for new custom assets.
1. First, there will be files for all packages in all of the console mods. They should theoretically be all the same for each console, and only the ones for the first skin are needed. I'll copy `cyclops_0101.fb.xml`, `cyclops_0101_nc.fb.xml`, and `cyclops_xml.fb.xml` from the `2. Default Assets - GameCube` folder and move them out to the main `Cyclops` folder, and delete all the other `.fb.xml` files.
![](https://c.l3n.co/i/Sn2anb.png)
2. Next, the animations can be moved. One animation can be used for all 5 consoles, so only one set is needed. PSP animations won't be compatible with other consoles, but other console animations will be compatible with the PSP. The PC animations are the best choice, but the GameCube, PS2, or Xbox will work as well. Since Cyclops has PC animations, I'll take the animations (`01_cyclops.igb`) from `2. Default Assets - PC\actors` and move them to `1. Base Assets\actors`, and I'll delete all the others. 
3. Cyclops is getting all new custom skins, HUDs, 3D heads, and icons, so I'll delete the old versions from all the `2. Default Assets` folders. I'll add the new files later. If I was keeping any of those files, I could rearrange them as needed.
   * The PC, PS2, and Xbox versions will use the same skins, HUDs, and 3D heads, so those skins will go in `1. Base Assets`. The GameCube and PSP will have unique versions of these assets, so their visuals will be in their respective `2. Default Assets` folders.
   * All consoles except for PSP will share icons, so those will go in `1. Base Assets`, and the PSP will have unique ones in `2. Default Assets - PSP`.
4. As an X2UP character, all of Cyclops's effect textures will be in the permanent package. `ripple.igb` is not in permanent, so I will move that there.
   * The PC and Xbox use the same version of effect textures, so those will be the `1. Base Assets` version. The GameCube, PS2, and PSP each will have their own unique versions in their respective `2. Default Assets` folders.
5. Cyclops's power model, `models\powers\cyclops_pylon.igb`, is the same for the PC and Xbox, but unique for the other consoles. So I'll move this file from `2. Default Assets - PC` to `1. Base Assets`, and then delete it from `2. Default Assets - Xbox`. The file will stay as-is for the GameCube, PS2, and PSP. 
6. The file distribution will now be as follows (refer to [Folder Structure and File Layout](https://github.com/EthanReed517/XML2-Ultimate-Patch/wiki/Folder-Structures-and-File-Layouts) for more information):
   * `1. Base Assets`: animations, data files, PC/Xbox version of the power model.
     * Main skins, HUDs, 3D heads, icons, the CSP, comic cover, loading screens, and the visor boltons will be added here later.
   * `2. Default Assets - GameCube`: GameCube version of the power model.
     * GameCube versions of the skins, HUDs, 3D heads, comic cover, loading screens and the visor boltons will be added here later.
   * `2. Default Assets - PC`: PC packages.
   * `2. Default Assets - PS2`: PS2 version of the power model.
     * PS2 versions of the comic cover and loading screens will be added here later.
   * `2. Default Assets - PSP`: PSP version of the power model.
     * PSP versions of the skins, HUDs, 3D heads, icons, the CSP, comic cover, loading screens, and the visor boltons will be added here.
   * `2. Default Assets - Xbox`: No files.

After rearranging the files, the new X2UP files can be uploaded. For a new character, this would all happen gradually as the files are developed. Since Cyclops has these files available already, I'll upload them simultaneously. Again, refer to [Folder Structure and File Layout](https://github.com/EthanReed517/XML2-Ultimate-Patch/wiki/Folder-Structures-and-File-Layouts) for more information on which files go where.
1. First, I'll add the new skins.
   * The skins that are compatible with the PC, PS2, and Xbox will go in `1. Base Assets\actors`.
   * The skins that are compatible with the GameCube will go in `2. Default Assets - GameCube\actors`.
   * The skins that are compatible with the PSP will go in `2. Default Assets - PSP\actors`.
2. Next, I'll add the new HUDs.
   * The HUDs that are compatible with the PC, GameCube, PS2, and Xbox will go in `1. Base Assets\hud`.
   * The HUDs that are compatible with the PSP will go in `2. Default Assets - PSP\hud`.
3. Next, I'll add the new 3D heads.
   * The 3D heads that are compatible with the PC, PS2, and Xbox will go in `1. Base Assets\ui\hud\characters`.
   * The 3D heads that are compatible with the GameCube will go in `2. Default Assets - GameCube\ui\hud\characters`.
   * The 3D heads that are compatible with the PSP will go in `2. Default Assets - PSP\ui\hud\characters`.
4. Next, I'll add the visor boltons.
   * The visor boltons that are compatible with the PC, PS2, and Xbox will go in `1. Base Assets\models\bolton`.
   * The visor boltons that are compatible with the GameCube will go in `2. Default Assets - GameCube\models\bolton`.
   * The visor boltons that are compatible with the PSP will go in `2. Default Assets - PSP\models\bolton`.
5. Next, I'll add the CSP.
   * The CSP that is compatible with the PC, GameCube, PS2, and Xbox will go in `1. Base Assets\ui\models\characters`.
   * The CSPs that are compatible with the PSP will go in `2. Default Assets - PSP\ui\models\characters`.
6. Next, I'll add the loading screens.
   * The loading screens that are compatible with the PC and Xbox will go in `1. Base Assets\textures\loading`.
   * The loading screens that are compatible with the GameCube will go in `2. Default Assets - GameCube\textures\loading`.
   * The loading screens that are compatible with the PS2 will go in `2. Default Assets - PS2\textures\loading`.
   * The loading screens that are compatible with the PSP will go in `2. Default Assets - PSP\textures\loading`.
7. Next, I'll add the comic cover.
   * The comic covers that are compatible with the PC and Xbox will go in `1. Base Assets\textures\comic`.
   * The comic covers that are compatible with the GameCube will go in `2. Default Assets - GameCube\textures\comic`.
   * The comic covers that are compatible with the PS2 will go in `2. Default Assets - PS2\textures\comic`.
   * The comic covers that are compatible with the PSP will go in `2. Default Assets - PSP\textures\comic`.
8. Next, I'll add the updated powerstyle, talents, and entities.
   * All data files go in their respective folders in `1. Base Assets\data`. They'll be decompiled to Raven-Formats .json format.
9. Next, I'll add the updated effects.
   * All effects files go in Cyclops's effects folder in `1. Base Assets\effects\charcyclop`. They'll be decompiled to Raven-Formats .json format.
10. Next, I'll fill out the data entries.
11. Next, I'll add the bonus content.
   * If the bonus content is compatible with multiple consoles, it can go in the `1. Base Assets` folder in a folder called `2. Bonus (bonus content type)`, depending on what the bonus content type is.
   * If the bonus content is compatible with only one console, it can go in that console's respective `2. Default Assets - (console)` folder, in a folder called `2. Bonus (bonus content type)`, depending on what the bonus content type is.
12. Lastly, I'll reconfigure the packages to work with the new files.
   * The main package, `cyclops_0101.fb.xml`, will contain the animation file, skin file, talents, entities, HUD, power models, both icon files, and the 3D head.
     * If Cyclops was a non-X2UP character, any effect textures that were not in the permanent package would be listed here. He doesn't, so there's nothing to add.
     * If Cyclops had a skin swap power, it would also be listed, but he doesn't, so there's nothing to add.
   * The _nc package, `cyclops_0101_nc.fb.xml`, will contain the animation file, skin file, talents, HUD, both icon files, and the 3D head.
     * If Cyclops had any models used in the character select screen, they could be added here. He doesn't, so there's nothing to add.
     * If Cyclops was a non-X2UP character and had menu effect(s) with texture(s) not found in the permanent package, the texture(s) could be added here.
   * The _xml package, `cyclops_xml.fb.xml`, will contain the talents file and the entities file.

Once the files are all set up, they can be updated accordingly.
1. Start `projectCompiler.exe` and navigate to the "Update Files" menu option.
2. Press Enter on this menu option, and then the update process will begin. It will go through all files that are able to be updated. If any errors are detected, you'll be notified. Once all updating is complete, you'll be notified as well. 

</details>

## Modifying Files
This example will show how to modify a character that's already ready to release but needs something changed. Cyclops's files will be used for an example.

<details>
<summary>Expand to see steps</summary>

For this example, I'll show how to update the files if I changed Cyclops's power model, `models\powers\cyclops_pylon.igb`, to a custom version. Currently, I don't plan to actually do this, but this is just an example of how to do it.
1. First, I replace the original files.
   * The main custom version will be compatible with PC, PS2, and Xbox. I'll replace it in `1. Base Assets\models\powers`.
   * The GameCube version will be unique, so I'll replace it in `2. Default Assets - GameCube\models\powers`.
   * The PS2 version is no longer unique, so I'll remove it from `2. Default Assets - PS2\models\powers`.
   * The PSP version will be unique, so I'll replace it in `2. Default Assets - PSP\models\powers`.
2. The file is no longer unmodified on the PC version, so the `compileInfo.xml` file needs to be updated. Manually editing the file isn't a good idea, because it could mess up the formatting. Instead, I'll edit it using the functionality in `projectCompiler.exe`.
   1. I'll launch `projectCompiler.exe` and navigate to the "Set up a compileInfo.xml file" option.
   2. Cyclops is a playable character, so I'll pick the "Playable Character" option.
   3. I'll navigate through and pick "Cyclops" from the list, since I'm updating him.
   4. The next prompt will say that Cyclops already has a compileInfo.xml file set up and ask if I want to update it. I'll type Y for Yes, since I do. Then I'll dismiss the prompt to continue.
   5. The program will display all of his existing settings, giving me the option to update them if I want to. Consoles, mods, basic information, skin information, loading screen information, and skin-specific file information are all fine, so I don't need to update them. I'll press N for no when it asks.
   6. When the program gets to the unmodified file information, I'll type Y for Yes, because I want to update it.
     * To update the information, I'll have to re-enter it. 
     * `models\powers\cyclops_pylon.igb` is no longer unmodified, so the only file that I'll enter is `actors\01_cyclops.igb`. It's done the same way as it is when the file was originally set up.
   7. I don't need to update the shared NPC info, so I'll press N for No.
   8. After all the updates are complete, it will go back to the main menu. I can now exit the program, since the updates are done!

</details>

# Compiling a Character for Individual Release
This example will show how an individual character can be compiled for release. Any character, regardless of which mod they're a part of (X2UP, package mods, or just an individual character) can be compiled for an individual release. Captain America will be used for this example.

<details>
<summary>Expand to see steps</summary>

1. First, make sure that all files that you want for the character are present in their files and are set up the way you want them.
2. Start `projectCompiler.exe`.
3. Using the arrow keys, navigate to the menu option that says "Compile a Specific Character" and press Enter.
4. Using the arrow keys, navigate through the list of characters to find the character that you want (Captain America in this case). Press Enter to pick him.
5. Pick the console that you want to compile the character for. Captain America is only on the PC, so that's the only option. Press Enter here to proceed.
6. If any errors are detected, the program will announce them. Otherwise, the program will say that the character was successfully compiled. You can press Enter to dismiss the message.
7. Using the arrow keys, navigate to the "Exit" option of the main menu and press Enter to close the program.
8. Captain America's compiled files will be in the `0. Ready Files` folder of the X2UP.

</details>