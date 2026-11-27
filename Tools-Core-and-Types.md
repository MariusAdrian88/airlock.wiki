The sets `core` and `types` hold the tools that open a binary, search it and read it. The `core` tools are the base of every dirty session. The `types` tools show the data types of the Ghidra project.

All samples on this page use placeholder values. The examples show a call as `tool(parameter=value)`. Your MCP client sends the same arguments as JSON. See [Tools-Overview](Tools-Overview) for the set model, [Output-Conventions](Output-Conventions) for the budget and cursor rules, and [Troubleshooting](Troubleshooting) for every error code.

## Common behaviour

- **Binary selection.** Every tool takes `binary` (a binary name or a sha256 prefix). You can omit it when the project has one binary. If the name is wrong and the project has one binary (or one binary whose name without extension matches), the tool uses that binary and prints `(binary: app.exe)` as a first line.
- **Several binaries.** `search` and `strings` cover every ready binary and prefix each hit with `[binary] `. `function`, `xrefs` and `callgraph` look the target up in every ready binary. One hit resolves. Several hits give `error ambiguous` with the candidates as `binary!name 0xaddr`. You can write `binary!name` or `name@binary` to choose.
- **Target forms.** A target is a name (`CMainFrame::OnFoo`), an address (`0x00401000`), a Ghidra default name (`DAT_00406000`, `LAB_0040102c`), an import (`ReadFile`, `KERNEL32!ReadFile`) or a language form (`TClass.Method`). An address inside a function resolves to that function and the answer says so.
- **Budget.** Default `token_budget` is 2000 tokens. `function` uses `function_budget` (10000). The parameter `budget` overrides it for one call. `max_budget` (32000) caps it.
- **Paging.** A cut result ends with `… N more lines. cursor=<id>`. Call the same tool with only `cursor=<id>` to read the next page. A cursor of another tool gives `error bad_cursor`.
- **Not ready.** While a binary is analysed, a tool that needs the index returns `error not_analysed: binary 'app.exe' is analysing (62%, 41s).` Tools work from the status `finishing` on.
- **Library names.** In the read tools (`search`, `function`, `xrefs`, `callgraph`, `strings` and others) a unique library name from the signature databases replaces `FUN_xxxxxxxx` in the output. See [Frameworks-Delphi](Frameworks-Delphi).
- **Role.** All tools of these sets are blocked in a clean session (`error wrong_role`). An unbound session gets `error unbound` and a list of the projects.
- **Format value.** The format of a binary is `pe32`, `pe32+` or `dotnet`.

Examples of the lines that every tool of these sets can return. See [Tools-Overview](Tools-Overview) for `unbound`, `wrong_role` and `bad_cursor`.

```
error not_found: no binary 'zzz' in project 'proj' (have: host.exe, plug.dll, tool.exe).
error ambiguous_binary: project 'proj' has 3 binaries: host.exe, plug.dll, tool.exe.
error no_binary: project 'proj' has no binaries.
error not_analysed: binary 'tool.exe' is queued (waiting, position 2 of 3).
error not_analysed: binary 'tool.exe' is analysing (62%, 41s).
error not_analysed: binary 'tool.exe' failed to index (<reason from the worker>).
error not_analysed: binary 'tool.exe' is interrupted (was analysing when the server stopped).
```

The first line has a binary name that no binary has. The second line shows a call without `binary` in a project with several binaries (`outline` needs one binary). The third line shows a project that is empty. The last four lines show a binary that is not ready: it waits, it runs, it failed, or the server stopped while it ran. The next call queues an interrupted binary again, and the line then ends with `; resumed after a server stop`.

## Set core

### open_binary

Registers a PE file in a project and starts the Ghidra analysis in the background. The call returns at once or after a short wait.

Set: core. Flags: none (not clean_safe, no writes, not always_on).

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `project` | string | required | Project name. A new name creates the project. An empty value gives `error bad_args`. |
| `path` | string | required | Path of a PE file (EXE or DLL). |

Example call:

```
open_binary(project="demo", path="C:\work\app\app.exe")
```

Sample output:

```
#1 app.exe pe32 x86 msvc sha256:0123456789ab status=analysing
analysis takes minutes; tools work from status finishing on
```

The line is `#<id> <name> <format> <arch> <toolchain> sha256:<12 hex> status=<status>`. A file that is part of a bundle shows `(in <host>)` after the name. The status is one of `queued`, `importing`, `analysing`, `extracting`, `finishing`, `ready` or `error`. A status of `error` adds the reason on the next line. A file that is already open in the project returns the second line `already opened`. A file that was open before a restart returns `resumed after restart`.

A second call with the same file does not start a new analysis:

```
open_binary(project="demo", path="C:\work\app\app.exe")
```

```
#1 app.exe pe32 x86 msvc sha256:0123456789ab status=ready
already opened
```

After a server restart, a file that was open before is queued again. The last line says so:

```
#1 app.exe pe32 x86 msvc sha256:0123456789ab status=analysing
analysis takes minutes; tools work from status finishing on
resumed after restart
```

When the import fails, the status is `error` and the next line gives the reason:

```
#2 broken.dll pe32 x86 msvc sha256:abcdef012345 status=error
<reason from the worker>
```

Errors, each with the call that causes it:

```
open_binary(project="", path="C:\work\app\app.exe")
error bad_args: project is empty.

open_binary(project="demo", path="C:\work\app\missing.exe")
error not_found: file 'C:\work\app\missing.exe' does not exist.

open_binary(project="demo", path="C:\work\app\notes.txt")
error unsupported: 'notes.txt' is not a PE file. airlock opens Windows PE executables and DLLs.
```

Notes: poll `index_status` to follow the analysis. For a whole program folder use `program_scan` and `project_create` ([Tools-Map-and-Admin](Tools-Map-and-Admin)).

### list_binaries

Lists the binaries of a project, or of every project when you give none, with status, group, code size, function count and cross-binary links.

