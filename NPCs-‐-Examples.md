This page contains examples of different types of NPC operations for the X2UP. For details on how each operation works, see the page [NPCs - Operations](https://github.com/EthanReed517/XML2-Ultimate-Patch/wiki/NPCs-%E2%80%90-Operations). For explanation of which files should be in which folders, see the page [NPCs - Folder Structure](https://github.com/EthanReed517/XML2-Ultimate-Patch/wiki/NPCs-%E2%80%90-Folder-Structure).

Many NPC operations depend on whether or not the NPC has variants. See the page [NPCs - Variant Information](https://github.com/EthanReed517/XML2-Ultimate-Patch/wiki/NPCs-%E2%80%90-Variant-Information) for more information on what variants are, and the difference between standard and special variants.

# Setting Up a New NPC
Currently, there shouldn't be any need to create a new NPC folder, since all existing NPCs have folders already. However, special variants need to have new folders created. This will be covered below, in "Converting an NPC from the Old X2UP Compiler Format." If there is a need to create a completely new NPC, I can add additional documentation for that.

# Converting an NPC from the Old X2UP Compiler Format
## NPC without Variants
Banshee is an NPC that has neither standard nor special variants. He's just a single NPC by himself. These steps will show how to convert him to work in the new format.

<details>
<summary>Expand to see steps</summary>

1. Start `projectCompiler.exe` and go to "Set up a compileInfo.xml file."
2. Banshee is an NPC, so pick the "NPC" option.
3. Navigate though the list to Banshee's name, and then pick him. The program will state that there isn't a compileInfo.xml file for Banshee, and that you will be walked through the creation process.
   1. The first question is which consoles the character is on. Banshee is on all of the game's consoles, so I'll pick them all by navigating with the arrow keys, pressing Space on each to highlight them, and then Enter after all 5 are highlighted.
   2. Next, I'll be asked if Banshee has any standard variants. He doesn't, so I'll type N for No. 
   3. Next, I'll be asked about various basic information about Banshee.
     * Banshee's internal name is "banshee."
     * Banshee's skin number is 1601.
     * He does not have a powerstyle, talents file, effects folder, or sound file, so I'll type N for all of those.
   4. I'll next be asked if Banshee has any files that aren't modified and can be excluded from the PC build. 
     * I'll enter the full path to each file, including folders and extensions. Banshee only has one: his animations (`actors\16_banshee.igb`).
     * After entering the file, I'll type N for No, since he has no other unmodified files.
   5. I'll be asked if Banshee shares any files with a special variant. He doesn't, so I'll type N for No.
   6. Next, I'll be asked if Banshee is in any maps.
     * Banshee is in 4 maps: genosha5 (which I think is an error, so I'll skip that for now), mansion1, pens3, and sewers2. Since he is in maps, I'll type Y for Yes. 
     * For each map, I'll type just the map's name, and not any of the folders it's in. For instance, for mansion1, I'll just type "mansion1" and not "act4\mansion\mansion1".
     * Between each map, I'll type Y for Yes to add the next map.
     * After the final map, I'll type N for No, since he isn't in any more maps. 
   7. Lastly, I'll get an announcement that the `compileInfo.xml` file was created, and that I can press Enter to return to the main menu. 
4. However, Banshee has some old format files from the old compiler. The program will automatically detect these and help you resolve them.
   1. First, I'll be asked about the old compiler files: `compile.bat`, `compile.ini`, `PCUnmodified.cfg`, `specialCompile.bat`, `update.bat`, `updateMaps.cfg`, and the `0. Simple Compilers` folder. For each, I'll be asked to confirm if they can be removed. None of them are needed anymore, so I'll type Y for Yes on all of them.
   2. Next, I'll be asked about the old .fb.cfg files. 
     * The program now uses the Raven-Formats FB tools, which use .xml files to define the packages. The program will help you reconfigure them.
     * The program can detect between main NPC packages and special variant packages based on whether or not the character's internal name is in the package name.
     * If a main NPC package is detected, you'll simply be asked whether or not you want the package to be reconfigured. Since all of Banshee's character packages are still needed, I'll choose the option for this each time. The alternative is to ignore it, which is not recommended. Banshee only has his own packages, and no other special variant's, so they are the only ones I'll be asked about. 
   3. Lastly, I'll be asked about renaming Banshee's data entries. This is necessary so that the compiler will recognize the files. 
     * For npcstat entries, the compiler will detect if it belongs to this NPC or another special variant. Banshee only has the one entry for himself, so I'll just be asked if I want to rename it. 
5. Once the compiler operations are done, I can close `projectCompiler.exe`.
6. Lastly, I'll delete any animation files from `2. Default Assets - PSP\actors`, since we now know that the PSP can use the same animations as all other consoles.

Once the files are all set up, they can be updated accordingly.
1. Start `projectCompiler.exe` and navigate to the "Update Files" menu option.
2. Press Enter on this menu option, and then the update process will begin. It will go through all files that are able to be updated. If any errors are detected, you'll be notified. Once all updating is complete, you'll be notified as well. 

</details>

## NPC with Standard Variants
The Anubite Greater is an NPC that has only standard variants (AnubiteGreater_a, AnubiteGreater_b, AnubiteGreater_c) and not special variants. These steps will show how to convert them to work in the new format.

<details>
<summary>Expand to see steps</summary>

1. Start `projectCompiler.exe` and go to "Set up a compileInfo.xml file."
2. Anubite Greater is an NPC, so pick the "NPC" option.
3. Navigate though the list to Anubite Greater's name (AnubiteGreater), and then pick him. The program will state that there isn't a compileInfo.xml file for Anubite Greater, and that you will be walked through the creation process.
   1. The first question is which consoles the character is on. AnubiteGreater is on all of the game's consoles, so I'll pick them all by navigating with the arrow keys, pressing Space on each to highlight them, and then Enter after all 5 are highlighted.
   2. Next, I'll be asked if AnubiteGreater has any standard variants. He does, so I'll type Y for Yes.
   3. Next, I'll be asked about various basic information about AnubiteGreater.
     * Since there are standard variants, the internal name is the same for all of them except for the suffix. The shared portion of the internal name is "anubitegreater", so I'll enter "anubitegreater" for the internal name. 
     * The skin number of the first variant (anubitegreater_a) is 5201.
     * AnubiteGreater does have a powerstyle, so I'll type Y for Yes, and then enter its name (ps_anubite_greater)
     * AnubiteGreater does not have a talents file, so I'll type N for No. 
     * AnubiteGreater does have an effects folder, so I'll type Y for Yes, and then enter its name (anub_g)
     * AnubiteGreater does have a sound file, so I'll type Y for Yes, and then enter its name (anub_l)
   4. Next, I'll be asked for information about the variants.
     * AnubiteGreater does have an _a variant (anubitegreater_a), so I'll type Y for Yes. I'll then enter its skin number, 5201.
     * AnubiteGreater does have an _b variant (anubitegreater_b), so I'll type Y for Yes. I'll then enter its skin number, 5202.
     * AnubiteGreater does have an _c variant (anubitegreater_c), so I'll type Y for Yes. I'll then enter its skin number, 5203.
     * AnubiteGreater does not have an _d variant, so I'll type N for No.
   5. I'll next be asked if AnubiteGreater has any files that aren't modified and can be excluded from the PC build. 
     * I'll enter the full path to each file, including folders and extensions. AnubiteGreater has several: his animation file (`actors\52_anubite_greater.igb`) and 6 effects files: `effects\char\anub_g\p1_charge.xmlb`, `effects\char\anub_g\p1_impact.xmlb`, `effects\char\anub_g\p1_power.xmlb`, `effects\char\anub_g\p1_shot.xmlb`, `effects\char\anub_g\p2_charge.xmlb`, and `effects\char\anub_g\p2_power.xmlb`.
       * In the old compiler, it was possible to exclude an entire folder from the PC build. This is no longer possible because of how Python handles folders vs files, but luckily NPCs rarely have very many files. 
     * In between each file, I'll type Y for Yes to add the next one.
     * After entering the last file, I'll type N for No, since he has no other unmodified files.
   6. I'll be asked if AnubiteGreater shares any files with a special variant. He doesn't, so I'll type N for No.
   7. Next, I'll be asked if AnubiteGreater is in any maps.
     * Variants of AnubiteGreater are found in 4 maps: egypt2 (_a and _b), egypt4 (_a), and bonus5 (_b). Since he is in maps, I'll type Y for Yes. 
     * For each map, I'll type just the map's name, and not any of the folders it's in. For instance, for egypt2, I'll just type "egypt2" and not "act5\egypt\egypt2". 
     * Each map allows you to pick which variant is in that map. Only one variant can be picked per map. Anubite Greater has 2 variants in egypt2, so I'll enter egypt2 twice. The first time, I'll pick the a variant. The second time, I'll pick the b variant. 
     * Between each map, I'll type Y for Yes to add the next map.
     * After the final map, I'll type N for No, since he isn't in any more maps. 
   8. Lastly, I'll get an announcement that the `compileInfo.xml` file was created, and that I can press Enter to return to the main menu. 
4. Anubite Greater has some old format files from the old compiler. The program will automatically detect these and help you resolve them.
   1. First, I'll be asked about the old compiler files: `compile.bat`, `compile.ini`, `PCUnmodified.cfg`, `specialCompile.bat`, `update.bat`, `updateMaps.cfg`, and the `0. Simple Compilers` folder. For each, I'll be asked to confirm if they can be removed. None of them are needed anymore, so I'll type Y for Yes on all of them.
   2. Next, I'll be asked about the old .fb.cfg files. 
     * The program now uses the Raven-Formats FB tools, which use .xml files to define the packages. The program will help you reconfigure them.
     * The program can detect between main NPC packages and special variant packages based on whether or not the character's internal name is in the package name.
     * If a main NPC package is detected, you'll simply be asked whether or not you want the package to be reconfigured. Since all of AnubiteGreater's packages are still needed, I'll choose the option for this each time. The alternative is to ignore it, which is not recommended. AnubiteGreater only has his own packages, and no other special variant's, so they are the only ones I'll be asked about. 
   3. Lastly, I'll be asked about renaming AnubiteGreater's data entries. This is necessary so that the compiler will recognize the files. 
     * For npcstat entries, the compiler will detect if it belongs to this NPC or another special variant. AnubiteGreater has entries for each variant, and the compiler is able to detect them based on the name, so you'll only be asked to rename them. 
5. Once the compiler operations are done, I can close `projectCompiler.exe`.
6. Lastly, I'll delete any animation files from `2. Default Assets - PSP\actors`, since we now know that the PSP can use the same animations as all other consoles.

Once the files are all set up, they can be updated accordingly.
1. Start `projectCompiler.exe` and navigate to the "Update Files" menu option.
2. Press Enter on this menu option, and then the update process will begin. It will go through all files that are able to be updated. If any errors are detected, you'll be notified. Once all updating is complete, you'll be notified as well. 

</details>

## NPC with Special Variants
Mister Sinister is an NPC that has only special variants (MrSinister and MrSinisterFinal) and not standard variants. These steps will show how to convert him to work in the new format.

<details>
<summary>Expand to see steps</summary>

1. Because there are two special variants of Mister Sinister, I need to create a new folder for one of them. Since the folder is named "MrSinister", I'll leave MrSinister there, and then I'll create a new folder for MrSinisterFinal:
   1. Start `projectCompiler.exe` and go to "Set up a New Asset Folder."
   2. Mister Sinister is an NPC, so pick the "NPC" option. 
   3. The program will state that you'll be walked through the folder setup process. Press Enter to continue.
   4. You'll be asked about the name of the folder. I'll call it "MrSinisterFinal."
   5. The program will announce that you'll now be walked through the compileInfo.xml creation process. Press Enter to acknowledge and continue.
     1. The first question is which consoles the character is on. Mister Sinister Final is on all of the game's consoles, so I'll pick them all by navigating with the arrow keys, pressing Space on each to highlight them, and then Enter after all 5 are highlighted.
     2. Next, I'll be asked if MrSinisterFinal has any standard variants. He doesn't, so I'll type N for No.
     3. Next, I'll be asked about various basic information about MrSinisterFinal.
       * His internal name is "MrSinisterFinal."
       * His skin number is 4801.
       * He does have a powerstyle, so I'll type Y for Yes, and then enter its name (ps_sinfinal)
       * He does not have a talents file, so I'll type N for No. 
       * He does have an effects folder, so I'll type Y for Yes, and then enter its name (mrsin)
       * He does have a sound file, so I'll type Y for Yes, and then enter its name (mrsin)
     4. I'll next be asked if MrSinisterFinal has any files that aren't modified and can be excluded from the PC build. 
       * I'll enter the full path to each file, including folders and extensions. Mister Sinister has several: his animation file (`actors\48_mr_sinister.igb`), his powerstyle (`data\powerstyles\ps_sinfinal.xmlb`), and 5 effects files: `effects\char\mrsin\attack.xmlb`, `effects\char\mrsin\p1_charge.xmlb`, `effects\char\mrsin\p1_impact.xmlb`, `effects\char\mrsin\p1_power.xmlb`, and `effects\char\mrsin\p2_charge.xmlb`.
         * In the old compiler, it was possible to exclude an entire folder from the PC build. This is no longer possible because of how Python handles folders vs files, but luckily NPCs rarely have very many files. 
       * In between each file, I'll type Y for Yes to add the next one.
       * After entering the last file, I'll type N for No, since he has no other unmodified files.
     5. Next, I'll be asked if MrSinisterFinal shares any files with a special NPC variant. He does, but MrSinister comes alphabetically before MrSinisterFinal. The compiler will run through the folders in alphabetical order, so it's better to have MrSinister send files to MrSinisterFinal rather than the other way around. As such, I'll type N for No.
     6. Next, I'll be asked if MrSinisterFinal is in any maps.
       * He is in one map (egypt1), so I'll type Y for Yes.
       * For the map, I'll type just the map's name, and not any of the folders it's in. For instance, for egypt1, I'll just type "egypt1" and not "act5\egypt\egypt1". 
       * Since he's not in any other maps, I'll type N for No.
   6. After creating the compileInfo file, it will ask if I want to decompile the assets for the consoles. The assets already exists and are decompiled, so I'll type N for No for each. 
   7. I'll also type N for No when asked about creating blank data entries, since he already has these.
2. Next, I'll reconfigure the existing folder of MrSinister to the new format.
   1. Start `projectCompiler.exe` and go to "Set up a compileInfo.xml file."
   2. MrSinister is an NPC, so pick the "NPC" option.
   3. Navigate though the list to MrSinister 's name, and then pick him. The program will state that there isn't a compileInfo.xml file for MrSinister, and that you will be walked through the creation process.
     1. The first question is which consoles the character is on. MrSinister is on all of the game's consoles, so I'll pick them all by navigating with the arrow keys, pressing Space on each to highlight them, and then Enter after all 5 are highlighted.
     2. Next, I'll be asked if MrSinister has any standard variants. He doesn't, so I'll type N for No.
     3. Next, I'll be asked about various basic information about MrSinister.
       * His internal name is "MrSinister."
       * His skin number is 4801.
       * He doesn't have a powerstyle, talents, effects folder, or sounds, so I'll type N for No for all of those options.
     4. I'll next be asked if MrSinister has any files that aren't modified and can be excluded from the PC build. 
       * I'll enter the full path to each file, including folders and extensions. MrSinister has one: his animation file (`actors\48_mr_sinister.igb`).
       * In between each file, I'll type Y for Yes to add the next one.
       * After entering the last file, I'll type N for No, since he has no other unmodified files.
     5. I'll be asked if MrSinister shares any files with a special variant. As mentioned earlier, of the two special variants, MrSinister comes alphabetically before MrSinisterFinal, so the shared files should come from him.
       * He shares 4 files with "MrSinisterFinal": `actors\48_mr_sinister.igb`, `actors\4801.igb`, `hud\hud_head_4801.igb`, and `ui\hud\characters\4801.igb`. 
       * I'll type Y for yes, and then enter "MrSinisterFinal" as the folder name. 
       * For each file, I'll enter the full in-game file path with the extension. For the skin, portrait, and 3D head, I'll be asked if the number is different. I'll type N for No. Between each file, I'll type Y for Yes to add another. 
       * After the last file, I'll type N for No, since there are no more files to add.
       * After that, I'll type N for No, since he doesn't share files with any other special variants. 
     6. Next, I'll be asked if MrSinister is in any maps.
       * He is in two maps (genosha2 and infinite6), so I'll type Y for Yes.
       * For each map, I'll type just the map's name, and not any of the folders it's in. For instance, for genosha2, I'll just type "genosha2" and not "act1\genosha\genosha2". Between each map, I'll type Y for Yes to add the next one.
       * After the last map, I'll type N for No, since he's not in any other maps.
     8. Lastly, I'll get an announcement that the `compileInfo.xml` file was created, and that I can press Enter to return to the main menu. 
  4. MrSinister has some old format files from the old compiler. The program will automatically detect these and help you resolve them.
   1. First, I'll be asked about the old compiler files: `compile.bat`, `compile.ini`, `PCUnmodified.cfg`, `specialCompile.bat`, `update.bat`, `updateMaps.cfg`, and the `0. Simple Compilers` folder. For each, I'll be asked to confirm if they can be removed. None of them are needed anymore, so I'll type Y for Yes on all of them.
   2. Next, I'll be asked about the old .fb.cfg files. 
     * The program now uses the Raven-Formats FB tools, which use .xml files to define the packages. The program will help you reconfigure them.
     * The program can detect between main NPC packages and special variant packages based on whether or not the character's internal name is in the package name.
     * If a main NPC package is detected, you'll simply be asked whether or not you want the package to be reconfigured. Since all of MrSinister's packages are still needed, I'll choose the option for this each time. The alternative is to ignore it, which is not recommended. 
     * If another NPC's packages are detected, you'll have the option to reconfigure and send to a new folder, delete, or skip. It's best to reconfigure and send, because the packages are still needed.
   3. Lastly, I'll be asked about renaming MrSinister's data entries. This is necessary so that the compiler will recognize the files. 
     * For npcstat entries, the compiler will detect if it belongs to this NPC or another special variant. If it belongs to a variant, you'll have the option to send it to another NPC's folder. Otherwise, you'll just get the option to rename it. 
5. Once the compiler operations are done, I can close `projectCompiler.exe`.
6. Next, I'll delete any animation files from `2. Default Assets - PSP\actors`, since we now know that the PSP can use the same animations as all other consoles.
7. After this, I'll move any files that are specific to MrSinisterFinal from the `MrSinister` folder to the `MrSinisterFinal` folder:
   * This includes his powerstyle, effects, loading screen, codex, and review_paths.
   * I don't need to copy his skin, conversation portrait, or 3D head, since those will be copied through the Update Files script. 

Once the files are all set up, they can be updated accordingly.
1. Start `projectCompiler.exe` and navigate to the "Update Files" menu option.
2. Press Enter on this menu option, and then the update process will begin. It will go through all files that are able to be updated. If any errors are detected, you'll be notified. Once all updating is complete, you'll be notified as well. 

</details>

## NPC with Standard and Special Variants
The Anubite has both standard variants (Anubite_a, Anubite_b, and Anubite_c) and a special variant (Anubite_Apoc). These steps will show how to convert them to work in the new format.

<details>
<summary>Expand to see steps</summary>

1. Because there is a special variant of the Anubite, I need to create a new folder for one of them. Since the folder is named "Anubite", I'll leave the standard variants there, and then I'll create a new folder for Anubite_Apoc:
   1. Start `projectCompiler.exe` and go to "Set up a New Asset Folder."
   2. Mister Sinister is an NPC, so pick the "NPC" option. 
   3. The program will state that you'll be walked through the folder setup process. Press Enter to continue.
   4. You'll be asked about the name of the folder. I'll call it "Anubite_Apoc."
   5. The program will announce that you'll now be walked through the compileInfo.xml creation process. Press Enter to acknowledge and continue.
     1. The first question is which consoles the character is on. Anubite_Apoc is on all of the game's consoles, so I'll pick them all by navigating with the arrow keys, pressing Space on each to highlight them, and then Enter after all 5 are highlighted.
     2. Next, I'll be asked if Anubite_Apoc has any standard variants. He doesn't, so I'll type N for No.
     3. Next, I'll be asked about various basic information about Anubite_Apoc.
       * His internal name is "Anubite_Apoc."
       * His skin number is 5102.
       * He does have a powerstyle, so I'll type Y for Yes, and then enter its name (ps_anubite)
       * He does not have a talents file, so I'll type N for No. 
       * He does have an effects folder, so I'll type Y for Yes, and then enter its name (anub)
       * He does have a sound file, so I'll type Y for Yes, and then enter its name (anub)
     4. I'll next be asked if Anubite_Apoc has any files that aren't modified and can be excluded from the PC build. 
       * I'll enter the full path to each file, including folders and extensions. Anubite_Apoc has several: his animation file (`actors\51_anubite.igb`), his powerstyle (`data\powerstyles\ps_anubite.xmlb`), and 2 effects files: `effects\char\anub\p1_power.xmlb` and `effects\char\anub\special_resurrect.xmlb`.
         * In the old compiler, it was possible to exclude an entire folder from the PC build. This is no longer possible because of how Python handles folders vs files, but luckily NPCs rarely have very many files. 
       * In between each file, I'll type Y for Yes to add the next one.
       * After entering the last file, I'll type N for No, since he has no other unmodified files.
     5. Next, I'll be asked if Anubite_Apoc shares any files with a special NPC variant. He does, but Anubite comes alphabetically before Anubite_Apoc. The compiler will run through the folders in alphabetical order, so it's better to have Anubite send files to Anubite_Apoc rather than the other way around. As such, I'll type N for No.
     6. Next, I'll be asked if Anubite_Apoc is in any maps.
       * He is in one map (egypt6), so I'll type Y for Yes.
       * For the map, I'll type just the map's name, and not any of the folders it's in. For instance, for egypt6, I'll just type "egypt6" and not "act5\egypt\egypt6". 
       * Since he's not in any other maps, I'll type N for No.
   6. After creating the compileInfo file, it will ask if I want to decompile the assets for the consoles. The assets already exists and are decompiled, so I'll type N for No for each. 
   7. I'll also type N for No when asked about creating blank data entries, since he already has these.
2. Next, I'll reconfigure the existing folder of Anubite to the new format.
   1. Start `projectCompiler.exe` and go to "Set up a compileInfo.xml file."
   2. Anubite is an NPC, so pick the "NPC" option.
   3. Navigate though the list to Anubite's name, and then pick him. The program will state that there isn't a compileInfo.xml file for Anubite, and that you will be walked through the creation process.
     1. The first question is which consoles the character is on. Anubite is on all of the game's consoles, so I'll pick them all by navigating with the arrow keys, pressing Space on each to highlight them, and then Enter after all 5 are highlighted.
     2. Next, I'll be asked if Anubite has any standard variants. He does, so I'll type Y for Yes.
     3. Next, I'll be asked about various basic information about Anubite.
       * Since there are standard variants, the internal name is the same for all of them except for the suffix. The shared portion of the internal name is "anubite", so I'll enter "anubite" for the internal name. 
       * The skin number of the first variant (anubite_a) is 5101.
       * He does have a powerstyle, so I'll type Y for Yes, and then enter its name (ps_anubite)
       * He does not have a talents file, so I'll type N for No. 
       * He does have an effects folder, so I'll type Y for Yes, and then enter its name (anub)
       * He does have a sound file, so I'll type Y for Yes, and then enter its name (anub)
     4. Next, I'll be asked for information about the variants.
       * Anubite does have an _a variant (anubite_a), so I'll type Y for Yes. I'll then enter its skin number, 5101.
       * Anubite does have an _b variant (anubite_b), so I'll type Y for Yes. I'll then enter its skin number, 5102.
       * Anubite does have an _c variant (anubite_c), so I'll type Y for Yes. I'll then enter its skin number, 5103.
       * Anubite does not have an _d variant, so I'll type N for No.
     5. I'll next be asked if Anubite has any files that aren't modified and can be excluded from the PC build. 
       * I'll enter the full path to each file, including folders and extensions. Anubite_Apoc has several: his animation file (`actors\51_anubite.igb`), his powerstyle (`data\powerstyles\ps_anubite.xmlb`), and 2 effects files: `effects\char\anub\p1_power.xmlb` and `effects\char\anub\special_resurrect.xmlb`.
         * In the old compiler, it was possible to exclude an entire folder from the PC build. This is no longer possible because of how Python handles folders vs files, but luckily NPCs rarely have very many files. 
       * In between each file, I'll type Y for Yes to add the next one.
       * After entering the last file, I'll type N for No, since he has no other unmodified files.
     6. I'll be asked if Anubite shares any files with a special variant. As mentioned earlier, of the two special variants, Anubite comes alphabetically before Anubite_Apoc, so the shared files should come from him.
       * He shares 7 files with "Anubite_Apoc": `actors\51_anubite.igb`, `actors\5102.igb`, `data\powerstyles\ps_anubite.xmlb`, `effects\char\anub\p1_power.xmlb`, `effects\char\anub\special_resurrect.xmlb`, `hud\hud_head_5102.igb`, and `ui\hud\characters\5102.igb`. 
       * I'll type Y for yes, and then enter "Anubite_Apoc" as the folder name. 
       * For each file, I'll enter the full in-game file path with the extension. For the skin, portrait, and 3D head, I'll be asked if the number is different. I'll type N for No. Between each file, I'll type Y for Yes to add another. 
       * After the last file, I'll type N for No, since there are no more files to add.
       * After that, I'll type N for No, since he doesn't share files with any other special variants. 
   7. Next, I'll be asked if Anubite is in any maps.
     * Variants of Anubite are found in 5 maps: egypt1 (_a), egypt2 (_b), egypt3 (_a), egypt4 (_b), bonus5 (_c). Since he is in maps, I'll type Y for Yes. 
     * For each map, I'll type just the map's name, and not any of the folders it's in. For instance, for egypt1, I'll just type "egypt1" and not "act5\egypt\egypt1". 
     * Each map allows you to pick which variant is in that map. I'll pick appropriately based on this.
     * Between each map, I'll type Y for Yes to add the next map.
     * After the final map, I'll type N for No, since he isn't in any more maps. 
     8. Lastly, I'll get an announcement that the `compileInfo.xml` file was created, and that I can press Enter to return to the main menu. 
  4. Anubite has some old format files from the old compiler. The program will automatically detect these and help you resolve them.
   1. First, I'll be asked about the old compiler files: `compile.bat`, `compile.ini`, `PCUnmodified.cfg`, `specialCompile.bat`, `update.bat`, `updateMaps.cfg`, and the `0. Simple Compilers` folder. For each, I'll be asked to confirm if they can be removed. None of them are needed anymore, so I'll type Y for Yes on all of them.
   2. Next, I'll be asked about the old .fb.cfg files. 
     * The program now uses the Raven-Formats FB tools, which use .xml files to define the packages. The program will help you reconfigure them.
     * The program can detect between main NPC packages and special variant packages based on whether or not the character's internal name is in the package name.
     * If a main NPC package is detected, you'll simply be asked whether or not you want the package to be reconfigured. Since all of Anubite's packages are still needed, I'll choose the option for this each time. The alternative is to ignore it, which is not recommended. 
     * If another NPC's packages are detected, you'll have the option to reconfigure and send to a new folder, delete, or skip. It's best to reconfigure and send, because the packages are still needed.
   3. Lastly, I'll be asked about renaming Anubite's data entries. This is necessary so that the compiler will recognize the files. 
     * For npcstat entries, the compiler will detect if it belongs to this NPC or another special variant. If it belongs to a variant, you'll have the option to send it to another NPC's folder. Otherwise, you'll just get the option to rename it. 
5. Once the compiler operations are done, I can close `projectCompiler.exe`.
6. Next, I'll delete any animation files from `2. Default Assets - PSP\actors`, since we now know that the PSP can use the same animations as all other consoles.

Once the files are all set up, they can be updated accordingly.
1. Start `projectCompiler.exe` and navigate to the "Update Files" menu option.
2. Press Enter on this menu option, and then the update process will begin. It will go through all files that are able to be updated. If any errors are detected, you'll be notified. Once all updating is complete, you'll be notified as well. 

</details>

# Modifying an NPC
## Modifying Files
This example will show how to modify an NPC that's already complete but needs something changed. The Anubite's files will be used for an example.

<details>
<summary>Expand to see steps</summary>

Info coming soon!

</details>