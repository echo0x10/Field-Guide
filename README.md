This is a fork of the Minecraft mod [Field Guide](https://modrinth.com/mod/field-guide)
which adds a category with all generated structures (including from all installed mods) and an option to switch entry browser layout from grid into a list.

It does not implement structure detection, so it's not useful by itself (all entries remain locked),
but it works with [a fork of Structure Credits](https://github.com/echo0x10/StructureCredits) which adds support for this mod,
automatically unlocking entries as structures are entered.

The list layout (displaying entry names) has been added because structure entries are provided without any visual identification (only a generic icon).
You may however use the [Exposure](https://modrinth.com/mod/exposure) mod (with which Field Guide integrates) to manually add images of structures.

Note that structure entry names are derived from their internal identifiers, e.g. `minecraft:village_plains` → "Village Plains",
so they may sometimes look strange.
(You can edit them in the entry description screen, though.)
