airlock keeps the context of the agent small. Every tool answers in compact plain text, cuts long answers at a token budget, and ends one-line errors with a clear code. This page lists the rules that all tools follow.

## Plain text, one item per line

Responses are plain text with a fixed, compact line layout. They are never JSON. JSON costs more tokens for the same information, and agents read the line format reliably.

| Rule | Detail |
|---|---|
| One item per line | A reference, a function, a string, a class: one line each |
| No output schemas | Tools declare input schemas only. airlock does not advertise `outputSchema` |
| One-sentence descriptions | A tool description is one sentence plus the parameter names. It holds no program data |
| Names carry the next step | Every line has the identifiers that the next call needs (binary, name, address) |

A sample `xrefs` answer:

```
xrefs to CAppDoc::LoadSettings (0x004a1c20), 3 calls
  0x004a3310  CMainFrame::OnFileOpen       call
  0x004b0e48  CSettingsDlg::OnOK           call
  0x0045f1a2  FUN_0045f100                 call
```

Several binaries add a binary name in brackets to each line:

```
  [main.exe] 0x00401300  LoadDoc   import
```

A sample `search` answer (hit lines show the kind, the name, the address and a short context):

```
[engine.dll] function Foo 0x10001000 user,64B
```

Examples of the head line and the item lines of other tools (output of a test project with synthetic names):

```
search(query="Main")
search 'Main': 2 hits
[host.exe] function Main 0x00401000 auto,64B
[tool.exe] function Main 0x00501000 auto,64B

strings(pattern="Open")
strings matching 'Open': 1
[tool.exe] 0x00503000 "Open the thing"  <- (no refs)

function(target="main", view="signature")
0x00401000 int main(void) [__cdecl, 64 bytes, user] callers 1

callgraph(target="main")
callees of main (0x00401000), depth 2
  CMainFrame::OnFoo (0x00401100)
    FUN_00401200 (0x00401200) [1 callees below]
  FUN_00401200 (0x00401200)
    main (0x00401000) [cycle]
  CreateFileW (0x00401300) [thunk]
```

Example of the rule "one-sentence descriptions". The tool list holds the name, one sentence and the input schema, and no output schema. The text below is the full description of the tool `xrefs`:

```
xrefs: List references to (or from) a function or address, one line each with the referencing function and kind.
```

## Token budgets

airlock estimates the size of every response in tokens and cuts the response at a budget. The estimate is conservative: characters divided by 2.4 for code, and by 2.8 for prose. The values come from measurements of decompiled C, disassembly and listings. These texts use many short tokens (names with hex digits), so a response holds fewer characters than the old estimate (3.5 and 4) allowed.

| Setting | Default | Applies to |
|---|---|---|
| `token_budget` | 2000 | Every tool except `function` |
| `function_budget` | 10000 | The `function` tool (decompiled C) |
| `max_budget` | 32000 | The largest value that a call may ask for with `budget=` |
| `detail` | `brief` | How much detail tools return |

The default `function_budget` is higher because function sizes vary. In a sample of one 32-bit MSVC program the median function was about 70 tokens and about 1 percent exceeded 2000 tokens. The largest functions (parsers, dispatch switches, loaders) reach 8000 to 30000 tokens, and agents read these most.

### The `budget` argument

Any tool accepts `budget=<tokens>` to change the budget for one call.

- A budget below 100 is raised to 100.
- A budget above the cap is lowered to the cap. The cap is `max_budget`, but never below the default of the tool.
- A budget of 0 or no budget uses the default of the tool.

Example: `search(query="license", budget=4000)`.

Examples of the three rules (the default of `search` is 2000 and the default of `function` is 10000):

```
search(query="license", budget=50)         # raised to 100
search(query="license", budget=100000)     # lowered to max_budget, 32000
search(query="license", budget=0)          # the default of the tool, 2000
function(target="main", budget=1000)       # inside the limits: 1000 applies
```

A config that sets the three budgets (the values are examples):

```jsonc
{ "token_budget": 3000, "function_budget": 16000, "max_budget": 48000 }
```

### Cut rules

- The cut falls at a line boundary. At least one line is always sent, so a continued cursor always makes progress.
- The cut reserves room for the footer line.
- Library names that the tool wrapper adds to the output are counted as shown, so the output stays inside the budget.

