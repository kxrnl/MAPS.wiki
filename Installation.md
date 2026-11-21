# Installation

## Requirements

| Item | Value |
|---|---|
| System | Windows (Linux and macOS are planned) |
| To build | `g++` from GCC 9 or newer, on the `PATH`. Use `-std=c++20` or `-std=c++17`. |
| To run | No compiler. You need `maps.exe` and the templates. If Windows reports a missing DLL, build with `-static`. |
| Libraries | None |

> **Note:** Dev-C++ 5.11 uses GCC 4.9.2. This compiler cannot build the `<filesystem>` header. Do not use it.

On Windows, MSYS2 and WinLibs both give a MinGW-w64 version of `g++`.

## Build

**Before you start**

1. Open a terminal.
2. Enter `g++ --version`.
3. Make sure that the version is 9 or newer.

**Build with `build.bat`**

1. Open a terminal in the project folder.
2. Enter `build.bat`.

Result: `build.bat` makes the `build` folder and compiles the program. It copies the templates to AppData and shows the help text.

> **Note:** `build.bat` stops with an error if `g++` is not on the `PATH`.

**Build by hand**

1. Open a terminal in the project folder.
2. Enter `mkdir build`.
3. Enter this command:

```
g++ -std=c++20 ./src/main.cpp -o ./build/maps.exe
```

Result: the file `build\maps.exe` is in the project folder.

> **Note:** To run `maps.exe` on a PC that has no MinGW, add `-static` to the command.

## Install

1. Run `build.bat`.
2. Make a permanent folder, for example `C:\Tools\MAPS`.
3. Copy `build\maps.exe` to this folder.
4. Open the Start menu.
5. Enter `environment variables`.
6. Select **Edit the system environment variables**.
7. Select **Environment Variables**.
8. Select **Path**, then select **Edit**.
9. Select **New**.
10. Enter the path of the permanent folder.
11. Select **OK** in each window.
12. Close the terminal. Open a new terminal.
13. Enter `maps help`.

Result: the terminal shows the help text.

> **Note:** `build.bat` copies the templates to `%APPDATA%\MAPS\templates`. The program reads them from this folder. The path does not depend on where `maps.exe` is.

### Install on a PC that has no source code

1. Copy `maps.exe` to a permanent folder and add the folder to the `PATH`.
2. Make the folder `%APPDATA%\MAPS`.
3. Copy the `templates` folder into the folder `%APPDATA%\MAPS`.
4. Enter `maps templates`.

Result: the terminal shows the templates folder and its languages.

## First project

1. Open a terminal.
2. Enter `maps new hello cpp`.
3. Enter `maps list`.

Result: the list shows the folder `C++` and the project `hello`.

## Next

- [Commands](Commands)
- [Examples](Examples)
