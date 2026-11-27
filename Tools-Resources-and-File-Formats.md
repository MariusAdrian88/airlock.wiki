This page covers two tool sets. The resources set reads the PE resources of a binary (dialogs, menus, string tables, version data). The fileformat set inspects raw files (OLE containers, hexdumps, diffs, record layouts). Neither set needs Ghidra.

For the output rules that all tools share, see [Output-Conventions](Output-Conventions). For the other sets, see [Tools-Overview](Tools-Overview).

## Set facts

| Tool | Set | clean_safe | writes | always_on | Default state |
|---|---|---|---|---|---|
| `pe_resources` | resources | no | no | no | on |
| `dialogs` | resources | no | no | no | on |
| `menus` | resources | no | no | no | on |
| `string_tables` | resources | no | no | no | on |
| `version_info` | resources | no | no | no | on |
| `ole_streams` | fileformat | no | no | no | on |
| `hexdump` | fileformat | no | no | no | on |
| `file_diff` | fileformat | no | no | no | on |
| `record_guess` | fileformat | no | no | no | on |

- Both sets are dirty-role only. A clean session cannot call them, because they return bytes and raw content.
- You can switch a set off with `disabled_sets` or `disabled_tools` in `config.jsonc` (see [Configuration](Configuration)).

## Which tools work without Ghidra

All nine tools work without Ghidra. They do not start the worker and do not need the JVM.

| Tool group | What it reads | What it needs |
|---|---|---|
| resources (`pe_resources`, `dialogs`, `menus`, `string_tables`, `version_info`) | The stored copy of the binary in the project (`artifacts\<sha256>`). The tool parses it with the `pefile` library. | The binary must be registered in the project. It does not need to be analysed. The tools fill the derived tables `res_*` of the index when they are missing or old. |
| fileformat (`ole_streams`, `hexdump`, `file_diff`, `record_guess`) | A file on disk, read directly. OLE files are read with the `olefile` library. | A project must be open. The file must be in an allowed folder (see below). |

Resource rows are a derived cache. The index can rebuild them from the stored binary at any time.

## Resources set

### Common behavior of the resources tools

- `binary` selects the binary. If you leave it empty and the project has more than one binary, the tools use the root executable of the project. If the project has no root executable, they look in every binary and prefix each line with `[binary_name]`.
- `binary="*"` (or `"all"`) covers every binary of the project. Each line has the prefix `[binary_name]`.
- The `id` parameter of `dialogs` and `menus` can have the form `binary!id`. The binary name before `!` selects the binary.
- `lang` is a language id as a number (for example `1033` for 0x0409). The default `-1` selects the language 0 (neutral), then 0x0409, then the lowest language that exists. If the language you ask for does not exist for a template, the tool shows the default language and adds `(no 0x…)`.
- Language ids are printed as `0x` plus four hex digits.
- `cursor` and `budget` work as in the other tools: the output is cut at the token budget and ends with `… N more lines. cursor=<id>`. An unknown or old cursor gives `error bad_cursor: cursor 'c_dead' is unknown or expired.`
- The examples below use a small test binary `app.exe` (and `lib.dll` with the same content) with invented content.

### pe_resources

List the resources of a PE file (type, id, language, size) and the managed resources of a .NET assembly.

Set: resources. Flags: none.

| Name | Type | Default | Meaning |
|---|---|---|---|
| `type` | string | `""` | A filter. Give a resource type by name (`DIALOG`, with or without the `RT_` prefix) or by number. For a .NET assembly you can also give `managed` (all managed resources and the entries of every `.resources` container), `resources` (the `.resources` containers) or `baml` (only BAML entries). Empty means all. |
| `binary` | string | `""` | The binary to read. |
| `cursor` | string | `""` | Cursor of a cut result. |
| `budget` | int | `0` | Token budget for this response. |

Output: for each binary, one summary line with the count of resources per type, then one line per resource, sorted by type, id and language. A .NET assembly adds lines that start with `managed`, and indented entry lines for the contents of `.resources` containers.

Example 1: list all resources. The lines are sorted by type number (MENU is 4, DIALOG is 5, STRING is 6), then by id, then by language. A resource with a name instead of a number sorts after the numbers.

```
pe_resources(binary="app.exe")
```

```
app.exe: 9 resources (DIALOG 3, MENU 2, STRING 2, VERSION 1, RCDATA 1)
MENU 128 lang=0x0409 size=134
MENU 130 lang=0x0409 size=160
DIALOG 129 lang=0x0407 size=128
DIALOG 129 lang=0x0409 size=252
DIALOG IDD_EX lang=0x0409 size=300
STRING 7 lang=0x0409 size=62
STRING 8 lang=0x0409 size=58
RCDATA 5 lang=0x0000 size=3
VERSION 1 lang=0x0409 size=244
```

Example 2: filter by type name. The prefix `RT_` is optional and the case does not matter.

```
pe_resources(type="DIALOG", binary="app.exe")
```

```
app.exe: 3 resources (DIALOG 3)
DIALOG 129 lang=0x0407 size=128
DIALOG 129 lang=0x0409 size=252
DIALOG IDD_EX lang=0x0409 size=300
```

Example 3: filter by type number. `4` is the same as `RT_MENU`.

```
pe_resources(type="4", binary="app.exe")
```

```
app.exe: 2 resources (MENU 2)
MENU 128 lang=0x0409 size=134
MENU 130 lang=0x0409 size=160
```

Example 4: a type that the binary does not have.

```
pe_resources(type="ICON", binary="app.exe")
```

```
app.exe: 0 resources (none)
```

Example 5: all binaries of the project. Each line has the prefix `[binary_name]`.

```
pe_resources(type="VERSION", binary="*")
```

