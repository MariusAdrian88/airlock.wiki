The set `annotate` holds the tools that write to the analysis: names, types, comments, notes, structures and bytes. They change the Ghidra project, which is the source of truth for names, types and comments.

Samples use placeholder values. See [Tools-Overview](Tools-Overview) for the set model and [Troubleshooting](Troubleshooting) for the error codes.

## Access rules

- All tools of this set have the flag `writes`. They exist only when the configuration key `allow_writes` is `true` (the default). With `allow_writes` off, the loader hides them. A direct call returns `error writes_disabled: allow_writes is off in config.jsonc.` Only the user can change this key, in `config.jsonc`. See [Configuration](Configuration).
- A clean session never reaches them. The role gate of the server answers before the tool runs. A clean profile has `allow_writes` off.
- `patch_bytes` is off by default, because the default of `disabled_tools` is `["patch_bytes"]`. Remove it from `disabled_tools` to turn it on.
Examples of the two refusals:

```
rename(target="main", new_name="x")
error writes_disabled: allow_writes is off in config.jsonc.
```

```
rename(target="main", new_name="x")
error wrong_role: rename is not available in a clean-room session (clean tools: spec_read, spec_list, spec_export).
```

An unbound session gets `error unbound: no project is open. projects: demo, other.` for every write tool.

- airlock does not ask the user for approval before a write. The tools make no MCP elicitation request. The only elicitation in this server is the approval of specifications (`spec_write` with `status=final` and `spec_export`) when `require_spec_review` is on ([Tools-Specifications](Tools-Specifications)).

## How a write works

1. The server resolves the target (function, address or variable) in the index.
2. The server sends one write operation to the worker. The worker takes the write lock, runs one Ghidra transaction and saves the program before it answers.
3. After a successful answer the server updates the index: names, signature, `name_state` (it becomes `user`) and the version of every function whose decompiled text can change. Direct callers (also callers through function pointers) are included for a rename and for a parameter change.
4. The tool never decompiles again at once. Cached decompiles, assembly and outlines of an older version are recomputed on the next request. Each answer says how many cached decompiles it invalidated.
5. The project map is rewritten in the background.

If the worker returns an error, the index stays unchanged. Ghidra is the source of truth. Notes are the exception: they are agent data in the index. The index keeps them, and (when `mirror_notes_to_ghidra` is on) the plate comment of the function mirrors them.

.NET methods have no Ghidra function. The tools `rename`, `retype`, `comment` and `patch_bytes` return `error managed: ...` for them, and `annotate` still saves the note. A managed-only .NET assembly has no Ghidra program at all. Names and types come from the metadata.

Every tool takes `binary` (name or sha256 prefix). You can omit it with one binary. Targets accept the forms described in [Tools-Core-and-Types](Tools-Core-and-Types).

A write to a .NET method returns one of these lines. The name is a placeholder:

```
rename(target="Ns.Type::Method", new_name="Open")
error managed: Ns.Type::Method is a .NET method; its name comes from metadata. A note is the only annotation it takes.
```

A call of `annotate` for the same method still saves the note.

A managed-only assembly has no Ghidra program. The line is `error managed: <binary> is a managed-only .NET assembly with no Ghidra program; <what> A note on a method is the only annotation it takes.`

## Tools

### rename

Renames a function, a global, a label or a local variable in Ghidra.

Set: annotate. Flags: writes.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `target` | string | required | For `kind=function`: the function name or address. For `global` and `label`: an address or an existing label name. For `local`: the current name of the variable as shown in the decompile. |
| `new_name` | string | required | The new name. No spaces and no control characters. |
| `kind` | string | `function` | `function`, `global`, `label` or `local`. |
| `function` | string | empty | The function that holds the variable. Required for `kind=local`. |
| `binary` | string | empty | Binary name or sha256 prefix. |

Behaviour:

