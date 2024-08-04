This page contains examples of different types of character operations for the X2UP. For details on how each operation works, see the page [Characters](https://github.com/EthanReed517/XML2-Ultimate-Patch/wiki/Characters).

# Setting Up a New Character
## Cyclops (Example with Console Assets)
<details>
<summary>Expand to see steps</summary>

Cyclops already has a character set up for the X2UP, but this example is going to use him to explain how a new character would be set up from console assets.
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
3. With the files uploaded, 

</details>

## Captain America (Example without Console Assets)
<details>
<summary>Expand to see steps</summary>

Coming soon!

</details>

# Converting a Character from the Old X2UP Compiler Format
## Cyclops
<details>
<summary>Expand to see steps</summary>

Coming soon!

</details>

# Modifying a Character
## Cyclops (Reconfiguring Freshly Extracted Console Assets)
<details>
<summary>Expand to see steps</summary>

Coming soon!

</details>

## Cyclops (Modifying X2UP Files)
<details>
<summary>Expand to see steps</summary>

Coming soon!

</details>

## Captain America (Developing from Scratch)
<details>
<summary>Expand to see steps</summary>

Coming soon!

</details>

# Compiling a Character for Individual Release
## Captain America
<details>
<summary>Expand to see steps</summary>

Coming soon!

</details>