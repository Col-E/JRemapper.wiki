## Features

* Easily rename classes, fields, and methods by clicking on them
    * The selected item will display as editable text-fields above the code-area
* Syntax highlighted source code _(Decompiled with [CFR](http://www.benf.org/other/cfr/))_ powered by [RichTextFX](https://github.com/FXMisc/RichTextFX)
* Easy to browse source 
    * When an item is selected _(indicated by the text-fields above the code-area)_ you can press `N` to _navigate_ to the declared item.
        * Immediately jump to methods and fields, even in other classes
        * Press `Backspace` to return to where you came from
* Simple, clean UI 
    * A comfortable dark theme to keep those eyes from going blind at 2AM
    * Looking for something? `Control + F` in the code-area to look for some text
* Simple undo/redo functionality with `Control + Z` / `Control + Y`

## How to use

First off, the UI is almost entierly keybind-driven, so learning the following binds will be important:

* Global keybinds
    * `Control + N` Open a jar file
    * `Control + O` Open mappings file
    * `Control + E` Export jar file _(mappings are applied to output)_ 
    * `Control + S` Save mappings to file _(Json)_
    * `Control + Z` Undo mapping change
    * `Control + Y` Redo mapping change
* Editor pane keybinds
    * `N` Navigate to selected item
    * `Backspace` Go to last item	
    
#### Loading a file

1. Run the jar _(JRemapper-2.x.x)_
2. Drop your jar file into the left-panel, or use the _Open file_ keybind _(`Control + N`)_
3. Select a class file from the tree menu on the left to begin editing

#### Renaming a class

1. In the code-area, select the class name. A text-field should appear above the code-area.
2. Type the new name in the text-field
3. Press `Return` or `Enter`

#### Renaming a field or method

1. In the code-area, select the member name. Multiple text fields should appear above the code-area.
    * The first field shows the class that holds the member declaration. 
    * The second field shows the member's name
    * The third field shows the member's type _(Not editable, shown for verification purposes)_
2. Type the new name in the member-name field _(2nd)_
    * You can also edit the member's owner _(1st field)_ this way
3. Press `Return` or `Enter`

#### Saving your progress

1. Create some mappings by renaming classes and members
    * Option 1-Mappings: Use the save-mappings keybind _(`Control + S`)_
    * Option-2-Jar: Use the save-jar keybind _(`Control + E`)_
3. Select a file-name to save to in the file-selection prompt.
4. Hit _OK_