```
[app.exe] app.exe: 1 resources (VERSION 1)
[app.exe] VERSION 1 lang=0x0409 size=244
[lib.dll] lib.dll: 1 resources (VERSION 1)
[lib.dll] VERSION 1 lang=0x0409 size=244
```

Example 6: the managed resources of a .NET assembly. `managed` lists every managed resource and the entries of every `.resources` container. The entry lines are indented. The sizes in this example are placeholders; the line format is verified by the tests.

```
pe_resources(type="managed", binary="lib.dll")
```

```
managed Demo.UI.MainForm.resources 1204 B embedded public 2 entries
  Demo.UI.MainForm.resources/greeting 8 B "Hello"
  Demo.UI.MainForm.resources/btnOk.ToolTip 14 B "Press <ok>"
```

- `type="resources"` lists only the `.resources` containers and their entries.
- `type="baml"` lists only the BAML entries of `*.g.resources` containers.
- With no `type`, a .NET assembly shows the native PE resources, then the `managed` lines of the containers.
- For a binary that is not a .NET assembly, `managed` gives the normal PE resource list.

Example 7: a file that is not a PE file.

```
pe_resources(binary="plain.bin")
```

```
not a PE file or no resources
```

Notes:

- If a .NET assembly has no managed resources and you ask for `managed`, `resources` or `baml`, the line is `<name>: no managed resources`.

Errors: `no_binary`, `not_found`, `resources_failed`, `bad_cursor`, and project errors such as `unbound`. See [Troubleshooting](Troubleshooting).

```
pe_resources(binary="missing.exe")
```

```
error not_found: no binary 'missing.exe' in project 'proj' (have: app.exe, lib.dll).
```

`not_found` also covers a binary whose stored file is gone:

```
pe_resources(binary="app.exe")
```

```
error not_found: the stored file of 'app.exe' is missing.
```

`no_binary` is the answer for a project without binaries: `error no_binary: project 'proj' has no binaries.` `resources_failed` has the form `error resources_failed: cannot read resources of app.exe (<ExceptionName>: <message>).` It appears when the parser fails on a damaged file.

```
pe_resources(cursor="c_dead")
```

```
error bad_cursor: cursor 'c_dead' is unknown or expired.
```

A call in a session with no open project gives `error unbound: no project is open.` and the list of projects.

### dialogs

List dialog templates, or show one dialog with its controls (id, class, caption, style).

Set: resources. Flags: none.

| Name | Type | Default | Meaning |
|---|---|---|---|
| `id` | string | `""` | The dialog id (a number or a name). It can be `binary!id`. Empty lists all dialogs. |
| `binary` | string | `""` | The binary to read. |
| `lang` | int | `-1` | The language id. `-1` selects the default language. |
| `cursor` | string | `""` | Cursor of a cut result. |
| `budget` | int | `0` | Token budget for this response. |

Output without `id`: one line per dialog: id, caption, control count, the box `x,y,cx,cy`, the language, other languages in parentheses, and (when the index knows them) the classes that use the dialog. Output with `id`: a header line with the dialog and its box, then one line per control. A control line has `id=`, the class, the caption and the style. When the index links the control to a handler, the line ends with that link.

Example 1: list the dialogs. A dialog that has a second language shows `(also 0x0407)`. An id can be a name (`IDD_EX`).

```
dialogs(binary="app.exe")
```

```
129 | "About" | 6 controls | 0,0,200,80 | lang 0x0409 (also 0x0407)
IDD_EX | "Extended" | 6 controls | 0,0,200,80 | lang 0x0409
```

When the index links the dialog to a class, the line ends with `| class <names>` (at most three names).

Example 2: show one dialog. A decimal id, a hex id (`0x81`) and a name (case does not matter) select a dialog in the same way as in the list.

```
dialogs(id="129", binary="app.exe")
```

```
dialog 129 "About" 0,0,200,80 lang 0x0409 (also 0x0407)
  id=1 Button "Go" BS_DEFPUSHBUTTON,tabstop
  id=2 Button "Stop" BS_PUSHBUTTON,tabstop
  id=-1 Static "#32512" SS_ICON
  id=1001 Edit ES_MULTILINE,tabstop
  id=1002 ComboBox CBS_DROPDOWNLIST
  id=1003 MyCtl "x" hidden,disabled
```

Example 3: show a dialog in a second language. `lang=1031` is 0x0407.

```
dialogs(id="129", lang=1031, binary="app.exe")
```

```
dialog 129 "Info" 0,0,200,80 lang 0x0407 (also 0x0409)
  id=1 Button "Go" BS_DEFPUSHBUTTON,tabstop
  id=2 Button "Stop" BS_PUSHBUTTON,tabstop
```

Example 4: a language that the dialog does not have. The tool shows the default language and adds `(no 0x…)`.

```
dialogs(id="129", lang=2457, binary="app.exe")
```

```
dialog 129 "About" 0,0,200,80 lang 0x0409 (no 0x0999) (also 0x0407)
  id=1 Button "Go" BS_DEFPUSHBUTTON,tabstop
  ...
```

Example 5: a dialog in another binary, with the form `binary!id`.

```
dialogs(id="lib.dll!129")
```

```
dialog 129 "About" 0,0,200,80 lang 0x0409 (also 0x0407)
  id=1 Button "Go" BS_DEFPUSHBUTTON,tabstop
  ...
```

Example 6: every binary of the project. Each line has the prefix `[binary_name]`.

```
dialogs(binary="*")
```

```
[app.exe] 129 | "About" | 6 controls | 0,0,200,80 | lang 0x0409 (also 0x0407)
[app.exe] IDD_EX | "Extended" | 6 controls | 0,0,200,80 | lang 0x0409
[lib.dll] 129 | "About" | 6 controls | 0,0,200,80 | lang 0x0409 (also 0x0407)
[lib.dll] IDD_EX | "Extended" | 6 controls | 0,0,200,80 | lang 0x0409
```

