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

The `commands` parameter is a list of commando commands.  Each commando command is either a string (for a command that doesn't require any parameters), or a list with two elements [<command>, <args>] where <args> is a dict.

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

working_dir (optional) - The directory to execute the command from. By default it is the path to the current open file (or the path to the first folder in the project).

env (optional) - A dict containing environment variables to be set for the command.

encoding (optional) - The expected encoding of the output of the command. Default is "utf-8".

#### Example

```json
["commando_exec", {"cmd": ["ls", "-l"], "working_dir": "/path/to/somewhere"}]
```

_Outputs a detailed list of files in /path/to/somewhere_

### commando_new_file

### commando_open_file

### commando_show_panel

### commando_quick_panel
### commando_input_panel
### commando_ok_cancel_dialog
### commando_switch