Set: core. Flags: none.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `project` | string | empty | Project name. Empty means every project. |

Example call:

```
list_binaries(project="demo")
```

Sample output:

```
demo/#1 app.exe pe32 x86 msvc sha256:0123456789ab ready group=core code=1.2MB fns=2310 links=4/0
demo/#2 plugin.dll pe32 x86 msvc sha256:abcdef012345 ready group=own_plugin code=240KB fns=410 links=0/12
```

Each line starts with `<project>/#<id>`. `group=` and `code=` come from the project manifest and are left out when unknown. `fns=` is the function count. `links=out/in` counts the cross-binary edges that leave and enter the binary. The output is `no binaries` when there are none.

Example 2, every project, with no project name. A binary that is not ready shows its status:

```
list_binaries()
```

```
demo/#1 app.exe pe32 x86 msvc sha256:0123456789ab ready group=core code=1.2MB fns=2310 links=4/0
demo/#2 plugin.dll pe32 x86 msvc sha256:abcdef012345 analysing group=own_plugin code=240KB fns=0 links=0/0
other/#1 tool.exe pe32+ x64 msvc sha256:fedcba987654 ready fns=88 links=0/0
```

Example 3, an empty project and a project that does not exist:

```
list_binaries(project="empty")
no binaries

list_binaries(project="nope")
error no_project: project 'nope' does not exist (have: demo, empty, other).
```

The only error of this tool is `no_project`. A call with a project name works in an unbound session. A call without a project name in an unbound session returns `error unbound`.

### outline

Summarises one binary: header facts, entry point, sections, function counts, imported DLLs, exports and string counts.

Set: core. Flags: none.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `binary` | string | empty | Binary name or sha256 prefix. Optional with one binary. |

Example call:

```
outline(binary="app.exe")
```

Sample output:

```
app.exe pe32 x86 msvc ptr 4 base 0x00400000 sha256:0123456789ab
entry 0x00401a30 entry
sections .text 0x00401000+0x9a000, .rdata 0x0049b000+0x1c000, .data 0x004b7000+0x8000
functions 2310 (auto 1900, library 300, user 110; thunks 40, external 120)
imports 640 from 12 DLLs: KERNEL32.DLL 180, USER32.DLL 150, GDI32.DLL 60
exports 0
strings 5400, edges 18200, decompiled 2310
```

When the project has other binaries and this binary imports from them, the tool adds the line `imports from project binaries: plugin.dll 12`. For a .NET binary the entry line names the managed entry point. The counts by name state use the values `auto`, `library`, `recovered`, `user` and `agent`.

Example 2, a project with several binaries. A call without `binary` fails. A binary that imports from another binary of the project gets an extra line:

```
outline()
error ambiguous_binary: project 'demo' has 2 binaries: app.exe, plugin.dll.

outline(binary="app.exe")
```

```
app.exe pe32 x86 msvc ptr 4 base 0x00400000 sha256:0123456789ab
entry 0x00401a30 entry
sections .text 0x00401000+0x9a000, .rdata 0x0049b000+0x1c000
functions 2310 (auto 1900, library 300, user 110; thunks 40, external 120)
imports 640 from 12 DLLs: KERNEL32.DLL 180, USER32.DLL 150, plugin.dll 12
imports from project binaries: plugin.dll 12
exports 0
strings 5400, edges 18200, decompiled 2310
```

A binary name that is wrong gives `error not_found: no binary 'zzz' in project 'demo' (have: app.exe, plugin.dll).` The other errors are `no_binary` and `not_analysed`. See the lines in Common behaviour.

### search

Full-text search over function names, strings, imports and agent notes. Each hit is one line.

Set: core. Flags: none.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `query` | string | empty | Text to find. An empty query gives `error bad_args`. Required unless `cursor` is set. |
| `binary` | string | empty | Limit the search to one binary. Empty means every ready binary. |
| `kind` | string | `any` | `function`, `string`, `import`, `note`, `any`, `const` or `class`. See below. |
| `limit` | integer | 20 | Hits per page, 1 to 200. |
| `cursor` | string | empty | Continue a cut result. |
| `budget` | integer | 0 | Token budget for this call. 0 means the default. |

Kinds:

- `any` mixes the kinds. Page 1 keeps a share of each kind: functions about 40 percent, imports, strings and notes about 20 percent each. Unused slots go to the kinds that have more hits.
- `function`, `string`, `import` and `note` search one kind.
- `const` is forwarded to `constants` (set `dataflow`). `class` is forwarded to `rtti_classes` (set `cpp`). The first line says `(constants used for kind=const)`. If the target tool is disabled, the result is `error not_supported`.
- A kind written with different case, plural form or separators (`Functions`) is read as the right kind. A fact line says so.

Ranking: an exact name match comes first, then a prefix match, then any other full-text hit. Named functions come before `FUN_` functions. A string that occurs several times is shown once with `(+N copies)`. Import names that duplicate import rows are dropped. Qt slots, published Delphi methods and generated MFC handler names are found by name even when the function is still `FUN_`. Searching for `main`, `WinMain` or `PASCALMAIN` in a Delphi or FPC program finds the program body. Library names (from IDR, the signature database or WARP) of functions that are still `FUN_` are found too. The text is matched word by word in the library name. The hit is a `function` line with the library name, the address and the note `(library name)`:

```
function Unit.Name 0x00401a10 (library name)
```

Example 1, mixed search:

```
search(query="open")
```

```
search 'open': 6 hits
function OpenFile 0x00401200 user,120B
function CDoc::OnOpen 0x00402300 auto,340B
import KERNEL32.DLL!OpenProcess slot 0x0049b100
import USER32.DLL!OpenClipboard slot 0x0049b2f0
string 0x004a1000 "open failed" 
string 0x004a1020 utf16le "Open file..." (+2 copies)
```

Example 2, one kind, one binary, with a page size:

```
search(query="config", binary="plugin.dll", kind="string", limit=5)
```