Example. A first line of 1000 characters is above a budget of 5 tokens. The tool still sends the whole first line and then the footer (the budget is an example; the layout is the real one):

```
<line 1: 1000 characters>
… 1 more lines. cursor=c_91d0
```

### Detail levels

| `detail` | Content |
|---|---|
| `brief` (default) | The answer only |
| `full` | Wider context, for example assembly next to C, or more callers |
| `evidence` | Adds how each fact was found (analyzer, profile, limits). Never the default |

For `function` with `view=c`:

- `brief` removes decompiler `/* WARNING */` lines and collapses a block of more than 6 local declarations into one line `// N locals: ...`.
- `full` returns the cached text unchanged.
- Line numbers (`lines=`, the page header, the outline) refer to the text of the chosen detail level. Cursors are bound to it.
- The reduction is only for display. The stored `decomp.c_text` stays raw.

Example. The same lines 1 to 12 of one function (a test function with 10 locals and one `WARNING` comment). `brief` shows 423 lines in total. `full` shows 434 lines, because it keeps the declarations and the warning:

```
function(target="main", lines="1-12")
// lines 1-12 of 423, function ~2700 tokens (budget 10000)
int main(void)

{
  // 10 locals: iVar0, iVar1, iVar2, iVar3, iVar4, iVar5, iVar6, iVar7, iVar8, iVar9 (detail=full shows types)

  switch(iVar0) {
  case 0:
  case 1:

function(target="main", detail="full", lines="1-14")
// lines 1-14 of 434, function ~2723 tokens (budget 10000)
int main(void)

{
  int iVar0;
  int iVar1;
  int iVar2;
  ...
```

Example of the config key `detail`, which sets the level for all tools, and of the argument of the `function` tool. In the current code, the `function` argument accepts only `brief` and `full`:

```jsonc
{ "detail": "full" }
```

```
function(target="main", detail="evidence")
error bad_args: unknown detail 'evidence' (details: brief, full).
```

## Cursors and paging

A truncated answer ends with one footer line:

```
… 412 more lines. cursor=c_7f3a
```

The number is the true number of lines that remain. To continue, call the same tool with only the cursor:

```
function(cursor="c_7f3a")
```

How cursors work:

| Property | Behaviour |
|---|---|
| Format | `c_` plus four hex digits |
| Storage | In memory in the server, up to 256 cursors. The oldest cursor is dropped first |
| Binding | A cursor belongs to the tool and to the arguments of the first call |
| Own arguments win | When you also pass other arguments, the cursor keeps its own. One line says so, for example `(cursor kept its arguments: query=license)` |
| Use once | A list cursor is used up when you continue it. A new footer holds a new cursor |
| Page size | The cursor remembers the page size, so the resume needs only the cursor |
| Restart | Cursors do not survive a server restart |

For `function`, the cursor holds a text offset and the identity `(binary, entry, fn_version)`. If the function changed since the cursor was made, the answer is `error stale_cursor`.

Cursor errors:

```
error bad_cursor: cursor 'c_00ff' is unknown or expired.
error bad_cursor: cursor 'c_7f3a' belongs to another tool.
error stale_cursor: cursor 'c_7f3a' is stale, the function changed since it was issued.
```

In each case, repeat the first call without a cursor.

Examples of the cursor properties (the cursor ids are placeholders):

```
# Use once: a list cursor is used up
strings(cursor="c_1b9e")        # answers with the next page and a new footer: … 40 more lines. cursor=c_5d02
strings(cursor="c_1b9e")        # the same cursor again
error bad_cursor: cursor 'c_1b9e' is unknown or expired.

# Own arguments win: the new pattern is ignored
strings(pattern="license", cursor="c_5d02")
(cursor kept its arguments: pattern=http)

# Binding: a cursor of `strings` used in `search`
search(cursor="c_5d02")
error bad_cursor: cursor 'c_5d02' belongs to another tool.

# A page number is not a cursor
strings(pattern="FILE", cursor="40")
error bad_cursor: cursor '40' is unknown or expired.

# Page size: the cursor remembers the limit of the first call
search(query="o", limit=2)
...                                       # 2 lines
… 5 more lines. cursor=c_77aa
search(cursor="c_77aa")                   # the next 2 lines, not 20
```

