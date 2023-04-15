# Introduction
[ScriptableChip](https://github.com/NicholasScott1337/LogicWorld-Mods/tree/master/ScriptableChip) is a mod built on top of [AbstractChipz](https://github.com/NicholasScott1337/LogicWorld-Mods/tree/master/AbstractChipz) and adds a resizable chip that can execute [LogicScript](https://github.com/pipe01/LogicScript/wiki/Syntax-reference), Logic World's built in interpreted language.

## Installation
⚠️ This mod depends on [AbstractChipz](https://github.com/NicholasScott1337/LogicWorld-Mods/tree/master/AbstractChipz). It must be installed for this mod to function! ⚠️

1. Drop the 'AbstractChipz' and 'ScriptableChip' mod folders into your `LogicWorld/GameData/` directory
2. Profit..

## Quick Start Guide
Ensure proper [Installation](#Installation) before proceeding.

### How Do I...
This section will cover basic starter questions that can get you from nothing to a working chip.
***
_**Write LogicScript??**_

[LogicScript](https://github.com/pipe01/LogicScript/wiki/Syntax-reference) is a scripting language designed to handle binary information. The provided link is a syntax reference, however behind it may be, that provides in-depth understanding of the language. Note: [Tasks](https://github.com/pipe01/LogicScript/wiki/Syntax-reference#Tasks), `@update`/`@print`, do not work as of 04/15/2023. For updating scripts see [AUTOUPDATE Tag](#LogicScript-Tags)

***
_**Run My Script??**_  -  Note: For more detailed information, see the [Commands](#Commands) section.

ScriptableChip provides several methods for getting your scripts into the in-game Chipz. The easiest by far is to place a new chip in the world, copy your LogicScript code to your clipboard, select your chip by pressing your Multiselector Button(Defualts to Z) and then execute the command `sCHZ.UpdateScript`. You should see a feedback message informing you the script from your clipboard was uploaded to the chip. To validate the script on any chip you can select the chip and type `sCHZ.GetScript` to print the current script to the console.

***
_**Understand Linked Label/Files??**_

When using the commmand `sCHZ.UpdateScript`, or it's alias `sCHZ.US`, the source of the script that will be inserted into the selected Chip(s) is determined in the following order:
1. Does the Chip have a Linked File via the `sCHZ.LinkFile` command? If so:
> &nbsp;&nbsp;&nbsp;&nbsp;Does the file exist, relative to your /GameData/ folder?

> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;If not this Chip is skipped and isn't updated. This is so you don't overwrite someone else's work in multiplayer!
> 
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;If so, the contents of the file are sent to the server for script validation and potential setting of new script.
2. Does the Chip have a Linked Label via the `sCHZ.LinkLabel` command? If so:

> &nbsp;&nbsp;&nbsp;&nbsp;Send the text contents of the Label object to the server for script validation and potential setting of new script.
3. Fallback and send the script from your clipboard to the server for validation.

Linking a label or file is a convenience feature that prevents you from having to type filenames or select labels everytime.

### LogicScript Tags

When loading LogicScript code, the scriptable chips' parsing will check for tags in any commented out lines. These tags should be formatted as such: `// [<TAG NAME>] <DATA>`

* `// [NAME] <string anyText>` 

&nbsp;&nbsp;&nbsp;&nbsp;Will set the ScriptableChip's visual display title to the text after the tag.
* `// [AUTOUPDATE] (int Frequency)`

&nbsp;&nbsp;&nbsp;&nbsp;Will run the script every frame, unless **optional** Frequency is specified, then it will run the script every \<Frequency\> frames.

### Commands
1. `sCHZ.GetData`  
   *Prints the data from the selected chip(s)*
2. `sCHZ.GetScript`  
   *Prints the script(s) from the selected chip(s)*
3. `sCHZ.LinkFile <FolderAndOrFileName>`  
   *Links the selected chip(s) with the specified file, relative to the /GameData/ folder*
4. `sCHZ.LinkLabel`  
   *Links the first selected chip with the first selected label*
5. `sCHZ.ClearLinked` | `sCHZ.Clear`  
   *Clears the linked label(s)/file(s) from the selected chip(s)*
6. `sCHZ.UpdateScript` | `sCHZ.US`  
   *Updates the selected chip(s) scripts' from the linked file, then label, then contents of the clipboard. Whichever succeeds first.*
