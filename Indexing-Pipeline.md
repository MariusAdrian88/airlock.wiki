Ghidra analysis and decompilation are slow. airlock does this work once, stores the result in the SQLite index, and then answers tool calls from the index. This page follows a program from the first scan to a ready index.

## Overview

```mermaid
flowchart TD
    A["program_scan<br/>light scan, no JVM"] --> B["project_create<br/>pick option A-D"]
    B --> C["Queue<br/>core, own_plugin, rest by size"]
    C --> D["importing<br/>Ghidra import"]
    D --> E["analysing<br/>Ghidra auto-analysis"]
    E --> F["extracting<br/>functions, imports, exports, strings, edges"]
    F --> G["finishing<br/>framework tables, missing functions,<br/>links, features, map"]
    G --> H["ready"]
    H --> I["Background decompile pass"]
    C -. ".NET IL-only assembly" .-> J["extracting<br/>dnfile metadata, no Ghidra"]
    J --> G
```

A binary moves through these states: `queued`, `importing`, `analysing`, `extracting`, `finishing`, `ready`. On failure the state is `error`. `index_status` shows the state of each binary.

## Step 1: light scan (`program_scan`)

The scan runs on the server with `pefile`. It starts no JVM. It takes seconds, even for 100 files.

For every file under the given folder (or the folder of the given executable) the scan reads:

- For PE files: bitness, code size (the sum of the executable sections), imports, export count, version info (`CompanyName`, `ProductName`), Rich header and CLI header (.NET).
- For other files: the count and size by extension. These are data-file candidates for the file-format tools.

The scan sorts each file into a group. The order of the checks is fixed.

| Group | Contents |
|---|---|
| `runtime` | Known compiler and framework runtimes (for example `msvcr*`, `mfc*`, `vcruntime*`, `ucrtbase`, `api-ms-*`). Found by name and vendor |
| `core` | The root executable plus the DLLs it imports from inside the program folder, when the vendor matches |
| `own_plugin` | Other DLLs and OCXs with the vendor of the root executable. They are loaded with `LoadLibrary`, so only the folder scan finds them |
| `third_party` | DLLs and OCXs with a different vendor |
| `separate_exe` | Other executables, drivers and installers in the folder |
| `system` | DLLs that are imported but not present in the folder (names only) |
| `data` | Non-PE files, by extension |

An example of the group of each file (names are placeholders):

```
app.exe               core          root executable
engine.dll            core          imported by app.exe, same vendor
codec.dll             own_plugin    same vendor, loaded with LoadLibrary
vendorlib.dll         third_party   other vendor
setup.exe             separate_exe  other executable in the folder
msvcr120.dll          runtime       compiler runtime, found by name
kernel32.dll          system        imported, not in the folder (name only)
data\sample.dat       data          not a PE file, counted by extension
```

The root executable is the one you name with `root_exe`. Otherwise it is the largest non-DLL executable in the top folder. The scan report says which and why. When two candidates are close, the report says `root unclear` and lists them. Example of the head line in both cases (the `score` text comes from the scan; names are placeholders):

```
C:\work\target | 12 PE, 40 data | root unclear: alpha.exe (score 1: largest code), beta.exe (score 0: none) — root_exe= picks one
```

The call that picks one root:

```
program_scan(path="C:\work\target", root_exe="alpha.exe")
```

### The options table

The scan prints cumulative options with the code size and an analysis-time estimate.

| Option | Contents |
|---|---|
| A. Core | `core` |
| B. Core + own plugins | A and `own_plugin` |
| C. + third party | B and `third_party` |
| D. Everything | C and `separate_exe` |

The `runtime` group is never analysed by default. Function ID signatures cover the runtime code.

A sample result (illustrative numbers):

```
C:\work\target | 12 PE, 40 data | root: app.exe (largest executable in the top folder)
A. Core | 3 files | 1.5 MB code | ~2 min | largest (added): app.exe 1.2 MB, engine.dll 0.3 MB
B. Core + own plugins | 9 files | 2.8 MB code | ~4 min | largest (added): codec.dll 0.8 MB
C. + third party | 11 files | 4.1 MB code | ~9 min | largest (added): vendorlib.dll 1.1 MB
D. Everything | 12 files | 4.6 MB code | ~11 min | largest (added): setup.exe 0.5 MB
runtime | 4 files | 1.0 MB code | not analysed by default
data: dat 31 (12.4 MB), cfg 6 (0.1 MB)
recommended: B (own plugins present)
```

The recommended option is B when own plugins exist, otherwise A.

### Time estimate

For each binary the estimate is:

```
estimate_seconds = analysis_overhead_s + work_MB * analysis_s_per_code_mb
```