Example of the limit of 256 cursors. After 256 further paged calls, the oldest cursor is dropped, and its use gives `error bad_cursor: cursor 'c_...' is unknown or expired.`

### A sample paged session

```
> strings(pattern="http")
strings matching 'http': 87
0x00512a40  "http://update.example.org/check"   <- CUpdater::CheckNow 0x0045a110
0x00512a80  "https://example.org/license"       <- (no refs)
...
… 71 more lines. cursor=c_1b9e

> strings(cursor="c_1b9e")
0x00513c00  "http_proxy"                         <- CNetConfig::Load 0x0046d900
...
```

The values are illustrative. The layout (a head line with a count, one string per line, the cursor footer) is the real layout.

### Large functions: the outline

When the decompiled C of a function does not fit the budget and you give no `cursor` or `lines`, `function` answers with an outline instead of page 1. The outline has:

- A header with the line count, the estimated tokens and how to read on.
- The signature.
- The control skeleton: nesting levels 0 to `outline_depth` (default 2, maximum 4) of `if`, `switch` and loops, as `La-Lb text (N lines)`.
- The callees with call count, and the strings with line numbers.

The outline is built by a line and brace scanner, not a C parser. Pass `outline=false` to page the C text as usual. `lines=a-b` reads a line range.

Example. A test function with 423 lines and a budget of 400 tokens (output of the real code on synthetic C):

```
function(target="main", budget=400)
// main 0x00401000: 423 lines, ~2700 tokens (budget 400), outline:
int main(void)
control:
  L6-L18 switch(iVar0) (13 lines)
  L6-L18   case 0..3,0x10,default (6 cases)
  L19-L21 if (iVar1 != 0) (3 lines)
calls:
  OnFoo 0x00401100 x2 L11
  FUN_00401200 x1 L14
strings:
  L20 "hello world"
```

Read the `switch` block, then page the C text with a cursor, and read one range:

```
function(target="main", lines="6-18")
function(target="main", budget=400, outline=false)
// lines 1-60 of 423, function ~2700 tokens (budget 400)
int main(void)
...
… 363 more lines. cursor=c_3fa6

function(cursor="c_3fa6", budget=400)
// lines 61-113 of 423, function ~2700 tokens (budget 400)
...
… 310 more lines. cursor=c_605c

function(target="main", lines="20-22")
// lines 20-22 of 423, function ~2700 tokens (budget 10000)
    OnFoo("hello world");
  }
  iVar2 = iVar2 + 0;

function(target="main", lines="999-1000")
error bad_args: lines 999-1000 is past the end of the function (423 lines).
```

## Error format

Every error is one line:

```
error <code>: <what happened>. <what to do next>.
```

Examples:

```
error not_analysed: binary 'app.exe' is analysing (62%, 41s).
error unbound: no project is open. projects: demo, tools.
error role_locked: this session is already dirty for demo; other work needs a new session.
error wrong_role: spec_write is not available in a clean-room session (clean tools: spec_read, spec_list, spec_export).
error ambiguous: 'Init' matches 2 functions: app.exe!Init 0x00401200, engine.dll!Init 0x10001000. Retry with binary!name or binary!address.
error not_found: no function or import named 'Foo' in 2 ready binaries. close names: Foo2 0x00401500, FooBar 0x00402a10.
```

Examples of more codes (output of the real code on synthetic data, one for each kind of cause):

```
error bad_args: unknown view 'zz' (views: c, asm, both, signature).
error bad_args: target names binary 'host.exe' but binary='plug.dll'.
error bad_target: target is empty.
error not_found: no function or import named 'Nope' in 3 ready binaries.
error external: KERNEL32!ReadFile is an imported function with no code.
error writes_disabled: allow_writes is off in config.jsonc.
error bad_name: InvalidInputException: invalid characters.
```

A message that is a status and not an error, and a worker error:

```
no projects
error timeout: 'decompile' did not answer within 60s; worker was restarted. details in logs\worker.log.
```

The depth of the outline: `function(target="main", budget=400, outline_depth=3)` lists three nesting levels (maximum 4).

