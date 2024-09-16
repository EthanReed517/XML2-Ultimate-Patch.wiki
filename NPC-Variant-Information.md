To make the compiler code as simple as possible, I decided to streamline how NPCs are handled to ensure that there are no gaps. The organization of NPCs has changed as a result. 
- Any character that shares no files with another NPC is kept in their own folder. They don't have variants.
- If a character shares files with other characters, they have variants, but only certain variants can be stored together.
   - If multiple NPCs have the same base internal name but with an `_a`, `_b`, `_c`, or `_d` suffix, then they have standard variants.
   - If multiple NPCs have different internal names, then they have special variants.

Some examples:
- Forge is a character with no variants. He's just one NPC, `Forge`. He only has one folder. 
- The Claw Beast is a character with standard variants. There are 4 variants: `ClawBeast_a`, `ClawBeast_b`, `ClawBeast_c`, and `ClawBeast_d`. There is only one folder for the Claw Beast.
- Apocalypse is a character with special variants. There are 3 variants: `Apocalypse`, `ApocalypseDumb`, and `ApocDummy`. Since these are special variants, there's one folder for each one.
- The Anubite is a character with both standard and special variants. There are 3 standard variants (`Anubite_a`, `Anubite_b`, `Anubite_c`), and one special variant (`Anubite_Apoc`). The 3 standard variants are in one folder together, and the special variant is in its own folder. 

Basically, the reason that I did this was to make it as easy as possible to set up the compileInfo file and the package names, and to have an expected number of NPCs in one folder. Of the 150+ unique NPCs, only about a dozen were special variants, so this was the easiest way to accommodate them. Special variants can still be set up to share files across their folders. 