Example 7: a binary without dialogs.

```
dialogs(binary="plain.bin")
```

```
no dialog templates
```

Errors: `not_found` (no dialog with that id; the message lists up to 12 ids that exist), `no_binary`, `bad_args` (`id` names one binary and `binary` another), `bad_cursor`. See [Troubleshooting](Troubleshooting).

```
dialogs(id="999", binary="app.exe")
```

```
error not_found: no dialog '999' in app.exe (have: 129, IDD_EX).
```

```
dialogs(id="lib.dll!129", binary="app.exe")
```

```
error bad_args: id names binary 'lib.dll' but binary='app.exe'.
```

When the search covers more than one binary and no binary has the id, the line is `error not_found: no dialog '999' in any binary.`

### menus

List menu templates, or show one menu as a tree of items (id, caption, popup path).

Set: resources. Flags: none.

| Name | Type | Default | Meaning |
|---|---|---|---|
| `id` | string | `""` | The menu id. It can be `binary!id`. Empty lists all menus. |
| `binary` | string | `""` | The binary to read. |
| `lang` | int | `-1` | The language id. `-1` selects the default language. |
| `cursor` | string | `""` | Cursor of a cut result. |
| `budget` | int | `0` | Token budget for this response. |

Output without `id`: one line per menu: id, count of items and popups, the top-level captions (first 8), and the language. Output with `id`: a header line, then one line per entry. A popup line ends with `>`. An item line has `id=`, the popup path (`File > Open`) and, when known, a link to a handler. Each depth level is indented by two spaces.

Example 1: list the menus.

```
menus(binary="app.exe")
```

```
128 | 4 items, 3 popups | File / Help | lang 0x0409
130 | 3 items, 2 popups | Tools / Extra | lang 0x0409
```

Example 2: show one menu. A popup line ends with `>`. Nested popups are indented.

```
menus(id="128", binary="app.exe")
```

```
menu 128 lang 0x0409
File >
  id=100 File > Open...
  Recent >
    id=110 File > Recent > One
  id=101 File > Exit
Help >
  id=200 Help > About
```

Example 3: a menu in another binary, with `binary!id`. The `lang` parameter and the `(no 0x…)` note work as for `dialogs`.

```
menus(id="lib.dll!130")
```

```
menu 130 lang 0x0409
Tools >
  id=300 Tools > Run
  id=301 Tools > Stop
Extra >
  id=302 Extra > Deep
```

Example 4: a binary without menus.

```
menus(binary="plain.bin")
```

```
no menu templates
```

Errors: `not_found` (the message lists up to 12 ids that exist), `no_binary`, `bad_args` (as for `dialogs`), `bad_cursor`. See [Troubleshooting](Troubleshooting).

```
menus(id="999", binary="app.exe")
```

```
error not_found: no menu '999' in app.exe (have: 128, 130).
```

### string_tables

Find string-table entries by id or by substring.

Set: resources. Flags: none.

| Name | Type | Default | Meaning |
|---|---|---|---|
| `query` | string | `""` | A string id (decimal or `0x` hex) or a substring of the text (not case sensitive). Empty lists all entries. |
| `limit` | int | `50` | The maximum number of entries on a page. The value is limited to 1 to 1000. |
| `binary` | string | `""` | The binary to read. |
| `lang` | int | `-1` | The language id. `-1` selects the default language. |
| `cursor` | string | `""` | Cursor of a cut result. |
| `budget` | int | `0` | Token budget for this response. |

Output: a first line `string table entries: <N>`, then one line per entry in the form `id | text`. Long text is shortened.

Example 1: list all entries.

```
string_tables(binary="app.exe")
```

```
string table entries: 3
96 | "alpha"
99 | "bravo text"
127 | "last of block"
```

Example 2: search by substring (not case sensitive).

```
string_tables(query="bravo", binary="app.exe")
```

```
string table entries: 1
99 | "bravo text"
```

Example 3: search by id. A decimal id and a hex id give the same result.

```
string_tables(query="0x63", binary="app.exe")
```

```
string table entries: 1
99 | "bravo text"
```

Example 4: limit the page size. `limit` is the number of entries on a page. The rest is under the cursor.

```
string_tables(limit=2, binary="app.exe")
```

```
string table entries: 3
96 | "alpha"
99 | "bravo text"
… 1 more lines. cursor=c_d338
```

```
string_tables(cursor="c_d338")
```

```
127 | "last of block"
```

Example 5: all binaries.

```
string_tables(query="bravo", binary="*")
```

```
string table entries: 2
[app.exe] 99 | "bravo text"
[lib.dll] 99 | "bravo text"
```

Example 6: a language. Only entries that exist in that language are shown. The default (`-1`) selects language 0, then 0x0409, then the lowest language that exists.

```
string_tables(query="alpha", lang=1031, binary="app.exe")
```

```
no string-table entries match 'alpha'
```

Example 7: no match, and a binary without string tables.

```
string_tables(query="zzz", binary="app.exe")
```

```
no string-table entries match 'zzz'
```

```
string_tables(binary="plain.bin")
```

```
no string tables
```

Errors: `no_binary`, `not_found` (unknown binary, or the stored file is missing), `resources_failed`, `bad_cursor`. See [Troubleshooting](Troubleshooting). The lines have the same form as in `pe_resources`.

### version_info

Show the version resource: file and product version, company, product name, description.

Set: resources. Flags: none.

| Name | Type | Default | Meaning |
|---|---|---|---|
| `binary` | string | `""` | The binary to read. |

This tool has no `cursor` or `budget` parameter. Its output is short.

Output: a line with the binary name and a colon, then indented `key: value` lines. The fixed file and product versions come first. The string entries follow (for example `CompanyName`, `FileDescription`).

Example 1: the test binary. The `language` line shows the language and code page of the string block.