- `kind=function`: `A::B::name` moves the function into the namespace `A::B`. A bare name keeps the namespace. If the name does not change, the answer is `unchanged: <name> already has this name.`
- `kind=global` and `kind=label`: with an address, the tool creates a label when none exists. A label address outside every function is changed to `kind=global`, and one fact line says so. With a name, the tool renames the existing global label. A label rename invalidates the functions that reference the address and the function that contains it. In a project with several binaries, give `binary`.
- `kind=local`: renames a parameter or a variable. The tool changes the signature when it is a parameter.

Example 1, rename a function:

```
rename(target="FUN_00401200", new_name="OpenFile")
```

```
renamed FUN_00401200 -> OpenFile at 0x00401200; invalidated 8 cached decompiles (the function and 7 callers)
0x00401200 int OpenFile(char *path) [__cdecl, user]
```

Example 2, move a function into a namespace:

```
rename(target="0x00402300", new_name="CDoc::Load", binary="app.exe")
```

```
renamed FUN_00402300 -> CDoc::Load at 0x00402300; invalidated 3 cached decompiles (the function and 2 callers)
0x00402300 int CDoc::Load(CDoc *this) [__thiscall, user]
```

Example 3, rename a local variable and a data label:

```
rename(target="local_10", new_name="file_handle", kind="local", function="OpenFile")
rename(target="0x004a1000", new_name="g_error_text", kind="global")
```

```
renamed variable local_10 -> file_handle in OpenFile; invalidated 1 cached decompile
named global g_error_text at 0x004a1000; invalidated 2 cached decompiles
```

Example 4, the same name again, and a label address outside every function. The tool changes `kind=label` to `kind=global` and says so:

```
rename(target="OpenFile", new_name="OpenFile")
rename(target="0x00403100", new_name="lbl_other", kind="label")
```

```
unchanged: OpenFile already has this name.
```

```
(kind=global used: 0x00403100 is not inside a function)
named global lbl_other at 0x00403100; invalidated 1 cached decompile
```

Example 5, a parameter. The tool changes the signature:

```
rename(target="path", new_name="file_path", kind="local", function="OpenFile")
```

```
renamed parameter path -> file_path in OpenFile; invalidated 8 cached decompiles
```

Example 6, the error lines:

```
rename(target="", new_name="x")
error bad_target: target is empty.

rename(target="main", new_name="x", kind="bogus")
error bad_args: unknown kind 'bogus' (kinds: function, global, label, local).

rename(target="main", new_name="has space")
error bad_args: new_name must be non-empty with no spaces.

rename(target="local_10", new_name="x", kind="local")
error bad_args: kind=local needs function=<name or address>; target is the variable's current name.

rename(target="nope_nope", new_name="x")
error not_found: no function or import named 'nope_nope'.

rename(target="Main", new_name="x")
error ambiguous: 'Main' matches 2 functions: host.exe!Main 0x00401000, tool.exe!Main 0x00501000.

rename(target="0x00403000", new_name="g_text", kind="global")
error ambiguous_binary: the project has several binaries: host.exe, plug.dll, tool.exe.

rename(target="KERNEL32.DLL!CreateFileA", new_name="x")
error external: KERNEL32.DLL::CreateFileA is an imported function with no code.

rename(target="main", new_name="bad!")
error bad_name: <message from Ghidra>.

rename(target="local_10", new_name="p", kind="local", function="main")
error exists: main already has a variable 'p'.
```

The last two lines are worker errors. The text after the code comes from the worker. See [Troubleshooting](Troubleshooting).

### retype

Sets the data type of a local variable or a parameter of a function and returns the decompile lines that use it.

Set: annotate. Flags: writes.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `function` | string | required | The function that holds the variable (name or address). |
| `variable` | string | required | The variable name as shown in the decompile. |
| `type` | string | required | The new type, for example `char *` or `HANDLE`. |
| `binary` | string | empty | Binary name or sha256 prefix. |

The answer has one head line, then the numbered decompile lines that name the variable (at most 12). When the decompiler renames the variable after the change, the tool shows the lines with the new type. If a parameter changes, the callers are invalidated as well, because their casts change.

Example:

```
retype(function="OpenFile", variable="path", type="const char *")
```