Rules:

- The code is a short lowercase word. [Troubleshooting](Troubleshooting) lists the codes by area.
- A message can be a status line instead of an error, for example `no projects` or `no specs`.
- An error caused by the worker uses the worker's error code (`timeout`, `worker_exited`, `busy`, `project_locked`).

## The no-hints rule

A tool does the next step itself. It does not tell the agent what to do. Agents ignore advice in output, so the advice only costs tokens.

| Situation | What the tool does |
|---|---|
| A name differs only in case | It resolves the name and says `resolved 'x' to X (case differs)` |
| A literal search finds nothing | It widens the search and says `(regex used: no literal match)` |
| A name is not found | The error lists close names as data: `close names: a 0x.., b 0x..` |
| Several functions match | The error lists each candidate as a ready-to-use selector |
| A decompile fails because of a transient worker failure | The tool retries once. `retry=true` is mentioned only when the retry also fails |
| Only the user can act | The error names the fix in one fact line, for example `allow_writes is off in config.jsonc` |
| The agent passes a wrong `kind` | The tool maps a near match and says `(kind: X read as Y)` |

One example for each row (output of the real code on synthetic data):

```
function(target="worker", view="signature")                      # a name that differs in case
resolved 'worker' to Worker (case differs)
0x10001000 Worker [64 bytes, auto] callers 0

strings(pattern="zzz|yyy")                                       # a literal search finds nothing
no strings match 'zzz|yyy' (regex used: no literal match)

xrefs(target="Nope")                                             # a name is not found
error not_found: no function or import named 'Nope' in 3 ready binaries.
                                                                 # with close names, the error ends with: close names: Foo2 0x00401500, FooBar 0x00402a10.

xrefs(target="Main")                                             # several functions match
error ambiguous: 'Main' matches 2 functions: host.exe!Main 0x00401000, tool.exe!Main 0x00501000.

xrefs(target="FUN_00401200", kind="calls")                       # a wrong kind
(kind: calls read as call)
xrefs to FUN_00401200 (0x00401200), 2 calls
...

rename(target="main", new_name="x")                              # only the user can act
error writes_disabled: allow_writes is off in config.jsonc.
```

A transient worker failure in a `function` call gives no line: the tool retries once and answers with the C text. If the retry fails too, the answer is the error line of the worker, as in the examples above.

"What to do next" is therefore only data (candidates, a cursor) or a fix that only the user can make. The test `tests/test_no_hints.py` scans the string literals of the server for imperative hints.

## Address formatting

| Rule | Example |
|---|---|
| `0x` plus lowercase hex, zero-padded to the pointer size of the binary | `0x00401000` (32-bit), `0x0000000140001000` (64-bit) |
| A non-default address space gets a prefix | `EXTERNAL:0x00000001` |
| A .NET metadata token always has 8 hex digits, on every architecture | `0x06000012` |
| A .NET user string uses the space `us` | `us:0x00000142` |

The pointer size comes from the program, not from a fixed 32-bit assumption.

Examples, one line for each rule (the first and third lines are real output of a test project; the others show the layout):

```
0x00401000 int main(void) [__cdecl, 64 bytes, user] callers 1                          32-bit binary
0x0000000140001000 int main(void) [__cdecl, 64 bytes, user] callers 1                   64-bit binary
EXTERNAL:0x00000001 void CreateFileW(void) [__stdcall, library, external] callers 0     address space EXTERNAL
0x06000012 MainForm.OnLoad ...                                                          .NET method token
us:0x00000142 "Hello"                                                                    .NET user string
```

## Target forms

Most tools take a `target`. One resolver (`server/targets.py` and `server/selectors.py`) serves all tools. The rules run in this order.

### Addresses

| Form | Example | Notes |
|---|---|---|
| Hex address | `0x00401000` | Also a bare hex string such as `401000` (checked after names) |
| Address with space | `EXTERNAL:0x1` | |
| Interior address | `0x00401234` | An address inside a function resolves to that function. The answer says `resolved from interior address` |

A raw address that starts no function works with `xrefs` (raw references) and not with `callgraph`, `function_map` or `feature_define`. `function` on such an address creates the function when the session may write (dirty role and `allow_writes`). Otherwise it shows the disassembly from the address to the first `RET` or unconditional `JMP` (at most 200 instructions) after the line `// no function at 0x..`.

