This page lists the requirements and every way to install airlock. It also explains `airlock init`, `airlock doctor`, the data folders, a Windows Defender exclusion, upgrade and removal.

For the short path, use the [Quickstart](Quickstart). To register the server with a client, see [MCP Client Setup](MCP-Client-Setup).

## Requirements

| Item | Requirement |
|---|---|
| Operating system | Windows x64. Linux and macOS can work, but they are not the primary target. |
| Python | 3.13 is recommended. `pyproject.toml` requires 3.10 or newer. `airlock doctor` accepts 3.10 to 3.13 and gives a warning for any other version. Ghidra bundles JPype wheels only up to Python 3.13. |
| Ghidra | [Ghidra 12.1.4](https://github.com/NationalSecurityAgency/ghidra/releases). Use a full release. |
| JDK | JDK 21 or newer, for example Eclipse Temurin 21. Ghidra 12.1.4 requires Java 21 or newer. |
| MCP client | For example Claude Code or OpenCode. |

Unpack Ghidra to a folder, for example `C:/Tools/ghidra_12.1.4_PUBLIC`. This folder is the value of `ghidra_dir`. It is the only setting that you must provide.

Check the Python version before you install:

```powershell
py -3.13 --version
```

```
Python 3.13.x
```

If the version is outside 3.10 to 3.13, `airlock doctor` prints a line like this one:

```
[WARN ] python: 3.9.x (C:\path\to\python.exe); airlock supports Python 3.10–3.13 only, use 3.13
```

The check accepts Python 3.10 to 3.13.

### PyGhidra

PyGhidra is not a dependency of airlock, because its version must match your Ghidra install. Ghidra bundles the correct wheels (PyGhidra and JPype) in this folder:

```
<ghidra>/Ghidra/Features/PyGhidra/pypkg/dist
```

Ghidra 12.1.4 has `pyghidra-3.1.0`. If your Ghidra has another version, use that version in the commands below. To see the version, list the folder:

```powershell
Get-ChildItem $dist | Select-Object -ExpandProperty Name
```

```
pyghidra-3.1.0-py3-none-any.whl
JPype1-<version>-<python tag>-<platform>.whl
```

- The clone method and the venv form of the wheel method install PyGhidra with `airlock doctor --fix`.
- A uv environment has no `pip`. The uvx method, the `uv tool` method and the uv form of the wheel method pass PyGhidra with `--with` and `--find-links` instead.

## The four install ways

All four ways need Ghidra, a JDK and the config file. Pick one.

| Way | Use it when |
|---|---|
| [A. From a clone](#a-from-a-clone) | You want to change the airlock code. |
| [B. uvx, no install](#b-uvx-no-install) | You want no install step. The MCP client starts airlock directly from GitHub. |
| [C. uv tool install](#c-uv-tool-install) | You want a fixed `airlock.exe` on the PATH. The MCP command is then only `airlock serve`. |
| [D. Wheel file](#d-wheel-file) | You install on a machine with no internet, or you give a file to other people. |

The examples use these two PowerShell variables:

```powershell
$ghidra = "C:/Tools/ghidra_12.1.4_PUBLIC"
$dist   = "$ghidra/Ghidra/Features/PyGhidra/pypkg/dist"
```

### A. From a clone

```powershell
git clone https://github.com/MariusAdrian88/airlock
cd airlock
py -3.13 -m venv .venv
.venv\Scripts\activate
pip install -e .            # for the tests: pip install -e .[dev]

airlock init --ghidra $ghidra
airlock doctor --fix        # installs PyGhidra from Ghidra's bundled wheels (offline)
airlock doctor --start      # also starts the worker and Ghidra once
```

To update, run `git pull` in the clone. The MCP command is `C:\path\to\airlock\.venv\Scripts\airlock.exe serve`.

Example. Install the extra `dev` and run the tests:

```powershell
pip install -e .[dev]
pytest -q
```

### B. uvx, no install

[uv](https://docs.astral.sh/uv/) runs airlock in a cached environment that it builds from GitHub. You need no clone and no venv.

```powershell
$src = "git+https://github.com/MariusAdrian88/airlock"

uvx --from $src airlock init --ghidra $ghidra
uvx --python 3.13 --from $src --find-links $dist --with pyghidra==3.1.0 airlock doctor --start
```

The MCP command is the same `uvx` line with `serve` in place of `doctor --start`. See [MCP Client Setup](MCP-Client-Setup).

- The first start takes about 1 minute, because uv builds the environment. Later starts use the cache.
- Without a commit or tag, uvx uses the newest `main`. To keep one version, add a tag or a commit to the URL: `git+https://github.com/MariusAdrian88/airlock@v0.1.0`.
- To get the newest `main` again, add `--refresh` to the command one time:

  ```powershell
  uvx --refresh --python 3.13 --from $src --find-links $dist --with pyghidra==3.1.0 airlock doctor --start
  ```

- To keep one version, use a tag in the URL:

  ```powershell
  uvx --python 3.13 --from "$src@v0.1.0" --find-links $dist --with pyghidra==3.1.0 airlock serve --profile dirty
  ```

### C. uv tool install

`uv tool install` makes a permanent environment for airlock. It puts `airlock.exe` in `%USERPROFILE%\.local\bin`. If that folder is not on your PATH, run `uv tool update-shell` one time.

```powershell
$src = "git+https://github.com/MariusAdrian88/airlock"    # or a wheel file, see D

uv tool install --python 3.13 --find-links $dist --with pyghidra==3.1.0 $src
airlock init --ghidra $ghidra
airlock doctor --start
```

uv remembers the `--with` and `--find-links` options for this tool. Check the result:

```powershell
airlock --version
```

```
airlock 0.1.0
```

| Task | Command |
|---|---|
| Update to the newest `main` | `uv tool upgrade airlock` |
| Install one fixed version | `uv tool install --force --python 3.13 --find-links $dist --with pyghidra==3.1.0 "$src@v0.1.0"` |
| Also install capstone (for `airlock delphi-sigs build`) | Add `--with capstone` to the install command. |
| Remove | `uv tool uninstall airlock` |

The MCP command is `airlock serve`. Your configuration and projects stay when you remove the tool.

Example. Install with capstone, then build the Delphi signature databases:

```powershell
uv tool install --python 3.13 --find-links $dist --with pyghidra==3.1.0 --with capstone $src
airlock delphi-sigs build "C:\Embarcadero\Studio\<version>" --bits 64
```

### D. Wheel file

A wheel (`airlock-<version>-py3-none-any.whl`) is one file that holds airlock. It holds no Ghidra and no PyGhidra.

**Get the wheel.** Use one of these sources:

- From a GitHub release. Open the [Releases](https://github.com/MariusAdrian88/airlock/releases) page and download the `.whl` file. You can also install directly from its URL: `https://github.com/MariusAdrian88/airlock/releases/download/v<version>/airlock-<version>-py3-none-any.whl`.
- Build it yourself from a clone. The wheel and the source archive (`.tar.gz`) go to `dist\`:

  ```powershell
  uv build              # or: pip install build; python -m build
  ```

**Install it with uv:**

```powershell
uv tool install --python 3.13 --find-links $dist --with pyghidra==3.1.0 .\airlock-0.1.0-py3-none-any.whl
airlock init --ghidra $ghidra
airlock doctor --start
```

**Install it with pip in a venv:**

```powershell
py -3.13 -m venv C:\Tools\airlock-venv
C:\Tools\airlock-venv\Scripts\activate
pip install .\airlock-0.1.0-py3-none-any.whl
airlock init --ghidra $ghidra
airlock doctor --fix
airlock doctor --start
```

The MCP command is then `C:\Tools\airlock-venv\Scripts\airlock.exe serve`.

**Machine with no internet.** airlock needs some packages from PyPI: `mcp`, `json5`, `pefile`, `olefile`, `dnfile` and their dependencies. On a machine with internet, download them all to one folder with the same Python version:

```powershell
pip download --only-binary=:all: -d .\wheels .\airlock-0.1.0-py3-none-any.whl
```

Copy the `wheels` folder and the airlock wheel to the other machine. Then install with no index:

```powershell
pip install --no-index --find-links .\wheels .\airlock-0.1.0-py3-none-any.whl
airlock doctor --fix        # PyGhidra comes from the Ghidra folder, also offline
```

## The config file: `airlock init`

`airlock init` writes the documented default config file. See [CLI Reference](CLI-Reference#airlock-init) for all flags.

```powershell
airlock init --ghidra C:/Tools/ghidra_12.1.4_PUBLIC
```

Expected output:

```
wrote C:\Users\<you>\AppData\Roaming\airlock\config.jsonc
```

If the file exists already, `airlock init` prints a message and stops with exit code 1. Add `--force` to overwrite it:

```powershell
airlock init --force --ghidra C:/Tools/ghidra_12.1.4_PUBLIC
```

```
wrote C:\Users\<user>\AppData\Roaming\airlock\config.jsonc
```

```
C:\Users\<you>\AppData\Roaming\airlock\config.jsonc already exists (use --force to overwrite)
```

If you run `airlock init` without `--ghidra`, the file has `"ghidra_dir": null`. The command prints a second line: `set "ghidra_dir" in it, then run `airlock doctor``. Set the path with `airlock config --set ghidra_dir C:/Tools/ghidra_12.1.4_PUBLIC`.

### Ghidra and JDK paths

The file holds two location keys for the Java side.

```jsonc
{
  "config_version": 1,
  "ghidra_dir": "C:/Tools/ghidra_12.1.4_PUBLIC",
  "jdk_dir": "C:/Program Files/Eclipse Adoptium/jdk-21.0.5.11-hotspot"
}
```

- `ghidra_dir` is the folder that holds `ghidraRun.bat`. A dirty session needs it. A clean session does not.
- `jdk_dir` is optional. With `jdk_dir` set, airlock gives that folder to PyGhidra and skips the search. With `null`, PyGhidra finds Java by itself: it uses `java` on the PATH or `JAVA_HOME`, then the search of Ghidra. `airlock doctor` checks only `java` on the PATH. Set `jdk_dir` when the PATH has no Java 21 or newer.
- Use forward slashes in paths inside the file.

Change a path without a text editor:

```powershell
airlock config --set jdk_dir "C:/Program Files/Eclipse Adoptium/jdk-21.0.5.11-hotspot"
```

See [Configuration](Configuration) for all keys.

Example. The `jdk` line of `airlock doctor` with `jdk_dir` set, with `jdk_dir` set to `null`, and with no Java:

```
[OK   ] jdk: Java 21 from jdk_dir C:/Program Files/Eclipse Adoptium/jdk-21.0.5.11-hotspot
[OK   ] jdk: Java 21 from PATH (C:\Program Files\Eclipse Adoptium\jdk-21.0.5.11-hotspot\bin\java.EXE)
[WARN ] jdk: java not on PATH; set jdk_dir to a JDK 21+ folder (or PyGhidra falls back to JAVA_HOME)
```

## Check the install: `airlock doctor`

```powershell
airlock doctor --fix        # install PyGhidra and ilspycmd, upgrade an old config file
airlock doctor --start      # also start the worker and Ghidra once
```

| Flag | What it does |
|---|---|
| `--fix` | Installs PyGhidra from the wheels in your Ghidra folder (offline). Downloads `ilspycmd` if the key `ilspycmd` is not set and writes its path to `config.jsonc`. Upgrades an old config file (a backup is made). |
| `--start` | Starts the worker and Ghidra once. It does this only if no check shows `[FAIL ]`. |
| `--profile` | Checks the install for a profile. A `clean` profile skips the Ghidra checks. |

Example. `--fix` on a new install:

```
[FIXED] pyghidra: installed pyghidra from <ghidra>\Ghidra\Features\PyGhidra\pypkg\dist
[FIXED] ilspycmd: installed ilspycmd <version> at C:\Users\<user>\AppData\Local\airlock\tools\ilspycmd.exe
```

Example. `--fix` with an old config file:

```
[FIXED] config: upgraded to version 1; backup C:\Users\<user>\AppData\Roaming\airlock\config.jsonc.bak; <summary of the added keys>
```

Example. `--profile clean` checks only Python, config, profile, data dir and projects root:

```powershell
airlock doctor --profile clean
```

```
[OK   ] python: 3.13.x (C:\path\to\python.exe)
[OK   ] config: C:\Users\<user>\AppData\Roaming\airlock\config.jsonc
[OK   ] profile: clean (role clean), 6 tools enabled
[OK   ] data dir: C:\Users\<user>\AppData\Local\airlock
[OK   ] projects root: C:\Users\<user>\airlock-projects
```

Each line starts with one of `[OK   ]`, `[WARN ]`, `[FAIL ]` or `[FIXED]`. Go on when each line of `airlock doctor --start` shows `[OK   ]`. Example output on a good install (values differ on your machine):

```
[OK   ] python: 3.13.x (C:\path\to\airlock\.venv\Scripts\python.exe)
[OK   ] config: C:\Users\<you>\AppData\Roaming\airlock\config.jsonc
[OK   ] profile: dirty (role dirty), <n> tools enabled
[OK   ] data dir: C:\Users\<you>\AppData\Local\airlock
[OK   ] projects root: C:\Users\<you>\airlock-projects
[OK   ] ghidra: <version> at C:\Tools\ghidra_12.1.4_PUBLIC
[OK   ] jdk: Java 21 from PATH (C:\...\java.EXE)
[OK   ] pyghidra: 3.1.0 installed
[OK   ] ilspycmd: C:\Users\<you>\AppData\Local\airlock\tools\ilspycmd.exe (<version>)
[OK   ] delphi sigdb: none in ...
[OK   ] warp libraries: none in ...
[OK   ] worker: pid <n>, Python 3.13.x, in kill-on-close job
[OK   ] ghidra start: Ghidra <version>, Java <n> (<java home>), <n>s
```

The command exits with code 1 if any line shows `[FAIL ]`. For a meaning and a fix of each message, see [Troubleshooting](Troubleshooting#messages-of-airlock-doctor).

## Data folders

airlock uses three locations. The config file is the only place for settings.

| Folder | Holds | Key that moves it |
|---|---|---|
| `%APPDATA%\airlock` | `config.jsonc`, the global config file. | The global option `--config <file>` selects another file. |
| `%LOCALAPPDATA%\airlock` | The data folder: `logs\` (`server.log`, `worker.log`), cursors, caches, `tools\ilspycmd.exe`, `sigdb\`, `warp\`. | `index_dir` |
| `%USERPROFILE%\airlock-projects` | One folder per analysed program: Ghidra project, SQLite index, specifications. | `projects_root` |

Example. Move the data folder and the projects to another disk, and use a config file in another place:

```jsonc
"index_dir": "D:/re/data",
"projects_root": "D:/re/projects"
```

```powershell
airlock --config D:\settings\airlock.jsonc doctor
```

On a system that is not Windows, airlock uses `~/.config/airlock` and `~/.local/share/airlock` (or `XDG_CONFIG_HOME` and `XDG_DATA_HOME`). `projects_root` must be an absolute path on a local disk. SQLite needs a local disk. `airlock doctor` warns if `index_dir` or `projects_root` is on a network drive.

The layout inside a project folder is in [Storage and Index](Storage-and-Index).

## Windows Defender exclusion

Real-time scanning slows Ghidra's project writes considerably. Add an exclusion for the data folder and for your `projects_root`. airlock never changes security settings itself.

Run this in an elevated PowerShell:

```powershell
Add-MpPreference -ExclusionPath "$env:LOCALAPPDATA\airlock"
Add-MpPreference -ExclusionPath "$env:USERPROFILE\airlock-projects"
```

The README names the data folder. Add the `projects_root` folder too when your projects are there, because the Ghidra project lives in it.

## Upgrade

| Install way | How to upgrade |
|---|---|
| A. Clone | `git pull` in the clone. Run `pip install -e .` again if dependencies changed. |
| B. uvx | Add `--refresh` to the command one time. |
| C. uv tool | `uv tool upgrade airlock`. |
| D. Wheel | Install the new wheel over the old one: `pip install --upgrade .\airlock-<new version>-py3-none-any.whl` or `uv tool install --force --python 3.13 --find-links $dist --with pyghidra==3.1.0 .\airlock-<new version>-py3-none-any.whl`. |

After an upgrade, bring the config file up to date. A new version can add keys. The command adds them and never changes what you wrote.

```powershell
airlock config upgrade --dry-run     # print the diff, write nothing
airlock config upgrade               # write the file, keep a backup
```

Example output of `airlock config upgrade`:

```
upgraded C:\Users\<user>\AppData\Roaming\airlock\config.jsonc to config_version 1; backup C:\Users\<user>\AppData\Roaming\airlock\config.jsonc.bak
keys: <added keys>
```

`airlock doctor --fix` also upgrades an old file. Restart the MCP client after an upgrade. See [Configuration](Configuration#upgrade-the-config-file).

## Remove

- Method C: `uv tool uninstall airlock`.
- Method A and the venv form of D: delete the venv (and the clone).
- Method B: no install exists. Run `uv cache clean` to remove the cached environment.
- Remove the registration from your client, for example `claude mcp remove airlock`.

Your configuration and projects stay when you remove airlock. To remove them as well, delete `%APPDATA%\airlock`, `%LOCALAPPDATA%\airlock` and your `projects_root` folder. A project folder holds your analysis data and specifications, so keep a copy first.

Example for method C. The last command removes the config and the data folder. It does not remove `projects_root`.

```powershell
claude mcp remove airlock
uv tool uninstall airlock
Remove-Item -Recurse "$env:APPDATA\airlock", "$env:LOCALAPPDATA\airlock"
```

## Releases

The GitHub workflow `.github/workflows/release.yml` builds the wheel and the source archive. To publish a release:

1. Change `__version__` in `src/airlock/__init__.py` (for example `__version__ = "0.1.0"`) and commit.
2. Create a tag with the same version and a `v` in front: `git tag v0.1.0`.
3. Push the tag: `git push origin v0.1.0`.

The workflow checks that the tag and `__version__` agree. It runs the tests on Windows, builds the wheel and starts `airlock --version` from that wheel. Then it makes a GitHub release with the two files. To build the files without a release, start the workflow by hand (Actions, release, Run workflow). The workflow then attaches the files to the run as an artifact.

## Optional programs

airlock works with Ghidra, a JDK and Python only. These programs and data sets add features. [Optional Programs](Optional-Programs) has the install steps, the config key and the check for each one.

| Program or data set | Needed for |
|---|---|
| ilspycmd | `dotnet_decompile` and the WPF part of `dotnet_events` |
| .NET reference assemblies | Enum member names in IL listings |
| capstone | Building the Delphi and Free Pascal databases, WARP matching |
| Delphi signature databases | Names for the Delphi RTL and VCL routines (see [Delphi Databases](Delphi-Databases)) |
| RTTI consensus database | Delphi names without a local Delphi install |
| Free Pascal signature databases | Names for the Free Pascal RTL and LCL routines |
| IDR knowledge bases | Names for the routines of older Delphi compilers |
| WARP libraries | Names from the delphinja files and your own libraries |

## Next steps

- [Optional Programs](Optional-Programs): install the optional programs.
- [MCP Client Setup](MCP-Client-Setup): register the server.
- [Quickstart](Quickstart): make your first project.
- [Troubleshooting](Troubleshooting): fix a failing check.
