# Commando User Documentation

## Usage

*Packages/User/My Commands.sublime-commands*

```json
{ "caption": "Diff File", "command": "commando", "args": {
  "commands": [
    ["commando_exec", {"cmd": ["git", "diff", "$file"]}],
    ["commando_new_file", {"syntax": "Diff", "scratch": true, "readonly": true, "name": "Git Diff"}]
  ]
}}
```

or

*Packages/User/Default (`<Your OS>`).sublime-keymap*

```json
{ "keys": ["ctrl+shift+d"], "command": "commando", "args": {
  "commands": [
    ["commando_exec", {"cmd": ["git", "diff", "$file"]}],
    ["commando_new_file", {"syntax": "Diff", "scratch": true, "readonly": true, "name": "Git Diff"}]
  ]
}}
```

The `commands` arg is a list of commando commands.  Each commando command is either a string (for a command that doesn't require any args), or a list with two elements [_command_, _args_] where _args_ is a dict.

## Core Concepts

**Commando Run** - The execution of a list of commando commands. Usually these are executed in order, beginning to end, and the output from each command is used as the input of the next.

However, a command can potentially change the execution by injecting more commands to execute (see `commando_input_panel`) or stopping the execution completely (when Cancel is selected in `commando_ok_cancel_dialog`). The goal is to make each command behave the way you would expect it to.

**Commando Command** (a.k.a. commando "cmd") - A single command that can be used within a *Commando Run*.

## Commands

Notes:

**`input` Arg** - Every commando command accepts a special arg called `input`.  If provided, that value is used as the input to the command in place of the standard input (e.g. the output of the previous command.)

**Variable Substitutions** - Some variable substitutions are supported within string command arguments (and within the "cmd" list in `command_exec`).  These are:

* $file - Replaced with the full path filename of the file in the current buffer.
* $input - The input of the command (usually the output of the previous command.
* More to come ...

### commando_exec

Executes a shell command in a new thread.

#### Input

Used as stdin for the executing command.

#### Output

The stdout of the executed command.

#### Args

`cmd` - The command to be executed, sent as a list (i.e. ["ls", "-l", "/path/to/somewhere"]).

`working_dir` - The directory to execute the command from. Default: he path to the current open file (or the path to the first folder in the project).

`env` - A dict containing environment variables to be set for the command. Default: None

`encoding` - The expected encoding of the output of the command. Default: "utf-8".

#### Example

```json
["commando_exec", {"cmd": ["ls", "-l"], "working_dir": "/path/to/somewhere"}]
```

_Outputs a detailed list of files in /path/to/somewhere_

### commando_new_file

Creates a new buffer.

#### Input

Used as the contents of the new buffer.

#### Output

The contents of the buffer (after it is closed).

#### Args

`name` - The name of the buffer. Will be used as the title of the tab, and the default name if the buffer is saved to a file.

`scratch` - The scratch flag for the buffer. Scratch buffers are never marked as dirty. Usually used for display-only buffers that aren't meant to be saved  Default: false

`readonly` - The read-only flag for the buffer. Read-only buffers can't be edited.  Default: false

`syntax` - The syntax file to use for new buffer. If the value is just a name (not a path) it assumes the full path Packages/_syntax_/_syntax_.tmLanguage. Default: None

#### Example

```json
["commando_new_file", {"syntax": "Diff", "scratch": true, "readonly": true, "name": "Git Diff"}]
```

_Creates a new read-only scratch buffer named Git Diff using the syntax file Packages/Diff/Diff.tmLanguage_

### commando_open_file

Opens a file into a new buffer.

#### Input

The filename.

#### Output

The contents of the file after it is closed.

#### Args

None.

#### Example

```json
["commando_exec", {"cmd": ["find", "/Users/eric", "-depth", "1", "-type", "f"]}],
["commando_exec", {"cmd": ["head", "-1"]}],
"commando_open_file"
```

_Opens the first file in my home directory._

### commando_show_panel

Opens a panel.

#### Input

Used as the contents of the panel.

#### Output

None (TODO: Should be the contents of the buffer. Will be fixed.)

#### Args

None

#### Example

```json
["commando_exec", {"cmd": ["cat", "$file"]}],
"commando_show_panel"
```

_Opens a panel containing the contents of the current file._

### commando_quick_panel

Opens a drop-down box (called a quick panel in Sublime) containing the items provided in the input.

#### Input

The list of items to show in the drop down.

#### Output

The value selected from the drop-down.

#### Args

`on_done` - A list of commands (a.k.a. **Commando Run**) to execute after an item is selected in the drop-down, but before any remaining commands.

#### Example

```json
["commando_exec", {"cmd": ["find", "/Users/eric", "-depth", "1", "-type", "f"]}],
"commando_split",
["commando_quick_panel", {"on_done": ["commando_open_file"]}]
```

_or_

```json
["commando_exec", {"cmd": ["find", "/Users/eric", "-depth", "1", "-type", "f"]}],
"commando_split",
"commando_quick_panel",
"commando_open_file"
```

_List the files in my home directory in a quick panel, and then opens the selected file._

### commando_input_panel

Prompts for input.

#### Input

Unused

#### Output

The value entered.

#### Args

`caption` - The prompt. Required.

`initial_text` - The value to pre-fill the input box with. Default: None

`on_done` - A list of commands (a.k.a. **Commando Run**) to execute after a value is entered, but before any remaining commands.

`on_change` - A **Commando Run** to execute every time a value is changed. The input will be the new value.

`on_cancel` - A **Commando Run** to execute if the prompt is dismissed (i.e. the user hits escape). Note: This will cancel execution of any remaining commands.

#### Example

```json
["commando_input_panel", {"caption": "Filename: ", "initial_text": "/Users/eric/.gitconfig",
"on_done": ["commando_open_file"],
"on_cancel": [["commando_show_panel", {"input": "CANCELED!"}]]}]
```

_Open the file entered in the input panel (defaults to my .gitconfig). If the input is canceled then a panel is opened with the message "CANCELED!"_

### commando_ok_cancel_dialog

Prompts the user to confirm the execution of the remaining commands.

#### Input

Passed through to the output.

#### Output

The input.

#### Args

msg - The message to display to the user.  Default: "Are you sure?"

#### Example

```json
["commando_ok_cancel_dialog", {"msg": "Are you sure you wish to delete this file?"}],
["commando_exec", {"cmd": ["rm", "$file"]}]
```

_Asks the user if they wish to delete the current file. If "Cancel" is clicked, execution stops. If "OK" is clicked, the current file is deleted._

### commando_switch

Allows conditional execution based on the input.

#### Input

Used to determine which commands to execute.

#### Output

None

#### Args

`(any input value)` - A list of commands to execute if the input matches the argument name.

`default` - A list of commands to execute if the input does not match any argument. Default: None

#### Example

```json
["commando_exec", {"cmd": ["whoami"]}],
["commando_switch", {
  "eric": [["commando_show_panel", {"input": "Hello sir!"}]],
  "default": [["commando_show_panel", {"input": "You're not eric ..."}]]
}]
```

_If the current user is 'eric' then open a panel saying "Hello sir!", otherwise open a panel saying "You're not eric ..."_

### commando_split

Splits the input.

#### Input

The string to be split.

#### Output

The results of the split.

#### Args

sep - The character to use as the separator. Default: \n

limit - The max number of splits to perform. Default: -1

#### Example

```json
["commando_exec", {"cmd": ["ls", "-l", "/Users/eric/"]}],
"commando_split",
"commando_quick_panel"
```