```
retyped parameter path in OpenFile to const char *; invalidated 8 cached decompiles
    3  int __cdecl OpenFile(const char *path)
    8    h = CreateFileA(path, 0x80000000, 1, 0, 3, 0, 0) /*0x0049b0f0*/;
```

Example 2, a local variable. The decompiler can rename an automatic variable after a type change. The answer then says so:

```
retype(function="main", variable="p", type="char *")
```

```
retyped variable p in main to char *; invalidated 1 cached decompile
no decompile line names 'p' now (the decompiler renames automatic variables by type)
```

Example 3, the error lines:

```
retype(function="main", variable="", type="char *")
error bad_args: variable and type are required.

retype(function="nope_nope", variable="p", type="char *")
error not_found: no function or import named 'nope_nope'.

retype(function="main", variable="p", type="not a type ***")
error bad_type: cannot parse type 'not a type ***'.

retype(function="main", variable="zz", type="int")
error no_variable: main shows no variable 'zz' <rest of the worker message>.
```

Other errors: `writes_disabled`, `wrong_role`, `ambiguous`, `external`, `managed`. The last two lines are worker errors.

### comment

Sets a plate, pre or end-of-line comment at an address in Ghidra. Empty text clears the comment.

Set: annotate. Flags: writes.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `address` | string | required | An exact address. A function name means its entry. |
| `text` | string | required | The comment text, at most 4000 characters. Empty text clears the comment. |
| `kind` | string | `plate` | `plate` (above a function), `pre` (above an instruction) or `eol` (end of line). |
| `binary` | string | empty | Binary name or sha256 prefix. |

A plate comment keeps the airlock notes block. The tool invalidates the function that contains the address.

Example 1 and 2:

```
comment(address="OpenFile", text="Opens the user document.")
comment(address="0x00401230", text="error path", kind="eol")
```

```
plate comment set at 0x00401200 in OpenFile; invalidated 1 cached decompile
eol comment set at 0x00401230 in OpenFile; invalidated 1 cached decompile
```

Example 3, a comment above an instruction (`pre`):

```
comment(address="0x00401005", text="check the result", kind="pre")
```

```
pre comment set at 0x00401005 in main; invalidated 1 cached decompile
```

Example 4, clear a comment:

```
comment(address="0x00401230", text="", kind="eol")
```

```
eol comment cleared at 0x00401230 in OpenFile; invalidated 1 cached decompile
```

Example 5, the error lines:

```
comment(address="main", text="x", kind="weird")
error bad_args: unknown kind 'weird' (kinds: plate, pre, eol).

comment(address="main", text="<4001 characters>")
error bad_args: text is 4001 characters, the limit is 4000.

comment(address="", text="x")
error bad_target: address is empty.

comment(address="nope_nope", text="x")
error not_found: no function or import named 'nope_nope'.
```

Other errors: `writes_disabled`, `wrong_role`, `managed`.

### annotate

Adds a note to a function, with an optional rename, in one step. Notes appear in the output of `function` and in `search` with `kind=note`.

Set: annotate. Flags: writes.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `target` | string | required | The function (name or address). Imported functions are allowed for a note. |
| `summary` | string | required | What the function does. At most 2000 characters. Empty gives `error bad_args`. |
| `tags` | string | empty | Comma or semicolon separated tags. Spaces inside a tag become `-`. Duplicates are dropped. |
| `confidence` | string | empty | `low`, `medium` or `high`. |
| `new_name` | string | empty | An optional new name for the function. No spaces. |
| `binary` | string | empty | Binary name or sha256 prefix. |

Behaviour:

- One function can have any number of notes. The newest notes are listed first. `function` shows the five newest notes of the current session above the code. Notes of other sessions follow the code and are marked as unverified.
- The note is saved in the index. When `mirror_notes_to_ghidra` is `true` (the default), the newest notes (up to 10) are also written to the plate comment of the function. A function in a .NET assembly, an imported function or an external function is not mirrored.
- With `new_name`, the rename and the note are one operation. For a .NET method the note is kept and the rename is refused, with one extra line that says so. An imported function cannot be renamed.
- Notes are agent data. They are not rebuilt from Ghidra.
- A note with the tag `patch` is created by `patch_bytes`.