| Part | Meaning | Default |
|---|---|---|
| `analysis_overhead_s` | Fixed seconds for import, extraction and linking | 6 |
| `analysis_s_per_code_mb` | Seconds for each megabyte of work | 170 |
| `work_MB` | The estimated function count divided by 9000 | from the scan |

The scan estimates the function count in one pass without disassembly. It counts the distinct targets of `call rel32` and `push imm32` that lie in code, the pointers into code found in data sections, and the exports. A binary without an estimate uses its code size in MB. Analysis time follows the function count better than the code size.

Worked example with the defaults. A binary has an estimated count of 18000 functions:

```
work_MB          = 18000 / 9000        = 2.0
estimate_seconds = 6 + 2.0 * 170       = 346 s   (about 6 min)
```

The two values are priors. After each binary finishes, airlock blends the prior with the measured times of the project. A single large binary cannot swing the model. The result is saved in the manifest key `queue`.

An IL-only .NET assembly counts as about 1 second.

## Step 2: project creation (`project_create`)

`project_create(path, name, option, add, remove)` works in an unbound session only.

1. **Name.** The name comes from the user. A call without a name returns `error need_name: the project name comes from the user.` The name is turned into a slug (letters, digits, `_` and `-`).
2. **Existing project.** A project with the same slug returns `error exists`.
3. **Scan.** The tool runs the scan. A folder without a PE file returns `error no_binaries`.
4. **No option yet.** When `option` is empty, the tool returns the scan table and one line, for example `option=A..D picks the files (recommended B); add= and remove= take comma lists`. Nothing is created.
5. **Selection.** The option gives a file list. `add=` adds files by path or unique file name. `remove=` removes files. An unknown option returns `error bad_option`. An unknown file returns `error bad_file`.
6. **Folders.** The tool builds the project in a temporary folder `.airlock-create-*` next to the project folders. It copies each selected file into `.airlock\artifacts\` under the SHA-256 of the copied bytes, and writes the manifest. Then it renames the temporary folder to the project name. If a copy fails, the tool returns `error create_failed` and leaves no project folder, so a second call with the same name works. A temporary folder older than 1 hour is left over from a crash, and the next `project_create` removes it.
7. **Deny rules.** The tool writes the deny-rule files in `clean\` (see [Clean-Room Workflow](Clean-Room-Workflow#deny-rule-files)).
8. **Queue.** The tool puts every selected PE file in the queue.
9. **Bind.** The session becomes a dirty session for the new project.

Examples of each step (the paths are placeholders). Calls and the first line of the answer:

```
project_create(path="C:\work\target", name="")
error need_name: the project name comes from the user.

project_create(path="C:\work\target", name="demo")        # name given, no option
(the scan table, then:) option=A..D picks the files (recommended B); add= and remove= take comma lists

project_create(path="C:\work\target", name="demo", option="B")   # when demo exists
error exists: project 'demo' already exists at C:\Users\you\airlock-projects\demo.

project_create(path="C:\work\docs", name="docs", option="A")     # no PE file
error no_binaries: no analysable executable found under C:\work\docs.

project_create(path="C:\work\target", name="demo", option="Z")
error bad_option: option 'Z' is not offered (options: A, B, C, D).

project_create(path="C:\work\target", name="demo", option="B", add="nosuch.dll")
error bad_file: 'nosuch.dll' is not a file of the scan (add=).

project_create(path="C:\work\target", name="demo", option="B", remove="app.exe")
error bad_file: 'app.exe' is not in the selection (remove=).    # only when app.exe is not in option B
```

A selection with `add` and `remove`:

```
project_create(path="C:\work\target", name="demo", option="A", add="plugins/codec.dll, vendorlib.dll", remove="engine.dll")
```

A sample response:

```
project demo created at C:\Users\you\airlock-projects\demo
option B: 12 files (9 executables), 2.8 MB code
root app.exe: importing; 8 other executables (8 queued)
deny rules for the clean folder written in C:\Users\you\airlock-projects\demo\clean
session dirty for demo: write notes and scratch files only under C:\Users\you\airlock-projects\demo\dirty
binaries: 0 ready, 9 queued
```

To add more files later, call `program_add`. It scans the folder again and queues only the new files:

```
program_add(option="C")
queued 2 files, 1.3 MB code, ~4 min: vendorlib.dll, helper.dll
```

`program_add` without arguments reports how many files each option would add. The tool `open_binary(project, path)` adds one single file to a project. Examples of the other answers (counts are placeholders):

```
program_add()
files not yet in the project per option: B +6, C +8

program_add(option="B")                    # every file of option B is already in the project
nothing to add: every file of the scan is already in the project.

program_add(option="Z")
error bad_option: option 'Z' is not offered (options: A, B, C, D).

program_add(files="nope.dll")
error bad_file: 'nope.dll' is not a file of the scan.

