This page lists every error code of airlock and every message of `airlock doctor`. Each entry has a cause and a fix. The codes are in groups: session, projects, analysis state, targets, write tools, decompiler, frameworks, specifications and worker.

## How errors look

An error from a tool is one line:

```
error <code>: <what happened>. <next step>.
```

Examples:

```
error not_analysed: binary 'app.exe' is analysing (62%, 41s).
error writes_disabled: allow_writes is off in config.jsonc.
error unbound: no project is open.
error role_locked: this session is already dirty for target; other work needs a new session.
error wrong_role: this server was started with --profile dirty.
```

- The code is the word after `error`. Find it in the tables below.
- The examples below show a `call:` line (the tool call that causes the error) and a `result:` line (the answer). The names, the numbers and the paths are placeholders. A tool call that comes from the worker ends with `details in logs\worker.log.`
- The message names the data that you need, for example the candidates of an ambiguous name. A tool does the next step itself where it can. The text after the code is data or a fix that only you can make.
- Log files are in `%LOCALAPPDATA%\airlock\logs`. `server.log` holds the server. `worker.log` holds the worker and Ghidra. Each project also has `dirty\.airlock\logs\project.log`. `project_info` and `index_status` name the paths. The logs rotate by size (2 MB, 3 backups).

Quick start for any problem:

1. Run `airlock doctor --start`. Fix every `[FAIL ]` line first.
2. Call `index_status` to see the state of the analysis.
3. Read `worker.log` for Ghidra errors.

## Session and role

| Code | Cause | Fix |
|---|---|---|
| `bad_path` | `project_set_clean` or `project_create(clean=)` got a path that is empty, relative, or an existing file. | Give an absolute folder path. |
| `not_empty` | The new clean folder exists and holds files. | Choose an empty or new folder. |
| `overlaps` | The new clean folder is inside or around the project folder, the program folder, the airlock data folder, the projects folder or another project. | Choose a folder outside all of them. |
| `move_failed` | The clean folder could not be moved, for example because a client or an editor holds it open. Nothing changed. | Close what uses the folder and repeat. |
| `manifest_failed` | The project manifest could not be read or saved during the move. The message says where the folder is. | Correct the file error in the message and repeat. |
| `unbound` | The session has no project. | Call `projects`, then `project_open` with a name and a role. |
| `bad_role` | The role is not `dirty` or `clean`. | Use `dirty` or `clean`. |
| `need_role` | `project_open` got no role, and the client folder does not belong to the named project. | Give `role="dirty"` or `role="clean"`. |
| `wrong_folder` | `project_open` asked for a dirty session from a client that runs in a clean folder. | Start the dirty client outside the clean folders, for example in `<projects_root>\<name>`. |
| `role_locked` | The session has a role already. The role cannot change in a session. A session that showed paths or file names of the analysed program also cannot become clean. | Start a new session for the other role. |
| `wrong_role` | The tool is not allowed for this role or this server profile. A clean session has no code tools. The server was started with another `--profile`. | Use a dirty session, or use a spec tool. Register a server with the other profile. |
| `writes_disabled` | `allow_writes` is off. | Run `airlock config --set allow_writes true` and restart the client. |
| `unknown_tool` | The name is not a tool of this server. | Check the name in [Tools Overview](Tools-Overview). |
| `not_implemented` | The name is in the tool catalog, but the server has no code for it. No tool of this version returns this error. | Update airlock. See [Tools Overview](Tools-Overview). |

Example for each code:

```
call:   strings(pattern="License")
result: error unbound: no project is open. projects: target.

call:   project_open(name="target", role="admin")
result: error bad_role: role 'admin' is not dirty or clean.

call:   project_open(name="other", role="dirty")      (the session is bound to target already)
result: error role_locked: this session is already dirty for target; other work needs a new session.

call:   project_open(name="target", role="clean")     (the server runs with --profile dirty)
result: error wrong_role: this server was started with --profile dirty.

call:   function(target="main")                       (in a clean session)
result: error wrong_role: function is not available in a clean-room session (clean tools: spec_read, spec_list, spec_export).

call:   rename(target="main", new_name="start")       (allow_writes is false)
result: error writes_disabled: allow_writes is off in config.jsonc.

call:   a name that the catalog does not know         (a direct call; an MCP client cannot send it)
result: error unknown_tool: nosuchtool is not a tool of this server.

call:   a catalog name that has no code             (no such tool in this version)
result: error not_implemented: <tool> is planned for <milestone> and not available yet.
```

Example: the agent binds a clean role on a server that has `--profile dirty`.

```
error wrong_role: this server was started with --profile dirty.
```

An `error role_locked` also appears when a session shows paths or file names first and then asks for the clean role:

```
call:   project_open(name="target", role="clean")
result: error role_locked: this session already showed paths or file names of the analysed program, so it cannot become clean; a clean session needs a new session.
```

