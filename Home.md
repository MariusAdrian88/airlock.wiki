airlock is a lean Ghidra MCP server for clean-room reverse engineering of Windows software. It gives an AI agent indexed decompilation, small answers and a strict split between analysis work and specification work.

This wiki is the user manual. The repository documents ([DESIGN.md](https://github.com/MariusAdrian88/airlock/blob/main/docs/DESIGN.md) is the source of truth) hold the full design. The pages here explain how to install, configure and use airlock.

## What airlock is

airlock connects an MCP client (for example Claude Code) to Ghidra. The agent asks for a function, a string or a call tree. airlock answers from a local index and returns a short text answer. The agent does not read the whole program.

airlock follows five key ideas.

| Idea | What it means |
|---|---|
| Light on context | There are few tools. No tool has an output schema. Answers are compact plain text with a token budget. A long answer ends with a cursor, for example `… 412 more lines. cursor=c_7f3a`. See [Output Conventions](Output-Conventions). |
| Index once | Ghidra analyses a binary one time and decompiles its functions in the background. The results go into a local SQLite index. Later calls read the index. See [Storage and Index](Storage-and-Index) and [Indexing Pipeline](Indexing-Pipeline). |
| Tool sets | Tools are grouped in sets (for example `core`, `cpp`, `delphi`, `dotnet`). You hide a tool or a set with `disabled_tools` or `disabled_sets` in the config file. See [Tools Overview](Tools-Overview) and [Configuration](Configuration). |
| Clean room | A `dirty` session analyses code and writes specifications. A `clean` session sees only the specifications. It never sees code, addresses or bytes. See [Clean-Room Workflow](Clean-Room-Workflow). |
| Only the Ghidra path is required | All settings are in one file, `%APPDATA%\airlock\config.jsonc`. Only `ghidra_dir` must be set. There are no environment variables. See [Configuration](Configuration). |

Example. The agent asks for the strings that match a text. airlock answers with one line per match and ends with a cursor when the answer is longer than the budget:

```
strings(pattern="License")
```

```
<one line per matching string, with the functions that reference it>
… 38 more lines. cursor=c_7f3a
```

The agent reads the next part with the same tool and `cursor="c_7f3a"`. For the exact line format, see [Output Conventions](Output-Conventions).

Example. Hide a tool set and a tool in `%APPDATA%\airlock\config.jsonc`:

```jsonc
"disabled_sets": ["delphi", "dotnet"],
"disabled_tools": ["patch_bytes"]
```

## Supported targets

airlock is Windows-first. It analyses Windows PE files (executables and DLLs).

| Target | Notes |
|---|---|
| Native PE, MSVC and MinGW builds | 32-bit and 64-bit. MSVC RTTI and vtables are read by `rtti_classes` and `vtable`. |
| MFC programs | `mfc_message_maps` decodes message maps, dispatch maps, interface maps and event sink maps. See [Frameworks: C++ and MFC](Frameworks-CPP-MFC). |
| Qt programs (Qt 5 and Qt 6) | `qt_metaobjects` lists signals, slots and properties. See [Frameworks: Qt](Frameworks-Qt). |
| Delphi programs (and Free Pascal) | The set `delphi` is off by default. See [Frameworks: Delphi](Frameworks-Delphi). |
| .NET assemblies | The set `dotnet` is off by default. C# comes from `ilspycmd`. See [Frameworks: .NET](Frameworks-DotNet). |

Other targets are out of scope. A file that is not a Windows PE file gives `error unsupported`.

Example. The agent calls `open_binary(project="target", path="C:\work\notes.txt")` with a text file:

```
error unsupported: 'notes.txt' is not a PE file. airlock opens Windows PE executables and DLLs.
```

Example. Check which sets are on with `airlock config`:

```
disabled_sets = ["delphi", "dotnet"] | default ["delphi", "dotnet"] | built-in
```

To turn on `delphi` and `dotnet`, run `airlock config --set disabled_sets "[]"` and restart the client.

## The two-process picture

airlock runs as two processes. The MCP server is a Python process that never starts a Java virtual machine. It handles the MCP client, the config, the tool registry, the budgets, the cursors and the SQLite index. The worker is a second Python process with PyGhidra and a JVM. It owns the Ghidra project and does the import, the analysis, the decompilation and every Ghidra write. The server and the worker talk through a JSON-lines protocol on pipes. If the worker stops, the server restarts it. See [Architecture](Architecture).

```
MCP client (Claude Code, OpenCode, ...)
   |  stdio, MCP
   v
airlock server  (Python, no JVM)
   |  stdio, JSON lines
   v
airlock worker  (Python + PyGhidra + JVM)
```

## First steps

1. Read [Installation](Installation) and install airlock.
2. Register the server with your client: [MCP Client Setup](MCP-Client-Setup).
3. Follow the [Quickstart](Quickstart) to make your first project.

## Manual contents

### Getting started

| Page | Description |
|---|---|
| [Installation](Installation) | Requirements, the four install ways, `airlock init`, `airlock doctor`, data folders. |
| [Optional Programs](Optional-Programs) | How to install ilspycmd, the Delphi databases, IDR files, WARP libraries and other optional programs. |
| [Quickstart](Quickstart) | First project end to end, five typical tasks, a first clean-room pass. |
| [MCP Client Setup](MCP-Client-Setup) | Register `airlock serve` with Claude Code and OpenCode; the `--profile` option. |
| [Configuration](Configuration) | Every key of `config.jsonc`, with type, default and meaning. |
| [CLI Reference](CLI-Reference) | Every `airlock` sub-command and flag, with examples. |
| [Troubleshooting](Troubleshooting) | Every error code and every `airlock doctor` message, with cause and fix. |

### Concepts

| Page | Description |
|---|---|
| [Architecture](Architecture) | Server, worker, protocol and the rules between them. |
| [Storage and Index](Storage-and-Index) | Project folders, the Ghidra project, the SQLite index and data locations. |
| [Indexing Pipeline](Indexing-Pipeline) | How analysis, extraction and background decompilation fill the index. |
| [Output Conventions](Output-Conventions) | Budgets, cursors, error lines, target forms and detail levels. |
| [Sessions and Projects](Sessions-and-Projects) | Project creation, `project_open`, roles and session binding. |
| [Clean-Room Workflow](Clean-Room-Workflow) | Dirty and clean roles, specification filter, publishing and approval. |

### Tool reference

| Page | Description |
|---|---|
| [Tools Overview](Tools-Overview) | All tool sets, the catalog flags and which tools are off by default. |
| [Tools: Core and Types](Tools-Core-and-Types) | Search, read and follow code; search and inspect data types. |
| [Tools: Annotate](Tools-Annotate) | Tools that write to the Ghidra project. |
| [Tools: Map and Admin](Tools-Map-and-Admin) | Project map, features, subsystems, queue and status, reindex and frontier. |
| [Tools: Dataflow](Tools-Dataflow) | Value tracing, switch tables and constants. |
| [Tools: Resources and File Formats](Tools-Resources-and-File-Formats) | PE resources and raw file inspection. |
| [Tools: Specifications](Tools-Specifications) | Write, read, list and export specifications. |

### Frameworks

| Page | Description |
|---|---|
| [Frameworks: C++ and MFC](Frameworks-CPP-MFC) | MSVC RTTI, vtables and MFC message maps. |
| [Frameworks: Qt](Frameworks-Qt) | Qt meta-objects, signals, slots and connect calls. |
| [Frameworks: Delphi](Frameworks-Delphi) | Delphi classes, forms, events and the signature databases. |
| [Delphi Databases](Delphi-Databases) | How to build the signature databases, the RTTI database, WARP libraries and IDR files that name Delphi and Free Pascal routines. |
| [Frameworks: .NET](Frameworks-DotNet) | .NET metadata and C# decompilation. |

### Project

| Page | Description |
|---|---|
| [Development](Development) | Build from a clone, run tests, add a tool, rules for contributors. |
| [Legal and FAQ](Legal-and-FAQ) | Intended use, your responsibility, license and common questions. |

## Where to get help

- Each error is one line: `error <code>: <what happened>. <next step>.` Look up the code in [Troubleshooting](Troubleshooting).
- Run `airlock doctor --start` to check the installation.
- Logs are in `%LOCALAPPDATA%\airlock\logs`.
- Source and issues: [github.com/MariusAdrian88/airlock](https://github.com/MariusAdrian88/airlock).