open_binary(project="demo", path="C:\work\target\helper.dll")
helper.dll ... status=analysing ... sha256:9f2c41ab...        # a file that is ready: "... status=ready ... already opened"
```

## Step 3: the queue

One worker handles one binary at a time. The queue order is:

1. Group `core`.
2. Group `own_plugin`.
3. All other groups. Within a group, the smaller code size goes first.

Example. A project with five files is queued in this order (sizes are code sizes, placeholders):

```
1. engine.dll     core         0.3 MB
2. app.exe        core         1.2 MB
3. codec.dll      own_plugin   0.8 MB
4. util.dll       third_party  0.1 MB
5. vendorlib.dll  third_party  1.1 MB
```

In each rank, the smaller code size goes first. The root executable has no special place: `engine.dll` runs before `app.exe` because it is smaller. All groups after `own_plugin` share one rank.

The queue runs on a background thread of the server. It never blocks the MCP calls. A session that needs the worker for another project goes first between jobs (see [Architecture](Architecture#server-side-view-of-the-worker)).

`ready` means that all index work for the binary is done. The background decompile pass runs after `ready` and has its own progress.

### States

| State | What happens |
|---|---|
| `queued` | Waits. `index_status` shows `waiting, position N of M` |
| `importing` | The worker opens the Ghidra project and imports the artifact. Imports of programs already in the project are linked first |
| `analysing` | Ghidra auto-analysis runs. Progress comes as `progress` events (percent, analyzers done, functions) |
| `extracting` | The server reads functions, imports, exports, strings and edges from the worker in pages |
| `finishing` | The work after extraction: framework tables, missing functions, links, features, map |
| `ready` | All index work is done |
| `error` | The step failed. The error text is stored and shown by `index_status` |
| `interrupted` | Shown when the server stopped while the binary was in a state before `ready`. It is queued again at the next open. If another airlock server process works on the binary now, `index_status` shows its status with the detail `owned by another server`, and this server does not queue it |

Tools work during `finishing`. They can see partial links or functions. A project counts a binary as ready only at `ready`.

Examples of the `index_status` lines for the states (placeholder names and numbers; the layout is the real one):

```
  queue: 1 importing, 5 queued | remaining ~12 min (6 s/binary + 170 s/MB)
  current: first.dll importing
  #1 first.dll importing: 3s
  #2 second.dll queued: waiting, position 1 of 5, est ~40s
  #3 engine.dll analysing: 62%, 12 analyzers done, 1500 functions, 74s
  #5 util.dll finishing: functions 1200/3769
  #6 codec.dll ready: 3769 functions, 2210 strings, 140 imports, 9000 edges; analysed in 2 min
  #7 old.dll error: <error text>
  #8 lib.dll interrupted: was analysing when the server stopped
```

A tool that needs a binary in another state than `ready` answers with the state:

```
error not_analysed: binary 'engine.dll' is analysing (62%, 12 analyzers done, 74s).
error not_analysed: binary 'old.dll' failed to index (<error text>).
```

A binary in `interrupted` is queued again by the first tool call that needs it. That call answers:

```
error not_analysed: binary 'app.exe' is queued (waiting, position 1 of 1, est ~40s; resumed after a server stop).
```

The Ghidra analysis time limit is `analysis_timeout_min` (default 60 minutes for one binary). A config that raises it for one project (the project overlay; see [Sessions and Projects](Sessions-and-Projects#project-overlay)):

```jsonc
"settings": { "analysis_timeout_min": 120 }
```

## Step 4: import and analysis

The worker imports the copy from `artifacts\` into the one Ghidra project of the project folder (`dirty\airlock_ghidra`). All binaries of a program live in one Ghidra project.

Before the analysis, the worker sets the external library paths of the new program to the programs already in the project. Imports then resolve to the exporting binary.

The analysis runs Ghidra auto-analysis. If the config key `decompiler_parameter_id` is `true` (the default), airlock runs Ghidra's Decompiler Parameter ID once afterwards when many functions have no calling convention. It costs about 6 ms for each function and sets `__thiscall`, `__stdcall` and parameter types.

You can cancel an analysis. The worker honours the cancel through the Ghidra task monitor.

Examples. The key `decompiler_parameter_id` in the config (the default is `true`) and the worker calls for one import and one analysis (placeholders for the paths):

```jsonc
{ "decompiler_parameter_id": false }
```

```json
{"id":7,"op":"import_binary","args":{"artifact_path":"C:\\Users\\you\\airlock-projects\\demo\\dirty\\.airlock\\artifacts\\41ab77c0","program_name":"engine_dll","project":"C:\\Users\\you\\airlock-projects\\demo\\dirty\\airlock_ghidra"}}
{"id":8,"op":"link_externals","args":{"links":[{"program":"engine_dll","libs":{"core.dll":"core_dll"}}]}}
{"id":9,"op":"analyze","args":{"program":"engine_dll","project":"C:\\Users\\you\\airlock-projects\\demo\\dirty\\airlock_ghidra","timeout_min":60,"parameter_id":true}}
```

The worker sets the external library paths (`link_externals`) of the new program to the programs of the project that exist already. The key of `libs` is the lowercase file name of a DLL. The value is the program name in the Ghidra project. A name that occurs twice in the project is left out. Imports of the new program then resolve to the exporting binary.

## Step 5: extraction

After the analysis, the server reads five kinds of data from the worker, one page at a time:

| Kind | Rows for each page |
|---|---|
| `functions` | 5000 |
| `imports` | 5000 |
| `exports` | 5000 |
| `strings` | 5000 |
| `edges` | 10000 |

A sample of the request that the server sends for one page:

```json
{"id":31,"op":"extract","args":{"program":"app.exe","kind":"functions","offset":0,"limit":5000,"project":"C:\\...\\dirty\\airlock_ghidra"}}
```

The worker replies with the column names, the rows, `done` or `next_offset`, the image base and the pointer size. The server writes the rows to the index in batches.

Extraction is idempotent. It first clears the derived rows of the binary (`clear_binary_data`). Notes, specs and agent features stay.

Example. The row counts of one binary around a second extraction (synthetic small binary):

```sql
SELECT (SELECT count(*) FROM function) AS functions, (SELECT count(*) FROM edge) AS edges,
       (SELECT count(*) FROM note) AS notes;
