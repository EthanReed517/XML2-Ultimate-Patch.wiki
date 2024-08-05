This page contains examples of different types of character operations for the X2UP. For details on how each operation works, see the page [Characters](https://github.com/EthanReed517/XML2-Ultimate-Patch/wiki/Characters).

# Setting Up a New Character
## Cyclops (Example with Console Assets)
Cyclops already has a character set up for the X2UP, and all default characters have already been set up, but this example is going to use him to explain how a new character would be set up from console assets if that's ever needed.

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

## Captain America (Example without Console Assets)
Captain America has already been set up as a character in the X2UP, but this guide will use him as an example to show how to set up a brand new character with no existing console assets.

<details>
<summary>Expand to see steps</summary>

Coming soon!

</details>

# Converting a Character from the Old X2UP Compiler Format
## Cyclops
Cyclops was previously set up in the X2UP when the old compiler format was used. These steps will show how to convert him to work in the new format.

<details>
<summary>Expand to see steps</summary>

Coming soon!

</details>

# Modifying a Character
## Captain America (Developing from Scratch)
This example will show how to work on a character from scratch after their folder has been set up, if they have no console assets available. This will focus on the file layout rather than the actual intricacies of creating a character, as that's too complicated for this tutorial. Captain America will be used for this example.

<details>
<summary>Expand to see steps</summary>

Coming soon!

</details>

## Cyclops (Reconfiguring Freshly Extracted Console Assets)
This example will use the newly extracted Cyclops files from "Setting Up a New Character/Cyclops (Example with Console Assets)" to show how a newly extracted character could be modified to be release-ready for the X2UP.

<details>
<summary>Expand to see steps</summary>

After setting up a new character from console assets, there are several things that can be taken care of to get the character ready for release.
1. First, many files can be moved around to get them in the right spot and minimize duplicates.
   1. First, there will be files for all packages in all of the console mods. They should theoretically be all the same for each console, and only the ones for the first skin are needed. I'll copy `cyclops_0101.fb.xml`, `cyclops_0101_nc.fb.xml`, and `cyclops_xml.fb.xml` from the `2. Default Assets - GameCube` folder and move them out to the main `Cyclops` folder, and delete all the other `.fb.xml` files.
   ![](https://c.l3n.co/i/Sn2anb.png)
2. Next, the files can be developed for release.

</details>

## Cyclops (Modifying X2UP Files)
This example will show how to modify a character that's already ready to release but needs something changed. Cyclops's files will be used for an example.

<details>
<summary>Expand to see steps</summary>

Coming soon!

</details>

# Compiling a Character for Individual Release
## Captain America
This example will show how an individual character can be compiled for release. Captain America will be used for this example.

<details>
<summary>Expand to see steps</summary>

Coming soon!

</details>