```
version_info(binary="app.exe")
```

```
app.exe:
  FileVersion (fixed): 2.1.3.4
  ProductVersion (fixed): 2.1.3.4
  language: 040904B0
  CompanyName: Acme
  ProductName: Widget
```

Example 2: a Windows system file (the same parser, real strings).

```
version_info(binary="notepad.exe")
```

```
notepad.exe:
  FileVersion (fixed): 10.0.26100.9818
  ProductVersion (fixed): 10.0.26100.9818
  language: 040904B0
  CompanyName: Microsoft Corporation
  FileDescription: Notepad
  FileVersion: 10.0.26100.9818 (WinBuild.160101.0800)
  InternalName: Notepad
  LegalCopyright: © Microsoft Corporation. All rights reserved.
  OriginalFilename: NOTEPAD.EXE
  ProductName: Microsoft® Windows® Operating System
  ProductVersion: 10.0.26100.9818
```

Example 3: all binaries. Each line has the prefix `[binary_name]`.

```
version_info(binary="*")
```

```
[app.exe] app.exe:
[app.exe]   FileVersion (fixed): 2.1.3.4
...
[lib.dll] lib.dll:
[lib.dll]   FileVersion (fixed): 2.1.3.4
...
```

Example 4: a file without a version resource.

```
version_info(binary="plain.bin")
```

```
plain.bin: no version resource
```

Errors: `no_binary`, `not_found`, `resources_failed`. See [Troubleshooting](Troubleshooting).

```
version_info(binary="missing.exe")
```

```
error not_found: no binary 'missing.exe' in project 'proj' (have: app.exe, lib.dll).
```

## Fileformat set

### Where the fileformat tools read files

The fileformat tools resolve a `path` against two roots. This keeps them from reading arbitrary files.

1. The folder of the program source (from the project manifest).
2. The `dirty\work` folder of the project.

Rules:

- A relative path is tried under each root in order.
- An absolute path must lie inside one of the two roots. Otherwise the tool returns `error outside_project`.
- A path that does not exist, but whose file name is that of exactly one analysed binary, gives the stored copy of that binary. The output then has a line `path not found; used the analysed copy of <name>`.
- If the file is not found, `error not_found` lists up to six files with the same name that exist under the roots.
- One hexdump or stream dump shows at most 16 KiB (16384 bytes) per call.

Typical use: place data files in `dirty\work`, then call the tools with a relative path.

Example: a path that does not exist, with the file name of an analysed binary. The tool uses the stored copy and says so in the first line.

```
hexdump(path="old/app.exe", length=16)
```

```
path not found; used the analysed copy of app.exe
app.exe 32 bytes, showing 0x0-0x10
0x00000000  4d 5a 00 01 02 03 04 05 06 07 08 09 0a 0b 0c 0d  |MZ..............|
… more bytes. offset=0x10
```

Example: errors for a path. In the first call, the file is outside both roots. In the second call, the file does not exist.

```
hexdump(path="C:\\data\\other.bin")
```

```
error outside_project: 'C:\data\other.bin' is outside the allowed folders: <program folder>, <project folder>\dirty\work.
```

```
hexdump(path="missing.bin")
```

```
error not_found: no file 'missing.bin' under the program folder or dirty\work.
```

When files with the same name exist under the roots, the line ends with `. Files with that name: <relative path>, ....` An empty path gives `error bad_args: path is empty.` A session without an open project gives `error unbound: no project is open.` and the list of projects. A clean session gives `error wrong_role: hexdump is not available in a clean-room session (clean tools: spec_read, spec_list, spec_export).`

### ole_streams

List the streams of an OLE compound file with their sizes, or hexdump one stream.

Set: fileformat. Flags: none.

| Name | Type | Default | Meaning |
|---|---|---|---|
| `path` | string | `""` | The OLE file. |
| `stream` | string | `""` | The name of a stream to hexdump, for example `Storage/Stream`. Empty lists all streams. |
| `cursor` | string | `""` | Cursor of a cut result. |
| `budget` | int | `0` | Token budget for this response. |

Output without `stream`: a summary line, then one line per storage (`name/ (storage)`) and per stream (`name size`), sorted by name. Output with `stream`: the hexdump of the first 16 KiB of the stream (see `hexdump` for the format).

Example 1: list the streams. Names start with `Root/`. A storage ends with `/ (storage)`.

```
ole_streams(path="a.doc")
```

```
ole a.doc 3 streams, 1 storages, 12288 stream bytes, file 14336 bytes
Root/Data/ (storage)
Root/Data/Records 4096
Root/Header 4096
Root/Index 4096
```

Example 2: dump one stream. The name can have or not have the `Root/` prefix. A budget cut ends with a cursor.

```
ole_streams(path="a.doc", stream="Header", budget=120)
```

```
a.doc:Header 4096 bytes, showing 0x0-0x1000
0x00000000  44 4f 43 31 02 00 00 00 00 00 00 00 00 00 00 00  |DOC1............|
0x00000010  00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  |................|
0x00000020  00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  |................|
0x00000030  00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  |................|
… 252 more lines. cursor=c_6462
```

Example 3: read the next page, and dump a stream in a storage.

```
ole_streams(cursor="c_6462")
```

```
ole_streams(path="a.doc", stream="Root/Data/Records", budget=40)
```

```
a.doc:Root/Data/Records 4096 bytes, showing 0x0-0x1000
0x00000000  52 52 52 52 52 52 52 52 52 52 52 52 52 52 52 52  |RRRRRRRRRRRRRRRR|
...
… 253 more lines. cursor=c_d37d
```

The stream name `\x05SummaryInformation` stands for a name that starts with the control character 0x05. Write it with the characters `\x05`.