Example 1, a note only:

```
annotate(target="ParseHeader", summary="Reads the 16 byte file header and checks the magic value.", tags="format, parser", confidence="high")
```

```
note #3 saved on ParseHeader 0x00401800; invalidated 1 cached decompile; mirrored to the plate comment
```

Example 2, a note with a rename:

```
annotate(target="FUN_00402500", new_name="CDoc::OnOpen", summary="Menu handler for File > Open.", confidence="medium")
```

```
note #4 saved on CDoc::OnOpen 0x00402500; renamed FUN_00402500 -> CDoc::OnOpen; invalidated 3 cached decompiles; mirrored to the plate comment
```

Example 3, a note on a function of another binary in a multi-binary project:

```
annotate(target="engine.dll!LoadDoc", summary="Exported entry point. Loads a document from a path.", tags="export", binary="engine.dll")
```

```
note #5 saved on LoadDoc 0x10001000; invalidated 1 cached decompile; mirrored to the plate comment
```

Example 4, a note on an imported function. A note is allowed. A rename is not:

```
annotate(target="KERNEL32.DLL!CreateFileW", summary="Opens a file.")
annotate(target="KERNEL32.DLL!CreateFileW", summary="Opens a file.", new_name="OpenIt")
```

```
note #3 saved on KERNEL32.DLL::CreateFileW EXTERNAL:0x00000001
```

```
error external: KERNEL32.DLL::CreateFileW is an imported function with no code.
```

Example 5, how to read the notes again. The call `search` with `kind="note"` lists them, and `function` shows the newest notes above the code:

```
search(query="header", kind="note")
```

```
search 'header': 1 hits
note #1 CMainFrame::OnFoo 0x00401100 [high] Reads the header. (tags: format,parser)
```

```
function(target="OnFoo", view="signature")
```

```
note #1 [high] Reads the header. (tags: format,parser)
0x00401100 void OnFoo(void) [__thiscall, 32 bytes, auto] callers 1
```

Example 6, the error lines:

```
annotate(target="OnFoo", summary="  ")
error bad_args: summary is empty. Say what the function does.

annotate(target="OnFoo", summary="x", confidence="sure")
error bad_args: confidence must be low, medium or high.

annotate(target="OnFoo", summary="<2001 characters>")
error bad_args: summary is 2001 characters, the limit is 2000.

annotate(target="nope_nope", summary="x")
error not_found: no function or import named 'nope_nope'.

annotate(target="main", summary="x", new_name="bad!")
error bad_name: <message from Ghidra>.
```

Other errors: `writes_disabled`, `wrong_role`, `ambiguous`. The last line is a worker error.

Notes: `search` finds notes with `kind=note`. A note that names a function is the way to hand knowledge to the next session. Specifications for the clean side use `spec_write` ([Tools-Specifications](Tools-Specifications)).

### struct_define

Creates or replaces a structure in the Ghidra project.

Set: annotate. Flags: writes.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `name` | string | required | A C identifier (letters, digits, underscore). |
| `fields` | list of objects | required | 1 to 512 entries. Each entry is `{offset, type, name}`. |
| `size` | integer | 0 | Total size in bytes. 0 means the call sends no explicit size. |
| `binary` | string | empty | Binary name or sha256 prefix. |

When a structure of this name exists, the tool replaces it and invalidates the functions whose decompile mentions the name.

Example:

```
struct_define(name="DocHeader", fields=[{"offset": 0, "type": "uint", "name": "magic"}, {"offset": 4, "type": "uint", "name": "version"}, {"offset": 8, "type": "char[8]", "name": "title"}], size=16)
```

```
struct DocHeader created: 16 bytes, 3 fields
```

A second call with the same name returns `struct DocHeader replaced: 16 bytes, 3 fields; invalidated 4 cached decompiles`.

Example of the error lines:

```
struct_define(name="1bad", fields=[{"offset": 0, "type": "uint", "name": "m"}])
error bad_args: '1bad' is not a C identifier (letters, digits, underscore).

struct_define(name="Empty", fields=[])
error bad_args: fields needs 1 to 512 entries of {offset, type, name}.
```