```
search 'config': 5+ hits
string 0x10020100 "config.ini"
string 0x10020140 "config file is damaged"
string 0x10020180 utf16 "Configuration"
string 0x100201c0 "[config]"
string 0x10020200 "config=%s"
… 12 more lines. cursor=c_7f3a
```

A `+` after the count means the count is a floor. Example 3, next page and a note search:

```
search(cursor="c_7f3a", limit=5)
search(query="parser", kind="note")
```

```
note #3 ParseHeader 0x00401800 [medium] Reads the file header (tags: format)
```

Example 4, one kind each (`function`, `import`, `string`):

```
search(query="onfoo", kind="function")
search 'onfoo': 1 hits
function CMainFrame::OnFoo 0x00401100 auto,32B

search(query="create", kind="import")
search 'create': 1 hits
import KERNEL32.DLL!CreateFileW slot 0x00402000

search(query="open", kind="string")
search 'open': 1 hits
string 0x00403000 "Open file failed"
```

The function line is `function <name> <address> <name state>,<size>B`. A name state of `library,thunk,6B` marks a library thunk.

Example 5, a project with several binaries. Each line starts with the binary. A binary that is not ready is skipped, and the head line says so. The parameter `binary` limits the search to one binary:

```
search(query="main")
search 'main': 2 hits
[host.exe] function Main 0x00401000 auto,64B
[tool.exe] function Main 0x00501000 auto,64B

search(query="main", binary="host.exe")
search 'main': 1 hits
function Main 0x00401000 auto,64B

search(query="main")
search 'main': 1 hits (1 binaries not ready, skipped)
[host.exe] function Main 0x00401000 auto,64B
```

The last call is the first call again, at a time when `tool.exe` is still in analysis.

Example 6, the kinds `const` and `class` go to other tools. The first line names the tool that answered:

```
search(query="Foo", kind="class")
(rtti_classes used for kind=class)
no RTTI classes: the binary has no MSVC RTTI (built without /GR) or no C++ classes.

search(query="0x12345678", kind="const")
(constants used for kind=const)
...
```

When the target tool is off in the configuration, the call returns an error. The tool `constants` refuses a value below `0x80`:

```
search(query="0x12345678", kind="const")
error not_supported: kind 'const' needs constants, which is off in config.jsonc.

search(query="0x10", kind="const")
error bad_args: values below 0x80 are encoded in one byte and occur in every function.
```

Example 7, a kind in another form gets a fact line, and a binary name that is nearly right gets a fact line:

```
search(query="onfoo", kind="Functions")
(kind: Functions read as function)
search 'onfoo': 1 hits
function CMainFrame::OnFoo 0x00401100 auto,32B

search(query="main", binary="host")
(binary: host.exe)
search 'main': 1 hits
function Main 0x00401000 auto,64B
```

Example 8, no hits and the error lines:

```
search(query="zzzqq")
no hits for 'zzzqq'

search(query="")
error bad_args: query is empty.

search(query="a", kind="foo")
error bad_args: unknown kind 'foo' (kinds: function, string, import, note, any, const, class).

search(cursor="c_nope")
error bad_cursor: cursor 'c_nope' is unknown or expired.
```

A search with `kind="note"` that finds nothing also returns `no hits for '<query>'`. The error `not_analysed` is shown in Common behaviour. The parameter `budget` works as described in [Tools-Overview](Tools-Overview).

Notes: use `strings` to find text by regular expression with its users. Use `function` after a hit. With several binaries each line starts with `[binary] `.

### function

Shows a function as decompiled C with call addresses, as assembly, as both, or as a signature.

Set: core. Flags: none.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `target` | string | empty | Function name, address, import or `binary!name`. Required. |
| `binary` | string | empty | Binary name or sha256 prefix. |
| `view` | string | `c` | `c`, `asm`, `both` or `signature`. |
| `lines` | string | empty | A line range such as `40-80`, for view `c` or `asm`. Not allowed with `both`. |
| `cursor` | string | empty | Continue a cut result. A known cursor carries its own arguments. |
| `budget` | integer | 0 | Token budget. 0 means `function_budget` (10000). |
| `detail` | string | `brief` | `brief` or `full`. `full` keeps context that `brief` removes. |
| `outline` | boolean | true | When the function does not fit the budget, show an outline first. |
| `retry` | boolean | false | Decompile again after a failed or timed-out attempt. |
| `outline_depth` | integer | 2 | Nesting levels of the outline, 0 to 4. |

Behaviour:

- `view=c` returns the decompiled C. Each call is followed by `/*0xaddr*/` with the address of the callee. Lines of notes and hints appear at the top as `// ...` lines: your own notes, names from RTTI, message maps, menus and dialogs, and table strings. Notes of other sessions follow the code.
- A function that is too long for the budget returns an outline: the signature, the control structure with line numbers, the callees and the strings. Read a part with `lines=a-b`. Without outline (`outline=false`) the C is paged with a cursor and a header `// lines 1-120 of 480, function ~9800 tokens (budget 2000)`.
- `view=asm` returns `0x00401200  PUSH EBP` lines, with `; → name` notes and `LAB_` labels. `view=both` returns both.
- `view=signature` returns one line: address, signature, flags (calling convention, size, name state, thunk, external) and the caller count.
- An overloaded .NET method or a name with several overloads lists the overloads first. An import with no code returns its callers (as `xrefs direction=to`). A Delphi or FPC class address shows the class and its slots. A .NET type name shows its members. A code address with no Ghidra function returns the disassembly from that address to the first return or unconditional jump (at most 200 instructions), after a line `// no function at 0x...`.

Example 1, decompiled C:

```
function(target="OpenFile")
```

```
// table string "open failed"
int __cdecl OpenFile(char *path)
{
  int h;

  h = CreateFileA(path, 0x80000000, 1, 0, 3, 0, 0) /*0x0049b0f0*/;
  if (h == -1) {
    ShowError("open failed") /*0x00402a10*/;
    return 0;
  }
  return h;
}
```

Example 2, assembly of a range and the signature:

```
function(target="0x00401200", view="asm", lines="1-4")
function(target="OpenFile", view="signature")
```

```
0x00401200  PUSH EBP
0x00401201  MOV EBP,ESP
0x00401203  PUSH ESI
0x00401204  CALL 0x0049b0f0  ; → CreateFileA
```

```
0x00401200 int OpenFile(char *path) [__cdecl, 120 bytes, user] callers 7
```

Example 3, a long function: outline, then a range, then a bigger budget.

```
function(target="ParseDocument")
function(target="ParseDocument", lines="40-80")
function(target="ParseDocument", budget=20000, outline=false)
```

```
// ParseDocument 0x00403000: 640 lines, ~14000 tokens (budget 10000), outline:
int __cdecl ParseDocument(FILE *f, Doc *doc)
control:
  L12-L70 while (more) (59 lines)
  L20-L65   switch (tag) (46 lines)
  L20-L65     case 1,2 (2 cases)
  L41-L43     if (x) (3 lines)
calls:
  ReadTag x2 L14 L80
  AllocNode x1 L90
strings:
  L33 "bad header"
```

The parameter `outline_depth` sets how many nesting levels the `control:` part shows. With `outline_depth=0` the part shows the outer block only (here the `while` line). With `outline_depth=1` it adds the `switch` and `case` lines. The default is 2. The outline of a function that has no control structure has the `calls:` part only:

```
function(target="host.exe!Main", budget=300)
```

```
// Main 0x00401000: 304 lines, ~1092 tokens (budget 300), outline:
int Main(void)
calls:
  step0 x1 L3
  step1 x1 L4
  ...
  +275 more callees
```

Example 4, a cut C text with a cursor, and the next page:

```
function(target="host.exe!Main", budget=500, outline=false)
function(cursor="c_16fd")
```

```
// lines 1-118 of 304, function ~1092 tokens (budget 500)
int Main(void)
{
  step0();
  ...
  step115();
… 186 more lines. cursor=c_16fd
```

```
// lines 119-304 of 304, function ~1092 tokens (budget 10000)
  step116();
  ...
  return 0;
}
```

Example 5, `view=both`, `detail` and a range of C lines:

```
function(target="main", view="both")
```

```
// C
void main(void)
{
  OnFoo/*0x00401100*/();
  FUN_00401200();
  return;
}
// asm (9 lines)
0x00401000  PUSH EBP
0x00401001  MOV EBP,ESP
...
```

`detail=brief` removes the decompiler warnings (`/* WARNING: ... */` lines) and collapses the declarations of local variables. `detail=full` returns the C text unchanged:

```
function(target="OpenFile", detail="full")
```

```
/* WARNING: Removing unreachable block (ram,0x00401220) */
int OpenFile(char *path)
{
  ...
```

```
function(target="main", lines="1-3")
```

```
// lines 1-3 of 6, function ~21 tokens (budget 10000)
void main(void)
{
  OnFoo/*0x00401100*/();
```

Example 6, other target forms: an address inside a function, an import with no code, and a name in a project with several binaries:

```
function(target="0x00401004", view="signature")
```

```
resolved from interior address 0x00401004 to Main at 0x00401000
0x00401000 Main [64 bytes, auto] callers 0
```

```
function(target="host.exe!CreateFileW")
```

```
(an import with no code: its references)
xrefs to KERNEL32.DLL::CreateFileW (EXTERNAL:0x00000002), 1 call_imp
  0x00401210  Writer                               call_imp
```

```
function(target="Main")
error ambiguous: 'Main' matches 2 functions: host.exe!Main 0x00401000, tool.exe!Main 0x00501000.

function(target="Main@tool.exe", view="signature")
0x00501000 Main [64 bytes, auto] callers 0
```

Example 7, a function that the decompiler cannot finish. `function` does not return an error. It returns a block listing from the disassembly, with a first line that says why:

```
function(target="host.exe!Reader")
```

```
// decompile failed: Reader: <reason>. Block listing from the disassembly (not C).
0x00401000 [5 insns] calls CMainFrame::OnFoo -> JZ LAB_00401012
0x0040100c [2 insns] refs "Open file failed" -> RET
0x00401012 [1 insns]
```

A call with `retry=true` decompiles the function again. After a timeout the first line shows the time: `// decompile failed: Writer: timed out after 30 s after 120 s. Block listing from the disassembly (not C).`

Example 8, the error lines:

```
function(target="")
error bad_target: target is empty.

function(target="Nope")
error not_found: no function or import named 'Nope'.

function(target="Nope")
error not_found: no function or import named 'Nope' in 3 ready binaries.

function(target="0x500000")
error not_found: no function at or containing 0x00500000.

function(target="plug.dll!ReadFile", view="signature")
error external: KERNEL32!ReadFile is an imported function with no code.

function(target="main", view="x")
error bad_args: unknown view 'x' (views: c, asm, both, signature).

function(target="main", detail="x")
error bad_args: unknown detail 'x' (details: brief, full).

function(target="main", lines="abc")
error bad_args: lines must look like 40-80.

function(target="main", lines="90-99")
error bad_args: lines 90-99 is past the end of the function (6 lines).

function(target="main", view="both", lines="1-3")
error bad_args: lines applies to view=c or view=asm, not both.

function(target="main", outline_depth=9)
error bad_args: outline_depth must be 0 to 4.

function(cursor="c_nope")
error bad_cursor: cursor 'c_nope' is unknown or expired.
```

The second `not_found` line is for a project with several binaries. A cursor of a function that changed (for example, after `rename` or `patch_bytes`) returns this line:

```
error stale_cursor: cursor 'c_16fd' is stale, the function changed since it was issued.
```

Errors: `bad_target` (empty target), `bad_args` (unknown view or detail, bad `lines`, `outline_depth` out of range, `lines` with `view=both`), `not_found`, `ambiguous`, `external`, `bad_cursor`, `stale_cursor` (the function changed since the cursor was issued), `not_analysed`. A decompiler failure or timeout does not give an error in this tool. It gives the block listing of Example 7.

