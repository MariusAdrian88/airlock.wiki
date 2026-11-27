This page lists every `airlock` sub-command with its flags, exit codes and examples. The sub-commands are `serve`, `init`, `config`, `spec-approve`, `guard`, `doctor` and `delphi-sigs`.

## Synopsis

```
airlock [-h] [--version] [--config CONFIG]
        {serve,init,config,spec-approve,guard,doctor,delphi-sigs} ...
```

| Global option | Meaning |
|---|---|
| `-h`, `--help` | Show the help and stop. Each sub-command has its own `--help`. |
| `--version` | Show the version, for example `airlock 0.1.0`. |
| `--config CONFIG` | Use this config file in place of the default `%APPDATA%\airlock\config.jsonc`. Put it before the sub-command. |

Example:

```powershell
airlock --version
airlock --config D:\settings\airlock.jsonc doctor
```

A sub-command is required. All commands read their settings from `config.jsonc`. There are no environment variables. See [Configuration](Configuration).

```
airlock --version
```

```
airlock 0.1.0
```

Example. `-h` shows the sub-commands. Each sub-command has its own help:

```powershell
airlock -h
airlock config -h
airlock delphi-sigs -h
```

## `airlock serve`

Runs the MCP server on stdio. An MCP client starts this command. You do not run it by hand.

```
airlock serve [-h] [--profile {dirty,clean}]
```

| Flag | Default | Meaning |
|---|---|---|
| `--profile {dirty,clean}` | `dirty` | The role of the tool list. With `--profile`, the server accepts only that role in `project_open`. Without it, the session picks the role. |

Examples:

```powershell
airlock serve --profile dirty
airlock serve --profile clean
```

Behaviour:

- The server logs to stderr and to `%LOCALAPPDATA%\airlock\logs\server.log`.
- If the config file is invalid, it prints `airlock: <message>` to stderr and exits with code 2:

  ```
  airlock: C:\Users\<user>\AppData\Roaming\airlock\config.jsonc: invalid JSONC at <line and column>. Fix the file, or run airlock init --force.
  ```

- In a dirty profile with no `ghidra_dir`, it prints `airlock: ghidra_dir is not set in config.jsonc; set it with airlock init --ghidra <path>` and keeps running. Tools that need Ghidra then fail. A tool that needs Ghidra gives `error not_configured: ghidra_dir is not set in config.jsonc; set it with airlock init --ghidra <path>`.
- Example with a profile and another config file: `airlock --config D:\settings\airlock.jsonc serve --profile clean`.

See [MCP Client Setup](MCP-Client-Setup).

## `airlock init`

Writes the documented default `config.jsonc`.

```
airlock init [-h] [--ghidra GHIDRA] [--force]
```

| Flag | Meaning |
|---|---|
| `--ghidra GHIDRA` | The Ghidra install folder. It is written as `ghidra_dir` (backslashes become forward slashes). |
| `--force` | Overwrite an existing config file. |

Example:

```powershell
airlock init --ghidra C:/Tools/ghidra_12.1.4_PUBLIC
```

```
wrote C:\Users\<you>\AppData\Roaming\airlock\config.jsonc
```

Without `--ghidra`:

```
wrote C:\Users\<you>\AppData\Roaming\airlock\config.jsonc
set "ghidra_dir" in it, then run `airlock doctor`
```

If the file exists and `--force` is not set, the output is `<path> already exists (use --force to overwrite)` and the exit code is 1. The command creates the folder if it is missing. With `--config <file>` before the sub-command, it writes that file.

```powershell
airlock init --ghidra C:/Tools/ghidra_12.1.4_PUBLIC
airlock init --force --ghidra "C:\Tools\ghidra_12.1.4_PUBLIC"
airlock --config D:\settings\airlock.jsonc init --ghidra C:/Tools/ghidra_12.1.4_PUBLIC
```

```
C:\Users\<user>\AppData\Roaming\airlock\config.jsonc already exists (use --force to overwrite)
wrote C:\Users\<user>\AppData\Roaming\airlock\config.jsonc
wrote D:\settings\airlock.jsonc
```