Errors: `not_ole` (the file is not an OLE compound file), `not_found` (no such stream; the message lists up to 12 streams that exist), `too_big` (the stream is larger than 256 MiB), `outside_project`, `bad_args`, `bad_cursor`. See [Troubleshooting](Troubleshooting). To read more than 16 KiB of a stream, use `hexdump` with `stream` and `offset`.

```
ole_streams(path="d.bin")
```

```
error not_ole: d.bin is not an OLE compound file (NotOleFileError).
```

```
ole_streams(path="a.doc", stream="nope")
```

```
error not_found: no stream 'nope' in a.doc (have: Root/Data/Records, Root/Header, Root/Index).
```

```
ole_streams(path="")
```

```
error bad_args: path is empty.
```

`too_big` has the form `error too_big: stream Root/Big is over 256 MiB.`

```
ole_streams(cursor="c_dead")
```

```
error bad_cursor: cursor 'c_dead' is unknown or expired.
```

### hexdump

Hexdump bytes of a file, of an OLE stream or of a program address, 16 bytes per line with ASCII.

Set: fileformat. Flags: none.

| Name | Type | Default | Meaning |
|---|---|---|---|
| `path` | string | `""` | The file. |
| `offset` | int | `0` | The first byte to show. With `address`, the number of bytes added to the address. |
| `length` | int | `256` | The number of bytes. The value is limited to 1 to 16384. |
| `stream` | string | `""` | The name of an OLE stream. If set, the tool dumps this stream of the OLE file in `path`. |
| `cursor` | string | `""` | Cursor of a cut result. |
| `budget` | int | `0` | Token budget for this response. |
| `address` | string | `""` | A virtual address of an analysed PE image (`0x403000`), or a function or label name. If set, the tool reads the bytes at this address and ignores `path`. |
| `binary` | string | `""` | The binary for `address`. Empty means the binary that the address selects, as in other tools. |

Output: a header line with the file name, the total size and the shown range. Then one line per 16 bytes: the offset, the hex bytes, and the ASCII text between `|` characters (a dot for a byte that is not printable). If more bytes remain, the last line is `… more bytes. offset=0x<next>`; use that value as `offset` in the next call.

Example 1: the first 32 bytes of a file. The last line gives the offset for the next call.

```
hexdump(path="d.bin", length=32)
```

```
d.bin 77 bytes, showing 0x0-0x20
0x00000000  00 01 02 03 04 05 06 07 08 09 0a 0b 0c 0d 0e 0f  |................|
0x00000010  10 11 12 13 14 15 16 17 18 19 1a 1b 1c 1d 1e 1f  |................|
… more bytes. offset=0x20
```

Example 2: continue from an offset. The offset is a decimal number in the call (`offset=32` is 0x20).

```
hexdump(path="d.bin", offset=32, length=16)
```

```
d.bin 77 bytes, showing 0x20-0x30
0x00000020  20 21 22 23 24 25 26 27 28 29 2a 2b 2c 2d 2e 2f  | !"#$%&'()*+,-./|
… more bytes. offset=0x30
```

Example 3: the end of the file. The last line has fewer than 16 bytes. A range that reaches the end has no `more bytes` line.

```
hexdump(path="d.bin", offset=60, length=20)
```

```
d.bin 77 bytes, showing 0x3c-0x4d
0x0000003c  3c 3d 3e 3f 48 65 6c 6c 6f 2c 20 77 6f 72 6c 64  |<=>?Hello, world|
0x0000004c  21                                               |!|
```

Example 4: dump a stream of an OLE file.

```
hexdump(path="a.doc", stream="Index", offset=0, length=32)
```

```
a.doc:Index 4096 bytes, showing 0x0-0x20
0x00000000  49 49 49 49 49 49 49 49 49 49 49 49 49 49 49 49  |IIIIIIIIIIIIIIII|
0x00000010  49 49 49 49 49 49 49 49 49 49 49 49 49 49 49 49  |IIIIIIIIIIIIIIII|
… more bytes. offset=0x20
```

Example 5: a length above the limit. The tool shows 16384 bytes and tells you the limit.

```
hexdump(path="big.bin", length=99999, budget=40000)
```

```
big.bin 20000 bytes, showing 0x0-0x4000
...
… more bytes. offset=0x4000 (max 16384 per call)
```

Example 6: a cut by `budget`. The cut ends with a cursor. Pass only the cursor to read the rest of the same range.

```
hexdump(path="big.bin", length=99999, budget=100)
```

```
big.bin 20000 bytes, showing 0x0-0x4000
0x00000000  00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  |................|
...
… 1022 more lines. cursor=c_1c73
```

Example 7: bytes at a program address. This is the way to read a data table, a record or a global that lies in the code section (a read tool names it when it refuses to make a function of it). The output has a header line with the binary, the address range, the section and its kind (`code` or `data`) and the number of initialised bytes. The address column has the width of a pointer of the program. The section can be longer than its file data: the rest reads as zeros. A range that starts there has the note `; this range is the zero-filled tail of the section` on the header line. If the section goes on after the range, the last line is `… more bytes. address=0x<next>`.

```
hexdump(address="0x403000", length=32)
```

```
app.exe 0x00403000-0x00403020, section at 0x00403000 data, 20 initialised bytes
0x00403000  48 65 6c 6c 6f 00 00 00 00 11 40 00 07 00 00 00  |Hello.....@.....|
0x00403010  ff ff ff ff 00 00 00 00 00 00 00 00 00 00 00 00  |................|
… more bytes. address=0x00403020
```

A function or label name gives the bytes from its entry. An explicit address inside a function stays that address. The limit of 16384 bytes per call applies, and the tail line then ends with `(max 16384 per call)`.

Errors of the address mode:

```
hexdump(address="0x500000")
```

```
error not_found: 0x00500000 is outside the sections of app.exe.
```

A binary that is not a PE image gives `error bad_args: <name> is not a PE image; address mode reads PE images only.` A name that is no address, function or label gives `error bad_target: '<text>' is not an address, function or label.`

