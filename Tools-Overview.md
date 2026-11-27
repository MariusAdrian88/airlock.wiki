airlock groups its tools into sets. A configuration file decides which sets and tools the server shows to the agent. This page explains the set model, lists every set and tool, and shows which tool answers which question.

## The tool-set model

The catalog in [`src/airlock/config/catalog.py`](https://github.com/MariusAdrian88/airlock/blob/main/src/airlock/config/catalog.py) lists every tool that airlock knows, by set. The configuration file `config.jsonc` decides which of them the server exposes. Each tool has three flags.

| Flag | Meaning |
|---|---|
| `clean_safe` | The tool returns no code, addresses or bytes, or it redacts its output by session role. A clean session may use only these tools. |
| `writes` | The tool changes the Ghidra project. It is hidden unless `allow_writes` is on. |
| `always_on` | `disabled_tools` and `disabled_sets` cannot hide the tool. The loader ignores such an entry and prints a warning. Role gating still applies. |

### Hide sets and tools

Two configuration keys hide tools. Both are lists. See [Configuration](Configuration) for the full key list.

| Key | Default | Meaning |
|---|---|---|
| `disabled_sets` | `["delphi", "dotnet"]` | Names of sets to hide. |
| `disabled_tools` | `["patch_bytes"]` | Names of single tools to hide. |
| `allow_writes` | `true` | `false` hides every tool with the `writes` flag (the `annotate` set). |

Rules:

- A tool is exposed when it is not in `disabled_tools`, its set is not in `disabled_sets`, and (for write tools) `allow_writes` is on.
- The sets `delphi` and `dotnet` and the tool `patch_bytes` are off by default. Remove them from the lists to turn them on.
- A name that is not in the catalog gives a warning (`unknown tool` or `unknown set`) and is ignored. `airlock doctor` reports it.
- A tool in the catalog that has no implementation yet is not advertised to the agent. In this version these tools are not implemented: `type_inspect`, `type_search`, `reindex` and `frontier`. A direct call returns `error not_implemented`. The project map (tool `overview`) already contains the frontier list.

```
frontier()
error not_implemented: frontier is planned for M3 and not available yet.
```

The numbers of the milestones are `M2` for `type_inspect` and `type_search`, and `M3` for `reindex` and `frontier`. A name that is not in the catalog returns `error unknown_tool: <name> is not a tool of this server.`
- A clean profile or a clean session exposes only the `clean_safe` tools. `disabled_tools` can remove more of them. It cannot add any.

### Example: change the tool list

The tool `project_info` shows the tools that the session can call. It lists tool names, not set names. This is the output of a dirty session with the default configuration (the output of the other lines is cut):

```
airlock 0.1.0 | profile dirty (role dirty) | writes on
session role dirty | project demo
tools (47): open_binary list_binaries outline search function xrefs callgraph
   strings rename retype comment annotate struct_define rtti_classes vtable
   mfc_message_maps qt_metaobjects pe_resources dialogs menus string_tables
   version_info trace_values switch_tables constants ole_streams hexdump
   file_diff record_guess spec_write spec_read spec_list spec_export overview
   project_describe features feature feature_define path graph_export
   program_add function_map cluster_label index_status program_scan projects
   project_info
```

The list has no `patch_bytes` (tool `disabled_tools`), no `delphi_*` tools (set `delphi`) and no `dotnet_*` tools (set `dotnet`). It has no `project_open` and no `project_create`, because a bound session cannot call them. It has no `type_inspect`, `type_search`, `reindex` and `frontier`, because they are not implemented.

To turn on the set `delphi` and the tool `patch_bytes`, and to hide the tool `hexdump`, write this in `config.jsonc`:

```jsonc
{
  // The set dotnet stays off. The set delphi is on.
  "disabled_sets": ["dotnet"],
  // patch_bytes is not in the list, so it is on. hexdump is off.
  "disabled_tools": ["hexdump"]
}
```

The command line does the same: `airlock config --set disabled_sets dotnet` and `airlock config --set disabled_tools hexdump`. The server reads the file when it starts. Restart the server. The new `project_info` output is:

```
tools (50): open_binary list_binaries outline search function xrefs callgraph
   strings rename retype comment annotate struct_define patch_bytes
   rtti_classes vtable mfc_message_maps qt_metaobjects delphi_classes
   delphi_forms delphi_events pe_resources dialogs menus string_tables
   version_info trace_values switch_tables constants ole_streams file_diff
   record_guess spec_write spec_read spec_list spec_export overview
   project_describe features feature feature_define path graph_export
   program_add function_map cluster_label index_status program_scan projects
   project_info
```

Three names were added (`delphi_classes`, `delphi_forms`, `delphi_events`), plus `patch_bytes`. One name was removed (`hexdump`). To hide all write tools, set `allow_writes` to `false`: the list then has 42 tools and no `rename`, `retype`, `comment`, `annotate` and `struct_define`.

In an unbound session the list is short and ends with a count:

```
tools (5): program_scan project_create projects project_open project_info (+44 more after project_open)
```

A clean session shows the clean-safe tools only. After `project_open` with the role `clean` the output is:

```
airlock 0.1.0 | role clean | project demo
tools (5): spec_read spec_list spec_export projects project_info
```

The set of clean-safe tools has six tools: `spec_read`, `spec_list`, `spec_export`, `projects`, `project_open` and `project_info`. The list above has five, because `project_open` returns `error role_locked` in a bound session.

A configuration problem appears as an extra line at the end of the `project_info` output. Examples:

```
warning: config: spec_list is always on and cannot be disabled (ignored)
warning: unknown tool 'hexdum' in disabled_tools (ignored)
warning: unknown set 'delfi' in disabled_sets (ignored)
```

### Always-on tools

These tools cannot be disabled:

| Tool | Set |
|---|---|
| `spec_read`, `spec_list` | spec_read |
| `index_status`, `program_scan`, `project_create` | admin |
| `projects`, `project_open`, `project_info` | admin |

### Sessions and roles

Every session starts unbound. In an unbound session only `projects`, `project_open`, `project_create`, `program_scan` and `project_info` work. Any other tool returns `error unbound`. `project_open` or a successful `project_create` binds the session to one project and one role (`dirty` or `clean`). The role cannot change afterwards. See [Sessions and Projects](Sessions-and-Projects) and [Clean-Room Workflow](Clean-Room-Workflow).

- A dirty session may use every exposed tool.
- A clean session may use only `spec_read`, `spec_list`, `spec_export`, `projects`, `project_open` and `project_info`. Other tools return `error wrong_role`.

Examples of the gate lines. The unbound line lists the projects, so the agent can choose one:

```
function(target="main")
error unbound: no project is open. projects: demo, other.

project_open(name="demo", role="dirty")
project_open(name="demo", role="clean")
error role_locked: this session is already dirty for demo; other work needs a new session.

project_open(name="demo", role="admin")
error bad_role: role 'admin' is not dirty or clean.

project_open(name="zzz", role="dirty")
error not_found: no project 'zzz' (have: demo, other).
```

In a clean session a tool that is not clean-safe returns this line:

```
rename(target="main", new_name="x")
error wrong_role: rename is not available in a clean-room session (clean tools: spec_read, spec_list, spec_export).
```

A server that starts with `--profile clean` accepts only the role `clean`:

```
project_open(name="demo", role="dirty")
error wrong_role: this server was started with --profile clean.
```

### Writes

Write tools (set `annotate`) need `allow_writes` and a dirty session. With `allow_writes` off the tools are hidden from the tool list. A direct call returns `error writes_disabled`. See [Tools-Annotate](Tools-Annotate).

```
rename(target="main", new_name="x")
error writes_disabled: allow_writes is off in config.jsonc.
```

## Resources and prompts

The server exposes tools only. It does not publish MCP resources or MCP prompts. The word "resources" in the tool names `pe_resources`, `dialogs`, `menus`, `string_tables` and `version_info` means Windows PE resources, not MCP resources. They are in the `resources` set and are documented in [Tools-Resources-and-File-Formats](Tools-Resources-and-File-Formats). The server sends one short instruction text to the client when the connection starts.

## Tool sets

| Set | Default | Tools | Documented in |
|---|---|---|---|
| core | on | `open_binary`, `list_binaries`, `outline`, `search`, `function`, `xrefs`, `callgraph`, `strings` | [Tools-Core-and-Types](Tools-Core-and-Types) |
| types | on | `type_inspect`, `type_search` (planned, not implemented) | [Tools-Core-and-Types](Tools-Core-and-Types) |
| annotate | on, needs `allow_writes` | `rename`, `retype`, `comment`, `annotate`, `struct_define`, `patch_bytes` (off by default) | [Tools-Annotate](Tools-Annotate) |
| map | on | `overview`, `project_describe`, `features`, `feature`, `feature_define`, `path`, `graph_export` | [Tools-Map-and-Admin](Tools-Map-and-Admin) |
| admin | on | `index_status`, `program_scan`, `project_create`, `projects`, `project_open`, `project_info`, `program_add`, `function_map`, `cluster_label`, `reindex` (planned), `frontier` (planned) | [Tools-Map-and-Admin](Tools-Map-and-Admin) |
| dataflow | on | `trace_values`, `switch_tables`, `constants` | [Tools-Dataflow](Tools-Dataflow) |
| resources | on | `pe_resources`, `dialogs`, `menus`, `string_tables`, `version_info` | [Tools-Resources-and-File-Formats](Tools-Resources-and-File-Formats) |
| fileformat | on | `ole_streams`, `hexdump`, `file_diff`, `record_guess` | [Tools-Resources-and-File-Formats](Tools-Resources-and-File-Formats) |
| spec_write | on | `spec_write` | [Tools-Specifications](Tools-Specifications) |
| spec_read | on | `spec_read`, `spec_list`, `spec_export` | [Tools-Specifications](Tools-Specifications) |
| cpp | on | `rtti_classes`, `vtable`, `mfc_message_maps`, `qt_metaobjects` | [Frameworks-CPP-MFC](Frameworks-CPP-MFC), [Frameworks-Qt](Frameworks-Qt) |
| delphi | off | `delphi_classes`, `delphi_forms`, `delphi_events` | [Frameworks-Delphi](Frameworks-Delphi) |
| dotnet | off | `dotnet_types`, `dotnet_decompile`, `dotnet_events` | [Frameworks-DotNet](Frameworks-DotNet) |

### Flags per tool

| Tool | Set | clean_safe | writes | always_on |
|---|---|---|---|---|
| `open_binary`, `list_binaries`, `outline`, `search`, `function`, `xrefs`, `callgraph`, `strings` | core | no | no | no |
| `type_inspect`, `type_search` | types | no | no | no |
| `rename`, `retype`, `comment`, `annotate`, `struct_define`, `patch_bytes` | annotate | no | yes | no |
| `rtti_classes`, `vtable`, `mfc_message_maps`, `qt_metaobjects` | cpp | no | no | no |
| `delphi_classes`, `delphi_forms`, `delphi_events` | delphi | no | no | no |
| `dotnet_types`, `dotnet_decompile`, `dotnet_events` | dotnet | no | no | no |
| `pe_resources`, `dialogs`, `menus`, `string_tables`, `version_info` | resources | no | no | no |
| `trace_values`, `switch_tables`, `constants` | dataflow | no | no | no |
| `ole_streams`, `hexdump`, `file_diff`, `record_guess` | fileformat | no | no | no |
| `spec_write` | spec_write | no | no | no |
| `spec_read`, `spec_list` | spec_read | yes | no | yes |
| `spec_export` | spec_read | yes | no | no |
| `overview`, `project_describe`, `features`, `feature`, `feature_define`, `path`, `graph_export` | map | no | no | no |
| `reindex`, `frontier`, `program_add`, `function_map`, `cluster_label` | admin | no | no | no |
| `index_status`, `program_scan`, `project_create` | admin | no | no | yes |
| `projects`, `project_open`, `project_info` | admin | yes | no | yes |

The file [docs/TOOLS.md](https://github.com/MariusAdrian88/airlock/blob/main/docs/TOOLS.md) is generated from the catalog and has the same data.

## Shared behaviour of the tools

All tools follow the rules in [Output-Conventions](Output-Conventions). These rules matter for every tool page:

- Output is plain text, one item per line. It is never JSON.
- The default budget is `token_budget` (2000 tokens). `function` uses `function_budget` (10000). A call can pass `budget=`. The key `max_budget` (32000) caps it. The cap is never lower than the default of the tool.
- A list that is too long ends with `… N more lines. cursor=<id>`. A call with only `cursor=` shows the next page.
- An error is one line: `error <code>: <what happened>. <what to do next>.` See [Troubleshooting](Troubleshooting).
- Most tools take `binary` (a binary name or a sha256 prefix). You can omit it when the project has one binary. With several binaries, `search` and `strings` cover all ready binaries. `function`, `xrefs` and `callgraph` look the target up in all ready binaries.
- A target is a name, an address, `binary!name` or `name@binary`. An address inside a function resolves to that function, and the answer says so.
- When a tool reads an argument in a different way than you wrote it, it puts a fact line first, for example `(binary: app.exe)` or `(kind: Functions read as function)`.

Examples of the shared behaviour. A call with `limit` and a cursor:

```
xrefs(target="ReadFile", limit=1)
xrefs to KERNEL32!ReadFile (import, 2 binaries), 3 refs: 1 call, 2 call_imp
  [host.exe] 0x00401010  Main                                 call
… 2 more lines. cursor=c_4939
```

```
xrefs(cursor="c_4939")
```

A call with a smaller or larger `budget` (in tokens). A small budget cuts the output and gives a cursor:

```
function(target="host.exe!Main", budget=500, outline=false)
// lines 1-118 of 304, function ~1092 tokens (budget 500)
...
… 186 more lines. cursor=c_16fd
```

A cursor that the server does not know, or that belongs to another tool, gives an error:

```
search(cursor="c_nope")
error bad_cursor: cursor 'c_nope' is unknown or expired.

xrefs(cursor="c_79bb")
error bad_cursor: cursor 'c_79bb' belongs to another tool.
```

A binary name that is wrong is corrected when the project has one binary, or when the name without extension matches. The answer starts with a fact line. A kind in another form is read as the right kind:

```
search(query="main", binary="host")
(binary: host.exe)
search 'main': 1 hits
function Main 0x00401000 auto,64B

xrefs(target="ReadFile", kind="Calls")
(kind: Calls read as call)
xrefs to KERNEL32!ReadFile (import, 2 binaries), 3 refs: 1 call, 2 call_imp
...
```

When no rule can correct the binary name, the answer is an error:

```
outline(binary="zzz")
error not_found: no binary 'zzz' in project 'proj' (have: host.exe, plug.dll, tool.exe).
```

A target that is a name, an address, `binary!name` or `name@binary`:

```
function(target="Main", view="signature")
error ambiguous: 'Main' matches 2 functions: host.exe!Main 0x00401000, tool.exe!Main 0x00501000.

function(target="tool.exe!Main", view="signature")
function(target="Main@tool.exe", view="signature")
0x00501000 Main [64 bytes, auto] callers 0

function(target="host.exe!0x401004", view="signature")
resolved from interior address 0x00401004 to Main at 0x00401000
0x00401000 Main [64 bytes, auto] callers 0
```

A project that is not analysed yet gives this line for the binary that is not ready:

```
outline(binary="tool.exe")
error not_analysed: binary 'tool.exe' is analysing (62%, 41s).
```

## Which tool for which question

| Question | Tool |
|---|---|
| Which program do I analyse? What does the folder contain? | `program_scan` |
| Start a new project from a program folder | `project_create` |
| Which projects exist? Open one | `projects`, `project_open` |
| What is the state of the session and the config? | `project_info` |
| Is the analysis finished? How long does it take? | `index_status` |
| Add more files of the program to the project | `program_add` |
| Add one file to a project by path | `open_binary` |
| What binaries does the project hold? | `list_binaries` |
| Give me the whole picture of the project | `overview` |
| What is the binary made of (sections, imports, entry point)? | `outline` |
| Find a function, a string or an import by name | `search` |
| Find a string by text or regular expression and see who uses it | `strings` |
| Show the code of a function | `function` |
| Who calls this function? What does it call? | `xrefs`, `callgraph` |
| How does A reach B? | `path` |
| Which part of the program does a task (a feature)? | `features`, `feature`, `feature_define` |
| Which subsystems does the program have? | `function_map`, `cluster_label` |
| Draw a graph for the user | `graph_export` |
| Which functions use this magic number? | `constants` |
| Which values flow into this variable? | `trace_values` |
| What are the cases of this `switch`? | `switch_tables` |
| Show a dialog, a menu, a string table or the version info | `dialogs`, `menus`, `string_tables`, `version_info`, `pe_resources` |
| List C++ classes and virtual tables | `rtti_classes`, `vtable` |
| List MFC message handlers | `mfc_message_maps` |
| List Qt signals and slots | `qt_metaobjects` |
| Delphi classes, forms and events | `delphi_classes`, `delphi_forms`, `delphi_events` |
| .NET types, C# code and event handlers | `dotnet_types`, `dotnet_decompile`, `dotnet_events` |
| Look into a data file or an OLE file | `ole_streams`, `hexdump`, `file_diff`, `record_guess` |
| Name a function, a variable or an address | `rename` |
| Change the type of a variable | `retype` |
| Describe a structure | `struct_define` |
| Add a comment to the code | `comment` |
| Save what I learned about a function | `annotate` |
| Change bytes in the Ghidra program | `patch_bytes` |
| Write a specification for the clean side | `spec_write` |
| Read, list or publish specifications | `spec_read`, `spec_list`, `spec_export` |

A typical dirty session runs in this order: `projects` or `program_scan` and `project_create`, then `index_status`, `overview`, `features`, `function_map`, then `search`, `strings`, `function`, `xrefs` and `callgraph`, then `rename`, `annotate` and `spec_write`. See [Quickstart](Quickstart).