The three lines are the outputs of the three commands in order, for a machine that has a config file already. The second command writes `"ghidra_dir": "C:/Tools/ghidra_12.1.4_PUBLIC"` (the backslashes become forward slashes).

## `airlock config`

Shows, changes, validates or upgrades the config file.

```
airlock config [-h] [--set KEY VALUE] [--unset KEY] [--dry-run]
               [--overlay OVERLAY] [--profile {dirty,clean}]
               [{show,upgrade,validate}]
```

| Argument or flag | Meaning |
|---|---|
| `show` | The default action. Shows every key with value, default and source. |
| `upgrade` | Brings the file up to the built-in layout. Writes `config.jsonc.bak` first. |
| `validate` | Checks types, ranges and unknown keys. Prints `config ok` or one line per problem. |
| `--set KEY VALUE` | Changes one key. Validates the value and restores the file if the result is not valid. |
| `--unset KEY` | Returns one key to its default. The key is commented out again. |
| `--dry-run` | With `upgrade`: prints the diff and writes nothing. |
| `--overlay OVERLAY` | A project overlay file to include in `show` and `validate`. |
| `--profile {dirty,clean}` | The role for `show`. The default is `dirty`. |

Exit codes: 0 on success. `validate` returns 1 when a line starts with `error`. Any other failure (an unknown key, a bad value, an invalid file) prints `airlock: <message>` and returns 2. `upgrade` returns 1 when the config file does not exist.

Examples (each command is explained after the list):

```powershell
airlock config
airlock config --profile clean
airlock config --set token_budget 3000
airlock config --set disabled_sets "[]"
airlock config --set jdk_dir null
airlock config --unset token_budget
airlock config validate
airlock config upgrade --dry-run
airlock config upgrade
```

Sample output of `--set`:

```
token_budget = 3000
```

Sample output of `--unset`:

```
token_budget: back to the default
token_budget: was not set
```

The second line is the output when the key is not set in the file.

Sample output of `show`. Each line is `key = value | default <default> | <source>`:

```
[Response size]
token_budget = 3000 | default 2000 | global file  *
(* differs from the default)
```

Sample output of `validate`, with its exit codes:

```powershell
airlock config validate; $LASTEXITCODE
```

```
config ok
0
```

```
warning: C:\Users\<user>\AppData\Roaming\airlock\config.jsonc: unknown key 'token_budgt' (ignored); did you mean 'token_budget'?
0
```

```
error: decompile_cpu_min must not exceed decompile_cpu_max
1
```

Sample output of a refused `--set` (exit code 2) and of `upgrade` when no file exists (exit code 1):

```powershell
airlock config --set token_budgt 3000
airlock config upgrade
```

```
airlock: unknown key 'token_budgt'; did you mean 'token_budget'?
C:\Users\<user>\AppData\Roaming\airlock\config.jsonc does not exist; run `airlock init`
```

Sample output of `upgrade --dry-run` and `upgrade`:

```
--- config.jsonc (current)
+++ config.jsonc (upgraded)
@@ ... @@
+  // === Added by airlock config upgrade (config_version 1) ===
# dry run: keys: <added keys>
```

```
upgraded C:\Users\<user>\AppData\Roaming\airlock\config.jsonc to config_version 1; backup C:\Users\<user>\AppData\Roaming\airlock\config.jsonc.bak
keys: <added keys>
```

Example of `--overlay`. The file `overlay.jsonc` holds `{ "token_budget": 1000 }`:

```powershell
airlock config --overlay D:\work\overlay.jsonc
airlock config validate --overlay D:\work\overlay.jsonc
```

```
token_budget = 1000 | default 2000 | project overlay  *
config ok
```