```

| When | functions | edges | notes |
|---|---|---|---|
| After the first extraction | 5 | 7 | 1 |
| During the second (after the clear) | 0 | 0 | 1 |
| After the second extraction | 5 | 7 | 1 |

The extraction needs several requests for a large binary. A page of the `edges` kind:

```json
{"id":36,"op":"extract","args":{"program":"app.exe","kind":"edges","offset":10000,"limit":10000,"project":"C:\\...\\dirty\\airlock_ghidra"}}
```

After the five kinds the server:

1. Stores the PE section ranges for the check of function-pointer tables.
2. Builds the call and reference edges and links string records to handler functions (`string_link`).
3. Rebuilds the full-text index (`fts`) for the binary.

## Step 6: the work in `finishing`

These steps run in this order. Each step is an extra: a failure writes a warning to `project.log` and the binary still becomes `ready`.

| Step (`index_status` text) | What happens |
|---|---|
| `tables` | The estimate model is refined from the measured time. For a mixed-mode .NET binary the metadata is read and bound to native methods. Export ordinals are fixed. PE resources are parsed (dialogs, menus, string tables, version info). The framework analyzers run (see below) |
| `functions d/n` | Entry points that Ghidra did not find are created as functions: MFC handlers, vtable targets, Delphi published methods and event handlers. The count shows `functions 1200/3769`. Direct call targets in no function are created too, in up to 5 rounds (see [below](#the-fix-up-pass-for-missing-functions-functions-dn)) |
| `Qt dispatch` | Qt method addresses and imported parent classes are resolved |
| `links` | Cross-binary edges are built: an import slot or thunk to the exporting function in another binary. Dynamic links (`LoadLibrary` and `GetProcAddress`) are added. The Ghidra external paths of earlier programs that import this binary are set |
| `features` | The feature index is derived and `PROJECT.md` of both sides is rewritten (on a background thread, merged for many binaries) |

A sample status line during this phase. The text after `finishing:` is the step that runs now (`tables`, `functions d/n`, `Qt dispatch`, `links`, `features`):

```
  #2 engine.dll finishing: tables
  #2 engine.dll finishing: functions 1200/3769
  #2 engine.dll finishing: Qt dispatch
  #2 engine.dll finishing: links
  #2 engine.dll finishing: features
