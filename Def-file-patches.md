If you wish to alter a definition in an existing def file (e.g. removing a definition) you can do so using def file patches.

Files named `[def file name].def.patch` will be loaded and applied as patches to loaded def files of the same name `[def file name].def`.

Def file patches consist of alternating lines of text, one line containing a regex expression (.NET version, useful [tool here](http://www.regexstorm.net/tester)) of the pattern to search for, and a second line containing the text to replace matches with.

As an example, if you place the following text in a file named `fcs_layout.def.patch` located in the root of your mods folder in `[kenshi install dir]/mods/[your mod]` the "Dialogue" category under "Dialogue Package" will be renamed "Dialogue but cooler".
```
\tDialogue: .*
	Dialogue but cooler:            DIALOGUE
```