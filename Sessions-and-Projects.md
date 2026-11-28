A session is one run of `airlock serve`, started by an MCP client. Every session starts unbound. It becomes bound to one project and one role, and it stays bound until it ends. This page explains the states of a session, the tools that create and open projects, and how roles, profiles and write access fit together.

## Session states

```mermaid
stateDiagram-v2
    [*] --> Unbound: client starts airlock serve
    Unbound --> Dirty: project_open(name, "dirty") or successful project_create
    Unbound --> Clean: project_open(name, "clean")
    Dirty --> Dirty: any later project_open or project_create returns error role_locked
    Clean --> Clean: any later project_open or project_create returns error role_locked
    Dirty --> [*]: client ends the session
    Clean --> [*]: client ends the session
```

| State | Tools that work |
|---|---|
| Unbound | `projects`, `project_open`, `project_create`, `program_scan`, `project_info`. Every other tool returns `error unbound: ...` |
| Dirty | Every tool of the tool list, subject to config. Binds to one project |
| Clean | `projects`, `project_open`, `project_info`, `spec_read`, `spec_list`, `spec_export`. Every other tool returns `error wrong_role: ...` |

The server never guesses the role. It does not detect the role from the client folder, flags or environment variables. The agent chooses the role together with the user.

One example call for each state (answers are real output of a test project):

```
# Unbound: a tool outside the list
function(target="main")
error unbound: no project is open. projects: demo, tools.

# Unbound: a tool in the list
projects
demo | specs 1

# Dirty: any tool of the tool list works
function(target="main", view="signature")
0x00401000 int main(void) [__cdecl, 64 bytes, user] callers 1

# Clean: a tool outside the clean list
function(target="main")
error wrong_role: function is not available in a clean-room session (clean tools: spec_read, spec_list, spec_export).

# Clean: a tool of the clean list
spec_list
fmt/a | Header | v1 | final
```

### The unbound error lists the projects

An unbound call to a tool outside the allowed list answers with the projects, so the agent can choose without an extra call:

```
error unbound: no project is open. projects: demo, tools.
```

When no project exists the line ends with `No project exists yet.`:

```
error unbound: no project is open. No project exists yet.
```

## Role fixed for the session

There is no tool that switches between dirty and clean. A switch cannot remove what the agent context already holds. A dirty to clean switch would fake a clean session. A clean to dirty switch would contaminate one.

