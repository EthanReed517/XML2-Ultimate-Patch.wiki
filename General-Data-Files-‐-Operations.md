This page covers all operations related to general data files in the XML2 Ultimate Patch.
* If setting up a completely new data file, follow "Setting Up Folders" and "Setting Up a `compileInfo.xml` File"
* If updating an existing data file, follow "Modifying General Data Files" and "Setting Up a `compileInfo.xml` File"
* After modifying any data file, follow "Updating General Data File Files"

# Setting Up Folders
The compiler has built-in functionality to set up a general data file folder for you. This is only needed when first setting up a new general data file. If a general data file already has a folder, this step can be skipped. Here's how to do it:

<details>
<summary>Expand to see steps</summary>

1. To begin, double click on `projectCompiler.exe`.
2. Using the arrow keys, navigate to the option that says "Set Up a New Asset Folder" and press Enter.
3. Using the arrow keys, navigate to the option for "General Data File" and press Enter.
4. Press Enter to advance to the setup process.
5. Enter the name of the folder. The name should be the same as the name of the data file.

After completing this step, you will be walked through the process for setting up a `compileInfo.xml` file, which will be explained below. Unlike other folder setup operations, I didn't include an option to decompile an existing file, so that has to be done separately.

</details>

# Setting Up a `compileInfo.xml` File
The `compileInfo.xml` file is an important file for the compiler process, as it tells the compiler lots of important information about the data file. Here's how to set one up (which includes creating a new one and updating an existing one):

<details>
<summary>Expand to see steps</summary>

There are several ways to get to this process:
* Setting up a new `compileInfo.xml` file:
   * Through menu options:
     1. To begin, double click on `projectCompiler.exe`.
     2. Using the arrow keys, navigate to the option that says "Set Up a compileInfo.xml file" and press Enter.
     3. Using the arrow keys, navigate to the option for "General Data File" and press Enter.
     4. Using the arrow keys, navigate through the list of general data files to one who doesn't have a `compileInfo.xml` file yet and press Enter.
   * After setting up a new general data file folder:
     1. Follow the steps in the above section titled "Setting Up Folders" to get to this point.
* Updating an existing `compileInfo.xml` file:
   * Through menu options:
     1. To begin, double click on `projectCompiler.exe`.
     2. Using the arrow keys, navigate to the option that says "Set Up a compileInfo.xml file" and press Enter.
     3. Using the arrow keys, navigate to the option for "General Data File" and press Enter.
     4. Using the arrow keys, navigate through the list of general data files to one who already has a `compileInfo.xml` file yet and press Enter.
   * If errors are detected during validation. This is checked during the file update process, which is also called during the compilation process.

When creating a new `compileInfo.xml` file, you'll be walked through all available settings. When updating an existing `compileInfo.xml` file, you'll be given the option to pick which settings you want to change only when choosing the option through the main menu. Both methods of updating a `compileInfo.xml` file will force you to re-enter settings that are incorrect.

Each option will tell you what to enter, and it will also validate your answer to ensure that it's formatted correctly. Here's a more in-depth explanation for each question:

1. You'll first be asked about some basic information about the file:
   1. The first question asks in what folder the file is found in the game. This is the game folder that the file is in, regardless of what package it's in. For example, the herostat is found in the `data` folder, so for that, I would enter "data". Sub-folders can be used, but the first folder needs to be one of the main game folders.
   2. Next, you'll be asked about the extension of the file. Pick the appropriate one from the list. Navigate with the arrow keys and pick an option with Enter.
   3. After this, you'll be asked about the root of the file. The root is the first bit of text within the data file. In .json files, it's within quotes on the second line. For example, it's "characters" in the herostat and "zoneinfo" in the zoneinfo file.
   4. Finally, you'll be asked where the file is found. The file can either be loose in assetsfb or found in one or more packages. Choose the appropriate option for the file.
     - Loose files will get compiled individually during the compilation process.
     - Data files found in packages will be sent to those packages and only compiled with them.
2. If the file is found in one or more packages, you'll have the option to pick the destinations next.
   - For each destination, you'll be asked first for the asset type that the destination is. Pick the appropriate option for the list. For example, for the permanent package, pick "Menu"
   - You'll then be asked for the folder of that package. Enter just the folder within the asset-specific folder. For example, for the permanent package, just enter "permanent", which is the name of the folder within the `4. Menus` folder. 
3. The next question asks which mod(s) the file is part of. Pick one or more mods. Use the arrow keys to navigate, Space to pick an option, i to invert the selection, and Enter to accept.
4. After this, you'll be asked if the file is made up of entries. Type Y for Yes or N for No as applicable.
5. Next, you'll be asked about the file name for each mod. Enter the appropriate file name without the extension or any folders.
   - If the file is made up of entries, each mod will give you the option to pick which entries are included. The list is generated from the existing files in the entries folder.
     - First, you'll be asked to pick which entries are used in the mod. Pick any entries that are used with any console, as well as any bonus entries that will be included in the mod.
     - After that, the list you picked previously will be presented for each console, and you can pick which of the entries are used within the file for that console.
     - Both lists can be navigated with the arrow keys. Space can be used to select entries, and i can be used to invert the selection. Press Enter to accept the selection.
     - Any entries that are part of a mod but not part of a console-specific file will be included as loose entries in the release.

</details>

# Modifying General Data Files
Modifying general data files refers to adding, replacing, or removing a general data file's files. This is something that can be done at any point in the development process, from initial folder creation all the way up to release.

<details>
<summary>Expand to see steps</summary>

* When adding files, be sure to add them to the appropriate place per the [General Data Files - Folder Structure](https://github.com/EthanReed517/XML2-Ultimate-Patch/wiki/General-Data-Files-%E2%80%90-Folder-Structure) page. 
* Data files should always stay decompiled rather than compiled.
* If new entries are added for a file (whether manually or through the Update Files option), it's not necessary to manually incorporate them into the file. However, the `compileInfo.xml` file should be updated to reflect this change, and then the file will be updated when the Update Files option is used (see below).
   * For some files, the order of the entries matters. Even though the compiler can set up the list of entries, it doesn't control their order. To avoid disruption to the order, it's best to modify the `compileInfo.xml` file manually to add or change entries. Look out for any `compileInfo.xml` files that have comments, as those will indicate that the order of the entries matters.

```xml
<!-- xml comments look like this -->
```

* After making changes to files, it's a good idea to update the general data file's files. See "Updating General Data File Files," below, for more information.

</details>

# Updating General Data File Files
Updating general data file files refers specifically to sending the files out to their appropriate destinations, as well as combining the entries into the result file (if applicable). It's also used to check the validity of the files. Here's how to do it:

<details>
<summary>Expand to see steps</summary>

1. Start projectCompiler.exe and navigate to the "Update Files" menu option.
2. Press Enter on this menu option, and then the update process will begin. It will go through all files that are able to be updated. 
   * If any errors are detected, you'll be notified, and you'll have the ability to address them.

</details>