```

A warning of a failed step in `project.log` (the text of the message is a placeholder). The binary still becomes `ready`:

```
2026-11-05 09:12:09,481 WARNING <step> failed for engine.dll: <error text>
```

### Framework analyzers

The analyzers read the stored PE file on the server. They need no JVM, except where noted.

| Analyzer | Writes | Pages |
|---|---|---|
| PE resources (`peres`) | `res_dialog`, `res_control`, `res_menu_item`, `res_string` | [Tools Resources and File Formats](Tools-Resources-and-File-Formats) |
| C++ / MFC (`cpp`) | `rtti_class`, `vtable_slot`, `msgmap_entry`, `mfc_class`, `mfc_map_entry` | [Frameworks CPP MFC](Frameworks-CPP-MFC) |
| Qt (`qt`) | `qt_class`, `qt_method`, `qt_prop`, `qt_enum`, `qt_connect`; method addresses use the worker | [Frameworks Qt](Frameworks-Qt) |
| Delphi / FPC (`delphi`) | `dl_*` tables, and names for library routines from IDR, signature databases and WARP libraries | [Frameworks Delphi](Frameworks-Delphi) |
| .NET (`dotnet`) | `dn_*` tables, with `dnfile` | [Frameworks DotNet](Frameworks-DotNet) |

Toolchain detection (`pefile`, no JVM) decides which analyzers matter. The order of the checks: .NET (CLI header), NativeAOT (export), Free Pascal (version string), Delphi (`TPF0` resource), Qt (`Qt5Core` or `Qt6Core` import), MSVC (Rich header or runtime imports), otherwise `unknown`.

Examples of the detection result for four files (placeholders for the names). The result is the column `binary.toolchain`:

```
app.exe       CLI header present                         -> dotnet
viewer.exe    imports Qt6Core.dll                        -> qt
editor.exe    resource TPF0 in the PE                    -> delphi
tool.exe      Rich header, imports msvcr120.dll          -> msvc
```

A query on the index shows what an analyzer wrote. This query lists the first rows of the C++ analyzer (the names are synthetic):

```sql
SELECT name, vtable_addr, bases FROM rtti_class ORDER BY name LIMIT 2;
```

| name | vtable_addr | bases |
|---|---|---|
| CAppDoc | 4784128 | CDocument |
| CMainFrame | 4784256 | CFrameWnd |

Some analyzers change names in the index. A function that an analyzer names has `name_state = recovered`.

### The Delphi RTL pass (worker)

The worker runs one more pass for 32-bit Delphi programs (`worker/ghidra_ops/delphirtl.py`). It runs in the same transaction as the Pascal string and register-prototype passes, after the register prototypes (`pascalconv`) are set. It works by code shape and needs no name:

| Step | Result in Ghidra |
|---|---|
| `DynArraySetLength` thunk | A stack parameter for the pushed length, and the varargs flag |
| Routines that return a compare in the flags | A `bool` in ZF (equality), or a `/airlock/cmpflags` struct with `cf`, `zf`, `sf`, `of` (ordered compares) |
| Nested procedures | The last parameter is named `parent_frame` and typed as a pointer to a struct of the frame of the parent. The nested procedure and its parent get a plate comment |

The pass is idempotent: a function that the pass changed has a user-defined signature, and a nested procedure has a parameter named `parent_frame`. It stores its version in the program options (`delphi_strings`). A project with an older version runs the pass again. See [Frameworks Delphi](Frameworks-Delphi#calls-of-runtime-routines-in-the-decompiled-c). The naming of RTL routines by the IDR files is in [Delphi Databases](Delphi-Databases#idr-knowledge-bases).

### The fix-up pass for missing functions (`functions d/n`)

The step `functions d/n` creates functions where Ghidra made none. A direct call that goes to an address in no function is also a candidate. The step works in rounds:

1. **Round 1.** It sends all candidates to Ghidra in chunks of 500 addresses. Each chunk is one transaction and one save. The status line shows `functions d/n` for this round.
2. **The read-back.** When round 1 created functions, airlock reads the functions and the edges of the binary again from the Ghidra project, and builds the links again.
3. **More rounds.** The new functions call other routines that have no function yet. airlock looks for direct call targets in no function that no earlier round tried. It sends only these addresses. After each round that created functions, it reads the binary again. It does at most 4 more rounds (`MAX_ROUNDS` = 4).
4. **The end.** The step stops when a round creates no function, when no new call target is left, or after round 5 (the first round and 4 more). It then stores the summed counts and the version of the pass (`fnfix_version`, now 7).

One target in the tests had 97 call targets in no function after one round. After the rounds, 6 were left. The log line of the step sums all rounds (the numbers are a placeholder):

```
2026-11-05 09:12:09,481 INFO missing functions of engine.dll: 412 of 530 created, 3 failed (38s)
```

`requested` is the sum of the addresses of all rounds. An address is never sent twice, so a call target that Ghidra cannot turn into a function (a `failed` or `skipped` address) does not start a new round.

The version 7 of the pass is new. A binary that was indexed with a lower version (6 and below) runs the pass again, with the rounds, at the next staleness check (see [Staleness and resume](#staleness-and-resume)). You can start it by hand with the tool `reindex`:

```
reindex(scope="stale")
```

The scope `stale` runs the missing-function step for each ready binary whose stored `fnfix_version` is lower than the code. The status of the run shows `functions d/n` again. See [Storage and Index](Storage-and-Index) for the key `fnfix_version:<id>`.

## .NET assemblies

An IL-only .NET assembly (also a ReadyToRun image) is read with `dnfile` on the server. It does not use Ghidra and does not wait in the Ghidra queue for analysis. Its states are `extracting`, `finishing`, `ready`. It takes about 1 second. A mixed-mode assembly (managed and native code) takes the Ghidra path and is also read with `dnfile`.

A single-file bundle is unpacked: each assembly in the bundle becomes a binary named `host.exe!entry.dll` in the manifest. An apphost is reported but not analysed unless you add it.

Example of the manifest entries for a bundle and the states of the two paths (placeholders; the `managed` flag marks an IL-only file):

```jsonc
"files": [
  { "path": "host.exe!lib.core.dll", "group": "core", "kind": "pe", "state": "ready", "managed": true },
  { "path": "host.exe!app.main.dll", "group": "core", "kind": "pe", "state": "ready", "managed": true }
]
```

```
  #1 app.main.dll extracting          (IL-only: dnfile, no Ghidra, about 1 s)
  #2 mixed.dll analysing: 40%, 6 analyzers done, 800 functions, 20s    (mixed mode: Ghidra path, then dnfile)