A read does not make a function of data. `function` (and other tools that create a function on demand) refuses an address that is data and not code. The address is data when no call or jump goes to it and one of these is true: code reads or writes it as memory, its bytes are a table of addresses inside the image (a jump table, a pointer array), or its bytes are zeros. Delphi keeps typed constants, jump tables and records in the code section, so this case is common there. The same rule applies in the worker when it creates missing functions: undefined bytes that code reads or writes count as data. The answer is one line. It names the kind of data, up to three referrers, and the `hexdump` call that shows the bytes:

```
function(target="0x00402500")
error not_found: no function at 0x00402500; it is data (a table of 6 addresses), referenced from Helper 0x00401782; bytes: hexdump address=0x00402500
```

For bytes that code accesses the text is `it is data (accessed by code: read/write)`. Zero bytes give `it is data (zero-filled bytes)`. A very long table shows a plus sign, for example `a table of 64+ addresses`.

Examples of the address forms. The answers are real output of a test project (host.exe has the functions `Main` at 0x00401000 and `Reader` at 0x00401100):

```
function(target="0x00401000", view="signature")             # hex address
0x00401000 Main [64 bytes, auto] callers 0

function(target="401000", view="signature")                # bare hex, checked after the names
binary host.exe
0x00401000 Main [64 bytes, auto] callers 0

function(target="EXTERNAL:0x2")                             # address with space
(an import with no code: its references)
xrefs to KERNEL32.DLL::CreateFileW (EXTERNAL:0x00000002), 1 call_imp
binary host.exe
  0x00401210  Writer                               call_imp

xrefs(target="host.exe!0x401004")                           # interior address
xrefs to Main (0x00401000), no references
resolved from interior address 0x00401004 to Main at 0x00401000

xrefs(target="host.exe!0x402000")                           # raw address, no function starts here
xrefs to 0x00402000, 2 refs: 1 call_imp, 1 jump
no function starts here; showing raw references
  0x00401110  Reader                               call_imp
  0x00401300  ReadFile                             jump

callgraph(target="host.exe!0x402000")                       # a raw address does not work here
error not_found: no function at or containing 0x00402000.
```

When the raw address lies in code and the session may not write, `function` shows the disassembly. The layout (the first line is the fact line; the next lines are instructions):

```
function(target="0x00402500")
// no function at 0x00402500; disassembly from there to the first RET or unconditional JMP; binary host.exe
0x00402500  PUSH EBP
...
```

### Names

| Form | Example |
|---|---|
| Exact name | `LoadDoc` |
| Namespaced name | `CMainFrame::OnFoo` |
| Name that differs in case | `loaddoc` resolves to `LoadDoc` with one fact line when exactly one function matches |
| Ghidra default names | `DAT_14026ebc8`, `PTR_FUN_00401000`, `LAB_0040102c`, `s_text_00402000` (resolved by their address) |
| Delphi and FPC names | `TMainForm.Button1Click`, `Unit.Class.Method`, `TClass::vslot 3`, `idr: Unit.Proc` |
| Qt names | `Class::slot` |
| MFC handler names | `CMainFrame::OnCommand_57600_Open` |

Matching of the language forms is case-insensitive. Several functions with the same name (overloads) give `error ambiguous` with the addresses. .NET overloads of one `Type::Name` in one binary are not an error: `function` shows the overload list and the first body.

Every name that a tool prints for a function can be used as a target.

Example calls for each name form. The first three answers are real output of a test project. The other calls show the form (the names are placeholders; the answer is the usual `function` answer):

```
function(target="Reader", view="signature")                   # exact name
binary host.exe
0x00401100 Reader [64 bytes, auto] callers 0

function(target="reader", view="signature")                   # name that differs in case
resolved 'reader' to Reader (case differs)
binary host.exe
0x00401100 Reader [64 bytes, auto] callers 0

function(target="CMainFrame::OnFoo")                          # namespaced name
function(target="DAT_14026ebc8")                              # Ghidra default name, resolved by its address
function(target="PTR_FUN_00401000")
function(target="LAB_0040102c")
function(target="s_text_00402000")
function(target="TMainForm.Button1Click")                     # Delphi or FPC name
function(target="TMainForm::vslot 3")                         # virtual slot of a Delphi VMT or a C++ vtable
function(target="idr: Unit.Proc")                             # name from the IDR knowledge base
function(target="CMainFrame::OnCommand_57600_Open")           # MFC handler name
function(target="Class::slot")                                # Qt name
```