Notes: the budget limit is the main control. Use `detail=brief` first. Related tools: `xrefs`, `callgraph`, `rename`, `annotate`.

### xrefs

Lists references to, or from, a function or an address, one line each with the referencing function and the kind.

Set: core. Flags: none.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `target` | string | empty | Function, import, address or `binary!name`. Required. |
| `binary` | string | empty | Binary name or sha256 prefix. |
| `direction` | string | `to` | `to` (who references the target) or `from` (what the target references). |
| `kind` | string | empty | Filter: `call`, `jump`, `code`, `read`, `write`, `data`, `import`, `dynamic`, `fnptr` or `table`. Empty means all kinds. See the table below. |
| `limit` | integer | 50 | Lines per page, 1 to 1000. |
| `cursor` | string | empty | Continue a cut result. |
| `budget` | integer | 0 | Token budget. |

Values of `kind`. The stored reference kinds are `call`, `call_ind` (call through a register or pointer), `call_imp` (call through an import slot), `jump`, `read`, `write`, `data`, `import`, `dynamic`, `fnptr` and `table`.

| Value of `kind` | Reference kinds that it shows |
|---|---|
| `call` | `call`, `call_ind`, `call_imp` |
| `jump` | `jump` |
| `code` | `call`, `call_ind`, `call_imp`, `jump` |
| `read`, `write`, `data`, `import`, `dynamic`, `fnptr`, `table` | The kind of the same name. |

Behaviour:

- `direction=to` lines are `  <address>  <referencing function>  <kind>`. `direction=from` lines are `  <address>  -> <target address> <target name>  <kind>`.
- For an import, `direction=to` lists the callers in every binary that imports it. An import has no outgoing references, so `direction=from` is changed to `to` and the first fact line says so.
- A reference through an import slot or a thunk adds a line `→ engine.dll!Foo 0x10001000` that shows where it resolves. Callers in other binaries have the prefix `[binary]`.
- An address that starts no function shows the raw references and says `no function starts here; showing raw references`. A string address lists the functions that use the string, and string tables show kind `table`.
- A .NET call site shows `+IL_0012`, the IL offset.
- The tool fetches up to 1000 references and pages them with a cursor.

The head line gives the count per stored kind when the list has more than one kind, for example `4 refs: 3 call, 1 data`.

Example 1, callers of a function:

```
xrefs(target="OpenFile")
```

```
xrefs to OpenFile (0x00401200), 3 calls
  0x00402310  CDoc::Load                           call
  0x00402a44  CDoc::Reload                         call
  0x00403150  Startup                              call
```

Example 2, outgoing references, code only, short page:

```
xrefs(target="OpenFile", direction="from", kind="call", limit=2)
```

```
xrefs from OpenFile (0x00401200), 3 calls
  0x0040121c  -> 0x0049b0f0 CreateFileA                call
  0x00401240  -> 0x00402a10 ShowError                  call
… 1 more lines. cursor=c_91b2
```

The next page, all kinds, and the kind `code`:

```
xrefs(cursor="c_91b2")
xrefs(target="main", direction="from")
xrefs(target="main", direction="from", kind="code")
```

```
xrefs from main (0x00401000), 4 refs: 3 call, 1 data
  0x00401005  -> 0x00403000 "Open file failed"             data
  0x00401010  -> 0x00401100 CMainFrame::OnFoo              call
  0x00401020  -> 0x00401200 FUN_00401200                   call
  0x00401030  -> 0x00401300 CreateFileW                    call
```

```
xrefs from main (0x00401000), 3 calls
  0x00401010  -> 0x00401100 CMainFrame::OnFoo              call
  0x00401020  -> 0x00401200 FUN_00401200                   call
  0x00401030  -> 0x00401300 CreateFileW                    call
```

Example 3, a data address and a string:

```
xrefs(target="0x004a1000", kind="data")
```

```
xrefs to 0x004a1000 "open failed", 1 data
no function starts here; showing raw references
  0x00401230  OpenFile                             data
```

Example 4, an import that two binaries use. The head line says `import` and the number of binaries. Each line has the binary. The kind `call` also shows `call_imp`:

```
xrefs(target="ReadFile", kind="call")
```

```
xrefs to KERNEL32!ReadFile (import, 2 binaries), 3 refs: 1 call, 2 call_imp
  [host.exe] 0x00401010  Main                                 call
  [host.exe] 0x00401110  Reader                               call_imp
  [plug.dll] 0x10001010  Worker                               call_imp
```

Example 5, an import with `direction=from`. An import has no code, so the tool uses `direction=to` and says so:

```
xrefs(target="plug.dll!ReadFile", direction="from")
```

```
xrefs to KERNEL32!ReadFile, 1 call_imp
(KERNEL32!ReadFile is an import with no code: direction=to used)
  0x10001010  Worker                               call_imp
```

Example 6, a read of a data address, an address inside a function, and no references:

```
xrefs(target="0x403100", kind="read")
```

```
xrefs to 0x00403100 "other", 1 read
no function starts here; showing raw references
  0x0040111c  CMainFrame::OnFoo                    read
```

```
xrefs(target="host.exe!0x401004")
xrefs(target="main", kind="write")
```

```
xrefs to Main (0x00401000), no references
resolved from interior address 0x00401004 to Main at 0x00401000
```

```
xrefs to main (0x00401000), no references
```

Example 7, a kind in another form gets a fact line:

```
xrefs(target="ReadFile", kind="Calls")
(kind: Calls read as call)
xrefs to KERNEL32!ReadFile (import, 2 binaries), 3 refs: 1 call, 2 call_imp
...
```

Example 8, the error lines:

```
xrefs(target="")
error bad_target: target is empty.

xrefs(target="main", direction="x")
error bad_args: direction must be to or from.

xrefs(target="main", kind="x")
error bad_args: unknown kind 'x' (kinds: call, jump, code, read, write, data, import, dynamic, table).

xrefs(target="Nope")
error not_found: no function or import named 'Nope'.

xrefs(target="0x700000")
error not_found: no function at or containing 0x700000 in 3 ready binaries.

xrefs(target="Main")
error ambiguous: 'Main' matches 2 functions: host.exe!Main 0x00401000, tool.exe!Main 0x00501000.

xrefs(cursor="c_nope")
error bad_cursor: cursor 'c_nope' is unknown or expired.
```

The list of kinds in the `unknown kind` line does not name `fnptr`, but the tool accepts `fnptr`. The error `not_analysed` is shown in Common behaviour.

### callgraph

Shows the call tree below (callees) or above (callers) a function as an indented list. Cycles are marked.

Set: core. Flags: none.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `target` | string | empty | Function, import or `binary!name`. Required. |
| `binary` | string | empty | Binary name or sha256 prefix. |
| `direction` | string | `callees` | `callees` or `callers`. |
| `depth` | integer | 2 | Levels, 1 to 6. |
| `cursor` | string | empty | Continue a cut result or a long list of one node. |
| `budget` | integer | 0 | Token budget. |
| `pointers` | boolean | true | Include calls through function pointers, marked `(ptr)`. |

Markers: `[cycle]` (the function is on the path above), `[seen]` (already expanded elsewhere), `[thunk]`, `(ptr)`, `(dynamic)` for run-time loaded libraries, `→ [binary]` for a call into another binary, `← [binary]` for a caller from another binary. A node at the depth limit shows `[N callees below]`. A node with more than 15 children lists 15 and a line `… N more callees of <node> not shown. cursor=<id>`. The tool stops at 500 lines and says so.

Example 1, callees:

```
callgraph(target="OpenFile")
```

```
callees of OpenFile (0x00401200), depth 2
  CreateFileA (0x0049b0f0) [thunk]
  ShowError (0x00402a10)
    MessageBoxA (0x0049b210) [thunk]
```

The exact lines depend on the binary. The shape is one function per line, two spaces per level.

Example 2, callers, deeper:

```
callgraph(target="ShowError", direction="callers", depth=3)
```

```
callers of ShowError (0x00402a10), depth 3
  OpenFile (0x00401200)
    CDoc::Load (0x00402300)
      CDoc::OnOpen (0x00402500) [2 callers below]
  SaveFile (0x00401400)
```

Example 3, without pointer calls, one node continued by cursor:

```
callgraph(target="Dispatch", depth=1, pointers=false)
callgraph(cursor="c_55e0")
```

```
callees of Dispatch (0x00403000), depth 1
  HandleA (0x00403100)
  … 20 more callees of Dispatch (0x00403000) not shown. cursor=c_55e0
```

Example 4, a call that returns to a function on the path (`[cycle]`) and a function that is shown already (`[seen]`):

```
callgraph(target="FUN_00401200", direction="callers", depth=3)
```

```
callers of FUN_00401200 (0x00401200), depth 3
  main (0x00401000)
    FUN_00401200 (0x00401200) [cycle]
  CMainFrame::OnFoo (0x00401100)
    main (0x00401000) [seen]
```

Example 5, a thunk and the import behind it, and a function that is cut by `depth`:

```
callgraph(target="host.exe!Main")
```

```
callees of Main (0x00401000), depth 2
  ReadFile (0x00401300) [thunk]
    KERNEL32.DLL::ReadFile (EXTERNAL:0x00000001)
```

```
callgraph(target="main", depth=1, pointers=false)
```

```
callees of main (0x00401000), depth 1
  CMainFrame::OnFoo (0x00401100) [1 callees below]
  FUN_00401200 (0x00401200) [1 callees below]
  CreateFileW (0x00401300) [thunk]
```

Example 6, an import. The callers come from every binary. The depth above 6 is cut to 6 and the head line shows the used value:

```
callgraph(target="ReadFile", direction="callers")
```

```
callers of KERNEL32!ReadFile (import, 2 binaries), depth 2
  [host.exe] Main (0x00401000)
  [host.exe] Reader (0x00401100)
  [plug.dll] Worker (0x10001000)
```

```
callgraph(target="main", depth=9)
```

```
callees of main (0x00401000), depth 6
  ...
```

Example 7, a function with no callees, and the error lines:

```
callgraph(target="tool.exe!Main")
callees of Main (0x00501000), depth 2
  (none)

callgraph(target="")
error bad_target: target is empty.

callgraph(target="main", direction="x")
error bad_args: direction must be callees or callers.

callgraph(target="Nope")
error not_found: no function or import named 'Nope'.

callgraph(target="Main")
error ambiguous: 'Main' matches 2 functions: host.exe!Main 0x00401000, tool.exe!Main 0x00501000.

callgraph(cursor="c_nope")
error bad_cursor: cursor 'c_nope' is unknown or expired.
```

The markers `(ptr)`, `(dynamic)`, `→ [binary]` and `← [binary]` appear on such lines (see the list of markers above). The error `not_analysed` is shown in Common behaviour.

### strings

Finds defined strings by substring or regular expression (case-insensitive) with the functions that use them.

Set: core. Flags: none.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `pattern` | string | empty | Text or regular expression. Empty lists every defined string, in pages. |
| `binary` | string | empty | Binary name or sha256 prefix. Empty means every ready binary. |
| `regex` | boolean | false | Treat `pattern` as a regular expression. |
| `with_refs` | boolean | true | Add the functions that use each string. |
| `limit` | integer | 30 | Lines per page, 1 to 500. |
| `cursor` | string | empty | Continue a cut result. With a pattern, an unknown cursor searches again. |
| `budget` | integer | 0 | Token budget. |

Fallbacks, each reported in one fact line: an invalid regular expression is searched as literal text (`(literal used: bad regex: ...)`). A literal pattern with regex characters (`a|b`, `^foo`) that finds nothing is searched again as a regular expression (`(regex used: no literal match)`). A regular expression that finds nothing is searched again as literal text (`(literal used: no regex match)`), which helps with paths that have backslashes.