```

## Step 7: decompilation

Decompilation is controlled by the config key `bulk_decompile`.

| Value | Behaviour |
|---|---|
| `background` (default) | After a binary is `ready`, airlock decompiles all its functions in parallel and caches the result. `function`, feature entry points and full-text search over C are then fast |
| `lazy` | A function is decompiled on the first `function` request and then cached |

Examples. The mode in the config, and the effect on the first `function` call for a function that has no cache row (the `lazy` call needs the worker; the `background` call reads the row):

```jsonc
{ "bulk_decompile": "lazy" }
```

```sql
-- background: after ready, the pass fills the table
SELECT status, count(*) FROM decomp GROUP BY status;
```

| status | count(*) |
|---|---|
| ok | 3690 |
| timeout | 8 |
| error | 2 |

### The background pass

The server runs one pass for one binary at a time:

1. It waits until the analysis queue is idle. Analysis has priority. A pass that already runs continues at the lower CPU share.
2. It plans: functions without a valid cache row, feature entry points first, then by caller count, then by address.
3. It sends one `bulk_decompile` request to the worker with that order.
4. It writes the `decompile_results` events to the index in batches until the final `decompile_progress` event.

The pass skips thunks, external functions and binaries of the group `runtime`. It resumes after a server restart. It runs only for the project that a session is bound to. While a session is bound to another project, `index_status` says `background pass waits until a session opens <project>`.

Example of the plan order. The plan holds only the functions without a valid cache row, in this order:

```
1. entries of the feature "settings-load"       (feature entry points first)
2. functions with the most callers
3. the rest, by address
```

Example of a stale row that the plan includes again, after a rename of the callee:

```sql
SELECT f.name, f.version, d.fn_version FROM function f JOIN decomp d ON d.function_id = f.id WHERE d.fn_version <> f.version;
```

| name | version | fn_version |
|---|---|---|
| main | 1 | 0 |

Example of the lines of `index_status` for the pass (the `decompiled` text is the real layout, the numbers are placeholders):

```
  #1 app.exe ready: 3769 functions, 2210 strings, 140 imports, 9000 edges; decompiled 1200/3700, 41.0 fn/s, threads 6 of 16 (stale 1) timeouts 8; links out 12 in 0; analysed in 2 min
  background pass waiting for analysis
  background pass waits until a session opens demo
```

Time limits:

| Key | Default | Meaning |
|---|---|---|
| `bulk_decompile_timeout_s` | 15 | Limit for one function in the background pass |
| `decompile_timeout_s` | 60 | Limit for one function you request |
| `decompile_timeout_max_s` | 600 | Upper limit for the adaptive limit |
| `decompile_cpu_min`, `decompile_cpu_max` | 0.5, 0.75 | CPU shares (see [Architecture](Architecture#decompiler-threads)) |

### Large functions

A function that timed out in the background pass is decompiled on its first request with an adaptive limit. The code is `adaptive_timeout` in `server/tools/core.py`. The function size is `function.size` in bytes:

```
extra   = max(0, size - 8192) * 6 // 1024        (6 seconds for each KB beyond 8 KB)
timeout = min(top, decompile_timeout_s + extra)
top     = max(decompile_timeout_s, decompile_timeout_max_s)
```

Worked example with the defaults (60 and 600):

| Function size | extra | First attempt |
|---|---|---|
| 6 KB (6144 bytes) | 0 s | 60 s |
| 40 KB (40960 bytes) | 192 s | 252 s |
| 120 KB (122880 bytes) | 672 s | 600 s (the cap) |

If that attempt times out or ends with a limit message, one more attempt runs with raised instruction and payload limits (1,000,000 instructions, 200 MB) and twice the time (still capped). If the second attempt also times out, the tools that need C text return:

```
error decompile_timeout: CAppDoc::Load: Decompiler timed out. The limit is decompile_timeout_max_s=600 in config.jsonc.
```

A function that still fails is not an error for `function view=c|both`. The answer is one note line (`// decompile failed: ...`) and one line for each basic block, built from the disassembly:

```
// decompile failed: Decompiler timed out. Block listing:
0x00401000 [12 insns] calls CAppDoc::Load, FUN_00402210; refs "settings.ini" -> JNZ LAB_0040102c
```

The block listing is not cached as C. The timeout row stays, so the next request shows the listing again. `retry=true` decompiles again. A result that Ghidra ended early keeps its text and gets a last line `// partial decompile`. Tools that need C text (`retype` excerpt, `dataflow`) return `error decompile_timeout`.

Examples of the other cases:

```
function(target="CAppDoc::Load", retry=true)          # decompile again, ignore the stored timeout row
...
  return;
// partial decompile                                   # last line of a result that Ghidra ended early
```

```sql
SELECT function_id, fn_version, status, substr(error, 1, 40) FROM decomp WHERE status <> 'ok';
```

| function_id | fn_version | status | substr(error, 1, 40) |
|---|---|---|---|
| 412 | 0 | timeout | Decompiler timed out |

Failures of the worker itself (`no_program`, `worker_exited`, a timeout of the request) are never stored in `decomp`. `function` retries once after such a failure. The answer after a second failure (placeholder text):

```
error worker_exited: worker process exited. details in logs\worker.log.
```

### What the decompile also stores

Each decompile writes `ast_node` rows from the decompiler's markup tree. Each call or string reference in the C text maps to an instruction address. This lets airlock annotate calls and strings in the output.

Example. The C text `void main(void)\n{\n  OnFoo();\n  FUN_00401200();\n  return;\n}\n` gives two rows. `start_off` and `end_off` are character offsets in the text. `address` is the call site and `target` is the callee (synthetic data):

```sql
SELECT kind, start_off, end_off, address, target, text FROM ast_node;
```

| kind | start_off | end_off | address | target | text |
|---|---|---|---|---|---|
| call | 20 | 25 | 4198416 | 4198656 | OnFoo |
| call | 31 | 43 | 4198416 | 4198912 | FUN_00401200 |

The `function` tool then prints the callee address after the name: `OnFoo/*0x00401100*/();`.

## Invalidation

A cached `decomp` row is valid only when `fn_version` and `analysis_profile` match. airlock recomputes a stale row on the next request. It does not do this eagerly.

`function.version` is raised by these changes:

| Change | Functions affected |
|---|---|
| Rename a function | The function and its direct callers |
| Change signature or calling convention | The function and its direct callers |
| Retype a parameter | The function and its direct callers |
| Retype a local | The function |
| Change a struct or field | Every function whose cached text names the struct |
| Comment, or plate-comment mirror of a note | The function |
| Rename a global | The functions that reference it |
| `patch_bytes` | The functions that overlap the patched range |

Direct callers include callers through function pointers (`fnptr` edges).

One example for each kind of change, with the answer line of the tool (synthetic names and numbers; the text before the semicolon is the real layout):

```
rename(target="FUN_00401200", new_name="ParseHeader")
renamed FUN_00401200 -> ParseHeader at 0x00401200; invalidated 3 cached decompiles (the function and 2 callers)

retype(function="main", variable="p", type="char *")
retyped variable p in main to char *  ...  (the changed line follows: char *p = OnFoo();)

comment(address="0x00401010", text="hello", kind="eol")
eol comment set at 0x00401010 in main ...

struct_define(name="Rec", fields=[{"offset":0,"type":"int","name":"a"}])
struct Rec replaced ... invalidated 1 ...

rename(target="0x00403000", new_name="g_msg", kind="global")
named global g_msg at 0x00403000 ...

patch_bytes(address="0x00401001", hex="90 90 90", why="skip the check")
patched 3 bytes at 0x00401001 in main: old 8bff55, new 909090; note #1; invalidated 1 cached decompile; re-disassembled 3 instructions
```

Only the functions that the table names change `version`. The query below shows it for the first rename. The callers `main` and `OnFoo` and the function itself have `version` 1, and `CreateFileW` has 0:

```sql
SELECT name, version FROM function WHERE is_external = 0 ORDER BY entry;
```

| name | version |
|---|---|
| main | 1 |
| OnFoo | 1 |
| ParseHeader | 1 |
| CreateFileW | 0 |

## Staleness and resume

A dirty session runs the following checks once for each project and server process, when it binds (`project_open` or `project_create`). They need no new analysis.

| Check | Action |
|---|---|
| A binary that was `finishing` when the server stopped | Marked `ready`. The refresh steps below redo the missing work |
| Manifest entries and index binaries that are neither `ready` nor `error` | Put in the queue again from the stored artifact |
| Post-analysis fixups from an older version | Applied again |
| Links built by an older `link_version` | Relinked |
| Features derived by an older `features_version` | Derived again |
| Framework tables older than the code (`.NET`, C++, Delphi, Qt, resources) | Rebuilt from the stored PE file |
| C++ entry points without a function | Created, then relinked |
| Ready binaries whose decompile pass was cut short | The pass resumes. It plans only functions without a valid row |