Errors: `bad_args` (the offset is past the end of the data, or the path is empty), `not_ole` and `too_big` (with `stream`), `not_found`, `outside_project`, `bad_cursor`. See [Troubleshooting](Troubleshooting).

```
hexdump(path="d.bin", offset=999)
```

```
error bad_args: offset 0x3e7 is past the end (77 bytes).
```

```
hexdump(path="d.bin", stream="Index")
```

```
error not_ole: d.bin is not an OLE compound file.
```

```
hexdump(cursor="c_dead")
```

```
error bad_cursor: cursor 'c_dead' is unknown or expired.
```

### file_diff

Diff two files and show the changed byte ranges with context. For two OLE files the tool compares per stream.

Set: fileformat. Flags: none.

| Name | Type | Default | Meaning |
|---|---|---|---|
| `path_a` | string | `""` | The first file. |
| `path_b` | string | `""` | The second file. |
| `stream` | string | `""` | The name of one OLE stream to compare. It works only if both files are OLE files. Otherwise the tool ignores it and says so. |
| `cursor` | string | `""` | Cursor of a cut result. |
| `budget` | int | `0` | Token budget for this response. |
| `offset` | int | `0` | The byte offset where the comparison starts. |

Output for two plain files: a header with both names and sizes and a summary (range count and changed bytes), then one line per changed range with the start and end offset, the length, and the bytes of both files with context. A range that exists in only one file is marked `only in a` or `only in b`. At most 16 bytes of a range are shown per side. The tool keeps up to 50000 ranges and counts the rest; use the `offset` from the last line to go on.

Output for two OLE files without `stream`: a header with the count of changed, added and removed streams, then lines `added <stream>`, `removed <stream>`, and `changed <stream>` with the range lines indented below.

Example 1: two plain files. In a range line, the bytes between `[` and `]` differ. A range that exists in only one file is marked `only in a` or `only in b`.

```
file_diff(path_a="v1.dat", path_b="v2.dat")
```

```
diff v1.dat 2048B vs v2.dat 2052B: 2 ranges, 6 bytes differ
0x00000010-0x00000011 2B  a: 00 00 00 00 [00 00] 00 00 00 00  b: 00 00 00 00 [02 03] 00 00 00 00
0x00000800-0x00000803 4B only in b: 41 42 43 44
```

Example 2: two plain files that are the same.

```
file_diff(path_a="v1.dat", path_b="v1.dat")
```

```
diff v1.dat 2048B vs v1.dat 2048B: identical.
```

Example 3: start the comparison at an offset. The tool skips the differences before the offset. Use it to continue after a range cap.

```
file_diff(path_a="v1.dat", path_b="v2.dat", offset=32)
```

```
diff v1.dat 2048B vs v2.dat 2052B: 1 ranges, 4 bytes differ
0x00000800-0x00000803 4B only in b: 41 42 43 44
```

Example 4: `stream` with files that are not two OLE files. The tool ignores `stream` and says so.

```
file_diff(path_a="v1.dat", path_b="v2.dat", stream="Header")
```

```
(stream ignored: not two OLE files) diff v1.dat 2048B vs v2.dat 2052B: 2 ranges, 6 bytes differ
0x00000010-0x00000011 2B  a: 00 00 00 00 [00 00] 00 00 00 00  b: 00 00 00 00 [02 03] 00 00 00 00
0x00000800-0x00000803 4B only in b: 41 42 43 44
```

Example 5: two OLE files, all streams. The tool lists added, removed and changed streams.

```
file_diff(path_a="a.doc", path_b="b.doc")
```

```
ole diff a.doc vs b.doc: 1 changed, 1 added, 1 removed of 4 streams
added Root/New 4096B
removed Root/Index 4096B
changed Root/Header 4096B -> 4096B: 1 ranges, 2 bytes differ
  0x00000008-0x00000009 2B  a: 48 48 48 48 [48 48] 48 48 48 48  b: 48 48 48 48 [05 00] 48 48 48 48
```

Example 6: two OLE files that are the same.

```
file_diff(path_a="a.doc", path_b="a.doc")
```

```
ole diff a.doc vs a.doc: 0 changed, 0 added, 0 removed of 3 streams. All streams identical.
```

Example 7: one stream of two OLE files.

```
file_diff(path_a="a.doc", path_b="b.doc", stream="Header")
```

```
diff stream Header: 4096B vs 4096B: 1 ranges, 2 bytes differ
0x00000008-0x00000009 2B  a: 48 48 48 48 [48 48] 48 48 48 48  b: 48 48 48 48 [05 00] 48 48 48 48
```

```
file_diff(path_a="a.doc", path_b="b.doc", stream="Data/Records")
```

```
diff stream Data/Records: 4096B vs 4096B: identical.
```

Example 8: many ranges and a budget. The cut ends with a cursor. The cursor holds the arguments of the first call.

```
file_diff(path_a="m1.dat", path_b="m2.dat", budget=120)
```

```
diff m1.dat 4000B vs m2.dat 4000B: 10 ranges, 10 bytes differ
0x00000000-0x00000000 1B  a: [00] 00 00 00 00  b: [01] 00 00 00 00
0x00000064-0x00000064 1B  a: 00 00 00 00 [00] 00 00 00 00  b: 00 00 00 00 [01] 00 00 00 00
0x000000c8-0x000000c8 1B  a: 00 00 00 00 [00] 00 00 00 00  b: 00 00 00 00 [01] 00 00 00 00
… 7 more lines. cursor=c_507a
```

```
file_diff(cursor="c_507a")
```

If you pass other values together with the cursor, the tool uses the arguments of the cursor and the first line is a note, for example `(cursor kept its arguments: offset=0x0)`.

