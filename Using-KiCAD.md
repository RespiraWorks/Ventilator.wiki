# Recommended keyboard shortcuts
Configure your own if there's a set of shortcuts you're already familiar with and prefer, but these have worked very well for me.
## Installation
1. Download the *.hotkeys files from [the KiCAD Library repo](https://github.com/RespiraWorks/KiCad-Library).
2. Open the KiCAD schematic editor, go to Preferences&rarr;Preferences, choose Hotkeys on the left, press the Import button, and choose the eeschema.hotkeys file.  Press OK.
3. Open the KiCAD layout editor, go to Preferences&rarr;Preferences, choose Hotkeys on the left, press the Import button, and choose the pcbnew.hotkeys file.  Press OK.
## Use
You can see the full list from the Hotkeys section in Preferences, but these are the most important keys to know.  
**Both schematic and layout:**  
'W' starts a wire or trace  
'X' moves an object (breaking any connections it may have), while 'G' drags an object or trace instead (attempting to keep its connections intact)  
'C' shows properties of an object  
'R' rotates, 'F' flips  
'D' deletes  
'Q' duplicates  
'Shift-G' shows a prompt for moving an object by an exact amount  
'Ctrl-F' shows a search  
'T' places text  
**Schematic only:**  
'A' adds a part from the library - you can then immediately start typing to search  
**Layout only:**  
'A' summons a part by reference  
'V' places a via  
'S' and 'Shift-S' increment or decrement the trace size  
'Space' changes trace orientation  

# Recommended plugins
* [KiBOM](https://github.com/SchrodingersGat/KiBoM): Generates much better BOMs than the export scripts that come with KiCAD; place [bom.ini](https://github.com/RespiraWorks/KiCad-Library/blob/main/bom.ini) in your project directory for a proven-good configuration which handles a lot of the subtleties correctly.
* [KiCAD action plugins](https://github.com/MitjaNemec/Kicad_action_plugins): All plugins here are useful, but replicate_layout is the essential one for copying a layout between multiple identical copies of a schematic section.
* [Interactive HTML BOM](https://github.com/MitjaNemec/InteractiveHtmlBom): Generates a local HTML file which highlights part locations; very useful for debugging and/or soldering.

# Directory setup
The library paths on the KiCAD project are currently set up so that they will work correctly when the "Ventilator" repository is checked out in the same directory as the "KiCAD-Library" repository.  For example, my (Don's) GitHub folder contains "KiCAD-Library", "Ventilator", etc.

# Schematic conventions
Manufacturer information is kept in the custom "Manufacturer" and "Part Number" fields: these will be exported to the BOM with the 'bom.ini' KiBOM settings in the repository.  You can add these fields to a part in the schematic editor from the part properties dialog ('C' key), or you can assign these in bulk in Tools->Edit Symbol Fields...
Schematic symbols in the library with unambiguous part numbers (an IC with one package option, for example, rather than a generic BJT or resistor) should have these fields created and filled in the library symbol itself.