The tool `reindex` runs the same steps on request, and more. Its scope `stale` runs the steps of the table above for the ready binaries. Its scope `analyzers` also runs every framework analyzer again. Its scope `all` also reads the functions, edges, strings, imports and exports again from the Ghidra project. The steps run in this order: re-read (scope `all`), invalidate (scopes `analyzers` and `all`), collector fixups, resources, .NET, C++, Delphi, Qt, missing functions, Qt dispatch, relink, links (scopes `analyzers` and `all`), features, decompile queue. Notes, specs and agent features are kept. See [Tools-Map-and-Admin](Tools-Map-and-Admin#reindex) and [Storage-and-Index](Storage-and-Index#reindex).

A binary that shows `interrupted` is queued again the first time a tool needs it. The tool then answers with `... resumed after a server stop`.

Example of the session line after the checks. The first `project_open` of a project after a server stop answers with the counts, and the refresh runs in the background:

```
project_open(name="demo", role="dirty")
session dirty for demo: write notes and scratch files only under C:\Users\you\airlock-projects\demo\dirty
binaries: 2 ready, 1 queued
```

```
project demo: 3 binaries | log C:\Users\you\airlock-projects\demo\dirty\.airlock\logs\project.log
  queue: 1 queued | remaining ~1 min (6 s/binary + 170 s/MB)
  #3 lib.dll queued: waiting, position 1 of 1, est ~40s
```

The Ghidra project cannot be open in the Ghidra GUI and in the worker at the same time. If a GUI holds it, the open fails with `project_locked`:

```
error project_locked: LockException: Unable to lock project. Close the project in the Ghidra GUI. details in logs\worker.log.
```

## Reading progress: `index_status`

`index_status` shows the worker state, the queue and the decompile progress. An illustrative result:

```
worker running, ghidra started
logs worker C:\Users\you\AppData\Local\airlock\logs\worker.log; server C:\Users\you\AppData\Local\airlock\logs\server.log
project demo: 3 binaries | log C:\Users\you\airlock-projects\demo\dirty\.airlock\logs\project.log
  queue: 1 ready, 1 analysing, 1 queued | remaining ~5 min (6 s/binary + 170 s/MB), then decompile ~2 min (3100 fn)
  current: engine.dll analysing 74s of ~3 min
  #1 app.exe ready: 3769 functions, 2210 strings, 140 imports, 9000 edges; decompiled 1200/3700, 41.0 fn/s, threads 6 of 16; links out 12 in 0; analysed in 2 min
  #2 engine.dll analysing: 62%, 12 analyzers done, 1500 functions, 74s
  #3 util.dll queued: waiting, position 1 of 1, est ~40s
```

| Part | Meaning |
|---|---|
| `queue:` | Count of binaries in each state, the remaining time estimate and the model (`overhead s/binary + s/MB`) |
| `then decompile` | The estimated time for the decompile pass and the number of functions |
| `current:` | The binary that runs now, its state, elapsed time and estimate. `~N min over estimate` appears when it takes longer |
| `decompiled X/Y` | Functions with a valid cache row of the total. `(stale N)` and `timeouts N` appear when not zero |
| `fn/s`, `threads N of P` | Speed of the background pass and the decompiler threads of the processors |
| `links out/in` | Cross-binary edges starting here and ending here |
| `background pass ...` | `waiting for analysis`, `about to start`, or `waits until a session opens <project>` |

A project shows at most 16 binary lines. The rest is `+N more`.

When a tool needs a binary that is not yet usable, it returns an error line with the state:

```
error not_analysed: binary 'engine.dll' is analysing (62%, 12 analyzers done, 74s).
```

Use [Tools Map and Admin](Tools-Map-and-Admin) for the full list of `index_status` and `project_info` details.

## When the worker is busy with another project

The worker has one open Ghidra project. If the queue works on project A and a session for project B needs the worker, the session waits. The wait limit is `session_wait_s` (default 120 seconds). The error after the wait is:

```
error busy: the worker is indexing project 'A' (engine.dll); about 90 s left there, waited 120 s.
```

A value of 0 for `session_wait_s` means no waiting. The error then comes at once. A config for the two cases:

```jsonc
{ "session_wait_s": 0 }      // fail at once when the worker is busy with another project
{ "session_wait_s": 300 }    // wait up to 5 minutes
```

## See also

- [Storage and Index](Storage-and-Index)
- [Architecture](Architecture)
- [Sessions and Projects](Sessions-and-Projects)
- [Configuration](Configuration)
- [Troubleshooting](Troubleshooting)
