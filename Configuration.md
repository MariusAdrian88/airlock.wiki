All settings of airlock are in one file, `config.jsonc`. This page lists every key with its type, default and meaning. It also explains profiles, tool sets, write control, budgets, the `airlock config` commands and the config upgrade.

There are no environment variables. Only `ghidra_dir` must be set.

## The config file

| Item | Value |
|---|---|
| Path on Windows | `%APPDATA%\airlock\config.jsonc` |
| Path on other systems | `~/.config/airlock/config.jsonc` (or `XDG_CONFIG_HOME`) |
| Other file | Use the global option `--config <file>`, for example `airlock --config D:\x\a.jsonc doctor`. |
| Format | JSONC. Comments (`//`) and trailing commas are allowed. |
| Created by | `airlock init`. See [CLI Reference](CLI-Reference#airlock-init). |

`airlock init` writes a file that holds every key with its documentation. Each key has a comment block with four lines: what it does, the allowed values, the default and when to change it. A key line that starts with `//` shows the built-in default. Remove the `//` and change the value to override it. A key that you leave out or keep commented uses the default.

Example of a minimal file:

```jsonc
{
  "config_version": 1,
  "ghidra_dir": "C:/Tools/ghidra_12.1.4_PUBLIC",
  // "jdk_dir": null,
  "allow_writes": true,
  "disabled_sets": ["delphi", "dotnet"],
  "disabled_tools": ["patch_bytes"]
}
```

### Layers

airlock builds the settings from layers. A later layer wins.

1. The built-in defaults (`src/airlock/config/keys.py`).
2. The global file `config.jsonc`.
3. A project overlay.

Merge rules: lists and scalars replace the earlier value. Dictionaries merge key by key. An explicit `null` removes a key that an earlier layer set, so the built-in default applies again. For the location keys, `null` means "not set".

The project manifest `airlock-project.jsonc` has a `settings` key. The manifest header describes it as a per-project config overlay. `airlock config --overlay <file>` shows the effect of an overlay file (its keys have the same names as in the global file).

Example. An overlay file that lowers one budget:

```jsonc
{
  "token_budget": 1000
}
```

```powershell
airlock config --overlay D:\work\overlay.jsonc
```

```
token_budget = 1000 | default 2000 | project overlay  *
```

### Unknown and old keys

- An unknown key gives a warning with a suggestion, for example `unknown key 'token_budgt' (ignored); did you mean 'token_budget'?`.
- The old keys `defaults`, `sets`, `profiles`, `default_profile` and `enabled_sets` are still read as far as possible. Run `airlock config upgrade` to migrate them.

Example. An old file and its migration:

```jsonc
{
  "defaults": { "token_budget": 3000 },
  "profiles": { "dirty": { "role": "dirty" } }
}
```

After `airlock config upgrade`, the key `token_budget` is a top-level key with the value `3000`. The old blocks stay as comments.

Example. The warnings for the old file above:

```
warning: <path>\config.jsonc: old key 'defaults' is <note>; run `airlock config upgrade`
warning: <path>\config.jsonc: unknown key 'defaults.token_budgt' (ignored); did you mean 'token_budget'?
```

## Every key

The keys are in seven groups. The type `path` means text (a path) or `null`. Use forward slashes in paths.

### Meta

| Key | Type | Default | Meaning |
|---|---|---|---|
| `config_version` | int (0 or more) | `1` | Version of the file layout. `airlock config upgrade` sets it. Never change it by hand. |

Example. A change by hand is refused:

```powershell
airlock config --set config_version 2
```

```
airlock: config_version is set by `airlock config upgrade`
```

### Locations

| Key | Type | Default | Meaning |
|---|---|---|---|
| `ghidra_dir` | path | `null` | Folder of the Ghidra install (the folder that holds `ghidraRun.bat`). Set it once after install. A dirty session needs it. A clean session does not. |
| `jdk_dir` | path | `null` | Folder of the JDK that runs Ghidra. If set, airlock gives it to PyGhidra as the Java home and PyGhidra does not search. `null` means PyGhidra finds Java by itself: `java` on the PATH or `JAVA_HOME`, then the search of Ghidra (`LaunchSupport`). `airlock doctor` checks only `java` on the PATH and gives a warning, not an error, when `jdk_dir` is `null` and the PATH has no Java. Set `jdk_dir` when the PATH has no Java 21 or newer. |
| `ilspycmd` | path | `null` | Path of `ilspycmd.exe` (version 11.2 or newer, a single file with no .NET runtime). `airlock doctor --fix` downloads it. Used to decompile .NET code. Optional. |
| `idr_kb_dir` | path | `null` | Folder with IDR knowledge bases (`kb2010.bin`, `syskb2012.bin` and so on) that name Delphi RTL and VCL functions. 32-bit files go in the folder or its `x86` subfolder. 64-bit files go in its `x64` subfolder. Optional. |
| `delphi_sigdb_dir` | path | `null` | Folder with the Delphi signature databases built by `airlock delphi-sigs build` (`30-32.sigdb` and so on) or `airlock delphi-sigs rtti-build` (`rtti-30-32.sigdb`). `null` means the `sigdb` folder in the data directory. |
| `warp_dir` | path | `null` | Folder with Binary Ninja WARP libraries of the Delphi RTL (`delphi-rtl-core-11.warp` and so on) from the delphinja project. They name Delphi functions of 32-bit programs after the signature databases. `null` means the `warp` folder in the data directory. |
| `index_dir` | path | `null` | Folder for logs, cursors and caches that belong to no project. `null` means `%LOCALAPPDATA%/airlock`. |
| `projects_root` | path | `null` | Folder that holds one folder per analysed program. `null` means `%USERPROFILE%/airlock-projects`. Must be an absolute path on a local disk. |

Example. Keys of the optional tools:

```jsonc
"ilspycmd": "C:/Users/<user>/AppData/Local/airlock/tools/ilspycmd.exe",
"idr_kb_dir": "D:/re/idr",
"delphi_sigdb_dir": "D:/re/sigdb",
"warp_dir": "D:/re/warp"
```

With `idr_kb_dir` set to `D:/re/idr`, the 32-bit files are in `D:/re/idr` or `D:/re/idr/x86`. The 64-bit files are in `D:/re/idr/x64`. Set the keys with `airlock config --set`, for example `airlock config --set idr_kb_dir D:/re/idr`.

Example. Keys of the main folders:

```jsonc
"ghidra_dir": "C:/Tools/ghidra_12.1.4_PUBLIC",
"jdk_dir": "C:/Program Files/Eclipse Adoptium/jdk-21.0.5.11-hotspot",
"projects_root": "D:/re/projects",
"index_dir": "D:/re/data"
```

### Response size

| Key | Type | Default | Meaning |
|---|---|---|---|
| `token_budget` | int (1 or more) | `2000` | Size limit of one response, in tokens, for list tools and outlines. Raise it if answers end too early. Lower it to save context. |
| `function_budget` | int (1 or more) | `10000` | Size limit of one response of the `function` tool (decompiled C), in tokens. |
| `max_budget` | int (1 or more) | `32000` | Upper limit for the `budget` argument that a single call may ask for. |
| `detail` | enum | `"brief"` | How much detail tools return. `brief` is the answer only. `full` adds wider context. `evidence` adds how each fact was found. Use `full` or `evidence` while you debug the analysis. |

Example: give a call more room.

```
function(target="CMainFrame::OnFileOpen", budget=20000)
```

A call that asks for more than `max_budget` is capped at `max_budget`. See [Output Conventions](Output-Conventions).

Example. Set the three size keys and the detail level:

```jsonc
"token_budget": 3000,
"function_budget": 15000,
"max_budget": 64000,
"detail": "full"
```

An unknown value of `detail` is refused:

```
airlock: detail must be one of brief, full, evidence (got 'long')
```

### Decompiler

| Key | Type | Default | Meaning |
|---|---|---|---|
| `decompile_timeout_s` | int (1 or more) | `60` | Time limit, in seconds, for one decompile that you request. Raise it for very large functions. |
| `decompile_timeout_max_s` | int (1 or more) | `600` | Upper limit, in seconds, for one decompile that you request. See the formula below. A function that still fails is shown as a block listing. |
| `bulk_decompile` | enum | `"background"` | When all functions get decompiled. `background` does it after analysis, while you work. `lazy` decompiles only what you ask for. Set `lazy` on a slow computer or to keep the CPU free. |
| `bulk_decompile_timeout_s` | int (1 or more) | `15` | Time limit, in seconds, for one function in the background pass. A function that times out is retried with `decompile_timeout_s` on the first function request. |
| `decompile_cpu_min` | float (above 0, at most 1) | `0.5` | Share of the processors that the background pass uses while analysis or a request runs. Lower it if the computer is slow while you work. |
| `decompile_cpu_max` | float (above 0, at most 1) | `0.75` | Share of the processors that the background pass uses while nothing else runs. Must not be below `decompile_cpu_min`. Raise it to finish the pass sooner. |
| `session_wait_s` | int (0 or more) | `120` | Time, in seconds, that a request waits when the worker analyses another project. Then it fails with the expected wait. `0` means no waiting. |

The time limit of the first decompile attempt for one function follows this formula. The size is the size of the function in bytes.

```
top     = max(decompile_timeout_s, decompile_timeout_max_s)
extra   = max(0, size - 8192) * 6 // 1024
timeout = min(top, decompile_timeout_s + extra)
```

A function of 8 KB or less gets `decompile_timeout_s`. Above 8 KB, the limit grows by 6 seconds for each KB, up to `top`. If the attempt times out, airlock tries once more with relaxed decompiler limits and `min(top, 2 * timeout)` seconds. The background pass uses `bulk_decompile_timeout_s` instead. The tool `dotnet_decompile` uses `max(30, decompile_timeout_s)`.

Example with the defaults (60 and 600). A function of 100000 bytes gets `extra = (100000 - 8192) * 6 // 1024 = 537` and `timeout = min(600, 60 + 537) = 597` seconds. A function of 200000 bytes reaches the upper limit: `min(600, 60 + 1123) = 600` seconds.

Example. Raise both limits for very large functions:

```jsonc
"decompile_timeout_s": 120,
"decompile_timeout_max_s": 1200
```

Example. Tighten the background pass and the share of the processors:

```jsonc
"bulk_decompile_timeout_s": 30,
"decompile_cpu_min": 0.25,
"decompile_cpu_max": 0.5,
"session_wait_s": 0
```

With `session_wait_s` set to `0`, a call that arrives while another project is in analysis fails at once:

```
error busy: the worker is indexing project 'other' (app.exe); about 41 s left there, waited 0 s. details in logs\worker.log.
```

Example: a slow computer.

```jsonc
"bulk_decompile": "lazy",
"decompile_cpu_min": 0.25,
"decompile_cpu_max": 0.5
```

### Analysis

| Key | Type | Default | Meaning |
|---|---|---|---|
| `analysis_timeout_min` | int (1 or more) | `60` | Time limit, in minutes, for the analysis of one binary. Raise it for very large binaries. |
| `decompiler_parameter_id` | bool | `true` | `true` runs the Ghidra Decompiler Parameter ID once after analysis when many functions have no calling convention. It sets `__thiscall`, `__stdcall` and parameter types (about 6 ms per function). Set `false` to skip it on very large binaries. airlock then guesses conventions from the instructions only. |
| `analysis_s_per_code_mb` | float (above 0) | `170` | Seconds of analysis per megabyte of code (the function count of a binary counts as code size, about 9000 functions per MB). A prior for the time estimates. It is refined from the binaries that the project measured. |
| `analysis_overhead_s` | float (0 or more) | `6` | Fixed seconds per binary for import, extraction and linking, whatever its size. A prior for the time estimates. It is refined from the measured binaries. |
| `jvm_max_memory` | text or `null` | `null` | Maximum memory of the Java process, for example `"8G"`. The pattern is digits and one of `k`, `m`, `g` (any case). `null` means the Ghidra default. Set it when Ghidra runs out of memory (`error out_of_memory`). |

Example:

```jsonc
"jvm_max_memory": "8G",
"analysis_timeout_min": 120
```

Example. Skip the parameter ID pass and set the priors of the time estimates:

```jsonc
"decompiler_parameter_id": false,
"analysis_s_per_code_mb": 120,
"analysis_overhead_s": 8
```

Example. An out of memory error and its fix:

```
error out_of_memory: <text>. Raise defaults.jvm_max_memory and restart. details in logs\worker.log.
```

```powershell
airlock config --set jvm_max_memory 12G
```

A value such as `12GB` does not match the pattern (digits and one of `k`, `m`, `g`) and is refused with `airlock: jvm_max_memory must be text such as 8G, or null`.

### Notes and maps

| Key | Type | Default | Meaning |
|---|---|---|---|
| `mermaid` | bool | `false` | `true` also writes Mermaid charts to the dirty `diagrams` folder after each map update. |
| `mirror_notes_to_ghidra` | bool | `true` | `true` also stores agent notes as plate comments in the Ghidra project. Set `false` to keep notes only in the index. |

Example:

```powershell
airlock config --set mermaid true
airlock config --set mirror_notes_to_ghidra false
```

```
mermaid = true
mirror_notes_to_ghidra = false
```

### Tools

| Key | Type | Default | Meaning |
|---|---|---|---|
| `allow_writes` | bool | `true` | `false` hides every tool that changes the Ghidra project (the `annotate` set). A clean session never has write tools. |
| `require_spec_review` | bool | `false` | `true` means an agent cannot set a spec to `final` or publish specs by itself. The user approves in the client (a prompt, when the client supports elicitation), or a person runs `airlock spec-approve <project>`. |
| `disabled_sets` | list of names | `["delphi", "dotnet"]` | Sets of tools to hide. |
| `disabled_tools` | list of names | `["patch_bytes"]` | Tools to hide. |

## Profiles and roles

airlock has two profiles, and each profile has one `role`:

| Profile | `role` | What the session can do |
|---|---|---|
| `dirty` | `dirty` | Analyse code and write specifications. This is the default. |
| `clean` | `clean` | Read specifications only. |

The command line picks the profile: `airlock serve --profile clean`. The names are fixed. Any other name gives `profile '<name>' is not defined (use 'dirty' or 'clean')`. See [MCP Client Setup](MCP-Client-Setup#profiles-dirty-and-clean).

Rules for the tool list of a profile:

- A clean profile only ever gets the clean-safe tools: `spec_read`, `spec_list`, `spec_export`, `projects`, `project_open` and `project_info`. The loader enforces this. `disabled_tools` and `disabled_sets` can only remove more.
- A clean profile has `allow_writes` forced to `false`.
- A dirty profile gets every tool that the config does not hide.
- Nothing that a clean profile can reach may return decompiled code, assembly, addresses, bytes, notes or provenance. See [Clean-Room Workflow](Clean-Room-Workflow).

The old `profiles` block of earlier config files is replaced by `disabled_tools` and `disabled_sets`. Run `airlock config upgrade` to migrate it.

Example. Show the values for the clean role, then check an old file with `--dry-run`:

```powershell
airlock config --profile clean
airlock config upgrade --dry-run
```

The first command prints the same table as `airlock config`. For the second command, see [Upgrade the config file](#upgrade-the-config-file).

## Tool sets: `disabled_sets` and `disabled_tools`

Tools are chosen by deny lists. A new version of airlock adds its tools without a change to your file.

The sets are: `core`, `types`, `annotate`, `cpp`, `delphi`, `dotnet`, `resources`, `dataflow`, `fileformat`, `spec_write`, `spec_read`, `map` and `admin`. See [Tools Overview](Tools-Overview).

Off by default: the sets `delphi` and `dotnet` and the tool `patch_bytes`.

In the generated file, every set and tool is one line. A line with no `//` hides the item. A line that starts with `//` shows it. For example, to show `patch_bytes` again, comment its line out. To hide `constants`, remove the `//` in front of it.

```jsonc
"disabled_sets": [
  // "core",
  // "types",
  "delphi",      // Delphi metadata. Off by default.
  "dotnet",      // .NET metadata. Off by default.
],
"disabled_tools": [
  "patch_bytes", // Write raw bytes into the program. Off by default.
  "constants",   // you can add a tool here to hide it
],
```

Example. A file with one entry of each kind and the warnings that the startup gives:

```jsonc
"disabled_tools": ["project_info", "no_such_tool"],
"disabled_sets": ["no_such_set"]
```

```
config: project_info is always on and cannot be disabled (ignored)
unknown tool 'no_such_tool' in disabled_tools (ignored)
unknown set 'no_such_set' in disabled_sets (ignored)
```

Always on (cannot be disabled): `spec_read`, `spec_list`, `index_status`, `program_scan`, `project_create`, `projects`, `project_open` and `project_info`. If you list one of these, or a set that holds only these, airlock ignores the entry and warns: `config: <tool> is always on and cannot be disabled (ignored)`. An unknown name gives `unknown tool '<name>' in disabled_tools (ignored)` or `unknown set '<name>' in disabled_sets (ignored)`.

Turn on the Delphi and .NET sets, then restart the client:

```powershell
airlock config --set disabled_sets "[]"
```

Turn on only the .NET set:

```powershell
airlock config --set disabled_sets delphi
```

Hide the set `cpp` for a program that has no C++:

```powershell
airlock config --set disabled_sets delphi,dotnet,cpp
```

```
disabled_sets = ["delphi", "dotnet", "cpp"]
```

## Write control: `allow_writes`

The tools of the set `annotate` (`rename`, `retype`, `comment`, `annotate`, `struct_define`, `patch_bytes`) change the Ghidra project. They are hidden when `allow_writes` is `false`. The startup log then says `'<name>' hidden: allow_writes is off`.

```powershell
airlock config --set allow_writes false      # read-only session
airlock config --set allow_writes true
```

If a tool is called while writes are off, it gives:

```
error writes_disabled: allow_writes is off in config.jsonc.
```

The startup log line of a hidden tool is `'rename' hidden: allow_writes is off`. A call from a clean session gives `error wrong_role: write tools are not available in a clean-room session.`

 `patch_bytes` also needs to be off the `disabled_tools` list. See [Tools: Annotate](Tools-Annotate).

## Spec review: `require_spec_review`

With `require_spec_review` set to `true`, `spec_write` with `status=final` and `spec_export` return `error needs_approval`. A person reads the specs and approves them, in one of two ways. The error without an approval:

```
error needs_approval: config require_spec_review is on; the user must approve final specs with `airlock spec-approve myproject`.
```

```powershell
airlock spec-approve myproject --yes
```

```
approved 1; published 1 specs to <projects_root>\myproject\clean\specs
```

Way 1 is the command above. Way 2 needs a client with elicitation: the tool asks the user in the client. The user accepts the prompt with `approve` checked. Then `spec_write` with `status=final` stores the spec, and `spec_export` publishes the reviewed specs. A decline, a cancel, or a client without elicitation gives the error above. No tool parameter can approve. The prompt works in both protocol eras: with the protocol 2026-07-28 or later the tool returns an "input required" result and the client calls it again with the answer (see [Clean-Room Workflow](Clean-Room-Workflow#two-protocol-eras)).

Example. The user accepts the prompt of `spec_export`. The audit table gets a row with profile `person`, tool `spec_approve`, and the detail `file-format/header v2 via elicitation`.

See [CLI Reference](CLI-Reference#airlock-spec-approve) and [Clean-Room Workflow](Clean-Room-Workflow#approval-by-the-user-in-the-client-elicitation).

## Budgets

Three keys set the size of a response. A call can pass `budget=` to ask for another size, up to `max_budget`.

| Where the limit applies | Key | Default |
|---|---|---|
| List tools and outlines | `token_budget` | 2000 |
| `function` | `function_budget` | 10000 |
| A single call with `budget=` | `max_budget` | 32000 |

A capped result ends with `… N more lines. cursor=<id>`. See [Output Conventions](Output-Conventions).

Example. A call with `budget=` above `max_budget` is capped. The last line of a long answer and the follow-up call:

```
… 412 more lines. cursor=c_7f3a
```

```
function(cursor="c_7f3a")
```

A cursor that is unknown or old gives `error bad_cursor: cursor 'c_dead' is unknown or expired.`

## The `airlock config` commands

| Command | Effect |
|---|---|
| `airlock config` or `airlock config show` | Shows every key with value, default and source. |
| `airlock config --set KEY VALUE` | Validates and converts the value. Writes it into the file and keeps the comments. Reads the file back. Restores the file if the result is not valid. |
| `airlock config --unset KEY` | Comments the key out again with its default. |
| `airlock config validate` | Checks types, ranges and unknown keys. |
| `airlock config upgrade` | Brings the file to the built-in layout. |
| `airlock config upgrade --dry-run` | Prints the diff and writes nothing. |

Options: `--overlay <file>` includes a project overlay file. `--profile dirty|clean` shows the values for one role. The full list is in [CLI Reference](CLI-Reference#airlock-config).

### Show

```powershell
airlock config
```

Each line is `key = value | default <default> | <source>`. A `*` at the end of a line marks a value that differs from the default. The source is `built-in`, `global file` or `project overlay`. Sample lines:

```
[Locations]
ghidra_dir = "C:/Tools/ghidra_12.1.4_PUBLIC" | default null | global file  *
jdk_dir = null | default null | built-in
[Response size]
token_budget = 2000 | default 2000 | built-in
function_budget = 10000 | default 10000 | built-in
...
[Tools]
allow_writes = true | default true | global file
disabled_sets = ["delphi", "dotnet"] | default ["delphi", "dotnet"] | global file
(* differs from the default)
```

### Set

Values are converted to the type of the key. A list can be a JSON list or a comma-separated text. `null` is allowed for keys that accept it.

```powershell
airlock config --set token_budget 3000
airlock config --set bulk_decompile lazy
airlock config --set jvm_max_memory 8G
airlock config --set disabled_tools "patch_bytes,constants"
airlock config --set jdk_dir null
```

Output:

```
token_budget = 3000
```

A bad value is refused and the file stays as it was. If the new value makes the file invalid after the write, the output is `set failed (file restored)`. The exit code of a refusal is 2:

```
airlock: bulk_decompile must be one of lazy, background (got 'never')
airlock: unknown key 'token_budgt'; did you mean 'token_budget'?
airlock: config_version is set by `airlock config upgrade`
```

If no config file exists, `--set` writes the default file first.

### Unset

```powershell
airlock config --unset token_budget
```

Output: `token_budget: back to the default`. If the key was not set, the output is `token_budget: was not set`.

### Validate

```powershell
airlock config validate
```

Output: `config ok`. Otherwise one line per problem. A line that starts with `error` gives exit code 1. A warning (for example an unknown key) does not.

```
warning: C:\Users\<you>\AppData\Roaming\airlock\config.jsonc: unknown key 'token_budgt' (ignored); did you mean 'token_budget'?
error: decompile_cpu_min must not exceed decompile_cpu_max
```

### Upgrade the config file

A new version of airlock can know more keys than your file. The upgrade adds the missing keys with their comment blocks and sets `config_version`. It follows these rules:

- A key that is neither active nor commented out in your file is new. It is added before the closing brace.
- A commented-out key was removed on purpose. It is never touched.
- Old files with `defaults`, `sets` and `profiles`: values that differ from the default become top-level keys. Tools and sets that you removed become `disabled_tools` and `disabled_sets`. The old blocks stay as comments.
- Nothing that you wrote is deleted or reordered.
- A backup `config.jsonc.bak` is written first. If the result does not parse and resolve, nothing is written. If the upgrade would hide a tool that you used, it stops with `upgrade would hide tools you use: <names>`.

```powershell
airlock config upgrade --dry-run
```

```
--- config.jsonc (current)
+++ config.jsonc (upgraded)
@@ ... @@
+  // === Added by airlock config upgrade (config_version 1) ===
...
# dry run: keys: <added keys>
```

```powershell
airlock config upgrade
```

```
upgraded C:\Users\<you>\AppData\Roaming\airlock\config.jsonc to config_version 1; backup C:\Users\<you>\AppData\Roaming\airlock\config.jsonc.bak
keys: <added keys>
```

If the file is current: `<path>: already up to date (config_version 1)`. If the file does not exist: `<path> does not exist; run `airlock init``.

Example. The refusal when the upgrade would hide a tool that you used:

```
upgrade would hide tools you use: <names>
```

`airlock doctor` and `airlock serve` warn when the file is older than the built-in layout: `version 0 < 1; N tools/keys missing; run airlock config upgrade`. `airlock doctor --fix` runs the same upgrade.

## Common settings

Large binaries:

```jsonc
"jvm_max_memory": "12G",
"analysis_timeout_min": 180,
"decompile_timeout_max_s": 1200
```

Small context budget:

```jsonc
"token_budget": 1000,
"function_budget": 5000
```

Read-only analysis with review of every specification:

```jsonc
"allow_writes": false,
"require_spec_review": true
```

## Related pages

- [CLI Reference](CLI-Reference)
- [Installation](Installation)
- [Troubleshooting](Troubleshooting)
