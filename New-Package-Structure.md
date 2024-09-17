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