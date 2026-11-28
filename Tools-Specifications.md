The specification tools write and read the output of a clean-room project: prose descriptions of an interface or file format. The dirty side writes the pages with `spec_write`. The clean side reads only the pages that a person approved and published. For the process, see [Clean-Room-Workflow](Clean-Room-Workflow).

For the output rules that all tools share, see [Output-Conventions](Output-Conventions). For the other sets, see [Tools-Overview](Tools-Overview).

## Set facts

| Tool | Set | clean_safe | writes | always_on | Role |
|---|---|---|---|---|---|
| `spec_write` | spec_write | no | no | no | dirty only |
| `spec_read` | spec_read | yes | no | yes | dirty and clean |
| `spec_list` | spec_read | yes | no | yes | dirty and clean |
| `spec_export` | spec_read | yes | no | no | dirty and clean |

- The `writes` flag in the catalog means "changes the Ghidra project". The spec tools write to the SQLite index and to the `clean\specs` folder, not to Ghidra, so the flag is `no`.
- `always_on` means that `disabled_tools` and `disabled_sets` cannot switch the tool off. `spec_read` and `spec_list` are always on. `spec_write` and `spec_export` can be switched off.
- A clean profile may expose only `spec_read`, `spec_list` and `spec_export`. The loader refuses to start a clean profile with any other tool.
- A clean session never opens the index. It reads only the published files in the `clean\specs` folder of the project.

## Spec page format

A spec page is a Markdown text with these fields.

