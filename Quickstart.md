This page takes you from nothing to a working project in about 15 minutes. It shows a first project end to end, five typical tasks with example tool calls and a first clean-room pass.

Other install ways are in [Installation](Installation). All tools are in [Tools Overview](Tools-Overview). Error messages are in [Troubleshooting](Troubleshooting).

## 1. What you need

- Windows x64.
- Python 3.13.
- [Ghidra 12.1.4](https://github.com/NationalSecurityAgency/ghidra/releases). Unpack it to a folder, for example `C:/Tools/ghidra_12.1.4_PUBLIC`.
- A JDK 21 or newer, for example Eclipse Temurin 21.
- An MCP client, for example Claude Code.

`airlock doctor --fix` gets three things for you:

- PyGhidra, from the wheels inside your Ghidra folder (no internet needed).
- `ilspycmd`, the .NET decompiler (a download).
- An upgrade of an old `config.jsonc`.

## 2. Install

Run these commands in PowerShell:

```powershell
git clone https://github.com/MariusAdrian88/airlock
cd airlock
py -3.13 -m venv .venv
.venv\Scripts\activate
pip install -e .
airlock init --ghidra C:/Tools/ghidra_12.1.4_PUBLIC
airlock doctor --fix
airlock doctor --start
```

`airlock init` writes `%APPDATA%\airlock\config.jsonc`. All settings are in this file. If `java` is not on your PATH, set `"jdk_dir"` in the file. Go on when each line of `airlock doctor --start` shows `[OK   ]`.

Expected output of `airlock init`:

```
wrote C:\Users\<user>\AppData\Roaming\airlock\config.jsonc
```

Example. Set the JDK folder when `java` is not on the PATH, then check it:

```powershell
airlock config --set jdk_dir "C:/Program Files/Eclipse Adoptium/jdk-21.0.5.11-hotspot"
airlock doctor
```

```
jdk_dir = "C:/Program Files/Eclipse Adoptium/jdk-21.0.5.11-hotspot"
...
[OK   ] jdk: Java 21 from jdk_dir C:/Program Files/Eclipse Adoptium/jdk-21.0.5.11-hotspot
```

The last two lines of a good `airlock doctor --start`:

```
[OK   ] worker: pid <n>, Python 3.13.x, in kill-on-close job
[OK   ] ghidra start: Ghidra <version>, Java <n> (<java home>), <n>s
```

## 3. Connect Claude Code

```powershell
claude mcp add airlock -- C:\path\to\airlock\.venv\Scripts\airlock.exe serve --profile dirty
```

Start a new Claude Code session. The tools of airlock are now available. For OpenCode and for the other install ways, see [MCP Client Setup](MCP-Client-Setup).

Check the connection. Ask the agent to call `project_info`. A new session is not bound to a project:

```
airlock 0.1.0 | profile dirty (role dirty) | writes on
config  C:\Users\<user>\AppData\Roaming\airlock\config.jsonc
data    C:\Users\<user>\AppData\Local\airlock
projects C:\Users\<user>\airlock-projects
session role unbound | project -
ghidra  C:/Tools/ghidra_12.1.4_PUBLIC (Ghidra 12.1.4)
jdk     auto
logs    worker <data>\logs\worker.log; server <data>\logs\server.log
tools <list of the tools that this session can call>
worker  not started
```

The sets `delphi` and `dotnet` are off by default. To turn them on, run this command and restart the client:

```powershell
airlock config --set disabled_sets "[]"
```

Expected output:

```
disabled_sets = []
```

## 4. Make your first project

A project is a program: an installation folder with executables, DLLs and data files. It is not a single file.

1. Put the program that you want to analyse in a folder, for example `C:\work\target`.
2. Tell the agent: `Reverse engineer the program in C:\work\target.`
3. The agent calls `program_scan(path="C:\work\target")`. It shows the files, the analysis options A to D and a time estimate. It also gives a recommendation. This scan does not start Ghidra.

   Example output (the values are placeholders):

   ```
   C:\work\target | 4 PE, 12 data | root: app.exe (<reason>)
   A. Core | 1 files | <n> MB code | ~<time> | largest (added): app.exe <size>
   B. Core + own plugins | 3 files | <n> MB code | ~<time> | largest (added): <name> <size>
   C. + third party | omitted: no third-party files found
   D. Everything | 4 files | <n> MB code | ~<time> | largest (added): <name> <size>
   runtime | <n> files | <n> MB code | not analysed by default
   data: .dat 8 (<size>), .cfg 4 (<size>)
   recommended: B
   ```
4. The agent asks you for a project name and an option. Answer it.
5. The agent calls `project_create(path="C:\work\target", name="target", option="B")`. Ghidra analyses the files in a queue and decompiles them in the background. The session is then bound to the project as `dirty`.

   Example output:

   ```
   project target created at C:\Users\<user>\airlock-projects\target
   option B: 3 files (3 executables), <n> MB code
   root app.exe: queued; 2 other executables <states>
   deny rules for the clean folder written in C:\Users\<user>\airlock-projects\target\clean
   session dirty for target: write notes and scratch files only under C:\Users\<user>\airlock-projects\target\dirty
   <queue state line>
   ```

   A call with no `option` shows the scan and the line `option=A..D picks the files (recommended B); add= and remove= take comma lists`. A name that exists gives `error exists: project 'target' already exists at C:\Users\<user>\airlock-projects\target.`
6. Ask `Is the analysis ready?`. The agent calls `index_status()`. You can work on a binary when it is ready. While a binary is analysing, a call on it gives a line such as `error not_analysed: binary 'app.exe' is analysing (62%, 41s).`

To change the file list at creation, the agent calls `project_create` with `add=` or `remove=` (file names from `program_scan`). To queue more files of the program folder later, the agent calls `program_add`.

```
project_create(path="C:\work\target", name="target", option="A", add="plugin.dll", remove="helper.exe")
program_add(option="C")
program_add(files="tools/extra.dll")
program_add()
```

```
queued 1 files, <n> MB code, ~<n> min: extra.dll
files not yet in the project per option: C +2, D +3
```

The call `program_add()` with no argument lists what is not yet in the project. If nothing is left, the output is `nothing to add: every file of the scan is already in the project.`

In a later session, tell the agent to open the project by name. The agent calls `projects()`, then `project_open(name="target", role="dirty")`. The role stays fixed for the whole session. See [Sessions and Projects](Sessions-and-Projects).

```
projects()
```

```
target | root app.exe | binaries 3 ready/0 queued | specs 0 | C:\Users\<user>\airlock-projects\target
```

```
project_open(name="target", role="dirty")
```

```
session dirty for target: write notes and scratch files only under C:\Users\<user>\airlock-projects\target\dirty
<queue state line>
<the first sections of the project map: purpose, binaries, features>
```

A second `project_open` in the same session gives `error role_locked: this session is already dirty for target; other work needs a new session.`. A name that does not exist gives `error not_found: no project 'nope' (have: target).`

After a bind, call `overview()` first. It shows the purpose, the binaries, the detected frameworks and the features.

```
overview()
```

```
<the sections of the map: purpose, binaries, features, ...>
```

## 5. Five typical tasks

Each task shows the prompt that you give the agent and the tool calls that the agent uses.

**Find a function by a string.**

Prompt: `Find the function that shows the text "License expired".`

```
strings(pattern="License expired")
function(target="0x00401000")
```

`strings` lists the matching strings and the functions that reference them. `function` shows one of those functions as decompiled C.

**Read a function.**

Prompt: `Show me the function CMainFrame::OnFileOpen as C.`

```
function(target="CMainFrame::OnFileOpen")
function(target="CMainFrame::OnFileOpen", view="asm")
```

The default view is `c`. The other views are `asm`, `both` and `signature`. A long function ends with a cursor: pass it back with `function(cursor="<id>")`.

```
function(target="CMainFrame::OnFileOpen", view="signature")
function(target="CMainFrame::OnFileOpen", lines="1-40")
function(cursor="c_7f3a")
```

A name that matches in two binaries gives `error ambiguous: 'LoadDoc' matches 2 functions: engine.dll!LoadDoc 0x10001000, app.exe!LoadDoc 0x00402000.`. Repeat the call with `target="engine.dll!LoadDoc"`.

**Follow the callers.**

Prompt: `Who calls LoadDocument? Show the callers 2 levels up.`

```
callgraph(target="LoadDocument", direction="callers", depth=2)
xrefs(target="LoadDocument", direction="to")
```

`callgraph` follows the calls up to `depth` levels. `xrefs` lists the places that refer to the function. A name that does not exist gives, for example, `error not_found: no function named 'LoadDocumnt'. close names: LoadDocument 0x00401200.`

**Delphi form events** (turn on the set `delphi` first, see step 3).

Prompt: `List the forms of this Delphi program. For TMainForm, show which handler runs on each button click.`

```
delphi_forms()
delphi_forms(form="TMainForm")
delphi_events(form="TMainForm")
function(target="TMainForm.Button1Click")
```

**A .NET method** (turn on the set `dotnet` first, see step 3).

Prompt: `Find the types that have "License" in the name. Show the C# of the method Check.`

```
dotnet_types(query="License")
dotnet_decompile(type="LicenseManager", member="Check")
```

A long answer ends with `… N more lines. cursor=<id>`. The agent continues with that cursor. See [Output Conventions](Output-Conventions).

## 6. Name what you find

In a dirty session, the agent can record a finding. The tools that write to Ghidra need `allow_writes` (on by default).

```
annotate(target="CMainFrame::OnFileOpen", summary="Opens a document file and loads its records.", new_name="OpenDocumentFile")
```

`annotate` stores a note on the function. With `new_name` it also renames the function in one step. Notes show in `function` output and in `search(kind="note")`.

Example. `allow_writes` is `false`:

```
error writes_disabled: allow_writes is off in config.jsonc.
```

Set it with `airlock config --set allow_writes true` and restart the client.

## 7. A first clean-room pass

Clean-room work has two sessions. The dirty session analyses code and writes specifications. The clean session sees the specifications only. See [Clean-Room Workflow](Clean-Room-Workflow).

**Step 1. Write a specification in the dirty session.**

A good call returns one line with the id, the topic, the version and the status:

```
spec 1 file-format/document/record-header v1 final
```

A second call with the same text and sources returns `spec 1 file-format/document/record-header v1 final unchanged: text, status and sources match the latest version.` A changed text makes version 2.

```
spec_write(
  topic="file-format/document/record-header",
  title="Record header",
  body="Each record starts with a header of 8 bytes. The first field is a 4-byte record type. The second field is a 4-byte length. All values are little-endian.",
  sources="decompile:app.exe!LoadDocument",
  status="final")
```

Rules for the body:

- The topic is a path of lowercase segments.
- The body must not hold code, addresses, Ghidra names (`FUN_...`) or long runs of hex bytes. The tool rejects it with `spec_has_code`, `spec_has_address`, `spec_has_ghidra_names` or `spec_has_bytes`. The message names the line.
- `sources` is required. Each item is `[method:]binary!function-or-address`.
- Describe layouts as tables of field, offset, size and meaning.

Example errors. Each error names the line and gives the allowed form:

```
error spec_has_code: line 2 opens a fenced block ('```c'). allowed: prose and field/offset/size/meaning tables.
error spec_has_ghidra_names: line 3 contains a Ghidra artefact name ('Calls FUN_00401000 to read the header'). allowed: the role in prose, no decompiler names.
error spec_has_address: line 4 carries a pointer-sized hex literal ('The table is at 0x00401000'). allowed: the thing by role, no address.
error spec_has_bytes: line 5 carries a run of <n> or more hex bytes ('<the line>'). allowed: the byte layout as fields, not dumped bytes.
error sources_required: spec_write needs sources. accepted sources: binary!function, binary!0xADDRESS, [decompile|file_diff|resources|observation:]binary!function, or a method word alone such as 'observation'; separate items with commas.
```

A bad topic gives `error bad_topic: 'File Format' is not a valid topic. topics are lowercase path segments, e.g. file-format/document/record-header.`

If the config key `require_spec_review` is on, an agent cannot set a spec to `final`. A person runs `airlock spec-approve <project> --yes`. See [CLI Reference](CLI-Reference#airlock-spec-approve).

Example. Turn the key on, then the agent publishes:

```powershell
airlock config --set require_spec_review true
```

```
require_spec_review = true
```

```
error needs_approval: config require_spec_review is on; the user must approve final specs with `airlock spec-approve target`.
```

The person runs:

```powershell
airlock spec-approve target --yes
```

```
approved 1; published 1 specs to C:\Users\<user>\airlock-projects\target\clean\specs
```

**Step 2. Publish the specifications.**

```
spec_export(topic_prefix="file-format")
```

`spec_export` writes the final specs as Markdown files to `<projects_root>\<name>\clean\specs\`.

```
published 1 specs to C:\Users\<user>\airlock-projects\target\clean\specs. Index: specs.json; audit-summary.md.
```

If a spec is not `final`, the line adds `, 1 not final and left out`.

**Step 3. Register a clean server and start a separate session.**

```powershell
claude mcp add airlock-clean -- C:\path\to\airlock\.venv\Scripts\airlock.exe serve --profile clean
```

Start the clean client in `<projects_root>\target\clean`. Then `project_open()` without arguments detects the project and the role clean. The explicit form also works.

In the clean session:

```
projects()
project_open(name="target", role="clean")
spec_list()
spec_read(topic="file-format/document/record-header")
```

Output of `projects()`, `project_open`, `spec_list` and `spec_read`, in this order:

```
target | specs 1
```

```
session clean for target: write the implementation under C:\Users\<user>\airlock-projects\target\clean; Specs: 1 published in C:\Users\<user>\airlock-projects\target\clean\specs
<the clean project map>
```

```
file-format/document/record-header | Record header | v1 | final
```

```
file-format/document/record-header | Record header | v1 | final
Each record starts with a header of 8 bytes. The first field is a 4-byte record type. ...
```

A topic that is not published gives `error not_found: no published spec 'file-format/none'. topics: file-format/document/record-header.`

A call of a code tool in the clean session gives `error wrong_role: function is not available in a clean-room session (clean tools: spec_read, spec_list, spec_export).`

The clean session sees only `spec_read`, `spec_list`, `spec_export`, `projects`, `project_open` and `project_info`. It never sees code, assembly, addresses, bytes or notes.

A session that already showed paths or file names of the analysed program cannot become clean. It gets `error role_locked`. Start a new conversation for the clean work.

```
error role_locked: this session already showed paths or file names of the analysed program, so it cannot become clean; a clean session needs a new session.
```

## Next steps

- [Configuration](Configuration): budgets, timeouts, tool sets.
- [Tools Overview](Tools-Overview): every tool.
- [Frameworks: Delphi](Frameworks-Delphi) and [Frameworks: .NET](Frameworks-DotNet): framework tools.
