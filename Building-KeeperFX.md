# Building KeeperFX

If you find any step in this guide unclear, seek out help on the [discord](https://discord.gg/zKTjfDh).

## Table of Contents

**Choose your platform:**
- [Building on Linux](#building-on-linux) - Native Linux development
- [Building on Windows](#building-on-windows-wsl-method) - Using WSL (Windows Subsystem for Linux)

**Optional tools and guides:**
- [Using Visual Studio Code](#using-visual-studio-code-optional) - IDE setup (optional but recommended)
- [Development Tips](#development-tips) - Faster builds and shortcuts
- [Debugging and Logging](#debugging-and-logging) - Debug tools and logging
- [Make Commands Reference](#make-commands-reference) - Complete list of build commands
- [Troubleshooting](#known-issues-and-solutions) - Common issues and solutions

## Prerequisites

### 1. Install KeeperFX Alpha
Update your game installation to the [latest alpha patch](https://keeperfx.net/downloads). Without the latest files, the game will encounter issues when launching the compiled executable.

## Building on Linux

### 1. Install Required Packages

Open your terminal and run:

```bash
sudo apt update
sudo apt install -y build-essential mingw-w64 libpng-dev
```

**Package Notes:**
- `mingw-w64` - Pulls in all necessary MinGW tools and compilers
- `libpng-dev` - Development headers and libraries (automatically pulls the correct runtime library)
- Recent Ubuntu versions include MinGW GCC 13+ which is required for KeeperFX

**Troubleshooting Compiler Version Issues:**

If you encounter compilation errors, check your mingw compiler version:
```bash
i686-w64-mingw32-gcc --version
```

MingW32 provides two separate threading implementations. One implementation uses POSIX threading whereas the other uses native Win32 threading. In order have threading support on Ubuntu versions with GCC 10.x or earlier, MingW32 requires you to manually select one of the two implementations. On such systems the POSIX implementation can be selected as the preferred compiler using the following commands: 
```bash
sudo update-alternatives --set i686-w64-mingw32-gcc /usr/bin/i686-w64-mingw32-gcc-posix
sudo update-alternatives --set i686-w64-mingw32-g++ /usr/bin/i686-w64-mingw32-g++-posix
```

### 2. Clone the Source Code

Navigate to your desired directory and clone the KeeperFX source code:
```bash
cd ~
git clone --recursive https://github.com/dkfans/keeperfx.git
cd keeperfx
```

### 3. Compile

**Quick Method:**
```bash
make all
```

**Faster compilation (parallel build):**
```bash
make -j8 all
```

**If you encounter issues:**
```bash
make clean
make -j8 all
```

The compiled files will be in the `/bin/` sub-directory. Copy these files to your KeeperFX game directory.

### 4. Linux Troubleshooting

- **Common compilation errors**:
  - `pkg_lang.mk:117: *** target pattern contains no '%'. Stop.`

    Various platforms such as Ubuntu will have the environment variable `LANGUAGE` predefined.
    As a workaround, prepend `LANGUAGE=eng` to the make command (eg. `LANGUAGE=eng make standard`).
- **Missing dependencies**: Re-run the package installation commands from step 1
- **Compiler too old**: Ensure you're using a recent Ubuntu version with GCC 13+

## Building on Windows (WSL Method)

### 1. Set Up WSL Environment

**For New Installations:**
Open a command prompt as administrator and install WSL with Ubuntu:
```cmd
wsl --install
```

**For Existing WSL Users with Older Environments:**
If you have an older WSL installation that may not include MinGW 13, it's recommended to create a fresh environment:

1. **Backup any important data** from your current WSL environment
2. **Remove the existing distribution:**
   ```cmd
   wsl --list
   wsl --unregister Ubuntu
   ```
3. **Install fresh Ubuntu:**
   ```cmd
   wsl --install
   ```

### 2. Install Required Packages

Open your WSL terminal and run:
```bash
sudo apt update
sudo apt install -y build-essential mingw-w64 libpng-dev
```

### 3. Clone the Source Code

**IMPORTANT: Do not use spaces in directory names! This will cause build failures.**

**Option A: Using Git on Windows**
Open a Windows command prompt or PowerShell:
```cmd
cd C:\
mkdir Github
cd Github
git clone --recursive https://github.com/dkfans/keeperfx.git
```

**Option B: Using GitHub Desktop**
- Download and install [GitHub Desktop](https://desktop.github.com/)
- Sign in with your GitHub account
- Click `File -> Clone repository`
- Use URL: `https://github.com/dkfans/keeperfx.git`
- Choose a Windows directory like `C:\Github\keeperfx` (NO SPACES in the path!)

### 4. Compile

Navigate to your cloned repository and compile:
```cmd
cd C:\Github\keeperfx
wsl make all
```

**For faster compilation:**
```cmd
wsl make -j8 all
```

**If you encounter issues:**
```cmd
wsl make clean
wsl make -j8 all
```

### 5. Transfer Files and Run

Copy the compiled files from `/bin/` to your KeeperFX game directory and run `keeperfx.exe`.

### 6. Windows Troubleshooting

**File Permission Errors:**
The "Cannot utime" and "Cannot change mode" errors are common with WSL and Windows filesystems. These are usually harmless warnings, but if they cause build failures:

1. **Avoid spaces in directory names** - Use `C:\Github\keeperfx` instead of `C:\Github\keeperfx code`

**WSL Performance Notes:**

Your compile speed depends on the directory you installed the source code to and your WSL version. To check your current WSL version, enter `wsl --list --verbose` into a command prompt. You can set your WSL version with: `wsl --set-version <NameOfDistribution> <Version>`

| | WSL1 | WSL2 |
|:------- |:------------------- |:------------------- |
| **Windows directory** <br> `C:\Github\keeperfx\` | Fast | Slow |
| **\\\\wsl$ directory** <br> `/home/username/keeperfx/` | Slow | Fast |

**Recommended setup:** WSL1 with source code in a Windows directory. If VSCode prompts you about upgrading to WSL2, you can ignore it and click `Don't show again` - WSL2 can massively slow things down if used incorrectly.

**Common Issues:**
- **SPACES IN PATHS**: Never use spaces in directory names - this will cause build failures
- **Permission errors**: Don't install your game in `Program Files` directories
- **Compilation errors**: Try the WSL reset method described in step 1
- **Path issues**: Ensure you're using the correct path format for your WSL version

## Using Visual Studio Code (Optional)

Visual Studio Code provides an excellent development environment for KeeperFX, but it's not required for building the project.

### 1. Install Visual Studio Code

Download and install [Visual Studio Code](https://code.visualstudio.com/).

**Windows users:** Optionally install the [Windows SDK](https://developer.microsoft.com/en-us/windows/downloads/windows-sdk/) to reduce linter warnings (not required for compilation).

### 2. Set Up the Project

**For Windows/WSL users:**
1. Open VSCode
2. Click `File -> Open Folder` and select your `keeperfx` directory
3. When prompted, select your game's `keeperfx.exe` executable
4. A `launch.json` file will be created in `/.vscode/`
5. Navigate to `/.vscode/` in VSCode's Explorer tab and open `launch.json`
6. Modify the `"args"` section to set the map and campaign/mappack you wish to load immediately upon game launch
7. The `"cwd"` field is your game directory where the compiled executable will be copied to

**For Linux users:**
1. Open VSCode  
2. Click `File -> Open Folder` and select your `keeperfx` directory
3. A `linuxscript.sh` file will be created in `/.vscode/`
4. Open `linuxscript.sh` and update the `game_directory` path to your KeeperFX game installation
5. Modify the `game_arguments` section to set the map and campaign/mappack you wish to load immediately upon game launch

### 3. Install Recommended Extensions

In VSCode, click the Extensions tab (located on the left side), search for `@recommended`, and install all recommended extensions.

### 4. Configure Launch Settings

**Windows (`launch.json`):**
- Modify the `"args"` section to set startup map/campaign
- Set `"cwd"` to your game directory path

**Linux (`linuxscript.sh`):**
- Update `game_directory` to your KeeperFX installation path
- Modify `game_arguments` for startup options

### 5. Compile and Debug

**Compile:**
- Windows: Press `F5`
- Linux: Press `Ctrl+Shift+B`

**Debugging:**
- Windows: After a crash, the executable will freeze for debugging and you'll need to press `Shift+F5` or hit `F5` twice to exit the game
- When a crash occurs, you might see an error like `function () at src/main.cpp:3386` where `3386` is the line number where the crash happened
- If line details aren't provided, type `-exec bt` in the debug console to help trace the cause of the crash

### 6. VSCode File Management

The files `settings.json`, `launch.json`, and `linuxscript.sh` in `/.vscode/` can be deleted to reset to defaults - they'll be recreated from templates when you restart VSCode. Git won't track any modifications to files inside `/.vscode/`.

## Development Tips

### Faster Development
In `keeperfx.cfg`, set:
```
DISABLE_SPLASH_SCREENS=TRUE
SKIP_HEART_ZOOM=TRUE
```

### Quick Exit
Press `Alt+F4` to instantly close the game.

### Compilation Speed
- Initial compilation takes longer
- Subsequent builds are much faster  
- Header file changes (`.h/.hpp`) can slow compilation

## Debugging and Logging

### Using Log Functions

Use `JUSTLOG()` to write values to `keeperfx.log`. See [globals.h](https://github.com/dkfans/keeperfx/blob/master/src/globals.h) for other logging functions.

**Examples:**
```c
// Print integer
JUSTLOG("%d", name_of_variable);

// Print float  
JUSTLOG("%f", name_of_variable);

// Print string
JUSTLOG("%s", name_of_variable);

// Print after 2 seconds (20 turns per second)
if (get_gameturn() == 40) {
    JUSTLOG("%d", name_of_variable);
}
```

### Monitoring Logs

**In-game:** Press `~` to view `keeperfx.log` in real-time

**Linux terminal:**
```bash
tail -f keeperfx.log
```

**Windows PowerShell:**
```powershell
Get-Content keeperfx.log -Wait
```

## Make Commands Reference

| Command | Description |
|:--------|:------------|
| `make all` | Clean if necessary, then build standard release |
| `make standard` | Build standard release binaries |
| `make heavylog` | Build release with extensive logging |
| `make clean` | Remove files from previous builds |
| `make package` | Compress binaries into 7z archive |
| `make pkg-languages` | Generate text strings from translations |
| `make pkg-gfx` | Generate all graphics files from PNGs |
| `make pkg-landviews` | Generate landview graphics only |
| `make pkg-menugfx` | Generate menu graphics only |  
| `make pkg-enginegfx` | Generate engine graphics only |
| `make pkg-sfx`* | Generate sound files from waves |

*`pkg-sfx` currently doesn't work with WSL - requires MinGW with MSYS.

## Known Issues and Solutions

### MinGW Version Compatibility
- **GCC 10.x errors**: Use GCC 13+ (included in recent Ubuntu versions)
- **Missing `_Static_assert`**: Compiler too old, upgrade environment
- **Header file issues**: Usually indicates version mismatch

### Common Errors
- **`target pattern contains no '%'`**: Comment out problematic line in `pkg_lang.mk`
- **`stdlib.h: No such file`**: Broken MinGW installation, reinstall packages
- **Permission errors**: Move game out of `Program Files` directories

For any other issues, ask on the [discord](https://discord.gg/zKTjfDh).