| Field | Rule |
|---|---|
| `topic` | The key of the page. It is a path of lowercase segments separated by `/`, for example `file-format/document/record-header`. Each segment starts with a letter or digit and holds only `a-z`, `0-9`, `.`, `_` and `-`. The topic has at most 120 characters. A segment must not be a reserved Windows device name (`con`, `prn`, `aux`, `nul`, `com1` to `com9`, `lpt1` to `lpt9`) and must not end with a dot. |
| `title` | One line of 1 to 160 characters. White space is normalised. |
| `body` | Markdown text of 1 to 200000 characters. Prose, lists and tables. |
| `status` | `draft`, `reviewed` or `final`. |
| `version` | A number. The first write is v1. Each write with a changed title, body or status makes the next version. |
| `sources` | Where the facts came from. Stored on the dirty side only (see [spec_provenance](#spec_provenance-dirty-side-only)). |

### Topics

Topics form a tree. The prefix of a topic works as a group: `spec_list`, `spec_export` and `airlock spec-approve` all accept a prefix. Use stable, neutral names such as `file-format/<name>/<part>` or `protocol/<name>/<message>`.

### What to write

Describe the interface, not the code. Good content:

- The role of a field or function in prose.
- A layout table with the columns field, offset, size and meaning.
- Magic values and signatures, sizes, constants, message ids, error codes, versions, ports.
- Pseudocode in prose, such as numbered steps or `if size > max then fail`.

## What spec_write rejects

`spec_write` checks the title and the body. It rejects a line that looks like code, a decompiler name, a byte dump or an address. The rule list is in the module `server/specfilter.py`. The filter is a heuristic aid. It is not a guarantee. The reviewer stays responsible.

| Error code | What it rejects |
|---|---|
| `spec_has_code` | A fenced block (three backticks or tildes). Statements in C, C++, C#, Pascal, IL or Python (assignments, calls, `return`, blocks, declarations, lambdas, attributes, preprocessor lines). One-line `if (...) stmt;` forms. These are also rejected inside backticks, in table cells and before a trailing comment. |
| `spec_has_ghidra_names` | Ghidra and decompiler names such as `FUN_`, `DAT_`, `undefined4`, `param_1`, `local_`, `iVar2`, `puVar3`, `uStack_`, `thunk_FUN_`, `switchD_`, `field_0x..`. |
| `spec_has_bytes` | A run of 16 or more hex bytes (when the project keeps a copy of its program: only a run that occurs in the program, or one longer than 256 bytes), 4 or more adjacent 8-digit hex words, 12 or more decimal byte values in a row, or a base64 run of 24 or more characters. |
| `spec_has_address` | A hex literal of pointer size, a hex literal inside the image range of a binary of the project, or a decimal number of 6 to 10 digits inside that range that words such as "at" or "address" mark as an address (the number must not be followed at once by `.` or `,`). |

The image range of a binary is from its image base to the highest known function or string address plus 1 MB. A small hex value outside the range stays allowed, so magic values (`4D 5A`, `0x504B0304`), offsets and sizes are possible.

The error line names the line number and shows the start of the offending line. The format is:

```
error <code>: line <n> <what> ('<start of the line>'). allowed: <what is allowed>.
```

The tool checks the title first and the body second. It returns the first offence only. `spec_export` and `airlock spec-approve` run the same check again, so an old row that now fails is not published.

### Examples of each rejection

Each example shows the offending line of the `body` and the reply. The other arguments are valid. The tool stores nothing when it rejects a write. In the examples, the image of `app.exe` has the base 0x400000.

`spec_has_code`: a fenced block.

```
body="Intro.\n```\nint x;\n```\n"
```

```
error spec_has_code: line 2 opens a fenced block ('```'). allowed: prose and field/offset/size/meaning tables.
```

`spec_has_code`: a one-line code block, an assignment, a Pascal statement, and a declaration in the title.

```
body="Intro.\nif (len > max) return -1;\n"
```

```
error spec_has_code: line 2 is a one-line code block ('if (len > max) return -1;'). allowed: prose and field/offset/size/meaning tables.
```

```
body="Intro.\ncount := count + 1;\n"
```

```
error spec_has_code: line 2 is an assignment statement ('count := count + 1;'). allowed: prose and field/offset/size/meaning tables.
```

```
title="int x = 1;"
```

```
error spec_has_code: line 1 is an assignment statement ('int x = 1;'). allowed: prose and field/offset/size/meaning tables.
```

The other messages of this code are: `opens a fenced block`, `is a preprocessor line`, `is a code block line`, `is a call or return statement`, `is a declaration`, `is a Pascal statement`, `is an IL line`, `is an IL directive`, `is a C# statement`, `contains a C# lambda`, `is a C# lambda expression`, `is an IL member reference`, `is a C# attribute line`, `is a C# declaration`, `is a C# property`, `is a one-line code block`, `is a Python statement`.

`spec_has_ghidra_names`: a decompiler name.

```
body="Intro.\nThe code in FUN_00401000 reads the length.\n"
```

```
error spec_has_ghidra_names: line 2 contains a Ghidra artefact name ('The code in FUN_00401000 reads the length.'). allowed: the role in prose, no decompiler names.
```

`spec_has_bytes`: a run of hex bytes, a base64 run, a run of decimal byte values, and adjacent 8-digit hex words. All four give the same code and the same message.

```
body="Intro.\n50 4B 03 04 14 00 06 00 08 00 00 00 01 02 03 04\n"
```

```
error spec_has_bytes: line 2 carries a run of 16 or more hex bytes ('50 4B 03 04 14 00 06 00 08 00 00 00 01 02 03 04'). allowed: the byte layout as fields, not dumped bytes.
```

The filter compares byte runs with the stored copies of the analysed programs. A run of bytes is refused only when it occurs in a stored program file (or when any 16-byte part of it occurs there), or when it is longer than 256 bytes. A run of one repeated byte (for example zeros) does not count as program content. A synthetic test vector that is not in the program passes. A base64 run is always refused. When a project has no stored copy of its program (or one copy is missing), the filter refuses every byte run of 16 or more bytes, as the examples here show. With the copies, the line of a refusal reads:

```
error spec_has_bytes: line 2 carries a run of bytes that occurs in the program image ('<the line>'). allowed: the byte layout as fields, or test-vector bytes that are not in the program.
```

A run longer than 256 bytes gives `carries a run of <n> bytes (the limit is 256)`.

```
body="Intro.\nSecret: QUJDREVGR0hJSktMTU5PUFFSU1RVVldYWVo0MTIzNDU2\n"
```

```
error spec_has_bytes: line 2 carries a run of 16 or more hex bytes ('Secret: QUJDREVGR0hJSktMTU5PUFFSU1RVVldYWVo0MTIzNDU2'). allowed: the byte layout as fields, not dumped bytes.
```

```
body="Intro.\nValues 17 34 51 68 85 102 119 136 153 170 187 204\n"
```

```
error spec_has_bytes: line 2 carries a run of 16 or more hex bytes ('Values 17 34 51 68 85 102 119 136 153 170 187 204'). allowed: the byte layout as fields, not dumped bytes.
```

```
body="Intro.\nWords 00112233 44556677 8899aabb 0ddeeff1\n"
```

```
error spec_has_bytes: line 2 carries a run of 16 or more hex bytes ('Words 00112233 44556677 8899aabb 0ddeeff1'). allowed: the byte layout as fields, not dumped bytes.
```

`spec_has_address`: a hex address in the image range, a hex address without `0x`, a pointer-sized literal, and a decimal address.

```
body="Intro.\nThe table is at 0x00401100.\n"
```

```
error spec_has_address: line 2 carries an address inside a binary's image ('The table is at 0x00401100.'). allowed: the thing by role, no address.
```

```
body="Intro.\nThe table is at 00401100 in the file.\n"
```

```
error spec_has_address: line 2 carries an address inside a binary's image ('The table is at 00401100 in the file.'). allowed: the thing by role, no address.
```

```
body="Intro.\nThe pointer is 0x0000000140001000 here.\n"
```

```
error spec_has_address: line 2 carries a pointer-sized hex literal ('The pointer is 0x0000000140001000 here.'). allowed: the thing by role, no address.
```

```
body="Intro.\nThe handler is at 4198656 in memory.\n"
```

```
error spec_has_address: line 2 carries a decimal address inside a binary's image ('The handler is at 4198656 in memory.'). allowed: the thing by role, no address.
```

Accepted text: magic values, versions, flags and offsets are interface facts. This body is stored without an error:

```
body="The file starts with the magic 4D 5A. The version field is 0x0100. The flag at offset 0x10 is 0x01 when set."
```

```
spec 1 a/magic v1 draft
```

Test vectors are also allowed: a single hash on a line with a digest word (`md5`, `sha256`, `checksum` and so on), and a line `vector: name=<hex> ...` with values of up to 64 bytes.

## Tools

### spec_write

Write a specification page. The tool rejects code and addresses. A rewrite of a topic makes a new version.

Set: spec_write. Flags: none (not clean_safe, no writes, not always_on). Dirty role only.

| Name | Type | Default | Meaning |
|---|---|---|---|
| `topic` | string | none (required) | The topic path. |
| `title` | string | none (required) | The title, 1 to 160 characters. |
| `body` | string | none (required) | The text, 1 to 200000 characters. |
| `sources` | string | none (required) | The facts used. See below. |
| `status` | string | `draft` | `draft`, `reviewed` or `final`. The tool changes upper case to lower case. |

#### The sources parameter

`sources` is required. You give a list of items. Separate the items with a new line, `;` or `,`. An item has one of these forms.

| Form | Meaning |
|---|---|
| `binary!function` | The function in that binary. The method is `decompile`. |
| `binary!0xADDRESS` | The function that contains the address. The method is `decompile`. |
| `method:binary!function` | The same with a method. The methods are `decompile`, `file_diff`, `resources` and `observation`. |
| `method` | A method word alone, for example `observation` or `file_diff`. |
| free prose with spaces | A line that is not a source form and has spaces is stored whole as an `observation` with that text (up to 300 characters). The reply names it. |

With a method other than `decompile`, a target that does not resolve keeps only the method. The binary, function and address are stored in the index. They never leave the dirty side.

Examples of the source forms. In each call, only `sources` changes. The reply has the same form for all of them.

| `sources` value | What the tool stores |
|---|---|
| `app.exe!main` | The function `main`, method `decompile`. |
| `app.exe!0x401000` | The function that contains the address, method `decompile`. |
| `decompile:app.exe!main` | The same as the first row, with the method written out. |
| `file_diff, app.exe!0x401100` | The method `file_diff` alone, and the function at that address (method `decompile`). |
| `resources:app.exe!nosuch` | The method `resources` only. The target does not resolve, and the method is not `decompile`, so there is no error. |
| `decompile` | A method word alone. |
| `observation` | A method word alone. |
| `app.exe!main` and `observation, file_diff` on two lines | Three sources: the function, and the two method words. |

```
spec_write(topic="a/many", title="M", body="Text.", sources="app.exe!main\nobservation, file_diff")
```

```
spec 3 a/many v1 draft
```

A prose line:

```
spec_write(topic="a/prose", title="P", body="Text.", sources="Read from the saved file, then compared with the header")
```

```
spec 2 a/prose v1 draft (stored as observation: "Read from the saved file, then compared with the header")
```

A `;` or a new line inside prose splits it into two items. Each part with spaces becomes its own observation, and the reply names both:

```
spec 3 protocol/session/handshake v1 draft (stored as observation: "Seen in the capture of two sessions") (stored as observation: "the nonce changes in each session.")
```

#### Output

Success: one line with the spec id, the topic, the version and the status. If the rewrite has the same title, body, status and sources as the latest version, no new version is made and the line says `unchanged`. A change of the sources alone makes a new version. If a prose source was stored, the line adds `(stored as observation: "...")`.

```
spec 14 file-format/document/record-header v1 draft
spec 14 file-format/document/record-header v1 draft unchanged: text, status and sources match the latest version.
```

#### Example 1: first draft with a function source

```
spec_write(
  topic="file-format/document/record-header",
  title="Record header",
  body="Each record starts with a 8-byte header.\n\n| Field | Offset | Size | Meaning |\n|---|---|---|---|\n| tag | 0 | 4 | Record type. The value 0x52454331 marks a data record. |\n| length | 4 | 4 | Length of the payload in bytes. |\n\nThe reader rejects a record when the length is larger than the rest of the file.",
  sources="decompile:app.exe!read_record, observation")
```

```
spec 14 file-format/document/record-header v1 draft
```

#### Example 2: new version with status `reviewed` and a file comparison as source

```
spec_write(
  topic="file-format/document/record-header",
  title="Record header",
  body="…the same table, with one new row for the flags field…",
  sources="file_diff, resources:app.exe!101",
  status="reviewed")
```

```
spec 15 file-format/document/record-header v2 reviewed
```

#### Example 3: sources as prose

Do not use `;` in a prose source. Use one sentence, or separate the parts with a new line.

```
spec_write(
  topic="protocol/session/handshake",
  title="Session handshake",
  body="The client sends a hello message. The server answers with a version and a nonce.",
  sources="Seen in the capture of two sessions, and the nonce changes in each session")
```

```
spec 16 protocol/session/handshake v1 draft (stored as observation: "Seen in the capture of two sessions, and the nonce changes in each session")
```

#### Example 4: the same text again

A write with the same title, body, status and sources as the latest version makes no new version.

```
spec 14 file-format/document/record-header v1 draft unchanged: text, status and sources match the latest version.
```

#### Example 5: a rejected write

The body has a line of C code. The tool stores nothing.

```
spec_write(
  topic="file-format/document/record-header",
  title="Record header",
  body="The reader checks the length.\nif (len > max) return -1;\n",
  sources="observation")
```

```
error spec_has_code: line 2 is a one-line code block ('if (len > max) return -1;'). allowed: prose and field/offset/size/meaning tables.
```

Rewrite the line as prose or as a layout table, then call the tool again. For the other codes, see [Examples of each rejection](#examples-of-each-rejection).

#### Example 6: status in upper case

The tool changes the status to lower case.

```
spec_write(topic="x/final", title="Record header", body="Text.", sources="app.exe!main", status="FINAL")
```

```
spec 11 x/final v1 final
```

#### Errors

| Code | Cause |
|---|---|
| `unbound` | No project is open. |
| `bad_topic` | The topic is not valid, or it takes the path of a generated file (the topic `audit-summary`, or a topic that starts with `specs.json/` or `audit-summary.md/`). |
| `bad_status` | The status is not `draft`, `reviewed` or `final`. |
| `bad_title`, `bad_body` | The length is outside the limit. |
| `spec_has_code`, `spec_has_ghidra_names`, `spec_has_bytes`, `spec_has_address` | The filter rejected the title or the body. |
| `sources_required` | `sources` is empty. |
| `bad_source` | An item names no single binary or no known function. The error lists the accepted forms. |
| `needs_approval` | `status` is `final`, the config key `require_spec_review` is on, and the user did not approve in the client (declined, cancelled, or no elicitation). See [Status and approval](#status-and-approval). |

See [Troubleshooting](Troubleshooting). Each error with the argument that causes it (the other arguments are valid):

```
topic="Bad Topic"
```

```
error bad_topic: 'Bad Topic' is not a valid topic. topics are lowercase path segments, e.g. file-format/document/record-header.
```

A topic with a reserved device name (`con/x`) or with `..` gives the same line.

```
status="done"
```

```
error bad_status: status 'done' is not one of draft, reviewed, final.
```

```
title=""
```

```
error bad_title: the title must be 1 to 160 characters.
```

```
body="  "
```

```
error bad_body: the body must be 1 to 200000 characters.
```

```
sources=""
```

```
error sources_required: spec_write needs sources. accepted sources: binary!function, binary!0xADDRESS, [decompile|file_diff|resources|observation:]binary!function, or a method word alone such as 'observation'; separate items with commas.
```

```
sources="app.exe!nosuchfn"
```

```
error bad_source: source 'app.exe!nosuchfn': no function named 'nosuchfn'. accepted sources: binary!function, binary!0xADDRESS, [decompile|file_diff|resources|observation:]binary!function, or a method word alone such as 'observation'; separate items with commas.
```

```
sources="nosuch.exe!main"
```

```
error bad_source: source 'nosuch.exe!main': no function named 'nosuch.exe!main'. close names: main 0x00401000. accepted sources: binary!function, binary!0xADDRESS, [decompile|file_diff|resources|observation:]binary!function, or a method word alone such as 'observation'; separate items with commas.
```

When `require_spec_review` is on and `status` is `final`:

```
spec_write(topic="a/b", title="t", body="Text.", sources="observation", status="final")
```

```
error needs_approval: config require_spec_review is on; the user must approve final specs with `airlock spec-approve proj`.
```

In a clean session:

```
error wrong_role: spec_write is not available in a clean-room session (clean tools: spec_read, spec_list, spec_export).
```

In a session with no open project:

```
error unbound: no project is open. projects: proj.
```

### spec_list

List specification topics with title, version and status.

Set: spec_read. Flags: clean_safe, always_on.

| Name | Type | Default | Meaning |
|---|---|---|---|
| `topic_prefix` | string | `""` | Only topics that start with this text. |
| `cursor` | string | `""` | Cursor of a cut result. |
| `budget` | int | `0` | Token budget for this response. |

Output in a dirty session: one line per topic, latest version only: `topic | title | v<n> | status | publish state | id <id>`. The publish state is `published` (the latest version is published), `published v<n>` (an older version is published) or `unpublished`.

Output in a clean session: one line per published topic: `topic | title | v<n> | status`. A clean session sees published topics only.

Example 1 (dirty): all topics. The last field before the id shows the publish state.

```
spec_list()
```

```
a/b | Record header | v1 | draft | unpublished | id 5
file-format/document/index | Index block | v1 | final | published | id 4
file-format/document/record-header | Record header | v6 | draft | unpublished | id 10
x/final | Record header | v1 | final | published | id 11
```

An older version that is published shows as `published v1` (for example, when v2 is a `reviewed` rewrite of a topic that was exported at v1).

Example 2 (dirty): a prefix.

```
spec_list(topic_prefix="file-format/")
```

```
file-format/document/index | Index block | v1 | final | published | id 4
file-format/document/record-header | Record header | v6 | draft | unpublished | id 10
```

Example 3 (clean): only published topics, and no id.

```
spec_list()
```

```
file-format/document/index | Index block | v1 | final
```

Example 4: no match.

```
spec_list(topic_prefix="zzz/")
```

```
no specs under 'zzz/'.
```

In a clean session, the lines are `no published specs.` and `no published specs under 'zzz'.`

Example 5: a cut result. A long list ends with a cursor. Pass only the cursor to read the next page.

```
spec_list(budget=300)
```

```
...
… 12 more lines. cursor=c_1a2b
```

```
spec_list(cursor="c_1a2b")
```

Errors: `unbound`, `bad_cursor`. See [Troubleshooting](Troubleshooting).

```
spec_list()
```

```
error unbound: no project is open. projects: proj.
```

```
spec_list(cursor="c_dead")
```

```
error bad_cursor: cursor 'c_dead' is unknown or expired.
```

### spec_read

Read a specification page by topic. The latest version is the default.

Set: spec_read. Flags: clean_safe, always_on.

| Name | Type | Default | Meaning |
|---|---|---|---|
| `topic` | string | `""` | The topic to read. |
| `version` | int | `0` | A version number. `0` means the latest version. |
| `id` | int | `0` | The spec id from `spec_list`. Dirty session only. |
| `cursor` | string | `""` | Cursor of a cut result. |
| `budget` | int | `0` | Token budget for this response. |

If you give neither `topic` nor `id`, the tool shows the spec list instead, with the first line `(no topic given: the spec list)`.

Output: a header line `topic | title | v<n> | status`, then the body line by line. The tool never returns the provenance, notes or addresses.

In a clean session the tool returns only the published version of the topic. If you ask for another `version`, the header adds `(v<n> is not published)`. A clean session cannot use `id`.

Example 1: read the latest version.

```
spec_read(topic="file-format/document/record-header")
```

```
file-format/document/record-header | Record header | v6 | draft
The record header starts with a length field.

| field | offset | size | meaning |
|---|---|---|---|
| length | 0 | 4 | bytes in the record |
| kind | 4 | 2 | record type, little endian |
```

Example 2: read an older version.

```
spec_read(topic="file-format/document/record-header", version=1)
```

```
file-format/document/record-header | Record header | v1 | draft
The record header starts with a length field.
...
```

Example 3: read by id (dirty session only). The id is the number at the end of a `spec_list` line. The id selects one version.

```
spec_read(id=1)
```

```
file-format/document/record-header | Record header | v1 | draft
The record header starts with a length field.
...
```

Example 4: no topic and no id. The tool shows the list.

```
spec_read()
```

```
(no topic given: the spec list)
a/b | Record header | v1 | draft | unpublished | id 5
...
```

Example 5: a long body. The tool cuts at the budget and gives a cursor.

```
spec_read(topic="a/long", budget=100)
```

```
a/long | Long | v1 | draft
Line 0 of the description text.
...
Line 9 of the description text.
… 390 more lines. cursor=c_8b09
```

```
spec_read(cursor="c_8b09")
```

Example 6: a clean session. It returns the published version. If you ask for another `version`, the header adds a note.

```
spec_read(topic="file-format/document/index", version=3)
```

```
file-format/document/index | Index block | v1 | final (v3 is not published)
The record header starts with a length field.
...
```

Errors: `not_found` (no such spec; the error lists up to 12 topics that exist), `bad_args` (a clean session used `id`), `unbound`, `bad_cursor`. See [Troubleshooting](Troubleshooting).

```
spec_read(topic="nope/x")
```

```
error not_found: no spec nope/x. topics: a/b, a/c, file-format/document/index, file-format/document/record-header, x/final.
```

```
spec_read(topic="file-format/document/record-header", version=9)
```

```
error not_found: no spec file-format/document/record-header v9. topics: a/b, a/c, file-format/document/index, file-format/document/record-header, x/final.
```

In a clean session:

```
spec_read(topic="nope")
```

```
error not_found: no published spec 'nope'. topics: file-format/document/index.
```

```
spec_read(id=3)
```

```
error bad_args: a clean session reads a spec by topic. topics: file-format/document/index.
```

```
spec_read(cursor="c_dead")
```

```
error bad_cursor: cursor 'c_dead' is unknown or expired.
```

### spec_export

Publish the final specs to the clean folder of the project as Markdown files plus an index. A clean session only reports what is published.

Set: spec_read. Flags: clean_safe. Not always_on.

| Name | Type | Default | Meaning |
|---|---|---|---|
| `topic_prefix` | string | `""` | Only topics that start with this text. |
| `format` | string | `md` | The file format. Only `md` is supported. |

Dirty session: the tool publishes the latest version of each topic with status `final`. It then writes the files described in [Export format and target folder](#export-format-and-target-folder). A topic under the prefix that is no longer final is withdrawn: its file and its index entry are removed. A spec that fails the filter is refused and, if it was published before, withdrawn. The reply tells the counts.

Clean session: the tool only reports the count of published specs.

Example 1 (dirty): publish one prefix. One topic under the prefix is not final and stays out.

```
spec_export(topic_prefix="file-format/")
```

```
published 1 specs to <project>\clean\specs, 1 not final and left out. Index: specs.json; audit-summary.md.
```

Example 2 (dirty): publish all. Specs that were published before and are no longer final are withdrawn.

```
spec_export()
```

```
published 1 specs to <project>\clean\specs, 5 not final and left out, 1 withdrawn. Index: specs.json; audit-summary.md.
```

Example 3 (dirty): a spec that fails the filter. The reply names the topics. This line is from the code; the tests do not print it.

```
published 2 specs to <project>\clean\specs, 1 failed the filter and left out (file-format/old-topic). Index: specs.json; audit-summary.md.
```

Example 4 (clean): the count of published specs, with and without a prefix.

```
spec_export()
```

```
1 published specs in <project>\clean\specs.
```

```
spec_export(topic_prefix="zzz")
```

```
0 published specs in <project>\clean\specs.
```

Example 5: the `format` parameter. `md` is the only value. The tool changes upper case to lower case.

```
spec_export(format="md")
```

With `require_spec_review` on, the export publishes only the specs that the user approved in the prompt. A spec that changed during the prompt is counted as `N not eligible for this approval and left out`.

Errors: `bad_format`, `needs_approval` (the config key `require_spec_review` is on; the user must approve in the client, or a person must run `airlock spec-approve`), `publish_conflict` (a target path in `clean\specs` is blocked, or `specs.json` cannot be read or is not valid; the export writes nothing), `unbound`. See [Troubleshooting](Troubleshooting).

```
spec_export(format="html")
```

```
error bad_format: format 'html' is not supported (formats: md).
```

```
spec_export()
```

```
error needs_approval: config require_spec_review is on; the user must approve final specs with `airlock spec-approve proj`.
```

A clean session does not get `needs_approval`: it only reports the count.

## Status and approval

| Status | Meaning |
|---|---|
| `draft` | Work in progress. This is the default. |
| `reviewed` | The author checked the page. A person can approve it. |
| `final` | Ready to publish. Only a `final` page is exported. |

Rules:

- Each topic has versions. The latest version counts. An older version stays in the index.
- `spec_list` and `spec_export` use the latest version of each topic.
- By default (`require_spec_review` is false) an agent can set `final` itself, and `spec_export` publishes it.
- If the config key `require_spec_review` is true, an agent cannot set `final` with `spec_write`, and `spec_export` is refused. Both return `error needs_approval`, unless the user approves in the client (see [Approval in the client](#approval-in-the-client-elicitation)). A person can also approve the pages with the CLI.

### Approval in the client (elicitation)

If the MCP client supports elicitation, `spec_write` with `status="final"` and `spec_export` ask the user in the client in place of returning the error at once. The prompt shows the project, the question, and for each spec the topic, the version, the title and the first 700 characters of the text (no provenance, no address, no note). It has one `approve` check box. See [Clean-Room Workflow](Clean-Room-Workflow#approval-by-the-user-in-the-client-elicitation) for the full prompt.

| Answer of the user | Result |
|---|---|
| Accept with `approve` checked | `spec_write` stores the spec as `final`. `spec_export` sets the `reviewed` specs to `final` and publishes them. The audit table gets a row `spec_approve` (profile `person`, detail ends with `via elicitation`). |
| Accept with the box not checked, decline, or cancel | `error needs_approval` |
| The client has no elicitation, or the request fails | `error needs_approval` |

The answer comes from the user of the client. No parameter of a tool can approve, so an agent cannot approve its own specs.

A client that speaks the protocol 2026-07-28 or later gets the prompt as an "input required" result, and the client calls the tool again with the answer. The tool stores nothing before the answer. The answer counts only for the same question and the same full spec text, so a forged or changed answer asks again. See [Clean-Room Workflow](Clean-Room-Workflow#two-protocol-eras).

Example. `spec_write` with `status="final"` when the user accepts:

```
spec_write(topic="a/b", title="t", body="Text.", sources="observation", status="final")
```

```
spec 3 a/b v1 final
```

Example. `spec_export` when the user accepts. The prompt asks `Project proj: approve and publish 1 specs to the clean folder?`, and the export publishes:

```
spec_export()
```

Example. The user declines, or the client has no elicitation:

```
error needs_approval: config require_spec_review is on; the user must approve final specs with `airlock spec-approve proj`.
```

### airlock spec-approve

The person runs this command. It is not an MCP tool.

```
airlock spec-approve [-h] [--prefix PREFIX] [--yes] project
```

| Argument | Meaning |
|---|---|
| `project` | The project name. |
| `--prefix PREFIX` | Only topics that start with this text. |
| `--yes` | Approve and publish. Without it the command only prints the specs. |

Steps:

1. Without `--yes`, the command prints every spec with status `reviewed` (latest version, under the prefix): a header `=== topic vN | title` and the body. It changes nothing. It ends with `N specs read above. Run again with --yes to approve and publish them.` and exits with code 1.
2. The person reads the pages.
3. With `--yes`, the command sets these pages to `final` and publishes them (the same action as `spec_export`). The output is `approved N; published M specs to <folder>`, with counts of pages that failed the filter or were withdrawn.

A reviewed spec that fails the filter is skipped. If no spec has status `reviewed`, the output is `no reviewed specs to approve`.

Example 1: read the reviewed specs (no `--yes`). The command exits with code 1.

```
airlock spec-approve proj --prefix file-format/
```

```
=== file-format/document/record-header v2 | Record header
The record header starts with a length field.
...

1 specs read above. Run again with --yes to approve and publish them.
```

Example 2: approve and publish.

```
airlock spec-approve proj --prefix file-format/ --yes
```

```
approved 1; published 1 specs to <project>\clean\specs
```

The line adds `; N failed the filter` and `; N withdrawn` when they apply.

Example 3: nothing to approve.

```
airlock spec-approve proj
```

```
no reviewed specs to approve
```

Example 4: errors. The command prints them to stderr and exits with code 2.

```
airlock spec-approve missing-project
```

```
airlock: no project 'missing-project'
```

If the config file cannot be loaded, the line is `airlock: <config error>`.

The status flow with `require_spec_review` on: the agent writes with `status="reviewed"`, the person runs the command, and the page becomes `final` and is published. The agent writes with `status="final"`, and gets `error needs_approval` when the user does not approve in the client (see [spec_write errors](#errors)).

## Export format and target folder

The target folder is `clean\specs` in the project folder. The clean side reads only this folder.

| File | Content |
|---|---|
| `<topic>.md` | One file per topic. The topic path gives the sub-folders. |
| `specs.json` | The index: `{"specs": [{"topic", "title", "version", "status", "file"}, ...]}`, sorted by topic. |
| `audit-summary.md` | A table of the count of calls per profile and tool, and the date range. |

Each topic file has a front matter block, then the body:

```
---
topic: file-format/document/index
title: "Index block"
version: 1
status: final
---
The record header starts with a length field.

| field | offset | size | meaning |
|---|---|---|---|
| length | 0 | 4 | bytes in the record |
| kind | 4 | 2 | record type, little endian |
```

After `spec_export` of the examples above, the folder has these files. The topic path gives the sub-folders. A folder with no files is removed when its last topic is withdrawn.

```
clean\specs\audit-summary.md
clean\specs\file-format\document\index.md
clean\specs\specs.json
clean\specs\x\final.md
```

`specs.json`:

```
{
 "specs": [
  {
   "topic": "file-format/document/index",
   "title": "Index block",
   "version": 1,
   "status": "final",
   "file": "file-format/document/index.md"
  },
  {
   "topic": "x/final",
   "title": "Record header",
   "version": 1,
   "status": "final",
   "file": "x/final.md"
  }
 ]
}
```

`audit-summary.md`:

```
# Audit summary

| profile | tool | calls |
|---|---|---|
| dirty | spec_export | 5 |
| dirty | spec_write | 12 |

Date range: 2026-11-27T19:01:48Z to 2026-11-27T19:01:48Z
```

The export never writes provenance, sources, addresses or notes to this folder. A clean session reads the body without the front matter.

## spec_provenance (dirty side only)

Each `spec_write` stores its `sources` in the table `spec_provenance` of the index: the binary, the function, the address and the method, per spec version. This is the proof of where a fact came from.

- Only the dirty side can see it. `spec_read` does not return it in any role.
- The export does not copy it. The clean folder has no provenance.
- A re-extraction of a binary keeps the rows and clears only the function link.
- The index has an `audit` table. It records each spec write, export and approval with the role, the tool and a digest of the arguments. The file `audit-summary.md` shows the counts only.

The table is part of the index. The index is a derived cache, but notes and specs are not rebuildable from Ghidra. Back them up (see [Storage-and-Index](Storage-and-Index)).

## Related

- [Clean-Room-Workflow](Clean-Room-Workflow) for the two-role process.
- [Tools-Resources-and-File-Formats](Tools-Resources-and-File-Formats) for the tools that supply `resources` and `file_diff` sources.
- [Configuration](Configuration) for `require_spec_review` and the profile role.