Fix: register a second server with `--profile clean`. See [MCP Client Setup](MCP-Client-Setup#profiles-dirty-and-clean).

## Projects and files

| Code | Cause | Fix |
|---|---|---|
| `need_name` | `project_create` got no name, or `project_open` got no name and the client folder is in no project folder. | Ask the user for a project name. The `project_open` error lists the projects. |
| `exists` | A project or a variable with this name exists already. | Use another name, or open the project. |
| `no_project` | The named project does not exist. | Call `projects` and use a name from the list. |
| `ambiguous_project` | Several projects exist and the call named none. | Name the project. |
| `no_binaries` | The folder has no analysable executable. | Check the path. Use `add=` with files from `program_scan`. |
| `create_failed` | `project_create` could not copy the selected files or save the new project. Nothing is left in the projects folder. | Read the operating-system error in the message and correct it. Then call `project_create` again with the same name. |
| `no_binary` | The project has no binaries. | Add files with `program_add`. |
| `bad_file` | A file in `add=` or `remove=` is not in the scan. | Use file names from `program_scan`. |
| `bad_option` | The analysis option is not offered. | Use an option that `program_scan` lists. |
| `no_manifest` | The project has no manifest (file list). | Create the project again with `project_create`. |
| `no_source` | The program folder of the project is gone. | Restore the folder or move it back. |
| `unsupported` | The file is not a Windows PE file. | Give a PE executable or DLL. |
| `artifact_integrity` | A stored file in `.airlock\artifacts` does not match its SHA-256 name. The index data of that file can describe other bytes. | Keep the project as it is. Import the original program into a new project. |
| `import_failed` | Ghidra could not import the file. The format or the language is not supported. | Check that the file is a valid PE file. See `worker.log`. |
| `outside_project` | The path is outside the program folder and `dirty\work`. | Copy the file into the program folder. |
| `not_ready` | No binary is analysed yet. | Wait. Call `index_status`. |

Example: a project name is used twice.

```
project_create(path="C:\work\target", name="target")
```

If the project `target` exists, the call gives `error exists`. Open the project with `project_open(name="target", role="dirty")` or use another name. See [Sessions and Projects](Sessions-and-Projects).

Example for each code:

```
call:   project_create(path="C:\work\target", name="")
result: error need_name: the project name comes from the user.

call:   project_create(path="C:\work\target", name="target", option="B")
result: error exists: project 'target' already exists at C:\Users\<user>\airlock-projects\target.

call:   list_binaries(project="nope")
result: error no_project: project 'nope' does not exist (have: proj).

call:   a call that names no project, when no project is current and two projects exist
result: error ambiguous_project: 2 projects exist: alpha, beta.

call:   project_create(path="C:\work\empty", name="x", option="A")
result: error no_binaries: no analysable executable found under C:\work\empty.

call:   strings(pattern="x")                          (the project has no binary)
result: error no_binary: project 'proj' has no binaries.

call:   project_create(path="C:\work\target", name="t2", option="A", add="nope.dll")
result: error bad_file: 'nope.dll' is not a file of the scan (add=).

call:   project_create(path="C:\work\target", name="t2", option="Z")
result: error bad_option: option 'Z' is not offered (options: A, B, D).

call:   program_add()                                 (the project manifest is missing)
result: error no_manifest: project 'target' has no manifest.

call:   program_add()                                 (the program folder was moved)
result: error no_source: the program folder C:\work\target is not available.

call:   open_binary(project="target", path="C:\work\notes.txt")
result: error unsupported: 'notes.txt' is not a PE file. airlock opens Windows PE executables and DLLs.

call:   open_binary(project="target", path="C:\work\broken.dll")
result: error import_failed: Ghidra could not import C:\work\broken.dll. Unsupported format or no matching language. details in logs\worker.log.

call:   hexdump(path="C:\other\data.bin")
result: error outside_project: 'C:\other\data.bin' is outside the allowed folders: <the allowed folders>.

call:   path(from="Boot", to="Idle")                  (no binary is analysed yet)
result: error not_ready: no analysed binary outside the runtime group.
```

## Analysis state

| Code | Cause | Fix |
|---|---|---|
| `not_analysed` | The binary is queued, in analysis, or failed. The message shows the state. | Wait and call `index_status`. If it failed, read `worker.log`. |
| `ambiguous_binary` | The project has several binaries and the call named none, or the name matches several. | Name the binary with `binary=`. |
| `busy` | The worker is busy with another job. | Wait. Call `index_status`. |
| `no_program` | The binary is not in the Ghidra project, or the project switched. | Call the tool again: the server retries this failure itself. If the binary is not in the project, call `program_add`. If it repeats, restart the client and read `worker.log`. |
| `wrong_project` | The worker works on another project. | Retry when the other work is done. |
| `project_locked` | Another process holds the Ghidra project. | Close the project in the Ghidra GUI. |
| `bad_scope` | The `scope` of `reindex` is not `stale`, `all` or `analyzers`. | Use one of the three values. |

Example:

```
error not_analysed: binary 'app.exe' is analysing (62%, 41s).
```

Wait, then call `index_status`. For a project that has several binaries, add `binary=app.exe` to the call. If a request waits for another project, the wait is limited by `session_wait_s` (default 120 seconds). See [Indexing Pipeline](Indexing-Pipeline).

Example for each code:

```
call:   strings(pattern="open", binary="app.exe")
result: error not_analysed: binary 'app.exe' is analysing (62%, 41s).

call:   strings(pattern="open", binary="other.dll")   (the analysis of other.dll failed)
result: error not_analysed: binary 'other.dll' failed to index (<reason>).

call:   outline()                                     (the project has three binaries)
result: error ambiguous_binary: project 'proj' has 3 binaries: host.exe, plug.dll, tool.exe.

call:   a call while the worker analyses another project, after session_wait_s seconds
result: error busy: the worker is indexing project 'other' (app.exe); about 41 s left there, waited 120 s. details in logs\worker.log.

call:   a call on a binary that is not in the Ghidra project
result: error no_program: No program 'app.exe' in the project. Call import_binary first. details in logs\worker.log.

call:   a call that names a project path that is not the open one
result: error wrong_project: the worker has <path> open, not <path>. Retry once the other project's work is done. details in logs\worker.log.

call:   a call while the Ghidra GUI holds the project
result: error project_locked: <text>. Close the project in the Ghidra GUI. details in logs\worker.log.

call:   reindex(scope="everything")
result: error bad_scope: scope 'everything' is not one of stale, all, analyzers.
```

The text of `no_program` names the step `import_binary`. In the tool list of this version, the tools that add a binary to a project are `open_binary` and `program_add`.

## Targets and arguments

| Code | Cause | Fix |
|---|---|---|
| `bad_args` | An argument is missing, empty or wrong. The message names it. | Correct the argument. |
| `bad_target` | The target is empty or has the wrong kind (for example an address where a name is needed). | Give a target in a form that the tool takes. |
| `not_found` | No function, feature, cluster, class or file matches. | Use `search` to find the name. |
| `ambiguous` | The name matches several items. The message lists them. | Use `binary!name`, or an address from the list. |
| `external` | The target is an imported function. It has no code. | Use `xrefs` on it to see the callers. |
| `no_function` | No function starts at the address. | Use an address inside a function. |
| `no_path` | No call chain joins the two points in the hop limit. | Raise the depth, or choose other points. |
| `not_clustered` | The function is a thunk, external, or in no cluster. | Use `function_map` to list clusters. |
| `not_supported` | The kind needs a tool that config turns off. | Turn on the set in `config.jsonc`. |
| `bad_cursor` | The cursor is unknown, expired, or from another tool. | Repeat the first call without a cursor. |
| `stale_cursor` | The function changed after the cursor was made. | Repeat the first call without a cursor. |
| `too_long` | A label or purpose text is over the limit. | Shorten the text. |
| `empty_purpose` | The purpose text is empty. | Give a text. |
| `bad_key` | The feature key has characters that are not allowed. | Use lowercase letters, digits and `- : _ .`. |
| `need_title` | A new feature needs a title. | Give `title=`. |

Example: a name that exists in two binaries.

```
error ambiguous: 'LoadDoc' matches 2 functions: engine.dll!LoadDoc 0x10001000, app.exe!LoadDoc 0x00402000.
```

Repeat the call with `target="engine.dll!LoadDoc"`. The target forms are in [Output Conventions](Output-Conventions).

Example for each code:

```
call:   open_binary(project="", path="C:\work\app.exe")
result: error bad_args: project is empty.

call:   function(target="")
result: error bad_target: empty target.

call:   function(target="rite")
result: error not_found: no function named 'rite'. close names: Writer 0x00401200.

call:   function(target="Main")
result: error ambiguous: 'Main' matches 2 functions: host.exe!Main 0x00401000, tool.exe!Main 0x00402000.

call:   function(target="KERNEL32!ReadFile")
result: error external: KERNEL32!ReadFile is an imported function with no code.

call:   rename(target="0x00401005", new_name="start", kind="function")   (no function starts there)
result: error no_function: no function starts at 0x00401005.

call:   path(from="Boot", to="Idle", max_depth=4)
result: error no_path: no call chain from Boot to Idle within 4 hops. Calls through function pointers are not in the graph.

call:   function_map(scope="GetModuleHandleA")
result: error not_clustered: <name> is a thunk, external or in a runtime binary, and no clustered function calls it.

call:   search(pattern="CMainFrame", kind="class")    (the tool rtti_classes is off)
result: error not_supported: kind 'class' needs rtti_classes, which is off in config.jsonc.

call:   function(cursor="c_dead")
result: error bad_cursor: cursor 'c_dead' is unknown or expired.

call:   function(cursor="c_7f3a")                     (the function changed after the cursor was made)
result: error stale_cursor: cursor 'c_7f3a' is stale, the function changed since it was issued.

call:   cluster_label(cluster="C3", label="<text of 61 characters or more>")
result: error too_long: label has 74 characters, the limit is 60.

call:   project_describe(purpose="   ")
result: error empty_purpose: purpose is empty.

call:   feature_define(key="Open File!", title="Open file")
result: error bad_key: 'open file!' is not a feature key (lowercase letters, digits and - : _ ., e.g. open-project-file).

call:   feature_define(key="open-file")               (a new feature with no title)
result: error need_title: new feature 'open-file' needs a title.
```

The code `too_long` also applies to `project_describe`: `error too_long: purpose has 1600 characters, the limit is 1500.`

## Write tools

| Code | Cause | Fix |
|---|---|---|
| `bad_name` | The new name is not a valid C name. | Use letters, digits and `_`. |
| `bad_type` | Ghidra cannot parse the type text. | Correct the type. |
| `wrong_kind` | The address is a function but `kind` says another kind. | Use `kind=function`. |
| `no_variable` | The function shows no variable with this name. The message lists the names. | Use a name from the list. |
| `no_code` | No instruction at the address, or the address is not executable. | Use an address in code. |
| `uninitialized` | The address is in memory without bytes. | Use an address in initialised memory. |
| `boundary` | A patch cuts an instruction, or the new bytes do not decode to whole instructions. | Patch whole instructions. |
| `changed` | The bytes at the address differ from the expected bytes. | Read the bytes again, then retry. |

See [Tools: Annotate](Tools-Annotate). These tools need `allow_writes` (`error writes_disabled` otherwise). `patch_bytes` is also off by default: remove it from `disabled_tools`.

Example for each code. The messages that start with a Ghidra class name come from Ghidra:

```
call:   rename(target="main", new_name="bad!")
result: error bad_name: InvalidInputException: <text of Ghidra>.

call:   retype(function="main", variable="local_10", type="no such type *")
result: error bad_type: cannot parse type 'no such type *'.

call:   rename(target="0x00401000", new_name="g_table", kind="label")   (the address is a function)
result: error wrong_kind: 0x00401000 is the function main; use kind=function.

call:   retype(function="main", variable="nope", type="int")
result: error no_variable: main shows no variable 'nope' (it shows: local_10, param_1).

call:   a disassembly at an address that has no instruction
result: error no_code: no instruction at 0x00500000.

call:   patch_bytes(address="0x7fff0000", hex="90")
result: error uninitialized: 0x7fff0000 is not in initialised memory (block .bss).

call:   patch_bytes(address="0x00401001", hex="90")   (the address is inside an instruction)
result: error boundary: the patch 0x00401001-0x00401001 cuts an instruction (code covers 0x00401000-0x00401002).

call:   patch_bytes(restore=1)                        (the bytes at the address are not the patch any more)
result: error changed: the bytes at 0x00401000 are 8b, not 90.
```

## Decompiler

| Code | Cause | Fix |
|---|---|---|
| `decompile_failed` | Ghidra or ilspycmd could not decompile the function. | Use `view=asm`. See `worker.log`. |
| `decompile_timeout` | The decompiler ran past the time limit. | Retry with `retry=true`. Raise `decompile_timeout_s` or `decompile_timeout_max_s` in config. |
| `decompiler_failed` | The decompiler could not open the program. | Call the tool again: a transient failure is retried by the server. If it repeats, restart the client (this starts a new worker) and read `worker.log`. |
| `cancelled` | The job was cancelled. | Start the call again. |

Example:

```powershell
airlock config --set decompile_timeout_s 120
airlock config --set decompile_timeout_max_s 1200
```

Restart the client. Then call `function(target="<name>", retry=true)`.

The time limit of a function follows this formula (the size is in bytes):

```
top     = max(decompile_timeout_s, decompile_timeout_max_s)
timeout = min(top, decompile_timeout_s + max(0, size - 8192) * 6 // 1024)
```

A function of 8 KB or less gets `decompile_timeout_s`. Above 8 KB, the limit grows by 6 seconds for each KB, up to `top`. See [Configuration](Configuration#decompiler).

Example for each code:

```
call:   function(target="BigFunction", retry=true)
result: error decompile_timeout: BigFunction: timeout. The limit is decompile_timeout_max_s=600 in config.jsonc.

call:   function(target="BadFunction")
result: error decompile_failed: BadFunction: <text of the decompiler>.

call:   function(target="BadFunction", view="asm")    (the fix: read the assembly)
result: <the assembly lines>

call:   a call when the decompiler cannot open the program
result: error decompiler_failed: cannot open decompiler for program: <text>. details in logs\worker.log.

call:   a call whose job was cancelled
result: error cancelled: <text>. details in logs\worker.log.
```

A function that still fails with `listing_ok` set is shown as a block listing. The first line of the listing is `// decompile failed: <name>: <reason>. Block listing from the disassembly (not C).`

## Frameworks and file formats

| Code | Cause | Fix |
|---|---|---|
| `not_delphi` | The binary is not a Delphi or FPC program. | Use another tool, or another binary. |
| `not_dotnet` | The binary is not a .NET assembly. | Use `binary=` with a managed file. |
| `not_qt` | The project has no Qt binary. | Use another tool. |
| `not_native` | The target has no native code (for example a .NET method). | Use `dotnet_decompile`. |
| `managed` | The function is managed code. It has no machine code. | Use `dotnet_decompile`. |
| `tool_missing` | `ilspycmd` is not set or not found. | Run `airlock doctor --fix`, or set `ilspycmd` in `config.jsonc`. |
| `dotnet_failed` | The .NET metadata cannot be read. | Check that the file is a valid assembly. |
| `resources_failed` | The PE resources cannot be read. | Check that the file is a valid PE file. |
| `not_ole` | The file is not an OLE compound file. | Use `hexdump` instead. |
| `too_big` | The OLE stream is over the size limit. | Read a smaller stream. |

Example: `error tool_missing` on `dotnet_decompile`.

```powershell
airlock doctor --fix
```

Example for each code:

```
call:   dotnet_decompile(type="LicenseManager")        (the key ilspycmd is not set)
result: error tool_missing: "ilspycmd" is not set in config.jsonc (run airlock doctor --fix).

call:   dotnet_decompile(type="LicenseManager")        (the key points to a missing file)
result: error tool_missing: ilspycmd not found at C:\tools\ilspycmd.exe ("ilspycmd" in config.jsonc); run airlock doctor --fix.

call:   delphi_forms()                                 (the project holds a Qt program)
result: error not_delphi: no Delphi binaries; frameworks: qt (app.exe).

call:   dotnet_types(binary="nativelib.dll")
result: error not_dotnet: 'nativelib.dll' is a msvc binary without .NET metadata (managed assemblies: app.dll).

call:   qt_metaobjects()
result: error not_qt: the project has no Qt binary.

call:   switch_tables(function="app.dll!Check")        (a managed method)
result: error not_native: 'app.dll!Check' has no native code to analyse.

call:   function(target="app.dll!Check")               (view c, a managed method)
result: error managed: app.dll!Check is managed code with no machine code and no IL listing.

call:   dotnet_types(binary="broken.dll")
result: error dotnet_failed: cannot read metadata of broken.dll (<exception type>: <message>).

call:   pe_resources(binary="broken.exe")
result: error resources_failed: cannot read resources of broken.exe (<exception type>: <message>).

call:   ole_streams(path="d.bin")
result: error not_ole: d.bin is not an OLE compound file.

call:   hexdump(path="doc.ole", stream="BigStream")
result: error too_big: stream BigStream is over <n> MiB.
```

`--fix` downloads `ilspycmd.exe` to `%LOCALAPPDATA%\airlock\tools` and writes its path to the key `ilspycmd`. The tools of the sets `delphi` and `dotnet` are hidden by default. Turn them on with `airlock config --set disabled_sets "[]"` (see [Configuration](Configuration#tool-sets-disabled_sets-and-disabled_tools)). See also [Frameworks: Delphi](Frameworks-Delphi) and [Frameworks: .NET](Frameworks-DotNet).

## Specifications

| Code | Cause | Fix |
|---|---|---|
| `bad_topic` | The topic is not a path of lowercase segments, or it takes the path of a generated file (the topic `audit-summary`, or a topic that starts with `specs.json/` or `audit-summary.md/`). | Use a topic like `file-format/document/record-header`. |
| `bad_title` | The title is empty or too long. | Use a title that is 1 to the limit in characters. |
| `bad_body` | The body is empty or too long. | Use a body that is 1 to the limit in characters. |
| `bad_status` | The status is not `draft`, `reviewed` or `final`. | Use one of these. |
| `bad_format` | `spec_export` knows the format `md` only. | Use `md`. |
| `publish_conflict` | A target path in `clean\specs` is blocked (for example, a folder with the name `specs.json` or `audit-summary.md`), or `specs.json` cannot be read or is not a valid index. | Move or rename what the error names. For a damaged `specs.json`, restore a valid copy. Then export again. |
| `bad_source` | A source item is not in a valid form. | Use a form that the message lists. |
| `sources_required` | `spec_write` needs sources. | Add `sources`. |
| `spec_has_code` | The text has a code block or code. Specifications may not carry code. | Describe the behaviour in prose and tables. |
| `spec_has_address` | The text has an address. | Name the thing by its role. |
| `spec_has_bytes` | The text has a long run of hex bytes. | Describe the layout as fields. |
| `spec_has_ghidra_names` | The text has a Ghidra name such as `FUN_...`. | Use the role in prose. |
| `needs_approval` | The config key `require_spec_review` is on, so an agent cannot set a specification to `final` or publish it. | Review the specifications, then run `airlock spec-approve <project> --yes`. Or use a client with elicitation and accept the prompt: a declined, cancelled or unanswered prompt gives this error again. |

The message of a `spec_has_*` error names the line that failed. The filter checks the title and the body, and `spec_export` checks them again. Topics are lowercase path segments (`a-z0-9._-`).

Allowed in a spec: magic values and signatures (`4D 5A`), offsets, sizes, constants, message IDs, versions, and a test vector in the form `vector: in=616263 out=900150983cd24fb0d6963f7d28e17f72`.

Example: approve specifications.

```powershell
airlock spec-approve myproject
airlock spec-approve myproject --yes
```

Example: approve in the client. The agent calls `spec_export`. The client shows the prompt `Project myproject: approve and publish 1 specs to the clean folder?` with the check box `approve`. When the user accepts with the box checked, the export runs. When the user declines, or the client has no elicitation, the result is the `needs_approval` line again.

Example for each code:

```
call:   spec_write(topic="File Format", title="x", body="x", sources="app.exe!Load")
result: error bad_topic: 'File Format' is not a valid topic. topics are lowercase path segments, e.g. file-format/document/record-header.

call:   spec_write(topic="a/b", title="", body="x", sources="app.exe!Load")
result: error bad_title: the title must be 1 to 160 characters.

call:   spec_write(topic="a/b", title="x", body="", sources="app.exe!Load")
result: error bad_body: the body must be 1 to 200000 characters.

call:   spec_write(topic="a/b", title="x", body="x", sources="app.exe!Load", status="open")
result: error bad_status: status 'open' is not one of draft, reviewed, final.

call:   spec_export(format="html")
result: error bad_format: format 'html' is not supported (formats: md).

call:   spec_write(topic="a/b", title="x", body="x", sources="nosuch.exe!Load")
result: error bad_source: source 'nosuch.exe!Load': <reason>. accepted sources: binary!function, binary!0xADDRESS, [decompile|file_diff|resources|observation:]binary!function, or a method word alone such as 'observation'; separate items with commas.

call:   spec_write(topic="a/b", title="x", body="x", sources="")
result: error sources_required: spec_write needs sources. accepted sources: binary!function, binary!0xADDRESS, ...

call:   spec_write(..., body="Text\n```c\nint x;\n```")
result: error spec_has_code: line 2 opens a fenced block ('```c'). allowed: prose and field/offset/size/meaning tables.

call:   spec_write(..., body="The table is at 0x00401000.")
result: error spec_has_address: line 1 carries a pointer-sized hex literal ('The table is at 0x00401000.'). allowed: the thing by role, no address.

call:   spec_write(..., body="<a line of 16 or more hex bytes>")
result: error spec_has_bytes: line 1 carries a run of <n> or more hex bytes ('<the line>'). allowed: the byte layout as fields, not dumped bytes.

call:   spec_write(..., body="Calls FUN_00401000 to read it.")
result: error spec_has_ghidra_names: line 1 contains a Ghidra artefact name ('Calls FUN_00401000 to read it.'). allowed: the role in prose, no decompiler names.

call:   spec_write(..., status="final")               (require_spec_review is true)
result: error needs_approval: config require_spec_review is on; the user must approve final specs with `airlock spec-approve myproject`.
```

See [Clean-Room Workflow](Clean-Room-Workflow) and [Tools: Specifications](Tools-Specifications).

## Worker and Ghidra

| Code | Cause | Fix |
|---|---|---|
| `not_configured` | `ghidra_dir` is not set. | Run `airlock init --ghidra <folder>`. |
| `pyghidra_missing` | PyGhidra is not installed in the Python of airlock. | Run `airlock doctor --fix`. |
| `ghidra_start_failed` | PyGhidra or the JVM stopped during start. | Run `airlock doctor --start`. Check `jdk_dir`. See `worker.log`. |
| `ghidra_not_started` | A call came before Ghidra started. | Retry the call. |
| `ghidra_error` | Ghidra raised an exception. | See `worker.log`. |
| `version_mismatch` | The project came from another Ghidra version. | Create the project again. |
| `out_of_memory` | The JVM has too little memory. | Raise `jvm_max_memory` in config and restart. |
| `timeout` | The worker did not answer in time. The server restarted it. | Retry the call. |
| `worker_exited` | The worker process stopped. | Retry the call. See `worker.log`. |
| `io_error` | Ghidra could not read or write a file. | Check the disk and the folder rights. |

Internal worker codes: the worker protocol also has the codes `worker_stopped` (the worker was stopped by a server shutdown), `unknown_op`, `internal` and `bad_request`. A tool shows them only when the server and the worker disagree on a message. Restart the client, and report the case with `worker.log` if it repeats.

Example: out of memory.

```powershell
airlock config --set jvm_max_memory 8G
```

Restart the client.

Example for each code:

```
call:   any call that needs Ghidra                    (ghidra_dir is not set)
result: error not_configured: ghidra_dir is not set in config.jsonc; set it with airlock init --ghidra <path>. details in logs\worker.log.

call:   any call that needs Ghidra
result: error pyghidra_missing: pyghidra is not installed in C:\path\to\python.exe (<import error>). Run `airlock doctor --fix`. details in logs\worker.log.

call:   any call that needs Ghidra
result: error ghidra_start_failed: PyGhidra exited during startup (<code>); see logs/worker.log in the data dir; run airlock doctor --start. details in logs\worker.log.

call:   a call that reaches the worker before Ghidra starts
result: error ghidra_not_started: Ghidra is not running. Call start_ghidra first. details in logs\worker.log.

call:   a call that makes Ghidra raise an exception
result: error ghidra_error: <ExceptionClass>: <message>. details in logs\worker.log.

call:   a project that came from another Ghidra version
result: error version_mismatch: <text>. details in logs\worker.log.

call:   a call that needs more memory than the JVM has
result: error out_of_memory: <text>. Raise defaults.jvm_max_memory and restart. details in logs\worker.log.

call:   a call that the worker does not answer
result: error timeout: 'decompile' did not answer within 300s; worker was restarted. details in logs\worker.log.

call:   a call while the worker process is gone
result: error worker_exited: cannot write to worker: <text>. details in logs\worker.log.

call:   a call when Ghidra cannot read or write a file
result: error io_error: <text>. details in logs\worker.log.
```

The text `Raise defaults.jvm_max_memory` is the text of the code. The key is `jvm_max_memory` in the top level of `config.jsonc`.

## Messages of `airlock doctor`

Each line starts with `[OK   ]`, `[WARN ]`, `[FAIL ]` or `[FIXED]`. The command exits with code 1 if one line is `[FAIL ]`.

| Message | Fix |
|---|---|
| `python`: the version is not 3.12 to 3.13 (a warning) | Use Python 3.13. `pyproject.toml` requires 3.12 or newer, and the check in `doctor.py` accepts 3.12 to 3.13. |
| `config`: no config file | Run `airlock init --ghidra <folder>`. |
| `config`: the file is old (`version N < M; ... run airlock config upgrade`) | Run `airlock doctor --fix`, or `airlock config upgrade`. |
| `config`: the file is not valid JSONC | Fix the file at the line that the message names, or run `airlock init --force`. |
| `config`: an unknown key (a warning) | Remove the key, or use the key that the message suggests. |
| `data dir` or `projects root` on a network drive | Use a local disk. Change `index_dir` or `projects_root`. |
| `data dir` or `projects root`: cannot write | Check the folder rights, or change `index_dir` or `projects_root`. |
| `ghidra`: `ghidra_dir` is not set, or the folder is not Ghidra | Run `airlock init --ghidra <folder>`. |
| `ghidra/python`, `jpype bundle`: Ghidra has no wheel for this Python | Use Python 3.13. |
| `pyghidra bundle`: no PyGhidra wheel in the Ghidra folder | Use a full Ghidra release. |
| `jdk`: Java is missing or too old | Install JDK 21 or newer. Set `jdk_dir` in `config.jsonc`. |
| `pyghidra`: not installed or a wrong version | Run `airlock doctor --fix`. |
| `ilspycmd`: not found, not set or older than version 11 | Run `airlock doctor --fix`. The .NET tools need it: `dotnet_decompile` (error `tool_missing` without it) and the reading of WPF (BAML) resources for `dotnet_events` (a fact line `wpf: N BAML resources not read (...)` without it). Native analysis does not need it. |
| `idr_kb_dir`, `delphi sigdb`, `warp_dir`: no files | Optional. Only Delphi naming needs them. See [Frameworks: Delphi](Frameworks-Delphi). |
| `codex trust`: a project has a Codex profile and the Codex config of the user does not trust its clean folder (a warning) | Run `airlock doctor --fix`. It writes the trust entry. If the Codex config is not valid TOML, `--fix` changes nothing and warns `could not write <file>: invalid TOML ...`. Repair the file, then run `--fix` again. |
| `ghidra start`: the worker or Ghidra did not start | Read the code in the message and use its row above. |

Example for each message, in the order of the table:

```
[WARN ] python: 3.9.13 (C:\path\to\python.exe); airlock supports Python 3.12–3.13 only, use 3.13
[WARN ] config: no config file; run `airlock init --ghidra <path>`
[WARN ] config: version 0 < 1; 5 tools/keys missing; run airlock config upgrade
[FAIL ] config: C:\Users\<user>\AppData\Roaming\airlock\config.jsonc: invalid JSONC at <line and column>. Fix the file, or run airlock init --force.
[WARN ] config: C:\Users\<user>\AppData\Roaming\airlock\config.jsonc: unknown key 'token_budgt' (ignored); did you mean 'token_budget'?
[WARN ] data dir: Z:\airlock is on a network drive; SQLite WAL needs a local disk; move index_dir to a local disk
[WARN ] projects root: Z:\projects is on a network drive; Ghidra projects need a local disk; move projects_root to a local disk
[FAIL ] data dir: D:\locked: [Errno 13] Permission denied: 'D:\\locked'
[FAIL ] ghidra: ghidra_dir is not set; run `airlock init --ghidra <path>`
[WARN ] ghidra/python: Ghidra lists Python 3.11, 3.12, 3.13
[WARN ] jpype bundle: no bundled JPype wheel for Python 3.14 on this OS (bundled: <tags>); offline install will fail, use Python 3.13
[FAIL ] pyghidra bundle: no pyghidra wheel in Ghidra/Features/PyGhidra/pypkg/dist; use a full Ghidra release
[FAIL ] jdk: Java 17 from PATH (C:\...\java.EXE); Ghidra needs 21+; set jdk_dir to a JDK 21+ folder
[WARN ] jdk: java not on PATH; set jdk_dir to a JDK 21+ folder (or PyGhidra falls back to JAVA_HOME)
[FAIL ] pyghidra: 2.0.0 installed, Ghidra bundles 3.1.0; run `airlock doctor --fix`
[WARN ] ilspycmd: not set; optional, for .NET; run `airlock doctor --fix`
[WARN ] idr_kb_dir: D:/re/idr: no kb*.bin / syskb*.bin found
[WARN ] codex trust: demo: Codex ignores C:\Users\<user>\airlock-projects\demo\clean\.codex\config.toml (folder not trusted), the clean session can read dirty; run `airlock doctor --fix`
[OK   ] delphi sigdb: none in <folder>; build them from your own install with `airlock delphi-sigs build <Delphi install folder>` or `airlock delphi-sigs fpc-build <FPC install folder>` (they cannot be downloaded)
[OK   ] warp libraries: none in <folder>; optional, delphi-rtl-*.warp from github.com/psifertex/delphinja (signatures)
[FAIL ] ghidra start: ghidra_start_failed: <message> (log: <path>\worker.log)
```

Example of a failing check and its fix:

```
[FAIL ] pyghidra: not installed; run `airlock doctor --fix`
```

```powershell
airlock doctor --fix
```

```
[FIXED] pyghidra: installed pyghidra from <ghidra>\Ghidra\Features\PyGhidra\pypkg\dist
```

Example of a start failure:

```
[FAIL ] ghidra start: ghidra_start_failed: <message> (log: <path>\worker.log)
```

Run `airlock doctor --start` again after you set `jdk_dir`, and read the log that the line names.

## Other problems

| Problem | Cause | Fix |
|---|---|---|
| The client shows no airlock tools. | The server did not start, or the client was not restarted. | Run the registered command by hand. Run `airlock doctor --start`. Start a new client session. |
| A tool of the set `delphi` or `dotnet` is missing. | These sets are off by default. | `airlock config --set disabled_sets "[]"`, then restart the client. |
| `patch_bytes` is missing. | The tool is off by default. | Remove it from `disabled_tools`. It also needs `allow_writes`. |
| A write tool is missing. | `allow_writes` is `false`. | `airlock config --set allow_writes true`, then restart the client. |
| Analysis is slow. | Real-time scanning slows the Ghidra project writes. | Add a Windows Defender exclusion. See [Installation](Installation#windows-defender-exclusion). |
| The computer is slow while the agent works. | The background decompile pass uses the processors. | Set `bulk_decompile` to `lazy`, or lower `decompile_cpu_min` and `decompile_cpu_max`. |
| A long answer ends with `… N more lines. cursor=<id>`. | The answer is over the budget. | Call the tool with `cursor=<id>`, or raise the budget with `budget=`. |
| A framework table, a link or a feature looks old after an update of airlock. | The stored version of that part is older than the code. | Call `reindex` (scope `stale`). Read the progress with `index_status`. |
| A framework table is wrong, or a decompile or link is missing. | The derived data is damaged or was built by a bug. | Call `reindex(scope="analyzers")`. |
| The functions, strings, imports or edges of a binary look wrong or old. | The extraction tables do not match the Ghidra project. | Call `reindex(scope="all")`. Notes, specs and agent features stay. |
| A tool call in a clean session ends with `airlock guard: blocked, <tool> reaches denied path <path>. A clean session reads only the published specs.` | The hook of the clean folder blocked the call: the command or the path names the dirty folder, the manifest, the data folder, the original program folder or `config.jsonc`. | Read the specs with `spec_read` in place of the file. If the call is wrong for a clean session, this is the intended result. See [MCP Client Setup](MCP-Client-Setup#the-claude-code-hook-airlock-guard). |
| Every call in the clean folder ends with `airlock guard: blocked, hook input could not be checked (<error>).` | The hook fails closed: it could not read the input of Claude Code. | Check the `command` path in `clean\.claude\settings.json`. Open the dirty project, or run `project_create` again, so that airlock writes the hook with the current Python. |
| The hook cannot start (the `command` path does not exist). | airlock was moved or reinstalled after the project was made. | Open the dirty project once, or run `project_create` again. The entry that airlock owns is replaced, not added twice. |
| The Codex session in `clean\` can read the dirty folder. | Codex applies a project file `.codex\config.toml` only in a trusted folder, and the clean folder is not in the Codex config of the user. `airlock doctor` shows `[WARN ] codex trust`. | Run `airlock doctor --fix`. It adds the clean folder with `trust_level = "trusted"` to `config.toml` in `CODEX_HOME` or `~\.codex`. |
| The config change has no effect. | The client keeps the old server process. | Restart the client. |
| `airlock config --set` says `set failed (file restored)`. | The new value made the file invalid. | Read the message, and use a valid value. The file is unchanged. |

Example for each row:

```
call:   (the client shows no airlock tools)
result: run the registered command by hand: airlock serve --profile dirty   (it must wait for input and print no error)

call:   delphi_forms()                                (the set delphi is off)
result: the tool is not in the tool list; run: airlock config --set disabled_sets "[]"

call:   patch_bytes(address="0x00401000", hex="90")   (patch_bytes is in disabled_tools)
result: the tool is not in the tool list; run: airlock config --set disabled_tools ""

call:   rename(target="main", new_name="start")       (allow_writes is false)
result: error writes_disabled: allow_writes is off in config.jsonc.

call:   function(target="BigFunction")                (the answer is over the budget)
result: <the first part>
        … 120 more lines. cursor=c_7f3a

call:   function(cursor="c_7f3a")
result: <the next part>

call:   reindex()                                     (a part is older than the code)
result: reindex r1 queued: scope stale, 1 binary, <N> steps (<step kinds>); progress in index_status.

call:   reindex(scope="analyzers", binary="app.exe")  (a framework table is wrong)
result: reindex r2 queued: scope analyzers, 1 binary, <N> steps (<step kinds>); progress in index_status.

call:   reindex(scope="all")                          (the extraction tables look wrong)
result: reindex r3 queued: scope all, 1 binary, <N> steps (re-read, invalidate, <step kinds>); progress in index_status.
```

For a slow computer, set `bulk_decompile` to `lazy`:

```powershell
airlock config --set bulk_decompile lazy
```

```
bulk_decompile = "lazy"
```

## Related pages

- [Installation](Installation)
- [Configuration](Configuration)
- [CLI Reference](CLI-Reference)
- [Output Conventions](Output-Conventions)