An overload in one binary gives one line for each address (real output of a test project):

```
function(target="Dup", view="signature")
error ambiguous: 'Dup' matches 3 functions: host.exe!0x00409000 Dup, host.exe!0x00409100 Dup, tool.exe!Dup 0x00509000.
function(target="host.exe!0x00409100", view="signature")
0x00409100 Dup [32 bytes, user] callers 0
```

### Binary selection

| Form | Example | Effect |
|---|---|---|
| Prefix | `engine.dll!LoadDoc`, `engine.dll!0x10001000` | Same as `binary=engine.dll` |
| Suffix | `LoadDoc@engine.dll` | Same as the prefix. Split at the last `@`, only when the right part is the exact name of a binary |
| Argument | `binary=engine.dll` | |
| None | `LoadDoc` | A project with one binary uses it. A project with several looks in every ready binary |

The text is split at the first `!` only when the left part is the exact name (any case) of a binary of the project. So names that contain `!` still work. Naming two different binaries (prefix and `binary=`) returns `error bad_args`.

With no binary named in a project of several binaries:

- One hit resolves there. The answer adds a line `binary <name>`.
- Several hits give `error ambiguous`, each as `bin!name 0xaddr`. When the name repeats inside one binary the candidate is `binary!0xaddr name`.
- No hit gives `error not_found`.

Three things can decide an ambiguity before an error is returned:

1. A qualifier (`name@binary`).
2. Definition over import: a name that is one function in one binary and an import in others is the function (tools that list relations: `xrefs`, `callgraph`, `function_map`). The note says `binary lib.exe; also an import in host.exe, plug.dll`.
3. Session focus: the binary of the function resolved last resolves an unqualified ambiguous name when that binary has exactly one such function. The answer says `binary tool.exe (current binary)`. An explicit `binary=` or `binary!` never uses the focus.

If `binary=` names no binary, airlock uses the only binary, or the one binary whose name without extension matches. A line `(binary: X)` says so.

Example calls for the four forms and the resolution rules. The project has `host.exe`, `plug.dll` and `tool.exe`. Answers are real output of a test project:

```
xrefs(target="plug.dll!Worker")                  # prefix
xrefs(target="Worker@plug.dll")                  # suffix
xrefs(target="Worker", binary="plug.dll")        # argument
xrefs(target="Worker", binary="plug")            # argument: name without extension, one match
xrefs to Worker (0x10001000), no references

xrefs(target="Worker")                           # none: one hit in all ready binaries
xrefs to Worker (0x10001000), no references
binary plug.dll

xrefs(target="host.exe!Main", binary="plug.dll") # two different binaries
error bad_args: target names binary 'host.exe' but binary='plug.dll'.

xrefs(target="Main")                             # two hits
error ambiguous: 'Main' matches 2 functions: host.exe!Main 0x00401000, tool.exe!Main 0x00501000.
```

The three things that decide an ambiguity before an error. Output of the same test project:

```
function(target="Main@tool.exe", view="signature")      # 1. a qualifier
0x00501000 Main [64 bytes, auto] callers 0

xrefs(target="ReadFile")                                # 2. definition over import (here lib.exe defines ReadFile)
xrefs to ReadFile (0x00601000), ...
binary lib.exe; also an import in host.exe, plug.dll

function(target="tool.exe!Main", view="signature")      # 3. session focus: the next call of the unqualified name
function(target="Main", view="signature")
binary tool.exe (current binary)
0x00501000 Main [64 bytes, auto] callers 0
```

### Imports

| Form | Example |
|---|---|
| Plain name | `ReadFile` |
| DLL and name | `KERNEL32!ReadFile`, `KERNEL32.DLL!ReadFile`, `KERNEL32.DLL::ReadFile`, `<KERNEL32>!ReadFile` |

