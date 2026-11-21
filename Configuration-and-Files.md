# Configuration and files

## Locations

| Item | Location |
|---|---|
| Head folder | `%USERPROFILE%\MAPS` (default) |
| Settings file | `%USERPROFILE%\.maps_config` |
| Templates | `%APPDATA%\MAPS\templates` |
| Marker file | `.maps`, inside each project |

Enter `maps info` to see the locations on your PC.

## Settings file

The settings file holds one line: the path of the head folder.

```
D:\Projects
```

- The command `maps root <path>` writes this file.
- The command `maps root reset` deletes this file.
- If the file is missing, MAPS uses the default head folder.

The program does not write in its own folder, because a folder such as Program Files can be read-only.

## Templates folder

MAPS reads the templates from `%APPDATA%\MAPS\templates`. The path does not depend on where `maps.exe` is.

`build.bat` copies the `templates` folder of the project to this location. See [Templates](Templates).

## Marker file

The file `.maps` is in each project that MAPS makes or imports. The command `maps list` shows only folders that have this file. The file is not hidden on Windows.

## Environment variables

| Variable | Use |
|---|---|
| `USERPROFILE` | The home folder. MAPS also tries `HOME` first. |
| `APPDATA` | The location of the templates folder. |
| `SystemRoot`, `ProgramFiles`, `ProgramFiles(x86)`, `ProgramData`, `LOCALAPPDATA` | The folders that `maps import` refuses. |

If `APPDATA` is not set, MAPS uses `.maps\templates` in the home folder.