Example 9: the range cap. The tool keeps at most 50000 ranges (3 in this example, to show the line). The last line gives the `offset` for the next call.

```
file_diff(path_a="m1.dat", path_b="m2.dat")
```

```
diff m1.dat 4000B vs m2.dat 4000B: 10 ranges, 10 bytes differ
0x00000000-0x00000000 1B  a: [00] 00 00 00 00  b: [01] 00 00 00 00
0x00000064-0x00000064 1B  a: 00 00 00 00 [00] 00 00 00 00  b: 00 00 00 00 [01] 00 00 00 00
0x000000c8-0x000000c8 1B  a: 00 00 00 00 [00] 00 00 00 00  b: 00 00 00 00 [01] 00 00 00 00
… 7 more ranges after 0x000000c9 not listed. offset=0xc9
```

A range line shows at most 16 bytes per side. A longer range ends with `…+N` (the count of bytes that are not shown).

Errors: `not_found` (a file, or the stream in the first file), `outside_project`, `not_ole` (only with `stream`), `bad_args` (an empty path), `bad_cursor`. See [Troubleshooting](Troubleshooting).

```
file_diff(path_a="a.doc", path_b="b.doc", stream="nope")
```

```
error not_found: no stream 'nope' in a.doc (have: Root/Data/Records, Root/Header, Root/Index).
```

```
file_diff(path_a="a.doc", path_b="missing.dat")
```

```
error not_found: no file 'missing.dat' under the program folder or dirty\work.
```

```
file_diff(cursor="c_dead")
```

```
error bad_cursor: cursor 'c_dead' is unknown or expired.
```

The same file name rules as for `hexdump` apply to both paths (`outside_project`, `bad_args: path is empty.`).

### record_guess

Guess the record layout of a data file: fixed strides, length prefixes, strings and columns.

Set: fileformat. Flags: none.

| Name | Type | Default | Meaning |
|---|---|---|---|
| `path` | string | `""` | The file. |
| `stream` | string | `""` | The name of an OLE stream. If set, the tool analyses that stream. |
| `offset` | int | `0` | The first byte of the region to analyse. |
| `cursor` | string | `""` | Cursor of a cut result. |
| `budget` | int | `0` | Token budget for this response. |

Output: a header line with the region and size (`window cut` if the data is larger than the analysis window), then up to four guesses, best score first, then strings found, then one line with the entropy in bits per byte. A guess describes a stride (a repeating record size), a length-prefixed chain, text columns, an offset table, or a known container such as a CSV table, a registry policy file, an OpenPGP packet chain or a Java class file. The tool also reports sample streams (audio-like data) as having no records.

Example 1: a fixed stride. The file has 200 records of 20 bytes. The field lines show the type, the range of values and a note such as `+1 per record`.

```
record_guess(path="f.dat")
```

```
record_guess region 0x0-0xfa0 (4000 bytes)
fixed stride 20: 200 records, 0 bytes left over; 73% of bytes repeat at +20 (typical 8%)
  +0x00 u32 0..199 (200 distinct, +1 per record)
  +0x04 u16 7..994 (179 distinct)
  +0x06..0x07 const fb ff
  +0x08 f32 0.5..299 (200 distinct)
  +0x0c text 7 chars e.g. "AB00000"
  +0x13 zero
strings: 200 ascii runs, 0 utf-16le runs
  strings recur at spacing 20 (191 of 199 gaps)
  0x32 ascii 9 chars "`@AB00002"
  0x96 ascii 9 chars "0AAB00007"
  ...
entropy 4.52 bits/byte
```

Example 2: start the analysis at an offset. The region line shows the changed start.

```
record_guess(path="f.dat", offset=40)
```

```
record_guess region 0x28-0xfa0 (3960 bytes)
fixed stride 20: 198 records, 0 bytes left over; 73% of bytes repeat at +20 (typical 8%)
  +0x00 u32 2..199 (198 distinct, +1 per record)
...
```

Example 3: a length-prefixed chain (a `u16` length, then the data). A chain that ends exactly at the end of the data is a strong sign.

```
record_guess(path="l.dat")
```

```
record_guess region 0x0-0x2d09 (11529 bytes)
length-prefixed u16le at +0, step = 2 + len: 150 records from 0x0, avg 77 bytes, chain ends exactly at 0x2d09
entropy 7.97 bits/byte (looks compressed or encrypted)
```

Example 4: chunk containers with a tag. The tool finds the tag column and counts the tags. This example is a PNG file (big-endian lengths); a RIFF file gives `u32le at +4, step = 8 + len, padded to 2`.

```
record_guess(path="p.png")
```

```
record_guess region 0x0-0xbd2 (3026 bytes)
length-prefixed u32be at +0, step = 12 + len: 8 records from 0x8, avg 377 bytes, chain ends exactly at 0xbd2; tag at +4 (4B): IDATx6, IHDR, IEND
entropy 7.93 bits/byte (looks compressed or encrypted)
```

```
record_guess(path="r.wav")
```

```
record_guess region 0x0-0x472 (1138 bytes)
length-prefixed u32le at +4, step = 8 + len, padded to 2: 5 records from 0xc, avg 225 bytes, chain ends exactly at 0x472; tag at +0 (4B): fmt , LIST, data, cue , junk
entropy 7.79 bits/byte (looks compressed or encrypted)
```

Example 5: an offset table. Each entry has an offset and a length of data in the same file.

```
record_guess(path="a.ico")
```

```
record_guess region 0x0-0x43a (1082 bytes)
offset/length table: 4 entries x 16 bytes from 0x6; offset u32le at +12, length u32le at +8; ascending non-overlapping ranges, lowest points right after the table, 3 of 3 contiguous
  +0x00..0x07 const 10 10 00 00 …
  +0x08 u32 183..344 (4 distinct)
  +0x0c u32 70..738 (4 distinct, ascending)