Matching ignores case, `__imp_` and `@N` decoration. Without an exact match, the `A` and `W` forms are matched together (`CreateFile` finds `CreateFileA` and `CreateFileW`). `DLL!` counts as a DLL only when the project imports from it.

Example calls for each import form. All six calls give the same answer (real output of a test project, where `host.exe` and `plug.dll` import `ReadFile` from KERNEL32):

```
xrefs(target="ReadFile")
xrefs(target="KERNEL32!ReadFile")
xrefs(target="KERNEL32.DLL!ReadFile")
xrefs(target="KERNEL32.DLL::ReadFile")
xrefs(target="<KERNEL32>!ReadFile")
xrefs(target="__imp_ReadFile")
xrefs to KERNEL32!ReadFile (import, 2 binaries), 3 refs: 1 call, 2 call_imp
  [host.exe] 0x00401010  Main                                 call
  [host.exe] 0x00401110  Reader                               call_imp
  [plug.dll] 0x10001010  Worker                               call_imp
```

The `A` and `W` forms together (`CreateFileA` in one binary, `CreateFileW` in the other):

```
xrefs(target="CreateFile")
xrefs to KERNEL32!CreateFileA, KERNEL32!CreateFileW (import, 2 binaries), 2 call_imps
  [host.exe] 0x00401210  Writer                               call_imp
  [plug.dll] 0x10001110  Other                                call_imp
```

A statically linked library function with the same name is the import's library function. A name that is an import in several binaries and a function in none is the import across all of them. It is not ambiguous.

### Which tool accepts which target

| Target form | `function` | `xrefs` | `callgraph` | `function_map` scope | `feature_define` functions | `path` |
|---|---|---|---|---|---|---|
| Name, `ns::name`, `bin!name` | yes | yes | yes | yes | yes | yes |
| Address, interior address | yes | yes | yes | yes | yes | yes |
| Raw address that starts no function | no | yes (raw refs) | no | no | no | no |
| Import | library function, else its thunk, else `error external` | callers in all binaries, merged | callers tree rooted at the import | clusters of its callers | no (`error bad_target`) | yes |
| String (quoted or plain) | no | no | no | no | no | yes |
| Feature key or cluster id | no | no | no | feature key or binary name | no | yes |

An import that has no code gives `error external` in `function`. The code is `external`. A wrong kind gives `error bad_target: 'X' is <kind>, but this tool takes <kinds>.`

One example call for each row of the table (answers are real output of a test project unless marked):

```
function(target="host.exe!Main", view="signature")        # name
0x00401000 Main [64 bytes, auto] callers 0

xrefs(target="host.exe!0x00401000")                       # address
function(target="host.exe!0x00401004")                    # interior address: first line "// resolved from interior address ..."

xrefs(target="host.exe!0x402000")                         # raw address: only xrefs accepts it
xrefs to 0x00402000, 2 refs: 1 call_imp, 1 jump

function(target="KERNEL32!ReadFile")                      # import: the library function, else its thunk
binary host.exe
0x00401300 ReadFile [6 bytes, library, thunk] callers 1

function(target="plug.dll!ReadFile", view="signature")    # import with no code
error external: KERNEL32!ReadFile is an imported function with no code.

callgraph(target="KERNEL32!ReadFile", direction="callers", depth=2)
callers of KERNEL32!ReadFile (import, 2 binaries), depth 2
  [host.exe] Main (0x00401000)
  [host.exe] Reader (0x00401100)
  [plug.dll] Worker (0x10001000)

function_map(scope="KERNEL32!ReadFile")                   # clusters of the callers
KERNEL32!ReadFile is called from M1 (2 callers), M2 (1 callers)
...

feature_define(key="reads", title="Reads", functions="KERNEL32!ReadFile")     # an import: not accepted
error bad_target: 'KERNEL32!ReadFile' is an import (KERNEL32!ReadFile) with no code of its own, but this tool takes a function name or address.

path(from="host.exe!Main", to="KERNEL32!ReadFile")        # import as the end point
path host.exe!Main → KERNEL32!ReadFile (import KERNEL32!ReadFile, 1 node), 1 hops
→ [host.exe] Main 0x00401000
→ import KERNEL32!ReadFile   call at 0x00401010

path(from="Main", to="\"Open the thing\"")                # string as the end point: the function that references it
path(from="reads", to="Reader")                           # feature key as the start point
function_map(scope="reads")                               # feature key as the scope
function(target="\"Open the thing\"")                     # a string is not a function
error bad_target: '"Open the thing"' is a quoted string, but this tool takes a function name or address or an import.
```