Every key and the output formats are in [Configuration](Configuration#the-airlock-config-commands). The key names are in [Configuration](Configuration#every-key).

## `airlock spec-approve`

The approval step for the config key `require_spec_review`. A person reads the reviewed specifications of a project, then sets them to `final` and publishes them to the `clean\specs` folder.

```
airlock spec-approve [-h] [--prefix PREFIX] [--yes] project
```

| Argument or flag | Meaning |
|---|---|
| `project` | The name of the project. |
| `--prefix PREFIX` | Only topics that start with this text. The default is all topics. |
| `--yes` | Approve and publish. Without it, the command only prints the specifications. |

Step 1. Read the specifications. Nothing changes.

```powershell
airlock spec-approve myproject
```

```
=== file-format/document/record-header v2 | Record header
Each record starts with a header of 8 bytes. ...

1 specs read above. Run again with --yes to approve and publish them.
```

The list also holds `final` specs that are not published at their latest version. The exit code is 1 in this mode. If no spec waits, the output is `no reviewed specs to approve` and the exit code is 0.

Step 2. Approve and publish.

```powershell
airlock spec-approve myproject --prefix file-format --yes
```

```
approved 1; published 1 specs to <projects_root>\myproject\clean\specs
```

The line can end with `; N failed the filter` (a spec that the specification filter rejects), `; N withdrawn` (a published topic that is no longer final) and `; N could not be published, review again` (a spec that changed after the printout). The command publishes only the specs that it printed. With `--yes` and no spec that waits, the command still withdraws the topics that are no longer final.

If a folder in `clean\specs` blocks `specs.json` or `audit-summary.md`, the output is `airlock: '<path>' is a directory blocking a generated file, move or rename it and retry` and the exit code is 2.

If the project does not exist, the output is `airlock: no project 'myproject'` and the exit code is 2. See [Clean-Room Workflow](Clean-Room-Workflow).

Example with failures and withdrawals in one line:

```powershell
airlock spec-approve myproject --yes
```

```
approved 3; published 2 specs to <projects_root>\myproject\clean\specs; 1 failed the filter; 1 withdrawn
```

Example with no specification in the status `reviewed`:

```
no reviewed specs to approve
```

## `airlock guard`

The hook command of a clean folder. Claude Code runs it before each tool call (a `PreToolUse` hook). `project_create` writes the hook into `clean\.claude\settings.json`, so you do not run it by hand. See [MCP Client Setup](MCP-Client-Setup#the-claude-code-hook-airlock-guard) for what it blocks and what it cannot do.

```
airlock guard [-h] [--deny-dir DENY_DIR] [--deny-file DENY_FILE]
              [--case-sensitive]
```

| Flag | Meaning |
|---|---|
| `--deny-dir DENY_DIR` | A denied folder. The folder and everything below it are denied. Repeat the flag for more folders. |
| `--deny-file DENY_FILE` | A denied file. Repeat the flag for more files. |
| `--case-sensitive` | Compare paths with case. The default on Windows is to ignore case. |

The command reads one JSON object from stdin: the hook event of Claude Code (`tool_name`, `tool_input`, `cwd`). It exits with code 0 to allow the call. It exits with code 2 to block the call, and writes one line to stderr. Claude Code shows that line to the agent. The command never exits with code 1, because Claude Code does not block on that code.

Example. A Bash command that names a file in the denied `dirty` folder (paths are placeholders):

```powershell
'{"tool_name":"Bash","tool_input":{"command":"type C:\\Users\\<user>\\airlock-projects\\target\\dirty\\notes.md"},"cwd":"C:\\Users\\<user>\\airlock-projects\\target\\clean"}' |
  airlock guard --deny-dir C:\Users\<user>\airlock-projects\target\dirty; $LASTEXITCODE
```

```
airlock guard: blocked, Bash reaches denied path c:/users/<user>/airlock-projects/target/dirty. A clean session reads only the published specs.
2
```

The path in the message is in the compared form: lowercase, forward slashes.

Example. A relative path. The command resolves `..` against `cwd`, so `cat ../dirty/x` in the `clean` folder is blocked too:

```powershell
'{"tool_name":"Bash","tool_input":{"command":"cat ../dirty/x"},"cwd":"C:\\Users\\<user>\\airlock-projects\\target\\clean"}' |
  airlock guard --deny-dir C:\Users\<user>\airlock-projects\target\dirty; $LASTEXITCODE
```

```
airlock guard: blocked, Bash reaches denied path c:/users/<user>/airlock-projects/target/dirty. A clean session reads only the published specs.
2
```

Example. A file tool on a denied file. The same line, with the tool name `Read`:

```
airlock guard: blocked, Read reaches denied path c:/users/<user>/airlock-projects/target/dirty. A clean session reads only the published specs.
```

Example. A call that is allowed (a spec file in `clean\`). There is no output and the exit code is 0:

```powershell
'{"tool_name":"Read","tool_input":{"file_path":"C:\\Users\\<user>\\airlock-projects\\target\\clean\\specs\\a.md"},"cwd":"C:\\Users\\<user>\\airlock-projects\\target\\clean"}' |
  airlock guard --deny-dir C:\Users\<user>\airlock-projects\target\dirty; $LASTEXITCODE
```

```
0
```

Example. The command fails closed. Input that is not JSON (or has no `tool_input` object) is blocked, with exit code 2:

```powershell
'not json' | airlock guard --deny-dir C:\x; $LASTEXITCODE
```

```
airlock guard: blocked, hook input could not be checked (JSONDecodeError: Expecting value: line 1 column 1 (char 0)).
2
```

## `airlock doctor`

Checks the installation. It prints one line per check.

```
airlock doctor [-h] [--profile PROFILE] [--fix] [--start]
```

| Flag | Meaning |
|---|---|
| `--profile PROFILE` | Check for this profile. A `clean` profile skips the Ghidra, JDK and PyGhidra checks. |
| `--fix` | Install PyGhidra from the wheels bundled with Ghidra (offline). Install `ilspycmd` and write its path to `config.jsonc` when `ilspycmd` is not set. Replace an `ilspycmd` that is missing or older than version 11. Upgrade an old config file (with a backup). Add the clean folder of a project to the Codex config when it is missing there (see [MCP Client Setup](MCP-Client-Setup#the-codex-profile)). `--fix` needs a config file first. |
| `--start` | Also start the worker and Ghidra. It runs only if no check shows `[FAIL ]`. |

Example:

```powershell
airlock doctor --fix
airlock doctor --start
airlock doctor --profile clean
airlock --config D:\settings\airlock.jsonc doctor
```

```
[FIXED] ilspycmd: installed ilspycmd <version> at C:\Users\<user>\AppData\Local\airlock\tools\ilspycmd.exe
[OK   ] worker: pid <n>, Python 3.13.x, in kill-on-close job
[OK   ] ghidra start: Ghidra <version>, Java <n> (<java home>), <n>s
```

Example. A project has a Codex profile in its clean folder, and your Codex config does not trust the folder. `doctor` warns, and `doctor --fix` writes the entry (paths are placeholders):

```
[WARN ] codex trust: demo: Codex ignores C:\Users\<user>\airlock-projects\demo\clean\.codex\config.toml (folder not trusted), the clean session can read dirty; run `airlock doctor --fix`
[FIXED] codex trust: demo: trusted C:\Users\<user>\airlock-projects\demo\clean in C:\Users\<user>\.codex\config.toml
```

Example. `--fix` with no config file does nothing and says so:

```
[WARN ] config: no config file; run `airlock init --ghidra <path>`
[WARN ] fix: needs a config file first; run `airlock init --ghidra <path>`
```

Example. `--fix` replaces an old `ilspycmd` (before version 11):

```
[WARN ] ilspycmd: <path>\ilspycmd.exe is version 8.2.0.7535: no per-method decompile, fails on .NET 9 and 10 assemblies; run `airlock doctor --fix`
[FIXED] ilspycmd: installed ilspycmd <version> at <path>\ilspycmd.exe
```

The first line is the output without `--fix`.

Each line is `[STATUS] name: detail`. The status is `OK`, `WARN`, `FAIL` or `FIXED`. The checks, in order, are: `python`, `config`, `profile`, `data dir`, `projects root`, `ghidra`, `ghidra/python`, `pyghidra bundle`, `jpype bundle`, `jdk`, `pyghidra`, `ilspycmd`, `idr_kb_dir`, `delphi sigdb`, `warp libraries`, `worker` and `ghidra start`.

```
[OK   ] profile: dirty (role dirty), <n> tools enabled
[FAIL ] pyghidra: not installed; run `airlock doctor --fix`
[FIXED] pyghidra: installed pyghidra from <ghidra>\Ghidra\Features\PyGhidra\pypkg\dist
```

The exit code is 1 if any line shows `[FAIL ]`, and 0 otherwise. For each message, see [Troubleshooting](Troubleshooting#messages-of-airlock-doctor). Install steps are in [Installation](Installation#check-the-install-airlock-doctor).

## `airlock delphi-sigs`

Builds and lists the signature databases that name the Delphi and Free Pascal RTL and VCL routines. The first positional argument is the action. The other positional arguments depend on the action. The databases are written to the folder `delphi_sigdb_dir` (or the `sigdb` folder in the data directory) unless `--out` is set.

```
airlock delphi-sigs [options] {build,rtti-build,list,kit,oracle,warp-build,fpc-build,fpc-oracle} [install ...]
```

Never commit the output files. They come from licensed software. For how the databases are used, see [Frameworks: Delphi](Frameworks-Delphi).

### Actions

| Action | Arguments (`install ...`) | What it does |
|---|---|---|
| `build` | The Delphi install folder (the one with `bin` and `Redist`) | Writes exact-version databases (`<compiler>-<bits>.sigdb`) for Delphi compilers, 32-bit and 64-bit. Needs a local Delphi install. Needs `capstone` (see [Installation](Installation#c-uv-tool-install)). |
| `rtti-build` | Folders with Delphi programs, one product per folder | Writes `rtti-*.sigdb` databases from the extended RTTI of programs. Keeps only what several binaries agree on. |
| `list` | none | Lists the databases in the output folder. |
| `kit` | The install folder, then a destination folder | Copies the parts of a Delphi install that `build` needs into a smaller folder. You can use the kit like the install. |
| `oracle` | A binary, then its linker map file | Measures how many routine names of the binary the databases get right (a quality check). |
| `warp-build` | Delphi installs or kits | Builds an own WARP library per bit width from the map builds of the installs. |
| `fpc-build` | FPC install folders or `fpc.exe` files | Builds Free Pascal RTL (and LCL) databases. |
| `fpc-oracle` | A program built with `-g` | Measures an FPC database against a program that has symbols. |

### Options

| Option | Used by | Default | Meaning |
|---|---|---|---|
| `--bits {32,64,both}` | `build`, `warp-build`, `fpc-build` | `both` | The platform. |
| `--out OUT` | all | `delphi_sigdb_dir`; `warp_dir` for `warp-build` | The folder of the databases. |
| `--jobs JOBS` | `build`, `warp-build`, `rtti-build` | `4` | Number of worker processes. |
| `--units` | `build` | off | Also builds a package of all compiled units (`.dcu`) with `dcc` and reads its map file. This gives the names of routines that the packages do not export. It takes many minutes. |
| `--map BINARY MAP` | `build`, `warp-build` | none | Adds the routine names of a binary and its linker map (`-GD`). Repeat the option for more pairs. |
| `--work WORK` | `build --units`, `warp-build` | a `work` folder in the output folder | The work folder. |
| `--keep-work` | `build --units`, `warp-build` | off | Keeps the package and map files. |
| `--min-binaries N` | `rtti-build` | `3` | The number of distinct files that must agree. |
| `--min-products N` | `rtti-build` | `1` | The number of distinct products that must agree. |
| `--exclude FILE` | `rtti-build` | none | A file to leave out. Repeat the option. |
| `--indy` | `rtti-build` | off | Also keeps the Indy (`Id*`) units. |
| `--lazarus DIR` | `fpc-build` | none | The Lazarus folder. It adds the LCL. |
| `--source DIR` | `fpc-build` | none | A Pascal source folder whose identifiers restore the case of the names. Repeat the option. |
| `--own DIR` | `oracle` | none | The folder of the program's own `.dcu` files. Their units are not library code. |
| `--hide-exact` | `oracle` | off | Leave-one-out: hides the database of the program's own compiler. Measures the other databases without and with the WARP libraries. |
| `--warp-dir DIR` | `oracle --hide-exact` | `warp_dir` | The folder of the WARP libraries. |
| `--own-units LIST` | `fpc-oracle` | none | Comma-separated units that are the program's own code. |
| `-v`, `--verbose` | all | off | Prints progress. |

### Examples

Example of the options in one place. Each option is used by the actions in the table above:

```powershell
# --bits, --jobs, --units, --map, --work, --keep-work, --out, -v with build
airlock delphi-sigs build "C:\Embarcadero\Studio\<version>" --bits 32 --jobs 8 --out D:\sigdb -v
airlock delphi-sigs build "C:\Embarcadero\Studio\<version>" --units --work D:\work --keep-work
airlock delphi-sigs build "C:\Embarcadero\Studio\<version>" --map D:\test\app.exe D:\test\app.map --map D:\test\b.exe D:\test\b.map

# --min-binaries, --min-products, --exclude, --indy with rtti-build
airlock delphi-sigs rtti-build D:\samples\productA D:\samples\productB --min-binaries 2 --min-products 2 --exclude D:\samples\productA\odd.exe --indy

# --lazarus, --source with fpc-build
airlock delphi-sigs fpc-build C:\FPC\3.2.2 --bits 64 --lazarus C:\lazarus --source D:\src\lcl --source D:\src\rtl

# --own, --hide-exact, --warp-dir with oracle; --own-units with fpc-oracle
airlock delphi-sigs oracle D:\test\app.exe D:\test\app.map --own D:\test\dcu
airlock delphi-sigs oracle D:\test\app.exe D:\test\app.map --hide-exact --warp-dir D:\warp
airlock delphi-sigs fpc-oracle D:\test\app_fpc.exe --own-units main,utils
```

Build the databases from a local Delphi install:

```powershell
airlock delphi-sigs build "C:\Program Files (x86)\Embarcadero\Studio\<version>"
airlock delphi-sigs build "C:\Embarcadero\Studio\<version>" --bits 64 --jobs 8 -v
airlock delphi-sigs build "C:\Embarcadero\Studio\<version>" --units
```

Output, one line per bit width:

```
<sigdb folder>\<compiler>-<bits>.sigdb: compiler <n>, <bits>-bit, <n> packages, <n> names, <n> distinct routines, <n> KB, <n> s
```

With `--map`, the line has `, <n> from maps` after the names. With `--units`, an extra line begins `<bits>-bit units: <n> packages, <n> units, ...`. If the units step fails, the database holds the package exports only, and a warning says so.

Example with `--map` and `--units`:

```
<sigdb folder>\<compiler>-64.sigdb: compiler <n>, 64-bit, <n> packages, <n> names, <n> from maps, <n> distinct routines, <n> KB, <n> s
64-bit units: <n> packages, <n> units, ...
```

List the databases:

```powershell
airlock delphi-sigs list
```

```
<file>: compiler <n>, <bits>-bit, <n> names, <n> KB, built <date> from <install or N binaries>
```

For a Free Pascal database the line begins `<file>: FPC <version>, ...`. If the folder holds no database, the output is `no signature databases in <folder>`.

Build from Delphi programs (extended RTTI):

```powershell
airlock delphi-sigs rtti-build D:\samples\productA D:\samples\productB --min-binaries 3 --exclude D:\samples\productA\odd.exe
```

```
<file>: compiler <n>, <bits>-bit, <n> binaries, <n> names, <n> code shapes (<n> names agreed by several products, <n> by one), <n> stub shapes dropped, <n> KB, <n> s
```

If no database results, the output is `no database written: no Delphi program with extended RTTI, or too few binaries agree` and the exit code is 1.

Make a kit, then build from it:

```powershell
airlock delphi-sigs kit "C:\Embarcadero\Studio\<version>" D:\kits\studio
airlock delphi-sigs build D:\kits\studio
```

```
D:\kits\studio: kit of <n> MB; use it like the install: delphi-sigs build
```

Build a WARP library:

```powershell
airlock delphi-sigs warp-build D:\kits\studio --bits 64 --out D:\warp
```

```
<kit>: <bits>-bit, <n> packages, <n> units, <n> left out
<warp folder>\<name>win64.warp: <n> function GUIDs, <n> names, <n> KB
```

Build Free Pascal databases:

```powershell
airlock delphi-sigs fpc-build C:\FPC\3.2.2 --lazarus C:\lazarus --source D:\src\lcl
```

```
<file>: FPC <version>, <bits>-bit, <n> programs, <n> names, <n> distinct routines, <n> KB, <n> s
```

Measure a database (a quality check):

```powershell
airlock delphi-sigs oracle D:\test\app.exe D:\test\app.map --own D:\test\dcu
airlock delphi-sigs oracle D:\test\app.exe D:\test\app.map --hide-exact --warp-dir D:\warp
airlock delphi-sigs fpc-oracle D:\test\app_fpc.exe --own-units main,utils
```

The output of these actions is a report of how many routine names of the binary the databases name right. The text of the report depends on the action and the data. For the use of the databases, see [Frameworks: Delphi](Frameworks-Delphi).

### Errors

| Message | Cause |
|---|---|
| `airlock: give the Delphi install folder (the one with bin and Redist)` | `build`, `kit` or `warp-build` got no folder. |
| `airlock: kit needs <install folder> <destination folder>` | `kit` needs exactly two folders. |
| `airlock: oracle needs <binary> <map file>` | `oracle` needs exactly two files. |
| `airlock: give one or more folders with Delphi programs (one product per folder)` | `rtti-build` got no folder. |
| `airlock: give the FPC install folder (or fpc.exe)` | `fpc-build` got no folder. |
| `airlock: fpc-oracle needs <binary built with -g>` | `fpc-oracle` needs exactly one file. |
| `airlock: no fpc.exe found` | The `fpc-build` folders hold no compiler for the chosen `--bits`. |
| `<bits>-bit: no package built` | `warp-build` found no package for that bit width. |

Example. One command for each message of the table, in the same order:

```powershell
airlock delphi-sigs build
airlock delphi-sigs kit "C:\Embarcadero\Studio\<version>"
airlock delphi-sigs oracle D:\test\app.exe
airlock delphi-sigs rtti-build
airlock delphi-sigs fpc-build
airlock delphi-sigs fpc-oracle
airlock delphi-sigs fpc-build C:\FPC\empty-folder
```

```
airlock: give the Delphi install folder (the one with bin and Redist)
airlock: kit needs <install folder> <destination folder>
airlock: oracle needs <binary> <map file>
airlock: give one or more folders with Delphi programs (one product per folder)
airlock: give the FPC install folder (or fpc.exe)
airlock: fpc-oracle needs <binary built with -g>
airlock: no fpc.exe found
```

The exit code of these commands is 2. The message `<bits>-bit: no package built` (for example `64-bit: no package built`) comes from `warp-build` when it finds no package for that bit width. The command goes on, and the exit code is 1 if nothing was built.

An error that the command reports is printed as `airlock: <message>` with exit code 2. A bit width that fails in `build` prints `<bits>-bit: <message>` and the command goes on. The exit code is 1 when no database was built.

## Exit codes in short

| Code | Meaning |
|---|---|
| 0 | Success. |
| 1 | `init`: file exists. `config validate`: an error line. `config upgrade`: no file. `spec-approve` without `--yes`. `doctor`: a `[FAIL ]` line. `delphi-sigs`: nothing built. |
| 2 | A config or argument error, or a missing project (`airlock: <message>`). `guard`: the tool call is blocked. |

Example. Read the exit code in PowerShell:

```powershell
airlock config --set token_budget abc; $LASTEXITCODE
```

```
airlock: token_budget: 'abc' is not a whole number
2
```

## Related pages

- [Installation](Installation)
- [Configuration](Configuration)
- [MCP Client Setup](MCP-Client-Setup)
- [Troubleshooting](Troubleshooting)
