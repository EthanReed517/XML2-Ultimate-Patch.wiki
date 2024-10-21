General Data Files can be found in the `3. General Data Files` folder. Each general data file will have their own folder there, named after themselves. These folders are created using the built-in folder creation tool of `projectCompiler.exe`. 

# Folder Structure
This is what the structure should be within each general data file folder:

<details>
<summary>Expand to see summary</summary>

* `1. Base Assets`: within the applicable sub-folder, the common version of the data file. If the file is made up of entries, there won't be a data file here, and the files will be in the console-specific files instead.
   * `1. Data Entries`: If applicable, any entries used to make the file. They are usually sent out from other asset folders.
* `2. Default Assets - GameCube`: within the applicable sub-folder, the GameCube version of the data file. If the file is made up of entries, this will be automatically generated when the "Update Files" option is run. Otherwise, this is added manually.
* `2. Default Assets - PC`: within the applicable sub-folder, the PC version of the data file. If the file is made up of entries, this will be automatically generated when the "Update Files" option is run. Otherwise, this is added manually.
* `2. Default Assets - PS2`: within the applicable sub-folder, the PS2 version of the data file. If the file is made up of entries, this will be automatically generated when the "Update Files" option is run. Otherwise, this is added manually.
* `2. Default Assets - PSP`: within the applicable sub-folder, the PSP version of the data file. If the file is made up of entries, this will be automatically generated when the "Update Files" option is run. Otherwise, this is added manually.
* `2. Default Assets - Xbox`: within the applicable sub-folder, the Xbox version of the data file. If the file is made up of entries, this will be automatically generated when the "Update Files" option is run. Otherwise, this is added manually.
* `compileInfo.xml`: the informational file for the compiler. This is created and updated using `projectCompiler.exe`.

</details>