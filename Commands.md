# Commands

## Summary

| Command | Action |
|---|---|
| [`maps new <name> <lang> [type]`](#maps-new) | Make a project from a template. |
| [`maps import <path> <lang>`](#maps-import) | Move a project folder into the head folder. |
| [`maps list`](#maps-list) | Show all projects, grouped by language. |
| [`maps templates`](#maps-templates) | Show the installed templates. |
| [`maps root`](#maps-root) | Show the head folder. |
| [`maps root <path>`](#maps-root) | Change the head folder. |
| [`maps root reset`](#maps-root) | Set the head folder back to the default. |
| [`maps info`](#maps-info) | Show where MAPS keeps its files. |
| [`maps help`](#maps-help) | Show the help text. `-h`, `--help` and `?` do the same. |

## maps new

Make a project from a template.

```
maps new <name> <lang> [type]
```

| Argument | Meaning |
|---|---|
| `<name>` | The project name. |
| `<lang>` | A language or an alias, for example `cpp`, `py`, `js`, `web`. |
| `[type]` | The template type. The default is `default`. |

**What the command does**

1. It checks the name, the language and the type.
2. It turns the alias into the language folder, for example `cpp` into `C++`.
3. It refuses an existing project.
4. It copies the template into `<head folder>\<LANG>\<name>`.
5. It replaces `{{name}}` with the project name.
6. It writes the marker file `.maps`.

**Output**

```
> maps new calc cpp
Created C:\Users\you\MAPS\C++\calc
```

**Messages**

| Message | Meaning |
|---|---|
| `Error: invalid name.` | The name, the language or the type is empty or has a bad character. |
| `Error: project already exists.` | The project folder is already there. MAPS does not change it. |
| `Note: no template at <path>, made an empty project folder.` | The template is not installed. The project has a `README.md` and the marker file. See [Troubleshooting](Troubleshooting). |

## maps import

Move a project folder into the head folder.

```
maps import <path> <lang>
```

| Argument | Meaning |
|---|---|
| `<path>` | The folder to move. A relative path is allowed. |
| `<lang>` | A language or an alias. |

**What the command does**

1. It checks that the folder exists.
2. It refuses protected folders. See [Safety rules](Safety-Rules).
3. It shows the old path and the new path.
4. It asks `Move the folder? (y/n)`.
5. It moves the folder to `<head folder>\<LANG>\<name>` and writes the marker file.

If the folder is already in the right place, the command only writes the marker file.

**Output**

```
> maps import C:\Users\you\Downloads\rofind-react web
Move from: C:\Users\you\Downloads\rofind-react
Move to  : C:\Users\you\MAPS\WEB\rofind-react
Move the folder? (y/n): y
Imported C:\Users\you\MAPS\WEB\rofind-react
```

**Messages**

| Message | Meaning |
|---|---|
| `Error: invalid language.` | The language template is empty or has a bad character. |
| `Error: that folder does not exist.` | The path is not a folder. |
| `Error: this folder is protected, <reason>.` | MAPS refuses to move this folder. |
| `Error: a project with this name already exists in <path>` | The new place already has a folder with this name. |
| `Cancelled.` | You did not answer `y`. The folder did not move. |
| `Error: could not move the folder. ...` | Another program uses the folder, or the new place is on a different drive. The original folder stays. |
| `Added <path>` | The folder was already in the right place. MAPS wrote the marker file. |

> **Note:** The old folder and the new folder must be on the same drive.

## maps list

Show all projects, grouped by language.

```
maps list
```

```
> maps list
C++
	calc
WEB
	site
```

The command shows only folders that have a `.maps` marker file. If there is no project, it shows `No projects yet.`

## maps templates

Show the installed templates.

```
maps templates
```

```
> maps templates
Templates folder: C:\Users\you\AppData\Roaming\MAPS\templates
C++
	default
	structured
PY
	default
```

If the templates folder is missing, the command shows the path where it must be.

## maps root

Show or change the head folder.

| Command | Action |
|---|---|
| `maps root` | Show the head folder. |
| `maps root <path>` | Change the head folder. |
| `maps root reset` | Set the head folder back to the default. |

**Change the head folder**

1. Make the new folder.
2. Enter `maps root <full path>`.
3. Read the old folder and the new folder.
4. Enter `y` to change the head folder. Enter `n` to cancel.

```
> maps root D:\Projects
Old head folder: C:\Users\you\MAPS
New head folder: D:\Projects
Old projects stay where they are.
Change it? (y/n): y
Head folder set.
```

**Messages**

| Message | Meaning |
|---|---|
| `Error: use the full path, for example C:\Users\name\Projects` | The path is not a full path. |
| `Error: that folder does not exist. Make it first, then try again.` | MAPS never makes the folder. |
| `Error: do not use a drive root or the program folder.` | These folders are not safe for projects. |
| `Cancelled.` | You did not answer `y`. |
| `Head folder is the default again: <path>` | The reset worked. |

> **Note:** The old projects stay in the old folder. MAPS does not move them.

## maps info

Show where MAPS keeps its files.

```
maps info
```

```
> maps info
Head folder : C:\Users\you\MAPS
Templates   : C:\Users\you\AppData\Roaming\MAPS\templates
Settings    : C:\Users\you\.maps_config  (not set, default head folder in use)
Marker file : .maps (inside each project)
```

A note in brackets shows when a location is missing: `(not made yet)` or `(missing)`.

## maps help

Show the help text and the head folder.

```
maps help
maps -h
maps --help
maps ?
```

If you enter `maps` with no argument, MAPS shows `ERROR: maps expected an argument. Try -> maps -h`. If the command is not known, MAPS shows `Unknown command or wrong arguments.` and the help text.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | The command finished. This includes a command that printed an `Error:` message for a bad input. |
| 1 | The command is not known, or a system error stopped the command. |