Line format: `<address> [encoding] "<text>"  <- <function> <function> +N`. Strings with no user show `<- (no refs)`. A string that is the key of a lookup table adds `table: <function> ...`. The encoding is left out for ASCII and shown as `utf16le` and so on otherwise.

Example 1, literal search:

```
strings(pattern="error")
```

```
strings matching 'error': 3
0x004a1000 "open failed"  <- OpenFile ShowError
0x004a1030 "error: bad header"  <- ParseHeader
0x004a1060 utf16le "Error"  <- (no refs)
```

Example 2, regular expression without references:

```
strings(pattern="^https?://", regex=true, with_refs=false, limit=10)
```

```
strings matching '^https?://': 2
0x004a2000 "http://example.invalid/update"
0x004a2040 "https://example.invalid/help"
```

Example 3, every string in pages:

```
strings(limit=100)
strings(cursor="c_2a10", limit=100)
```

```
strings: 5400+
0x004a1000 "open failed"  <- OpenFile ShowError
…
… 5300 more lines. cursor=c_2a10
```

Example 4, a project with several binaries. Each line starts with the binary. The parameter `binary` limits the search to one binary, and then the prefix is not shown:

```
strings(pattern="open")
strings matching 'open': 1
[tool.exe] 0x00503000 "Open the thing"  <- (no refs)

strings(pattern="open", binary="tool.exe")
strings matching 'open': 1
0x00503000 "Open the thing"  <- (no refs)
```

Example 5, the three fallbacks. An invalid regular expression is searched as text. A text that looks like a regular expression is searched as a regular expression when the text search finds nothing:

```
strings(pattern="(", regex=true)
no strings match '(' (literal used: bad regex: missing ), unterminated subpattern at position 0)

strings(pattern="open|zz")
strings matching 'open|zz': 1 (regex used: no literal match)
0x00403000 "Open file failed"  <- main
```

A regular expression that finds nothing is searched as text. If the text search finds strings, the head line is `strings matching '<pattern>': <n> (literal used: no regex match)`. If it finds nothing too, the result has no note:

```
strings(pattern="^zzz", regex=true)
no strings match '^zzz'
```

Example 6, an unknown cursor with a pattern. The tool searches again and says so. Without a pattern the call returns `bad_cursor`:

```
strings(pattern="open", cursor="c_old")
strings matching 'open': 1 (cursor c_old unknown, searched anew)
0x00403000 "Open file failed"  <- main

strings(cursor="c_old")
error bad_cursor: cursor 'c_old' is unknown or expired.
```

Example 7, empty results and a binary name that is wrong:

```
strings(pattern="qqq")
no strings match 'qqq'

strings()
no strings

strings(pattern="open", binary="nope")
error not_found: no binary 'nope' in project 'proj' (have: host.exe, plug.dll, tool.exe).
```

The result is `no strings match '<pattern>'` when nothing matches. The error `not_analysed` is shown in Common behaviour.

Errors: `not_analysed`, `bad_cursor`, `not_found`.

## Set types

The set `types` reads the data types of the Ghidra project: the types of the program and the types that Ghidra copied in from applied type archives. Both tools only read. They do not change the project. Use `retype` and `struct_define` ([Tools-Annotate](Tools-Annotate)) to change types.

Flags of both tools: none. They are not clean-safe, so a clean session gets `error wrong_role`. Both need a ready binary. Pointer types and array types are not listed or searched. Ghidra makes one for each use, and their names do not help a search.

Sizes show as `0x` and a hex number. A type with a dynamic size shows `?`.

### type_inspect

Shows the layout of one data type: a struct, union, enum, typedef, function type, pointer, array or built-in type. You give a name, a full path, or an address in the program.

Set: types. Flags: none.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `name` | string | empty | A type name or a full path that starts with `/`. The match ignores case. A value that looks like an address (`0x...`) is read as `address`. |
| `address` | string | empty | An address (`0x...`). The tool shows the type of the data that contains the address. |
| `binary` | string | empty | Binary name or sha256 prefix. You can omit it when the project has one binary. |
| `cursor` | string | empty | Continue a cut result. |
| `budget` | integer | 0 | Token budget. |

You must give `name` or `address`. If you give both, `address` wins.

Output: a head line, then the body. The head line is `<path>  <kind>  size <size>`. For a struct or union it adds `  align <n>`. For data at an address it adds `  at <address>` (the start of the data). For a typedef, pointer or array it adds `  -> <target>`. The kinds are `struct`, `union`, `enum`, `typedef`, `funcdef`, `pointer`, `array`, `builtin` and `other`.

The body depends on the kind:

| Kind | Body |
|---|---|
| struct, union | One line per member: `+<offset>  <size>  <type>  <name>`, and `  ; <comment>` when the member has a comment. A bit field shows `<base type>:<bits>` as the type. Members that Ghidra has not defined (padding) are not listed. `(no members)` when there are none. The tool shows at most 4000 members. |
| enum | One line per value, sorted by value: `NAME = <decimal> (0x<hex>)`. A negative value shows its 64-bit hex form. `(no values)` when there are none. |
| funcdef | One line with the prototype. |
| typedef | A second head line `-> <path>  <kind>  size <size>` for the type behind it, and the body of that type. When the target is a pointer, array, built-in type or another typedef, only the second head line shows. |
| pointer, array, builtin, other | No body. |

Example 1, a struct (real output from the open-source program `WinMTR64.exe`; the first lines):

```
type_inspect(name="IMAGE_DOS_HEADER")
```

```
/DOS/IMAGE_DOS_HEADER  struct  size 0x80  align 1
+0x0  0x2  char[2]  e_magic  ; Magic number
+0x2  0x2  word  e_cblp  ; Bytes of last page
+0x4  0x2  word  e_cp  ; Pages in file
+0x6  0x2  word  e_crlc  ; Relocations
+0x8  0x2  word  e_cparhdr  ; Size of header in paragraphs
```