entropy 7.72 bits/byte (looks compressed or encrypted)
```

Example 6: delimited text (CSV). The tool gives the separator, the line ends, the header row and the type of each column.

```
record_guess(path="t.csv")
```

```
record_guess region 0x0-0x628 (1576 bytes)
delimited text (ascii/utf-8): 60 rows x 4 fields, separator comma, CRLF line ends, from 0x0 to 0x628; 59 of 59 rows have 4 fields
  header row: id,name,score,when
  field 1 id: int 0..59
  field 2 name: text 5..6 chars, 13 distinct
  field 3 score: number 0..88.5
  field 4 when: date 2024-01-01..2024-01-28
strings: 61 ascii runs, 0 utf-16le runs
...
entropy 4.01 bits/byte
```

Example 7: a registry policy file (`.pol`).

```
record_guess(path="r.pol")
```

```
record_guess region 0x0-0x468 (1128 bytes)
bracketed records [key;value;type;size;data] (utf-16le): 12 records from 0x8, chain ends at 0x468; types szx6, dwordx6
  3 distinct keys, first "Software\Policies\Vendor0"
entropy 3.09 bits/byte
```

Example 8: an OpenPGP packet chain.

```
record_guess(path="k.gpg")
```

```
record_guess region 0x0-0x1c7 (455 bytes)
openpgp packets: 3 records from 0x0, chain ends exactly at 0x1c7
  tags: sig, pubkey, uid
  headers (length width): old 1B x2, old 2B x1
entropy 7.47 bits/byte
```

Example 9: a Java class file.

```
record_guess(path="W.class")
```

```
record_guess region 0x0-0xa5 (165 bytes)
java class file: version 52.0 (Java 8), constant pool of 16 slots (14 entries) from 0xa to 0x73
  class demo/Widget, super java/lang/Object, access 0x21, 0 interfaces
  1 fields, 1 methods; the class ends exactly at 0xa5 (end of data)
  pool entries: Utf8x6, Classx2, NameAndTypex1, Methodrefx1, Longx1, Doublex1
entropy 3.99 bits/byte
```

Example 10: sample data (audio-like). The tool reports no records.

```
record_guess(path="s8.raw")
```

```
record_guess region 0x0-0x4e20 (20000 bytes)
sample stream: 8-bit PCM-like waveform (24..231, unsigned centre, neighbouring samples smooth), no records; channel count and rate come from the container header
entropy 7.62 bits/byte (looks compressed or encrypted)
```

Example 11: random data, and a stream of an OLE file.

```
record_guess(path="r.dat")
```

```
record_guess region 0x0-0xfa0 (4000 bytes)
no fixed stride or length-prefixed chain found.
entropy 7.95 bits/byte (looks compressed or encrypted)
```

```
record_guess(path="a.doc", stream="Tbl")
```

```
record_guess region 0x0-0x1770 (6000 bytes)
fixed stride 4: 1500 records, 0 bytes left over; 100% of bytes repeat at +4 (typical 50%)
  +0x00..0x03 const 07 00 00 00
entropy 0.81 bits/byte
```

Other layouts use the same line forms: a length-prefixed chain with a varint or a `len*2` step, a chain after a header (for example a dBase table), a table with 16-bit or 64-bit entries, and an offset/length pair (`offset/length pair: u32be offset at +0 and length at +4 from 0x4 ... covers the rest of the data exactly`). When the data is larger than the analysis window (1 MiB), the region line ends with `, window cut`:

```
record_guess region 0x0-0x100000 (1048576 bytes, window cut)
```

Example 12: data that is too small.

```
record_guess(path="tiny.dat")
```

```
record_guess region 0x0-0x3 (3 bytes)
too small to guess a layout.
```

Example 13: a generic tagged-chunk file. Each record has a tag (1 to 4 bytes) and a size field (16 or 32 bits, little or big endian). The size is that of the payload or of the whole record. The walker tries these layouts, with an optional header, padding to 2 bytes, a trailer and nested chunks. It does not run on an OLE stream. It scans the first 256 KiB only. The guess has three lines: the count of records and where the chain ends, the layout, and the tags with their counts. A size field that lies gets one more line: the walker found the next tag at another distance than the size field says. Here the size field of one `LIST` record claims 17 bytes too many. The line has the offset of the size field. The text `(<n> records)` is added when several records of one tag lie. The lines are an excerpt of the guess:

```
record_guess(path="chunks.bin")
```

```
tagged chunks: 6 records from 0x0, chain ends exactly at 0x12b
  layout: tag 4B then size u32le, size is that of the payload
  tags: 'BODY'x3, 'HEAD', 'LIST', 'TAIL'
  chunk 'LIST' size field 0x82: next tag found at +48, size says +65
```

Notes:

- The result is a hint. Verify it with `hexdump`. It is not a parser.
- A file that is mostly zero bytes gives no global stride. High-entropy data (above 7.5 bits per byte) skips the string search and the output says `looks compressed or encrypted`.

Errors: `bad_args` (the offset is outside the data), `not_ole`, `not_found`, `too_big`, `outside_project`, `bad_cursor`. See [Troubleshooting](Troubleshooting).

```
record_guess(path="f.dat", offset=99999)
```

```
error bad_args: offset 0x1869f is outside the data (4000 bytes).
```

```
record_guess(path="r.dat", stream="Tbl")
```

```
error not_ole: r.dat is not an OLE compound file.
```

```
record_guess(path="a.doc", stream="nope")
```

```
error not_found: no stream 'nope' in a.doc (have: Root/Tbl).
```

## Related

- [Tools-Specifications](Tools-Specifications) to record what you learn about a format as a specification.
- [Clean-Room-Workflow](Clean-Room-Workflow) for the process.
- The `file_diff` and `resources` words are valid `sources` methods for `spec_write`.