### Tools that list and tools that show one body

- Tools that show one body or edit one function (`function`, the annotate tools, `feature_define`) need a single target. Several matches give `error ambiguous`.
- Tools that list relations (`xrefs`, `callgraph`, `path`) aggregate an import over all binaries that have it. `path` also takes every function of one name as one endpoint. `xrefs` and `callgraph` keep a single function and give `error ambiguous` like `function`.
- A function in one binary plus an import of the same name in another: the function wins when every import binding resolves to it.

Examples. The tool that shows one body needs one target. The tool that lists relations merges an import over all binaries (real output of a test project):

```
function(target="Main")
error ambiguous: 'Main' matches 2 functions: host.exe!Main 0x00401000, tool.exe!Main 0x00501000.

xrefs(target="KERNEL32!ReadFile")                         # an import: merged over 2 binaries
xrefs to KERNEL32!ReadFile (import, 2 binaries), 3 refs: 1 call, 2 call_imp
...
```

## Across binaries

`search` and `strings` without `binary` cover every ready binary of the project. Binaries that are not ready are skipped, and the head line says how many. Hit lines start with the binary name in brackets. With `binary=` or one binary, there is no prefix. `limit` and cursors count the merged lines. In `strings`, the binaries are interleaved so that one binary cannot crowd out the others.

`search` ordering is deterministic:

1. With `kind=any`, functions, imports and strings each get one slot first, then a share of `limit` (functions 40 percent, imports 20 percent, strings 20 percent). A kind that cannot fill its share gives the slots to the others, functions first.
2. Inside a kind: exact name, then prefix, then token match. Real names come before default names (`FUN_...`).
3. Remaining ties keep the order of the full-text engine.
4. The output order is functions, imports, strings.

String hits whose value equals an import name are dropped. Identical string values collapse to one line with the lowest address and `(+N copies)`.

Examples (real output of a test project with the binaries `host.exe`, `plug.dll` and `tool.exe`):

```
search(query="Main")                              # all ready binaries: the binary name is the prefix
search 'Main': 2 hits
[host.exe] function Main 0x00401000 auto,64B
[tool.exe] function Main 0x00501000 auto,64B

search(query="Main", binary="tool.exe")           # one binary: no prefix
search 'Main': 1 hits
function Main 0x00501000 auto,64B

search(query="o", limit=2)                        # kind=any: the output order is functions, imports, strings
```

Identical strings collapse (a line from a test; `+2 copies` means two more strings with the same value):

```
0x00606000 "same value" (+2 copies)
```

A head line when some binaries are not ready says how many were skipped (the counts in the example are placeholders; the wording is the real one):

```
strings matching 'http': 87 (2 binaries not ready, skipped)
search 'Main': 2 hits (1 binaries not ready, skipped)
```

## Output through the library-name display

A function that is still `FUN_xxxxxxxx`, but that has exactly one library name from the Delphi/FPC knowledge sources, is shown under that name in read tools. This is display only and follows the version of the knowledge data at once. A rename by a user or agent always wins. Ambiguous hits stay `FUN_`.

Example. The index holds the name `FUN_00402210` (state `auto`). The knowledge data has exactly one library name for it. A read tool shows the library name, the index row does not change, and a rename wins over it (placeholder names):

```
xrefs(target="CAppDoc::Load")
  0x00401a10  FUN_00402210                      call        # before the knowledge data had a name
  0x00401a10  Unit.FileCheck                    call        # after: one library name

rename(target="FUN_00402210", new_name="MyFileCheck")
  0x00401a10  MyFileCheck                       call        # the rename always wins
```

## See also

- [Tools Overview](Tools-Overview)
- [Tools Core and Types](Tools-Core-and-Types)
- [Configuration](Configuration)
- [Troubleshooting](Troubleshooting)