Example 2, the same type by its full path. The result is the same as Example 1:

```
type_inspect(name="/DOS/IMAGE_DOS_HEADER")
```

Example 3, an enum (placeholder names):

```
type_inspect(name="Color")
```

```
/demo/Color  enum  size 0x4
RED = 0 (0x0)
BLUE = 2 (0x2)
```

Example 4, a typedef. The second line shows the type behind it. Its members follow:

```
type_inspect(name="PPOINT")
```

```
/demo/PPOINT  typedef  size 0x8  -> /demo/POINT
-> /demo/POINT  struct  size 0x8  align 4
+0x0  0x4  int  x
+0x4  0x4  int  y  ; row
```

Example 5, a function type (placeholder):

```
type_inspect(name="HandlerProc")
```

```
/demo/HandlerProc  funcdef  size 0x?
<prototype of the function type>
```

Example 6, the type of the data at an address. The head line has the start of the data. The second call gives the same result, because a value that looks like an address is read as `address`:

```
type_inspect(address="0x00403000")
type_inspect(name="0x00403000")
```

```
/demo/POINT  struct  size 0x8  align 4  at 0x00403000
+0x0  0x4  int  x
+0x4  0x4  int  y  ; row
```

Example 7, a binary, a small budget and the next page:

```
type_inspect(name="IMAGE_DOS_HEADER", binary="app.exe", budget=300)
type_inspect(cursor="c_0254")
```

Example 8, error lines. Each line comes from the call above it:

```
type_inspect()
error bad_args: name or address is empty: a type name, a path or an address is needed.

type_inspect(address="zz")
error bad_args: 'zz' is not an address (0x... expected).

type_inspect(name="poin")
error not_found: no data type 'poin'. near names: /demo/POINT.

type_inspect(name="T")
error ambiguous: 'T' matches 2 data types: /a/T (struct), /b/T (enum).

type_inspect(address="0x00403000")
error not_found: no data is defined at 00403000.

type_inspect(name="POINT", binary="nope")
error not_found: no binary 'nope' in project 'proj' (have: host.exe, plug.dll, tool.exe).

type_inspect(cursor="c_nope")
error bad_cursor: cursor 'c_nope' is unknown or expired.
```

- The `not_found` line for a name lists up to 5 near names. The tool finds them by similar spelling and by names that contain your text. The `near names:` part is missing when there is none.
- The `ambiguous` line lists up to 12 types, then `(+N more)`. Repeat the call with the full path of one of them.
- The `not_found` line for an address means that the address has no defined data. Define the data first (see `retype` in [Tools-Annotate](Tools-Annotate)), or inspect the type by name.

Errors: `bad_args`, `not_found`, `ambiguous`, `bad_cursor`, `not_analysed`, `no_binary`, `ambiguous_binary`, `wrong_role`, `unbound`.

Notes: related tools are `type_search` (find the name or path first), `function view=signature`, `retype` and `struct_define`.

### type_search

Searches the data types of the binary by name or path. Each result is one line with the path, the kind and the size.

Set: types. Flags: none.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `query` | string | empty | A substring of the type name or path, without case. `*` and `?` turn it into a pattern for the name or for the whole path (`*` is any text, `?` is one character). Empty lists every type. |
| `limit` | integer | 20 | Lines per page. The value must be at least 1. |
| `binary` | string | empty | Binary name or sha256 prefix. You can omit it when the project has one binary. |
| `cursor` | string | empty | Continue a cut result. |
| `budget` | integer | 0 | Token budget. |

Output: a head line `<N> data types match '<query>'`, then one line per type, sorted by path: `<path>  <kind>  <size>`. The tool keeps at most 20000 lines. If there are more matches, the head line adds `(first 20000 listed)`. A cut result ends with `… N more lines. cursor=<id>`.

Example 1, a substring, first page (real output from the open-source program `WinMTR64.exe`):

```
type_search(query="image_", limit=8)
```

```
19 data types match 'image_'
/Demangler/CMenuImages/IMAGE_STATE  enum  0x4
/DOS/IMAGE_DOS_HEADER  struct  0x80
/IMAGE_RESOURCE_DIRECTORY_ENTRY_DirectoryStruct  struct  0x4
/IMAGE_RESOURCE_DIRECTORY_ENTRY_DirectoryUnion  union  0x4
/IMAGE_RICH_HEADER  builtin  ?
/PE/_IMAGE_RUNTIME_FUNCTION_ENTRY  struct  0xc
/PE/IMAGE_BASE_RELOCATION  struct  0x8
/PE/IMAGE_DATA_DIRECTORY  struct  0x8
… 11 more lines. cursor=c_0254
```

Example 2, the next page:

```
type_search(cursor="c_0254")
```

Example 3, a pattern. This call lists the types whose name starts with `IMAGE_` and ends with `_HEADER` (placeholder output):

```
type_search(query="IMAGE_*_HEADER")
```

```
<N> data types match 'IMAGE_*_HEADER'
/DOS/IMAGE_DOS_HEADER  struct  0x80
<more lines>
```

Example 4, a binary, a large page and a small budget:

```
type_search(query="point", limit=100, binary="app.exe", budget=500)
```

Example 5, no match, and the error lines. Each error line comes from the call above it:

```
type_search(query="qqq")
no data type matches 'qqq'.

type_search(query="point", limit=0)
error bad_args: limit must be at least 1.

type_search(query="point", binary="nope")
error not_found: no binary 'nope' in project 'proj' (have: host.exe, plug.dll, tool.exe).

type_search(cursor="c_nope")
error bad_cursor: cursor 'c_nope' is unknown or expired.
```

Errors: `bad_args`, `not_found`, `bad_cursor`, `not_analysed`, `no_binary`, `ambiguous_binary`, `wrong_role`, `unbound`.

Notes: use `type_inspect` with a path from the result to see the layout. A built-in type shows size `?` when Ghidra gives it no fixed size.