- `project_open(name, role)` or a successful `project_create` binds the process once. `project_open()` without arguments takes the project and the role from the client folder: the clean folder of a project gives `clean`, any other folder of a project gives `dirty`. The clean folder is `<projects_root>\<name>\clean`, or the folder that `project_set_clean` chose. A client in a clean folder cannot open a dirty session (`error wrong_folder`). See [Tools: Map and Admin](Tools-Map-and-Admin#project_open).
- Any later call returns:

```
error role_locked: this session is already dirty for demo; other work needs a new session.
```

- A restart of the client starts a new unbound session. Clean work must therefore begin in a new conversation.
- A session that already showed paths or file names of the analysed program cannot become clean. The tools `project_info` and `program_scan` show such data before a bind. If the agent called one of them while unbound, a later clean `project_open` returns:

```
error role_locked: this session already showed paths or file names of the analysed program, so it cannot become clean; a clean session needs a new session.
```

Examples of the locked answers when the session is bound (real output of a test project). A failed call does not change the session:

```
project_open(name="demo", role="clean")        # the session is dirty
error role_locked: this session is already dirty for demo; other work needs a new session.

project_open(name="nope", role="dirty")        # the check for the lock comes first
error role_locked: this session is already dirty for demo; other work needs a new session.

project_create(path="C:\work\target", name="z")
error role_locked: this session is already dirty for demo; other work needs a new session.
```

The tool `projects` is role-aware and safe to call first. In an unbound or clean session it shows the project name and the number of published specs only.

## Typical start of a session

The server gives the agent these instructions:

> Start every session with projects, then project_open(name, role) chosen from the user's task: reverse engineering and specs are dirty, implementing from specs is clean (ask the user if unclear). To analyse a new program call project_create. The role cannot change in a session.

A sample dirty session on an existing project:

```
> projects
demo | root app.exe | binaries 3 ready/0 queued | specs 2 | C:\Users\you\airlock-projects\demo

> project_open(name="demo", role="dirty")
session dirty for demo: write notes and scratch files only under C:\Users\you\airlock-projects\demo\dirty
binaries: 3 ready, 0 queued
## Purpose
...
```

## `projects`

`projects` lists the project folders under `projects_root`. A folder is a project when it holds the file `airlock-project.jsonc`.

| Session | Line format |
|---|---|
| Dirty | `<name> \| root <exe> \| binaries <ready> ready/<queued> queued[/<n> failed] \| specs <n> \| <path>` |
| Clean, unbound, or `--profile clean` | `<name> \| specs <n>` |

When there is no project, the answer is `no projects`.

Examples of the two line formats (real output of a test project):

```
# dirty session
projects
demo | root app.exe | binaries 1 ready/1 queued | specs 1 | C:\Users\you\airlock-projects\demo

# unbound session, clean session, or a server with --profile clean
projects
demo | specs 1

# no project folder
projects
no projects
```

## `program_scan`

`program_scan(path, root_exe="")` scans a program folder or an executable and shows file groups, analysis options A to D with time estimates, and a recommendation. It does not start Ghidra. It works in an unbound session. See [Indexing Pipeline](Indexing-Pipeline#step-1-light-scan-program_scan) for the groups, the options and the estimate formula.

The tool accepts an optional `root_exe` to pick the root executable when the scan says `root unclear`.

Example calls (the first line of each answer; the full table is in [Indexing Pipeline](Indexing-Pipeline#the-options-table)):

```
program_scan(path="C:\work\target")
C:\work\target | 12 PE, 40 data | root: app.exe (largest executable in the top folder)

program_scan(path="C:\work\target\app.exe")             # an executable: its folder is scanned

program_scan(path="C:\work\two-roots")
C:\work\two-roots | 6 PE, 2 data | root unclear: alpha.exe (score 1: largest code), beta.exe (score 0: none) — root_exe= picks one

program_scan(path="C:\work\two-roots", root_exe="alpha.exe")
```

### The options

| Option | Contents | When to choose it |
|---|---|---|
| A. Core | The root executable and the DLLs it imports from its own folder | Fast first look. The recommended option when no own plugins exist |
| B. Core + own plugins | A and DLLs with the vendor of the root executable | The recommended option when own plugins exist |
| C. + third party | B and DLLs from other vendors | When you must understand the third-party code too |
| D. Everything | C and the other executables in the folder | The whole folder |

The `runtime` group (compiler and framework runtimes) is never analysed by default. You can add single files from any group with `add=` in `project_create` or `program_add`.

One example call for each option (the file counts depend on the program):

```
project_create(path="C:\work\target", name="demo", option="A")     # app.exe and the DLLs it imports from its own folder
project_create(path="C:\work\target", name="demo", option="B")     # A and the own plugins
project_create(path="C:\work\target", name="demo", option="C")     # B and the third-party DLLs
project_create(path="C:\work\target", name="demo", option="D")     # C and the other executables
project_create(path="C:\work\target", name="demo", option="A", add="msvcr120.dll")   # one file of the runtime group
```

## `project_create`

`project_create(path, name, option, add, remove)` creates a project from a scanned program and binds the session as dirty. It works in an unbound session only. A bound session gets `error role_locked`.

| Parameter | Meaning |
|---|---|
| `path` | The program folder, or an executable inside it |
| `name` | The project name from the user. It is turned into a slug: letters, digits, `_` and `-` |
| `option` | `A` to `D`. Without it, the tool returns the scan table and creates nothing |
| `add` | Comma list of files to add. A path relative to the program folder, or a unique file name |
| `remove` | Comma list of files to remove from the option |

A call without a name returns `error need_name: the project name comes from the user.` A name that exists returns `error exists`.

### A worked session

1. The user says: "Reverse engineer the program in `C:\work\target`."
2. The agent calls `program_scan(path="C:\work\target")` and shows the options table to the user.
3. The user picks an option and a name: B, `demo`.
4. The agent calls `project_create(path="C:\work\target", name="demo", option="B")`.
5. The tool writes the folders, copies the files into `artifacts\`, writes the manifest and the deny rules, queues the binaries and binds the session as dirty.
6. The agent calls `index_status` to follow the queue. It can work on a binary as soon as that binary is `ready`.

The response of step 4:

```
project demo created at C:\Users\you\airlock-projects\demo
option B: 12 files (9 executables), 2.8 MB code
root app.exe: importing; 8 other executables (8 queued)
deny rules for the clean folder written in C:\Users\you\airlock-projects\demo\clean
session dirty for demo: write notes and scratch files only under C:\Users\you\airlock-projects\demo\dirty
binaries: 0 ready, 9 queued
```

If a deny-rule file could not be verified, the fourth line is `deny rules not applied: <file>` instead:

```
deny rules not applied: C:\Users\you\airlock-projects\demo\clean\.claude\settings.json
```

Examples of the errors (see [Indexing Pipeline](Indexing-Pipeline#step-2-project-creation-project_create) for each case):

```
project_create(path="C:\work\target", name="")
error need_name: the project name comes from the user.

project_create(path="C:\work\target", name="demo", option="B")        # demo exists
error exists: project 'demo' already exists at C:\Users\you\airlock-projects\demo.
```

## `program_add` and `open_binary`

| Tool | Use |
|---|---|
| `program_add(option, files)` | Scans the program folder again and queues only files that are not yet in the project. Without arguments it reports how many files each option would add |
| `open_binary(project, path)` | Adds a single file by path. It copies the file into `artifacts\` by SHA-256 and queues it. A file that is already `ready` answers `already opened` |

Examples (the first answer is real output of a test project with placeholders for the names; the others come from the tests of the tools):

```
program_add()
files not yet in the project per option: B +6, C +8

program_add(option="C")
queued 2 files, 1.3 MB code, ~4 min: vendorlib.dll, helper.dll

program_add(files="plugins/codec.dll")
queued 1 files, 0.8 MB code, ~2 min: codec.dll

open_binary(project="demo", path="C:\work\target\helper.dll")
helper.dll ... status=analysing ... sha256:9f2c41ab...

open_binary(project="demo", path="C:\work\target\helper.dll")      # the file is ready now
helper.dll ... status=ready ... already opened
```

## `project_open`

`project_open(name, role)` binds the session to an existing project.

| Check | Result |
|---|---|
| Role is not `dirty` or `clean` | `error bad_role: role 'x' is not dirty or clean.` |
| Session is already bound | `error role_locked: ...` |
| Project does not exist | `error not_found: no project 'x' (have: a, b).` The name matching is case-insensitive and also accepts the slug |
| Server was started with a different `--profile` | `error wrong_role: this server was started with --profile clean.` |

Examples of the checks (real output of a test project). A failed call does not bind the session:

```
project_open(name="demo", role="x")
error bad_role: role 'x' is not dirty or clean.

project_open(name="nope", role="dirty")
error not_found: no project 'nope' (have: demo).

project_open(name="DEMO", role="Dirty")          # case-insensitive
session dirty for demo: write notes and scratch files only under C:\Users\you\airlock-projects\demo\dirty

project_open(name="demo", role="dirty")          # on a server that started with --profile clean
error wrong_role: this server was started with --profile clean.
```

A **dirty** open does these things:

- It binds the session and makes the project the current project of the indexer.
- It resumes the project: queues files that are not `ready`, and refreshes tables, links and features that are older than the code (see [Indexing Pipeline](Indexing-Pipeline#staleness-and-resume)).
- It writes the clean map `clean\PROJECT.md` again through the spec filter, and writes the deny rules again when one is missing.
- It returns the session line, the binary counts and the first sections of the project map (purpose, binaries, features), cut to 1500 tokens.

A **clean** open does these things:

- It reads only files in `clean\`. It never opens the index.
- It returns the session line and the clean map:

```
session clean for demo: write the implementation under C:\Users\you\airlock-projects\demo\clean; Specs: 2 published in C:\Users\you\airlock-projects\demo\clean\specs
# demo
Purpose: ...
```

The clean answer never shows the path of the `dirty\` folder.

## `project_info`

`project_info(check_ghidra=false)` is allowed in every role and shows what the session can use.

Dirty or unbound output:

```
airlock 0.1.0 | profile dirty (role dirty) | writes on
config  C:\Users\you\AppData\Roaming\airlock\config.jsonc
data    C:\Users\you\AppData\Local\airlock
projects C:\Users\you\airlock-projects
session role dirty | project demo
ghidra  C:\Tools\ghidra_12.1.4_PUBLIC (Ghidra 12.1.4)
jdk     auto
logs    worker ...\worker.log; server ...\server.log
        project ...\demo\dirty\.airlock\logs\project.log
tools (51): open_binary list_binaries outline search ...
worker  not started
```

Set `check_ghidra=true` to start Ghidra in the worker and verify it. The line then reads `worker  ok: Ghidra 12.1.4, Java 21..., PyGhidra 3.1.0, started in 9.4s`. A failure shows `worker  error <code>: <message> (log: <path>)`.

Clean output shows only the version, the role, the project name and the enabled tool names. It shows no paths, no binary names and no Ghidra paths:

```
airlock 0.1.0 | role clean | project demo
tools (6): projects project_open project_info spec_read spec_list spec_export
```

An unbound session shows the tools it can use and a note `(+N more after project_open)`. Calling `project_info` while unbound marks the session as one that showed paths. It cannot become clean afterwards.

Examples of the failure and of the unbound line (the number N is a placeholder):

```
project_info(check_ghidra=true)
worker  error ghidra_start_failed: PyGhidra exited during startup (...); see logs/worker.log in the data dir; run airlock doctor --start (log: C:\Users\you\AppData\Local\airlock\logs\worker.log)

project_info                                    # unbound
airlock 0.1.0 | profile dirty (role dirty) | writes on
...
tools (5): projects project_open project_create program_scan project_info (+48 more after project_open)
```

## Profiles and roles

The words are close, so keep them apart.

| Term | Meaning |
|---|---|
| Role | `dirty` or `clean`. The role of a session. The agent sets it with `project_open` |
| Profile | The role of the tool list of the server process. `airlock serve --profile dirty\|clean`. The default is `dirty` |

For normal use, register `airlock serve` once for each MCP client. A session then picks its role at run time. The profile stays at its default.

You can also register two servers, one with `--profile dirty` and one with `--profile clean`. This is useful for scripted use:

```powershell
claude mcp add airlock -- C:\path\to\airlock\.venv\Scripts\airlock.exe serve --profile dirty
claude mcp add airlock-clean -- C:\path\to\airlock\.venv\Scripts\airlock.exe serve --profile clean
```

Rules of the profile:

- A server with `--profile clean` lists only the tools flagged `clean_safe`. The loader enforces this and leaves out every other tool.
- A server with `--profile clean` accepts only `project_open(name, "clean")`. A dirty open returns `error wrong_role`.
- A server with `--profile dirty` accepts only a dirty bind. `project_create` also returns `error wrong_role` on a clean server.
- Without `--profile`, the role of the tool list is `dirty`, and the session can bind as dirty or clean. A clean session on such a server is gated at call time.
- `disabled_sets` and `disabled_tools` in the config can only remove tools. They can never add a tool to the clean role.

The exact tool list of a server with `--profile clean` is six tools, in catalog order. Output of the server for the listing (the tool names are real):

```
projects
project_open
project_info
spec_read
spec_list
spec_export
```

Examples of the three profile rules:

```
airlock serve --profile clean         # lists the 6 tools above
project_open(name="demo", role="dirty")
error wrong_role: this server was started with --profile clean.

airlock serve --profile clean
project_create(path="C:\work\target", name="demo")
error wrong_role: this server was started with --profile clean.

airlock serve --profile dirty
project_open(name="demo", role="clean")               # a clean bind is refused on this server

airlock serve                          # no --profile: the tool list of the dirty role, the session picks its role
```

An example of the config that removes tools. It cannot add a tool to the clean role:

```jsonc
{ "disabled_sets": ["delphi", "dotnet"], "disabled_tools": ["patch_bytes"] }
```

### Tools that cannot be disabled

The catalog flags some tools as `always_on`. The config cannot hide them. Role gating still applies.

| Tool | Unbound | Dirty | Clean |
|---|---|---|---|
| `projects`, `project_open`, `project_info` | yes | yes | yes |
| `project_create`, `program_scan` | yes | yes | no |
| `index_status` | no | yes | no |
| `spec_read`, `spec_list` | no | yes | yes |

`spec_export` is clean-safe but a user can disable it.

Examples. A config that tries to disable tools that cannot be disabled. The loader ignores the entries and writes one warning for each (the text is the real text):

```jsonc
{ "disabled_tools": ["index_status", "projects"], "disabled_sets": ["spec_read"] }
```

```
config: spec_read is always on and cannot be disabled (ignored)
config: spec_list is always on and cannot be disabled (ignored)
config: index_status is always on and cannot be disabled (ignored)
config: projects is always on and cannot be disabled (ignored)
```

`spec_export` is in the set `spec_read` but is not `always_on`, so the set entry removes only `spec_export`.

## `allow_writes`

The config key `allow_writes` (default `true`) decides whether tools that change the Ghidra project exist at all.

| Setting | Effect |
|---|---|
| `true` | The annotate set is available in dirty sessions: `rename`, `retype`, `comment`, `annotate`, `struct_define`. `patch_bytes` is also in the set but is off by default through `disabled_tools` |
| `false` | The loader removes every tool that writes. The tool is not in the list. The write tools also check the key at call time, as a second guard |

A clean role never has write tools, whatever `allow_writes` says. A session on a clean profile has `allow_writes` forced off.

Examples of the answers of a write tool in each case (real output of a test project):

```
rename(target="FUN_00401200", new_name="ParseHeader")          # allow_writes on, dirty session
renamed FUN_00401200 -> ParseHeader at 0x00401200; invalidated 3 cached decompiles (the function and 2 callers)

rename(target="main", new_name="x")                            # a call when allow_writes is off
error writes_disabled: allow_writes is off in config.jsonc.

rename(target="main", new_name="x")                            # a clean session
error wrong_role: write tools are not available in a clean-room session.
```

The info line of `project_info` shows the state of the key:

```
airlock 0.1.0 | profile dirty (role dirty) | writes on
airlock 0.1.0 | profile dirty (role dirty) | writes off
```

To change the setting:

```powershell
airlock config --set allow_writes false
```

Restart the MCP client afterwards. Clients do not refresh the tool list while a session runs.

A write is one operation in the worker. It runs inside one Ghidra transaction, and airlock saves the program before it replies. See [Architecture](Architecture#how-a-write-keeps-both-stores-in-line).

## Project overlay

Each project can change single config keys in the `settings` object of `airlock-project.jsonc`. Dicts merge key by key. Lists and scalars replace the global value. A `null` removes the key, so the built-in default applies again. See [Configuration](Configuration).

Example. The global config and the overlay of the project `demo`, and the effective value for `demo`:

```jsonc
// config.jsonc (global)
{ "analysis_timeout_min": 60, "disabled_sets": ["delphi"], "bulk_decompile": "background" }

// airlock-project.jsonc, key "settings"
"settings": { "analysis_timeout_min": 120, "disabled_sets": ["delphi", "dotnet", "cpp"], "bulk_decompile": null }
```

| Key | Global | Overlay | Effective for `demo` |
|---|---|---|---|
| `analysis_timeout_min` | 60 | 120 (scalar replaces) | 120 |
| `disabled_sets` | `["delphi"]` | `["delphi", "dotnet", "cpp"]` (list replaces) | `["delphi", "dotnet", "cpp"]` |
| `bulk_decompile` | `"background"` | `null` (removes the key) | `"background"`, the built-in default |

## Notes of other sessions

Notes written with `annotate` carry an author label that is unique for each server process (`s-<8 hex>`). The tool `function` shows the notes of this session above the code. Notes of other sessions come after the code under a heading that says they are unverified:

```
// notes from other sessions (unverified, not checked against this code; confidence as written by the author):
// note #14 2026-11-05 [medium] reads the settings file and checks the version
```

## Several sessions on one project

A project can have more than one session over time. Only one worker holds the Ghidra project at a time. The index is shared. When a session needs the worker while another project is in the analysis queue, it waits up to `session_wait_s` seconds (default 120) and then returns `error busy`. See [Indexing Pipeline](Indexing-Pipeline#when-the-worker-is-busy-with-another-project).

Example. Session 1 is bound to project `A`, and the queue indexes `engine.dll` of `A`. Session 2 binds to project `B` and calls `function`. The call waits for the end of the current job. After `session_wait_s` seconds it answers (placeholder values):

```
error busy: the worker is indexing project 'A' (engine.dll); about 90 s left there, waited 120 s.
```

Example of notes written by two sessions. The session that wrote note 14 is another process (the author label `s-<8 hex>` differs), so the note comes after the code under the heading of unverified notes:

```
function(target="ParseHeader")
// note #15 [medium] reads the 12-byte header and checks the version (tags: header)    <- this session, above the code
void ParseHeader(void)
{
  ...
}
// notes from other sessions (unverified, not checked against this code; confidence as written by the author):
// note #14 2026-11-05 [medium] reads the settings file and checks the version
```

Do not open the same Ghidra project in the Ghidra GUI while a session uses it. If a GUI holds the project, airlock cannot open it and reports the holder:

```
error project_locked: LockException: Unable to lock project. Close the project in the Ghidra GUI. details in logs\worker.log.
```

## See also

- [Clean-Room Workflow](Clean-Room-Workflow)
- [Indexing Pipeline](Indexing-Pipeline)
- [MCP Client Setup](MCP-Client-Setup)
- [Tools Map and Admin](Tools-Map-and-Admin)
- [Troubleshooting](Troubleshooting)
