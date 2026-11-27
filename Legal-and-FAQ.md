This page has the legal note, the license and answers to common questions about airlock.

## Legal note

airlock is meant for lawful analysis. In particular it supports work on interoperability under EU Directive 2009/24/EC, Article 6. Interoperability with file formats is the main use case of the project.

Article 6 of the directive allows decompilation when all of these conditions are true:

- the decompilation is indispensable to obtain the information that is necessary to achieve interoperability of an independently created program;
- the information is not otherwise readily available;
- the work is confined to the parts of the program that are necessary.

Article 8 states that contract terms that are contrary to Article 6 are null and void.

You are responsible for having the right to analyse the software that you load into airlock. The law is different in different countries. The license of the software can add limits. airlock does not check any of this.

The clean-room design of airlock helps you keep the analysis and the new implementation apart. See [Clean-Room-Workflow](Clean-Room-Workflow). A tool cannot make a session clean room by itself. A single agent session that both decompiles and implements is not clean room, whatever the tooling does.

**This is not legal advice.** Ask a lawyer if you are not sure.

## License

airlock is released under the MIT license. The license text is in the file [LICENSE](https://github.com/MariusAdrian88/airlock/blob/main/LICENSE).

The file [THIRD_PARTY_NOTICES.md](https://github.com/MariusAdrian88/airlock/blob/main/THIRD_PARTY_NOTICES.md) lists the projects that airlock depends on or takes ideas from, with their licenses. It has these groups:

- Runtime dependencies that airlock does not redistribute: Ghidra and PyGhidra (Apache-2.0), the MCP Python SDK (MIT), `json5` (Apache-2.0) and `capstone` (BSD-3-Clause, only for `airlock delphi-sigs build`).
- Format references and optional data sources, for example IDR (MIT), WARP and delphinja (Apache-2.0 and MIT) and ILSpy (MIT). airlock copies no code from these projects. The IDR knowledge bases, the WARP libraries and the signature databases are supplied or built by the user and are never committed.

Ghidra, the JDK and `ilspycmd` are not part of airlock. You install them separately and you accept their licenses.

## FAQ

### Why does airlock answer in plain text and not in JSON?

The aim of the project is a small agent context. Plain text with one item per line costs fewer tokens than JSON. A tool has no output schema, and its description is one sentence. A result has a token budget (2000 tokens by default), and a longer result ends with a `cursor=` line. See [Output-Conventions](Output-Conventions).

Example. The call `rtti_classes limit=2` gives plain text, one class on each line. The last line is the cursor. The call `rtti_classes cursor="<id>"` gives the next lines:

```text
CAboutDlg vtable 0x0045a010 slots 63 bases CDialog
CChildFrame vtable 0x0045a1c0 slots 64 bases CMDIChildWnd
… 22 more lines. cursor=<id>
```

An error is one line:

```text
error not_found: no message map for 'CNope'. classes with a map: CAboutDlg, CChildView, CMainFrame.
```

### Why are there no environment variables?

This is a project rule. All settings live in one file, `%APPDATA%\airlock\config.jsonc`. That file is the only place that you have to look at, and it is the same for every MCP client. Use `airlock config` to show the keys, `airlock config --set KEY VALUE` to change one and `airlock config validate` to check the file. See [Configuration](Configuration).

```powershell
airlock config --set allow_writes true
airlock config validate
```

```text
allow_writes = true
config ok
```

The command `airlock config` shows one line for each key. A key that differs from the default has a `*` at the end of its line:

```text
disabled_sets = ["dotnet"] | default ["delphi", "dotnet"] | global file  *
```

### Can I use airlock without Ghidra?

Only in part. Most tools need Ghidra, because they use the analysis and the decompiler. These tools do not need a Ghidra analysis:

- the `fileformat` tools (`ole_streams`, `hexdump`, `file_diff`, `record_guess`);
- the resource tools (`pe_resources`, `dialogs`, `menus`, `string_tables`, `version_info`), which read the PE file;
- the .NET tools for managed-only assemblies. See [Frameworks-DotNet](Frameworks-DotNet);
- `program_scan`, which does a light scan of a folder.

The command `airlock doctor --start` checks that Ghidra starts. See [Installation](Installation).

Examples of tools that work on a project without a finished Ghidra analysis (placeholder values):

```text
pe_resources type="ICON"
menus
program_scan path="D:\samples\demo"
dotnet_types query="Main"
hexdump path="data.bin" offset=0 length=32
```

The tool `program_scan` reads the folder and gives a time estimate. Its first line has the form:

```text
D:\samples\demo | 3 PE, 2 data | root: app.exe (largest executable)
```

### Which versions of Ghidra, Java and Python do I need?

Ghidra 12.1.4, a JDK 21 or newer, and Python 3.13. Ghidra bundles the PyGhidra and JPype wheels only up to Python 3.13. The package accepts Python 3.12 and newer. `airlock doctor --fix` installs PyGhidra from the wheels that Ghidra bundles. See [Installation](Installation).

The command `airlock doctor` checks the versions. Each line starts with a status (`OK`, `WARN`, `FAIL` or `FIXED`). Example lines (placeholder paths):

```text
[OK   ] ghidra: 12.1.4 at C:\Tools\ghidra_12.1.4_PUBLIC
[OK   ] delphi sigdb: none in C:\Users\<user>\AppData\Local\airlock\sigdb; build them from your own install with ...
[WARN ] ilspycmd: not set; optional, for .NET; run `airlock doctor --fix`
```

The command `airlock --version` prints the version of airlock:

```text
airlock 0.1.0
```

### Which programs can airlock analyse?

Native Windows PE files (32-bit and 64-bit) and .NET assemblies, and some file formats. The framework support covers MSVC C++ and MFC, Qt 5 and Qt 6, Delphi and Free Pascal, and .NET. See [Frameworks-CPP-MFC](Frameworks-CPP-MFC), [Frameworks-Qt](Frameworks-Qt), [Frameworks-Delphi](Frameworks-Delphi) and [Frameworks-DotNet](Frameworks-DotNet). airlock does only static analysis. It does not run the program and it does not debug it.

Example. The tool for each framework answers for a program of that framework. Placeholder calls:

| Program | Call | First line of the answer |
|---|---|---|
| MSVC C++ | `rtti_classes limit=1` | `CMainFrame vtable 0x0045a3e8 slots 62 bases CMDIFrameWnd` |
| MFC | `mfc_message_maps target="CMainFrame"` | `CMainFrame map 0x0046c1a0 entries 3` |
| Qt 5 or Qt 6 | `qt_metaobjects limit=1` | `MainWindow : QMainWindow meta 0x00453a20 signals 1 slots 4 methods 7 (mapped 6) props 0` |
| Delphi or Free Pascal | `delphi_classes limit=1` | `TMainForm : TForm unit Main vmt 0x0045a000 size 812 published 5 virtual 62 fields 4` |
| .NET | `dotnet_types limit=1` | `dotnet_types App.exe: 120 types, 800 methods, 4 pinvokes, 1 com` |

### Does airlock change the program that I analyse?

No. airlock copies each file into the project by its SHA-256 hash and works on the copy. The original folder is never changed. The tool `patch_bytes` can write bytes into the Ghidra program (the copy). It is off by default.

Example. The file `app.exe` becomes a copy under its hash in the project folder. The `patch_bytes` tool is hidden by default. When `disabled_tools` is the default, a call to it is not possible. To allow it, empty the list and allow writes:

```powershell
airlock config --set disabled_tools "[]"
airlock config --set allow_writes true
```

The first line of the answer of `project_info` shows `writes on` after the change.

### How big is the index?

The documents give no fixed size. The size depends on the program and on the number of functions. Two kinds of data exist for each project:

- The Ghidra project, which holds the analysis, names, types and comments.
- The SQLite index (`index.sqlite`) and the decompile cache, which hold a derived copy of the data for fast answers.

Everything in the index except notes and specifications can be rebuilt from the Ghidra project. The tool `reindex` rebuilds stale parts. See [Storage-and-Index](Storage-and-Index). The data lives in `%LOCALAPPDATA%\airlock` and in the folder `projects_root`. Keep both on a local disk. Ghidra projects on a network drive are not supported.

### Why is the analysis slow, and what can I do?

Ghidra analysis of a large program takes minutes. Real-time scanning by Windows Defender slows the writes of Ghidra projects a lot. Consider an exclusion for the folder `%LOCALAPPDATA%\airlock`. The tool `program_scan` gives a time estimate and options before you create a project. See [Indexing-Pipeline](Indexing-Pipeline) and [Quickstart](Quickstart).

### How do I hide tools from the agent?

Use the deny lists in `config.jsonc`. `disabled_tools` hides single tools. `disabled_sets` hides whole sets. A tool that a new version adds appears without a change in the file.

- The default of `disabled_sets` is `delphi` and `dotnet`. The default of `disabled_tools` is `patch_bytes`.
- `allow_writes: false` hides every tool that changes the Ghidra project.
- Some tools are always on and cannot be hidden: `spec_read`, `spec_list`, `index_status`, `program_scan`, `project_create`, `projects`, `project_open` and `project_info`.

Examples of the three ways to hide tools in `config.jsonc`:

```jsonc
"disabled_tools": ["patch_bytes", "graph_export"],   // hides two tools
"disabled_sets": ["delphi", "dotnet"],               // hides two sets
"allow_writes": false,                               // hides every tool that writes
```

A line from the command line does the same:

```powershell
airlock config --set disabled_tools patch_bytes,graph_export
```

```text
disabled_tools = ["patch_bytes", "graph_export"]
```

The config check warns about an always-on tool in a deny list. The tool stays visible:

```text
config: project_info is always on and cannot be disabled (ignored)
```

Restart the MCP client after a change. There is no runtime switch. See [Configuration](Configuration) and [Tools-Overview](Tools-Overview).

### What can a clean session see?

A clean session has only the clean-safe tools: `spec_read`, `spec_list`, `spec_export` (unless you disabled it), `projects`, `project_open` and `project_info`. It never sees code, addresses, bytes or notes. A call of a tool that is not clean safe answers with one line.

```text
error wrong_role: function is not available in a clean-room session (clean tools: spec_read, spec_list, spec_export).
```

The text names the three spec tools. The three session tools are also allowed. In a clean session `projects` shows only the name and the number of published specifications, and `project_info` shows only the role, the project name, the version and the tool names. A clean `project_open` reads only the files in the `clean\` folder and never opens the index. Config can only remove tools from the clean role. It cannot add any. See [Clean-Room-Workflow](Clean-Room-Workflow).

Examples of the redacted output of a clean session (placeholder names):

```text
projects
```

```text
demo | specs 4
```

```text
project_info
```

```text
airlock 0.1.0 | role clean | project demo
tools (5): spec_read spec_list spec_export projects project_info
```

The list has five tools, not six. The call `project_open` is locked after the role is set, so `project_info` leaves it out. The server tool list of a clean profile has all six.

### Can a session change its role?

No. A new session starts without a role. `project_open(name, role)` or a successful `project_create` fixes the role and the project for the rest of the session. A later call gives `error role_locked`. This is on purpose: a switch cannot remove what the agent already holds in its context. Start clean work in a new conversation. See [Sessions-and-Projects](Sessions-and-Projects).

Example:

```text
project_open name="demo" role="dirty"
project_open name="demo" role="clean"
```

```text
error role_locked: this session is already dirty for demo; other work needs a new session.
```

A call of any other tool before a role is set gives `error unbound: no project is open.` A role other than `dirty` or `clean` gives `error bad_role: role 'x' is not dirty or clean.`

### Can a person review the specifications before the clean side sees them?

Yes. Set `require_spec_review` to true. An agent then cannot set a specification to final or publish it. A person approves them with `airlock spec-approve <project>`. See [Clean-Room-Workflow](Clean-Room-Workflow) and [CLI-Reference](CLI-Reference).

```powershell
airlock config --set require_spec_review true
airlock spec-approve demo
```

```text
=== <topic> v<version> | <title>
<body of the specification>

1 specs read above. Run again with --yes to approve and publish them.
```

```powershell
airlock spec-approve demo --yes
```

```text
approved 1; published 1 specs to <specs folder>
```

When no specification is waiting, the answer is `no reviewed specs to approve`.

### Why are the Delphi and .NET tools missing?

The sets `delphi` and `dotnet` are off by default. Remove the entry from `disabled_sets` in `config.jsonc` and restart the client. See [Frameworks-Delphi](Frameworks-Delphi) and [Frameworks-DotNet](Frameworks-DotNet).

```powershell
airlock config --set disabled_sets "[]"
airlock config validate
```

```text
disabled_sets = []
config ok
```

A call of `delphi_classes` in a project without Delphi programs is a different case. The tool is present, and it answers with the frameworks of the project:

```text
error not_delphi: no Delphi binaries; frameworks: qt (app.exe), none (msvc: helper.dll).
```

### Why does a tool not tell me what to do next?

Tools in airlock do the next step themselves. They retry, widen the search or follow a link, and they say so in one fact line. They give advice only where the user must make a fix, for example a setting in `config.jsonc`. When the agent must choose, the tool lists candidates or a cursor. The test `tests/test_no_hints.py` enforces this. See [Development](Development).

Example. A tool does not answer `no match. Use a shorter query.` It does the step or lists data. A `vtable` call with a wrong class name gives close names:

```text
error not_found: no class 'CMainFrme' with a vtable. close names: CMainFrame.
```

A `.NET` call with a wrong member name lists the members of the type:

```text
error not_found: no member 'Nope' in Demo.MainForm (members: OnOpen, OnSave).
```

A fix that only the user can make stays in the text. For example, a missing path in `config.jsonc`:

```text
error tool_missing: "ilspycmd" is not set in config.jsonc (run airlock doctor --fix).
```

### Where do I find the error codes?

Every error is one line: `error <code>: <what happened>.` The page [Troubleshooting](Troubleshooting) lists every code with its cause and its fix. Examples of the form:

```text
error bad_args: limit must be at least 1.
error not_dotnet: project 'demo' has no ready managed assembly.
error role_locked: this session is already dirty for demo; other work needs a new session.
```

### Can I contribute?

Yes. See [Development](Development) for the setup, the tests and the rules. A short start:

```powershell
git clone https://github.com/MariusAdrian88/airlock
cd airlock
py -3.13 -m venv .venv
.venv\Scripts\activate
pip install -e .[dev]
pytest -q
```