Errors: `writes_disabled`, `wrong_role`, `bad_args` (name is not a C identifier, `fields` empty or longer than 512), `no_binary`, `ambiguous_binary`, `managed`, worker errors such as `bad_type`.

### patch_bytes

Writes bytes into the Ghidra program (never into the file on disk) and records a note for each patch. `restore=<note id>` undoes a patch.

Set: annotate. Flags: writes. Off by default (in `disabled_tools`).

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `address` | string | empty | The address to patch. Required unless `restore` is set. |
| `hex` | string | empty | The bytes as hex digits, 1 to 512 bytes. Spaces, commas and `0x` are allowed, for example `90 90` or `8BFF55`. |
| `why` | string | empty | The reason. It is stored in the note. |
| `force` | boolean | false | Allow a patch that cuts or re-decodes instructions, or a restore after the bytes changed again. |
| `restore` | integer | 0 | The id of a patch note. The tool writes the old bytes back. |
| `binary` | string | empty | Binary name or sha256 prefix. |

Behaviour: the tool saves one note with the tag `patch` for each patch. The note text is `patch <address> <n> bytes: old=<hex> new=<hex>`. The reason follows as `why: <text>`, and a restore adds `(restore of note #<id>)`. It invalidates the functions that contain the address. When instructions are cleared, the tool disassembles the range again and reports the count. A restore checks that the current bytes still equal the patched bytes. If they differ, it needs `force=true`.

Example 1, patch:

```
patch_bytes(address="0x00401230", hex="90 90", why="skip the check")
```

```
patched 2 bytes at 0x00401230 in OpenFile: old 7405, new 9090; note #6; invalidated 1 cached decompile; re-disassembled 2 instructions.
```

The note that this call saves is:

```
search(query="patch", kind="note")
note #6 OpenFile 0x00401200 patch 0x00401230 2 bytes: old=7405 new=9090 why: skip the check (tags: patch)
```

Example 2, restore:

```
patch_bytes(restore=6)
```

```
patched 2 bytes at 0x00401230 in OpenFile: old 9090, new 7405; note #7; invalidated 1 cached decompile; re-disassembled 2 instructions.
```

Example 3, a restore after the bytes changed again. The call fails. With `force=true` the tool writes the old bytes anyway:

```
patch_bytes(restore=6)
error changed: <message from the worker>. the bytes changed since the patch; force=true restores anyway.

patch_bytes(restore=6, force=true)
```

Example 4, a patch that cuts an instruction. The call fails. With `force=true` the tool clears the code and decodes it again:

```
patch_bytes(address="0x00401231", hex="90")
error boundary: the patch 0x00401231-0x00401231 cuts an instruction (code covers 0x00401230-0x00401231). force=true cuts or re-decodes them.

patch_bytes(address="0x00401231", hex="90", force=true)
```

Example 5, the error lines:

```
patch_bytes(address="", hex="90")
error bad_target: address is empty.

patch_bytes(address="0x00401230", hex="zz")
error bad_args: hex must be 1 to 512 bytes of hex digits, e.g. '90 90' or 8BFF55.

patch_bytes(restore=99)
error not_found: note #99 is not a patch note of this binary. List them with search kind=note.

patch_bytes(address="0x7fff0000", hex="90")
error uninitialized: 0x7fff0000 is not in initialised memory. uninitialised memory has no file bytes.
```

With `patch_bytes` in `disabled_tools` the tool is not in the tool list. See [Tools-Overview](Tools-Overview).

Errors: `writes_disabled`, `wrong_role`, `bad_target` (empty address), `bad_args` (invalid hex, more than 512 bytes), `not_found` (a restore id that is not a patch note; list them with `search kind=note`), `managed`. Worker errors tell you when the memory has no file bytes (`uninitialized`), when the patch crosses an instruction (`boundary`, use `force=true`), or when the bytes changed since the patch (`changed`).

Notes: the file on disk is never changed. The patch exists only in the Ghidra project.
