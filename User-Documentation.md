# Commando User Documentation

## Usage

```json
{ "keys": ["ctrl+shift+d"], "command": "commando", "args": {
  "commands": [
    ["commando_exec", {"cmd": ["git", "diff", "$file"]}],
    ["commando_new_file", {"syntax": "Diff", "scratch": true, "readonly": true, "name": "Git Diff"}]
  ]
}}
```

The `commands` parameter is a list of commando commands.  Each commando command is either a string (for a command that doesn't require any parameters), or a list with two elements [_command_, _args_] where _args_ is a dict.

## Core Concepts

**Commando Run** - The execution of a list of commando commands. Usually these are executed in order, beginning to end, and the output from each command is used as the input of the next.

However, a command can potentially change the execution by injecting more commands to execute (see `commando_input_panel`) or stopping the execution completely (when Cancel is selected in `commando_ok_cancel_dialog`). The goal is to make each command behave the way you would expect it to.

**Commando Cmd** (a.k.a. commando command) - A single command that can be used within a *Commando Run*.

## Commands

### commando_exec

Executes a shell command in a new thread.

#### Input

Used as stdin for the executing command.

#### Output

The stdout of the executed command.

#### Args

cmd - The command to be executed, sent as a list (i.e. ["ls", "-l", "/path/to/somewhere"]).

working_dir - The directory to execute the command from. Default: he path to the current open file (or the path to the first folder in the project).

env - A dict containing environment variables to be set for the command. Default: None

encoding - The expected encoding of the output of the command. Default: "utf-8".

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

name - The name of the buffer. Will be used as the title of the tab, and the default name if the buffer is saved to a file.

scratch - The scratch flag for the buffer. Scratch buffers are never marked as dirty. Usually used for display-only buffers that aren't meant to be saved  Default: false

readonly - The read-only flag for the buffer. Read-only buffers can't be edited.  Default: false

syntax - The syntax file to use for new buffer. If the value is just a name (not a path) it assumes the full path Packages/_syntax_/_syntax_.tmLanguage. Default: None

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

_Opens the first file in my home directory.  (Note: This doesn't quite work yet due to a bug in v0.2.0, but it will!)_

### commando_show_panel

#### Input
#### Output
#### Args
#### Example

### commando_quick_panel

#### Input
#### Output
#### Args
#### Example

### commando_input_panel

#### Input
#### Output
#### Args
#### Example

### commando_ok_cancel_dialog

#### Input
#### Output
#### Args
#### Example

### commando_switch

#### Input
#### Output
#### Args
#### Example
