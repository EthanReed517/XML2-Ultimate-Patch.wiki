# Adding an Entry to the Items File
In this example, Dazzler will get a new `items.json` file added.

<details>
<summary>Expand to see steps</summary>

1. First, the new entry will get created in Dazzler's folder. It would go in `1. Playable Characters\Dazzler\1. Base Assets\1. Data Entries` and be called `items.json`. 
   - The file can be set up with whatever content is needed. The spacing should match at the beginning and end. An existing entry from another character if needed. It doesn't matter if the final bracket has a comma after or not.
2. After her entry is set up, run the "Update Files" option in the compiler. This will send her new entry to the appropriate folder.
3. Next, go to `3. General Data Files\items` and open `compileInfo.xml`. The file has comments in it, so that means that the order matters, and the entries should be updated manually. One of the comments starts the section of character entries, and Dazzler's should be added under it. Add a new line like so (see the last line):
   - Dazzler is not on any roster of the X2UP, so her line shows "False" for each console. This means that her entries will be included as bonus files within the release.
   - With the exception of the herostat, all entries use the character's internal name. 

```xml
<compile>
    <info folder="data" extension=".engb" root="inventory" destination="package" />
    <destinations>
        <destination type="Menu" folder="permanent" />
    </destinations>
    <mods>
        <mod name="X2UP" fileName="items">
            <!-- Informational Stuff -->
            <entry name="AffecterCostList.json" PC="True" GameCube="True" PS2="True" PSP="True" Xbox="True" />
            <entry name="Prefixes.json" PC="True" GameCube="True" PS2="True" PSP="True" Xbox="True" />
            <entry name="Suffixes.json" PC="True" GameCube="True" PS2="True" PSP="True" Xbox="True" />
            <entry name="ItemNames.json" PC="True" GameCube="True" PS2="True" PSP="True" Xbox="True" />
            <entry name="ClassNames.json" PC="True" GameCube="True" PS2="True" PSP="True" Xbox="True" />
            <!-- Generic Items -->
            <entry name="Common.json" PC="True" GameCube="True" PS2="True" PSP="True" Xbox="True" />
            <entry name="Belts.json" PC="True" GameCube="True" PS2="True" PSP="True" Xbox="True" />
            <entry name="Gloves.json" PC="True" GameCube="True" PS2="True" PSP="True" Xbox="True" />
            <entry name="Armor.json" PC="True" GameCube="True" PS2="True" PSP="True" Xbox="True" />
            <!-- Character Entries -->
            <entry name="Bishop.json" PC="True" GameCube="True" PS2="True" PSP="True" Xbox="True" />
            <entry name="Colossus.json" PC="True" GameCube="True" PS2="True" PSP="True" Xbox="True" />
            <entry name="Cyclops.json" PC="True" GameCube="True" PS2="True" PSP="True" Xbox="True" />
            <entry name="Dazzler_Hero.json" PC="False" GameCube="False" PS2="False" PSP="False" Xbox="False" />
...
```


</details>

