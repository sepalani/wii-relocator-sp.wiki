# Introduction #

The imports can be extracted only through a memory dump. Why? Because they
aren't in the RSO file itself, they're dynamically imported. When you launch
the game and a RSO file is used, it will make links with the imports. The
program has bunch of tools which can find the relocated address and resolve
it, to find where in the memory the import is. The methods presented will
work for imports, exports, externals and internals relocation entries even if
it will be really useful only for imports and at least for externals
relocation entry. The rest can be extracted directly from the file.


# Details #

## Load Memory Dump ##

  1. Launch **Wii Relocator SP**
  1. Go to **File > Open as...**
  1. Enter **RSO offset**
  1. Enter **address rectification**
    * For a **MEM1 Dump** (_-0x80\_00\_00\_00_)
    * For a **MEM2 Dump** (_-0x90\_00\_00\_00_)
    * For a **RSO file** from the **ISO** (_0x00_)
  1. Browse to your **Memory Dump** file
  1. If it was done correctly you should see the **RSO file tree**


## Get Relocated Address ##

Optional if you know the **r\_offset** and the **relocated address**. This
method needs the **RSO file** to **be loaded** !

  1. Then go to **Tools > Resolve address...**
  1. Fill the **r\_offset** text field, with :
    * The one from any of the **relocation entry** (cf. _Tree View > Imports_)
    * Or the one from the **externals relocation** matching this import
(cf. _Relocation Tables > Externals_)
    * **NB:** They should all give the same resolved address, if not it could
be an issue of my program.
  1. Choose the address rectification ("_From: (...)_")
    * For a **MEM1 Dump** (**automatic**, _-0x80\_00\_00\_00_)
    * For a **MEM2 Dump** (**automatic**, _-0x90\_00\_00\_00_)
    * For a **RSO file** from the **ISO** (**automatic/default**, _0x00_)
    * **Custom** for an uncommon address (**manual**, _user choice_)
  1. Press the "**Get relocated address**" button
  1. Usually it will fill the **relocated address** text field automatically.


## Resolve Relocated Address ##

This part can work even if the file isn't loaded. It only needs the
**r\_offset** and **relocated address** text fields to be filled correctly.
  1. Fill the **relocated address** text field (_if it wasn't done_)
  1. Choose the **relocation type** (cf. _where you found the **r\_offset**_)
  1. Press the "**Resolve**" button
  1. It should give you the **resolved address**


## Extract Imports ##

If the previous part was done correctly (i.e. shows a **resolved address**)
you can choose the extraction format, **binary** (_for Assembly code_) or
**object** (_for an object_). I assume there are others format but I didn't
figure out those yet. Of course you should use **binary**, if you want to
extract **imports**, **exports**, **assembly entries**.
  1. Finally, press the "**Extract**" button
  1. And browse to your output file
