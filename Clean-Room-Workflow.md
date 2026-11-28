airlock has a clean-room mode for teams that must write a compatible program without copying code. One side (dirty) reads the code and writes specifications. The other side (clean) sees only the specifications and writes the new program. airlock enforces the separation in the tool layer and keeps an audit trail.

## The model

Clean-room reverse engineering uses two separate parties.

| Side | Does | Sees |
|---|---|---|
| Dirty | Decompiles and analyses the original program. Writes notes and specifications | Code, assembly, addresses, bytes, notes, specs, provenance |
| Clean | Implements the new program from the specifications | Published specifications only |

```mermaid
flowchart LR
    subgraph Dirty["dirty role"]
        A["Analyse code<br/>function, xrefs, ..."] --> B["spec_write<br/>draft"]
        B --> C["review"]
        C --> D["final"]
    end
    D -- "spec_export<br/>filter runs again" --> E[("clean specs folder<br/>topic.md, specs.json,<br/>audit-summary.md")]
    subgraph Clean["clean role"]
        E --> F["spec_list, spec_read"]
        F --> G["Implement"]
    end
```

The separation has three layers:

1. **Roles.** The role of a session is fixed. A clean session has only three spec tools (plus the role-aware `projects`, `project_open`, `project_info`).
2. **A filter on the content.** `spec_write` rejects code and addresses. `spec_export` checks again.
3. **Files and clients.** The clean folder is separate. Deny-rule files stop the file tools of a client from reading the dirty folder. In Claude Code, a hook (`airlock guard`) also checks shell commands. The Codex profile is enforced by the sandbox.

A single agent session that both decompiles and implements is not clean room, whatever the tooling does. The two folders make the separation visible. The deny rules and the hook are not a guarantee (the hook narrows Bash, it does not close it). The reviewer remains responsible.

## Roles and what each side can use

| Tool | Unbound | Dirty | Clean |
|---|---|---|---|
| `projects` | yes (redacted) | yes | yes (redacted) |
| `project_open`, `project_info` | yes (`project_info` is not redacted before a bind) | yes | yes (redacted) |
| `project_create`, `program_scan` | yes | yes | no |
| Analysis tools (`function`, `xrefs`, `search`, ...) | no | yes | no |
| `annotate`, `rename`, ... (writes) | no | yes, if `allow_writes` | no |
| `spec_write` | no | yes | no |
| `spec_list`, `spec_read` | no | yes (all versions, with ids) | yes (published only) |
| `spec_export` | no | yes (publishes) | yes (reports the published count) |

A clean session returns this for every tool outside its list:

```
error wrong_role: function is not available in a clean-room session (clean tools: spec_read, spec_list, spec_export).
```

A server that starts without `--profile` lists the same tools in every session role, and the role gates the call. A server that starts with `--profile clean` lists only six tools: `projects`, `project_open`, `project_info`, `spec_read`, `spec_list` and `spec_export`. Tool descriptions contain no program data.

One example for each tool that a clean session can call (real output of a test project, with the project name `demo`; paths are placeholders):

```
projects
demo | specs 1

project_info
airlock 0.1.0 | role clean | project demo
tools (6): projects project_open project_info spec_read spec_list spec_export

spec_list
fmt/a | Header | v1 | final

spec_read(topic="fmt/a")
fmt/a | Header | v1 | final
The record header starts with a length field.
...

spec_export
1 published specs in C:\Users\you\airlock-projects\demo\clean\specs.
```

One example of the dirty side, for the same tools:

```
projects
demo | root app.exe | binaries 1 ready/1 queued | specs 1 | C:\Users\you\airlock-projects\demo

spec_list
fmt/a | Header | v1 | final | published | id 4
fmt/header | Header | v2 | reviewed | unpublished | id 2
```

### The `clean_safe` flag and the loader

Every tool in the catalog (`src/airlock/config/catalog.py`) has a flag `clean_safe`. A tool has the flag only if its output cannot carry code, assembly, addresses, bytes, notes or provenance. Tools with the flag are role-aware: they redact their output in a clean session.

The tools with `clean_safe`:

| Tool | What the clean side gets |
|---|---|
| `spec_read` | Title, body, status, version of the published spec. Never provenance |
| `spec_list` | Topic, title, version, status of published specs |
| `spec_export` | Only the count of published specs |
| `projects` | Project name and published spec count. No paths into `dirty\`, no binary names |
| `project_open` | Reads only `clean\` files. The purpose comes from `clean\PROJECT.md`. It never opens the index |
| `project_info` | Role, project name, version, enabled tool names. No paths |

The loader enforces the rules:

- A profile with `"role": "clean"` (`airlock serve --profile clean`) lists only tools with `clean_safe`. All other tools are left out.
- The config can never add a tool to the clean role. `disabled_sets` and `disabled_tools` can only remove tools, and never the `always_on` ones.
- A session bound as clean is gated at call time by the same flag.
- Nothing that a clean profile can reach returns decompiled code, assembly, addresses, bytes, notes or `spec_provenance`.

Examples of the three loader rules:

```
airlock serve --profile clean                     # lists exactly: projects project_open project_info spec_read spec_list spec_export
```

```jsonc
// config.jsonc: disabled_tools can only remove tools. This entry removes spec_export from the clean list (five tools remain).
// An entry in disabled_tools for spec_read is ignored with a warning, because spec_read is always_on.
{ "disabled_tools": ["spec_export"] }
```

```
# A session bound as clean on a server without --profile: the call is gated by the same flag
function(target="main")
error wrong_role: function is not available in a clean-room session (clean tools: spec_read, spec_list, spec_export).
```

See [Sessions and Projects](Sessions-and-Projects#profiles-and-roles) for the difference between role and profile.

### Why the role cannot change

A role switch cannot remove what the agent context already holds. A dirty to clean switch would fake a clean session. A clean to dirty switch would contaminate one. `project_open` or `project_create` binds the process once. A later call returns `error role_locked`. Clean work must start in a new conversation.

A session that already called `project_info` or `program_scan` while unbound showed paths or file names. It cannot become clean:

```
error role_locked: this session already showed paths or file names of the analysed program, so it cannot become clean; a clean session needs a new session.
```

The clean answer of `project_open` never shows the path of the dirty folder. The clean map scrubs it from the purpose text.

## Specifications

### Tools

| Tool | Parameters | Result |
|---|---|---|
| `spec_write` | `topic`, `title`, `body`, `sources`, `status=draft` | `spec <id> <topic> v<n> <status>` |
| `spec_list` | `topic_prefix?`, `cursor?`, `budget?` | One line for each topic |
| `spec_read` | `topic` or `id` (dirty only), `version?`, `cursor?`, `budget?` | A title line and the body |
| `spec_export` | `topic_prefix?`, `format=md` | Dirty: publishes. Clean: reports the count |

### Topics

A topic is a path of lowercase segments. A segment uses the characters `a-z`, `0-9`, `.`, `_` and `-`, and starts with a letter or digit. The topic is at most 120 characters. The topic also names the published file. A segment may not be a reserved Windows device name (`con`, `prn`, `aux`, `nul`, `com1` to `com9`, `lpt1` to `lpt9`) and may not end with a dot. A topic may not take the path of a file that airlock generates in `clean\specs`: airlock refuses the topic `audit-summary` and every topic that starts with `specs.json/` or `audit-summary.md/`.

```
file-format/document/record-header
protocol/handshake
algorithm/checksum
```

Examples of topics that the tool refuses (each gives the `bad_topic` error below):

```
File Format                  uppercase and a space
../x                         a segment that is not a name
file-format/con              a reserved Windows device name
file-format/name.            a segment that ends with a dot
audit-summary                the name of a generated file (audit-summary.md)
(121 characters)             longer than 120 characters
```

A bad topic returns:

```
error bad_topic: 'File Format' is not a valid topic. topics are lowercase path segments, e.g. file-format/document/record-header.
```

A feature key is also a topic prefix. Work on one feature is therefore found together with the notes and specs of that feature.

Example. The feature key `file-format` and the specs under it (the topic prefix filters the list):

```
spec_list(topic_prefix="file-format")
file-format/document/record-header | Document record header | v2 | final | published | id 4
file-format/index/block | Block index | v1 | draft | unpublished | id 6

spec_list(topic_prefix="zzz")
no specs under 'zzz'.
```

### Limits

| Item | Limit |
|---|---|
| Title | 1 to 160 characters |
| Body | 1 to 200,000 characters |
| Status | `draft`, `reviewed`, `final` |

Examples of the errors (real text of the code; the numbers come from the limits above):

```
error bad_title: the title must be 1 to 160 characters.
error bad_body: the body must be 1 to 200000 characters.
error bad_status: status 'done' is not one of draft, reviewed, final.
spec_export(format="pdf")
error bad_format: format 'pdf' is not supported (formats: md).
```

### Status lifecycle

```mermaid
stateDiagram-v2
    [*] --> draft: spec_write status=draft
    draft --> draft: new version
    draft --> reviewed: spec_write status=reviewed
    reviewed --> final: spec_write status=final, airlock spec-approve --yes, or the prompt in the client
    final --> published: spec_export
    published --> withdrawn: newer version is not final, then spec_export
    withdrawn --> final: spec_write status=final, then spec_export
```

| Status | Meaning |
|---|---|
| `draft` | Work in progress. Never published |
| `reviewed` | A person or a second reviewer has read it |
| `final` | Ready to publish. `spec_export` publishes the latest version of each final topic |

A worked example of the lifecycle for one topic `a/b` (real output of a test project; each `spec_write` has a changed body):

```
spec_write(topic="a/b", ..., status="draft")
spec 1 a/b v1 draft

spec_write(topic="a/b", ..., status="reviewed")
spec 2 a/b v2 reviewed

spec_write(topic="a/b", ..., status="final")
spec 3 a/b v3 final

spec_export
published 1 specs to C:\Users\you\airlock-projects\demo\clean\specs. Index: specs.json; audit-summary.md.

spec_write(topic="a/b", ..., status="final")           # a new final version
spec 4 a/b v4 final
spec_list
a/b | Header | v4 | final | published v3 | id 4        # the published copy is older than the latest version

spec_write(topic="a/b", ..., status="draft")           # back to draft
spec 5 a/b v5 draft

spec_export                                            # the topic is no longer final: the published file is withdrawn
published 0 specs to C:\Users\you\airlock-projects\demo\clean\specs, 1 not final and left out, 1 withdrawn. Index: specs.json; audit-summary.md.
spec_list
a/b | Header | v5 | draft | unpublished | id 5

spec_write(topic="a/b", ..., status="final")           # final again, then spec_export publishes the new version
```

A spec has these rules:

- **Versions are immutable rows.** A rewrite with different text or status creates a new row with the next version number. A rewrite with the same title, body, status and sources returns `unchanged` and creates nothing. A change of the sources alone creates a new version:

```
spec 3 file-format/document/record-header v2 final unchanged: text, status and sources match the latest version.
```

- **Re-extraction never drops specs.** Specs, provenance and the audit log are agent data.
- **The latest version counts.** `spec_list` and `spec_export` use the highest version of each topic. If the latest version is `draft`, the topic is not final, and a published copy is withdrawn at the next export.

### Writing a spec

The body is prose plus data-layout tables. It describes behaviour and formats. It does not copy code.

```
spec_write(
  topic="file-format/document/record-header",
  title="Document record header",
  body="""
Every record starts with a fixed 12-byte header. All numbers are little-endian.

| Field | Offset | Size | Meaning |
|---|---|---|---|
| magic | 0 | 4 | The bytes 4D 5A 52 31 (signature) |
| version | 4 | 2 | Format version. Value 3 is the current one |
| flags | 6 | 2 | Bit 0: payload is compressed. Bit 1: payload is encrypted |
| length | 8 | 4 | Payload size in bytes, without the header |

A reader must reject a record with a version higher than 3.
If bit 0 is set, the payload is deflate-compressed.
""",
  sources="decompile:app.exe!LoadRecord, observation",
  status="draft")
```

Result:

```
spec 1 file-format/document/record-header v1 draft
```

### Sources and provenance

`spec_write` requires `sources`. Each source says where the facts came from. The sources go into the table `spec_provenance`, which only the dirty side can read. They never go into a published file.

A source list is separated by newlines, `;` or `,`. The accepted forms:

| Form | Example | Stored |
|---|---|---|
| `binary!function` | `app.exe!LoadRecord` | Method `decompile`, binary id, function id, address |
| `binary!0xADDRESS` | `app.exe!0x00401230` | The same, by address |
| `method:binary!function` | `file_diff:app.exe!Save` | The given method |
| Method word alone | `observation`, `resources`, `file_diff`, `decompile` | Only the method |

The methods are `decompile`, `file_diff`, `resources` and `observation`. A `binary!function` form resolves with the target rules in [Output Conventions](Output-Conventions#target-forms). A non-decompile method with a target that does not resolve keeps just the method.

A line that is not a source form and has spaces is prose. It is stored whole (commas kept) as an `observation` with its text (at most 300 characters). The reply says so:

```
spec 2 protocol/handshake v1 draft (stored as observation: "seen in the log of the test server, steps 1 to 3")
```

A bad item returns `error bad_source` with the accepted forms. No sources returns `error sources_required`.

A re-extraction of a binary keeps the provenance rows and clears only `function_id`.

One example call for each form, and the error lines (real output of a test project):

```
spec_write(..., sources="app.exe!LoadRecord")                      # binary!function
spec_write(..., sources="app.exe!0x00401230")                      # binary!0xADDRESS
spec_write(..., sources="file_diff:app.exe!Save")                  # method:binary!function
spec_write(..., sources="observation, resources")                  # method words alone
spec_write(..., sources="file_diff, app.exe!0x401100")             # a list

spec_write(..., sources="")
error sources_required: spec_write needs sources. accepted sources: binary!function, binary!0xADDRESS, [decompile|file_diff|resources|observation:]binary!function, or a method word alone such as 'observation'; separate items with commas.

spec_write(..., sources="app.exe!nosuchfn")
error bad_source: source 'app.exe!nosuchfn': no function named 'nosuchfn'. accepted sources: binary!function, binary!0xADDRESS, [decompile|file_diff|resources|observation:]binary!function, or a method word alone such as 'observation'; separate items with commas.
```

The rows that these sources give in `spec_provenance` (the dirty side only):

| spec_id | binary_id | function_id | address | method |
|---|---|---|---|---|
| 1 | 1 | 1 | 4198400 | decompile |
| 3 | NULL | NULL | NULL | observation: seen in the log of the test server, steps 1 to 3 |

### What `spec_write` rejects

`spec_write` runs the filter on the title and the body. The module is `src/airlock/server/specfilter.py`. It is a heuristic aid and not a guarantee. The reviewer remains responsible.

| Error code | What it catches |
|---|---|
| `spec_has_code` | Fenced code blocks. C, C#, Pascal, IL and Python statement shapes (also inside backticks, in table cells and after a trailing comment). One-line `if (...) stmt;` and `{ stmt; }` blocks |
| `spec_has_ghidra_names` | Ghidra artefact names: `FUN_`, `thunk_FUN_`, `DAT_`, `s_..._<addr>`, `switchD_`, `puVar3`, `uStack_`, `param_1`, `local_`, `field_0x..`, `undefined4` |
| `spec_has_bytes` | 16 or more consecutive hex bytes. When the project keeps a copy of its program, only a run that occurs in the program (or one longer than 256 bytes) is refused, so a synthetic test vector passes. Also 4 or more adjacent 8-digit hex words, 12 or more decimal byte values in a row, and a base64 run of 24 or more characters with mixed case and digits |
| `spec_has_address` | A hex address inside the image range of any binary of the project, or a zero-padded 64-bit user-space pointer. A decimal number only when a word such as "at" or "address" marks it as an address |

The "image range" of a binary is from its image base to the highest known function or string address plus 1 MB.

The error names the offending line:

```
error spec_has_address: line 7 carries an address inside a binary's image ('The loader at 0x00401230 reads the header'). ...
```

The other three codes, each with a line that triggers it (real output of the filter on test input):

```
x = y + 1;
error spec_has_code: line 2 is an assignment statement ('x = y + 1;'). allowed: prose and field/offset/size/meaning tables.

  FUN_00401000(a, b);
error spec_has_ghidra_names: line 2 contains a Ghidra artefact name ('FUN_00401000(a, b);'). allowed: the role in prose, no decompiler names.

50 4B 03 04 14 00 06 00 08 00 00 00 01 02 03 04
error spec_has_bytes: line 2 carries a run of 16 or more hex bytes ('50 4B 03 04 14 00 06 00 08 00 00 00 01 02 03 04'). allowed: the byte layout as fields, not dumped bytes.
```

The agent then rewrites the line as prose or as a data-layout table. One example of each fix:

| Line that fails | Line that passes |
|---|---|
| `x = y + 1;` | `The result is the sum of the field and 1.` |
| `FUN_00401000(a, b);` | `The loader reads the header.` |
| `50 4B 03 04 14 00 06 00 ...` | `The first four bytes are the signature 50 4B 03 04.` (a short magic value is allowed) |
| `The loader at 0x00401230 reads the header` | `The loader reads the header.` |

What stays allowed, with one example line for each:

```
- Magic values and signatures:        The file starts with the bytes 4D 5A. The ZIP signature is 0x504B0304.
- Offsets and sizes:                  The length field is at offset 8 and has 4 bytes.
- Constants, polynomials:             The CRC polynomial is 0xEDB88320.
- Message IDs, error codes, ports:    Message 0x0102 means "open". The server uses port 8443. Error code 7 means "bad version".
- Versions:                           Format version 3 is the current one.
- Pseudocode in prose:                1. Read the length. 2. If size > max then fail. 3. Read size bytes.
- Plain decimal lists:                The column widths are 12, 40, 8, 8, 16, 20, 4, 4, 4, 4, 4, 4.
```

#### Test vectors

A clean implementation needs data to check itself. Two forms are allowed:

1. One hex token of exactly 32, 40, 64 or 128 digits on a line that holds a digest word (`MD5`, `SHA-1`, `SHA-256`, `SHA-512`, `hash`, `digest`, `checksum`, `HMAC`, `fingerprint`). A spaced byte dump on the same line still fails.
2. A line that starts with `vector:` and holds only `name=<hex>` pairs. Each value is up to 64 bytes of contiguous hex.

```
SHA-256 of the empty input: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
vector: in=616263 out=900150983cd24fb0d6963f7d28e17f72
```

Other text on a `vector:` line, a value over 64 bytes, or a vector marker in the middle of a line gets no exception. The image-address and Ghidra-name checks stay active on both forms.

### Listing and reading

In a dirty session `spec_list` shows the publish state and the id:

```
file-format/document/record-header | Document record header | v2 | final | published | id 4
protocol/handshake | Handshake sequence | v1 | draft | unpublished | id 2
algorithm/checksum | Checksum | v3 | final | published v2 | id 7
```

A line `published v2` means that the published copy is an older version than the latest.

In a clean session `spec_list` shows the published files:

```
algorithm/checksum | Checksum | v2 | final
file-format/document/record-header | Document record header | v2 | final
```

`spec_read(topic="file-format/document/record-header")` in a clean session:

```
file-format/document/record-header | Document record header | v2 | final
Every record starts with a fixed 12-byte header. All numbers are little-endian.
...
```

A clean session reads by topic only. A call with `id` returns `error bad_args`. An unknown topic returns `error not_found: no published spec 'x'.` with the list of topics (`topics: a, b, ...`). A call with a `version` that is not the published one adds `(v1 is not published)` to the title line. A call without a topic shows the list.

Examples of the clean-session rules (real output of a test project):

```
spec_read(id=1)
error bad_args: a clean session reads a spec by topic. topics: fmt/a.

spec_read(topic="fmt/header")                          # a draft that is not published
error not_found: no published spec 'fmt/header'. topics: fmt/a.

spec_read(topic="a", version=2)                        # the published file is v3
a | T | v3 | final (v2 is not published)
Body.

spec_read                                              # no topic: the list
(no topic given: the spec list)
fmt/a | Header | v1 | final

spec_read(topic="../../dirty/x")                       # a path trick is just an unknown topic
error not_found: no published spec '../../dirty/x'. topics: fmt/a.

spec_list                                              # nothing published yet
no published specs.
```

Examples of the dirty-session reads (real output of a test project):

```
spec_read(topic="fmt/header")                          # the latest version
fmt/header | Header | v2 | reviewed
The record header starts with a length field.
...

spec_read(topic="fmt/header", version=1)               # an older version
spec_read(id=1)                                        # by id; ids come from spec_list

spec_read(topic="nope")
error not_found: no spec nope. topics: fmt/header, proto/hs.
```

A published file that has more than one hard link is not read. The answer is the same as for an unknown topic:

```
spec_read(topic="fmt/a")
error not_found: no published spec 'fmt/a'. topics: fmt/a.
```

Paging works as for every tool: a long spec ends with a cursor line. See [Output Conventions](Output-Conventions#cursors-and-paging).

## Review and approval

By default an agent can set a spec to `final` and publish it. A team that wants a person in the loop sets `require_spec_review`.

```powershell
airlock config --set require_spec_review true
```

With `require_spec_review` set to `true`:

- `spec_write` with `status=final` returns `error needs_approval`, unless the user approves in the client (below).
- `spec_export` returns `error needs_approval`, unless the user approves in the client (below).
- The agent can still write `draft` and `reviewed` specs.

```
error needs_approval: config require_spec_review is on; the user must approve final specs with `airlock spec-approve demo`.
```

The person runs the command in a terminal:

```powershell
airlock spec-approve demo                # print the reviewed specs, change nothing
airlock spec-approve demo --prefix file-format/   # only topics that start with this text
airlock spec-approve demo --yes          # approve and publish
```

| Step | What the command does |
|---|---|
| Without `--yes` | Prints every latest spec with status `reviewed` (topic, version, title, body) and exits with code 1. It changes nothing |
| With `--yes` | Sets those specs to `final`, writes an audit row with the profile `person`, and publishes them |

Specs that fail the filter are skipped.

### Approval by the user in the client (elicitation)

When the MCP client supports elicitation (a prompt that the client shows to the user), the person does not need the terminal. With `require_spec_review` on:

- `spec_write` with `status=final` asks the user before it stores the spec.
- `spec_export` asks the user before it publishes. The prompt lists the specs that are `reviewed` or `final` and not yet published at that version.

The prompt shows the project, the question, and for each spec the topic, the version, the title and the first 700 characters of the text. It has one check box, `approve`. The prompt shows spec text only. It shows no provenance, no address and no note.

Example. The prompt for `spec_export` (the text is a placeholder):

```
Project demo: approve and publish 2 specs to the clean folder?

file-format/document/record-header v2 | Document record header
Every record starts with a fixed 12-byte header. ...

algorithm/checksum v1 | Record checksum
The checksum is the sum of all bytes ... (2400 characters)

[ ] approve  - Approve and publish these specs
```

The check box looks different in each client.

### Two protocol eras

The prompt is the same in both eras. The way it reaches the client is different. The server checks the protocol version of the session.

| Protocol | How the prompt works |
|---|---|
| Up to 2025-11-25 | The server sends an elicitation request while the tool call runs, and waits for the answer. |
| 2026-07-28 and later | A server may not send a request in the middle of a call. The tool returns an "input required" result with the same prompt. The client shows it to the user, then calls the tool again with the answer (`input_responses`) and a `request_state`. |

In the new era the tool runs again from the start and builds the same question. It stores nothing before the user has answered, so the second run is safe. The server accepts an answer only under a key that is a sha256 digest of the question text and the full text of the specs. The `request_state` must be the same digest. The digest does not hold any spec text. A forged `request_state`, an answer for another question, or a changed spec body gives no yes: the server asks again. A client can therefore not approve something other than what the prompt showed.

The rules for both eras:

- Only the answer `accept` with `approve` checked counts as a yes. `Decline`, `cancel`, an unchecked box, an error and a client without elicitation all give `error needs_approval`, as before. The same error text applies.
- A yes has the same effect as `airlock spec-approve --yes`. For `spec_export`, the `reviewed` specs become `final` and the export publishes them. For `spec_write`, the new spec is stored as `final`.
- A yes for `spec_export` approves only the exact specs that the prompt showed. If an agent writes a new version or a new topic while the prompt is open, that spec is not published. It waits for the next review, and the result line ends with `N from the prompt could not be published; review again` when a spec of the prompt was left out.
- airlock stores the approvals before it writes any file. If the export fails after that (for example, a disk error), the approved specs stay `final`.
- If no spec waits for approval, `spec_export` asks nothing and runs. It publishes no new spec, but it withdraws the published topics that are no longer final.
- The audit table gets the same row (`spec_approve`, profile `person`). For `spec_write`, the detail ends with `via elicitation`.
- The answer comes from the user of the client. No tool parameter can approve, so an agent cannot approve its own specs. Whether a client shows the prompt to the user, and does not answer it by itself, is the behaviour of the client.

Example. The agent calls `spec_write` with `status=final`, and the user accepts the prompt:

```
spec_write(topic="file-format/document/record-header", title="Document record header", body="...", sources="...", status="final")
spec 14 file-format/document/record-header v3 final
```

Example. The same call, and the user declines (or the client has no elicitation). Nothing is stored:

```
error needs_approval: config require_spec_review is on; the user must approve final specs with `airlock spec-approve demo`.
```


Examples of the output of the command (the text is the real layout; the spec text is a placeholder):

```
> airlock spec-approve demo
=== file-format/document/record-header v2 | Document record header
Every record starts with a fixed 12-byte header. ...

1 specs read above. Run again with --yes to approve and publish them.

> airlock spec-approve demo --yes
=== file-format/document/record-header v2 | Document record header
...
approved 1; published 1 specs to C:\Users\you\airlock-projects\demo\clean\specs

> airlock spec-approve demo --prefix algorithm/
no reviewed specs to approve

> airlock spec-approve nosuch
airlock: no project 'nosuch'
```

If a spec fails the filter at the publish step, the line ends with `; 1 failed the filter`. If a spec changes between the printout and the publish step, airlock does not publish it, and the line ends with `; 1 could not be published, review again`.

The printout also shows `final` specs that are not published at their latest version, so the person sees every spec that the command publishes. If nothing waits, `--yes` still runs the publish step, and it withdraws the topics that are no longer final.

The person reads the printed text. This is the human review step of the clean-room process.

## Publishing

`spec_export` in a dirty session publishes the latest version of each `final` topic under the prefix.

1. The filter runs again on each spec. A spec that fails is refused. If it was published earlier, it is withdrawn.
2. For each topic, airlock writes `clean\specs\<topic>.md`.
3. airlock writes `specs.json` and `audit-summary.md`.
4. Topics under the prefix that are no longer final are withdrawn. The file and the entry are removed, and empty folders are removed. airlock removes only regular files inside `clean\specs`. It does not follow a link out of the folder, and it never removes `specs.json` or `audit-summary.md`.

If a folder in `clean\specs` has the name `specs.json` or `audit-summary.md`, airlock cannot write the generated file. The export writes nothing and returns `error publish_conflict`. The same error comes when `specs.json` cannot be read or is not a valid index, when 2 specs need the same file, or when a spec file must also be a folder for another spec. In each case airlock checks all target paths before it writes the first file. Move or rename the folder, then export again.
5. Every write is atomic (temporary file, then replace).

A published file has a front matter:

```
---
topic: file-format/document/record-header
title: "Document record header"
version: 2
status: final
---
Every record starts with a fixed 12-byte header. All numbers are little-endian.
...
```

`specs.json`:

```json
{
 "specs": [
  {"topic": "algorithm/checksum", "title": "Checksum", "version": 2, "status": "final", "file": "algorithm/checksum.md"},
  {"topic": "file-format/document/record-header", "title": "Document record header", "version": 2, "status": "final", "file": "file-format/document/record-header.md"}
 ]
}
```

`audit-summary.md` holds the count of calls for each profile and tool and the date range:

```
# Audit summary

| profile | tool | calls |
|---|---|---|
| dirty | spec_export | 5 |
| dirty | spec_write | 9 |
| person | spec_approve | 2 |

Date range: 2026-11-05T09:12:04Z to 2026-11-09T16:40:31Z
```

The answer of `spec_export`:

```
published 2 specs to C:\Users\you\airlock-projects\demo\clean\specs, 1 not final and left out. Index: specs.json; audit-summary.md.
```

It can also say `N failed the filter and left out (topics)` and `N withdrawn`. Examples (the first two lines are real output of a test project; the third shows the filter text):

```
published 0 specs to C:\Users\you\airlock-projects\demo\clean\specs, 1 not final and left out, 1 withdrawn. Index: specs.json; audit-summary.md.
published 0 specs to C:\Users\you\airlock-projects\demo\clean\specs. Index: specs.json; audit-summary.md.
published 1 specs to C:\Users\you\airlock-projects\demo\clean\specs, 1 failed the filter and left out (algorithm/checksum). Index: specs.json; audit-summary.md.
```

The folder after two published topics:

```
clean\specs\
  specs.json
  audit-summary.md
  algorithm\
    checksum.md
  file-format\
    document\
      record-header.md
```

After the topic `algorithm/checksum` is withdrawn, the file `algorithm\checksum.md`, its entry in `specs.json` and the empty folder `algorithm\` are gone.

Provenance, addresses and notes never leave the index. The clean side reads only `clean\specs\`. It never opens `dirty\.airlock\`.

A clean `spec_read` refuses a published file that has more than one hard link, because a hard link could point at a dirty file. The path of a file comes from the index entry, never from the caller.

A clean session that calls `spec_export` gets only the count:

```
2 published specs in C:\Users\you\airlock-projects\demo\clean\specs.
```

Specs from an older filter version cannot slip through. At the start of the server, the clean map of every project whose purpose fails the filter is reset to `(not set yet)`. A dirty `project_open` renders the clean map again through the filter.

Example of the reset at the start of the server. A project has a purpose text that carries an address and fails the filter of the new version. The clean map shows the placeholder (the first and last lines are the real layout of the map; the purpose is a placeholder):

```
# demo (clean map)
## Purpose
(not set yet)
```

## The project purpose

The tool `project_describe` sets the purpose paragraph of the project map. Examples (the first answer is the real layout; the number is a placeholder):

```
project_describe(purpose="A desktop editor for the document format. The tool reads and writes records.")
purpose set (82 chars). Maps updated: C:\Users\you\airlock-projects\demo\dirty\PROJECT.md, C:\Users\you\airlock-projects\demo\clean\PROJECT.md.

project_describe(purpose="")
error empty_purpose: purpose is empty.

project_describe(purpose="<1600 characters>")
error too_long: purpose has 1600 characters, the limit is 1500.

project_describe(purpose="The loader at 0x00401230 reads the header.")
error spec_has_address: line 1 carries an address inside a binary's image ('The loader at 0x00401230 reads the header.'). allowed: the thing by role, no address.
``` The purpose goes through the same filter as a spec. The clean map drops a purpose that fails the filter. `clean\PROJECT.md` holds the project name, the purpose, and the published specs with topic, title, version and status. It holds no code, no addresses and no binary names.

## Deny-rule files

The folders still matter to the clients. `project_create` writes deny rules so that a client that is started in `clean\` cannot read the sibling `dirty\`.

| Client | File in `clean\` | What it denies | Shell blocked? |
|---|---|---|---|
| Claude Code | `.claude\settings.json` | `permissions.deny` with `Read` and `Edit` of `//<abs>/dirty/**`, the manifest `airlock-project.jsonc`, the data folder (logs), the original program folder and `config.jsonc`. The `//` prefix means an absolute path from the file system root, with forward slashes. The file also has a `PreToolUse` hook that runs `airlock guard` | The deny rules: no, `type` and `cat` on the path still work. The hook: narrowed, not closed (see [The guard hook](#the-guard-hook)) |
| OpenCode | `opencode.json` | `permission.external_directory` `{"*": "deny"}`. Blocks paths outside the launch folder, bash included | Yes, for paths outside the launch folder |
| Codex | `.codex\config.toml` | A permission profile `airlock-clean` with five `"deny"` entries: the dirty folder, the manifest `airlock-project.jsonc`, the data folder, the original program folder and the config file `config.jsonc`. The same profile gives read access to the file system root and write access to the workspace root | Yes. The sandbox enforces `deny` on every process it runs (see [The Codex profile](#the-codex-profile)) |

The five targets are the same for Claude Code and Codex. Claude Code gets a `Read` rule and an `Edit` rule for each target. Codex gets one `"deny"` entry for each target.

The dirty folder gets its own `.claude\settings.json` with `Edit(//<abs>/clean/**)`. The file tools of the dirty agent then cannot put text into `clean\`. Nothing reaches `clean\` outside the spec filter.

Rules for these files:

- Existing user files are never overwritten. The JSON files are merged and the user's entries win. The Codex file is left alone, unless it still starts with the first line that airlock wrote (see [The Codex profile](#the-codex-profile)).
- After the merge, airlock reads each JSON file back. A rule that is missing is reported as `deny rules not applied: <file>`, and not as written.
- A dirty `project_open` writes the rules and the hook again when the read-back shows one missing.
- Relative `..\dirty` rules are not used, because their resolution is not confirmed in all three clients.

A sample of the Claude Code file (absolute paths shortened). The `hooks` part is explained in the next section:

```json
{
  "permissions": {
    "deny": [
      "Read(//C:/Users/you/airlock-projects/demo/dirty/**)",
      "Edit(//C:/Users/you/airlock-projects/demo/dirty/**)",
      "Read(//C:/Users/you/airlock-projects/demo/airlock-project.jsonc)",
      "Edit(//C:/Users/you/airlock-projects/demo/airlock-project.jsonc)",
      "Read(//C:/Users/you/AppData/Roaming/airlock/config.jsonc)",
      "Edit(//C:/Users/you/AppData/Roaming/airlock/config.jsonc)",
      "Read(//C:/Users/you/AppData/Local/airlock/**)",
      "Edit(//C:/Users/you/AppData/Local/airlock/**)",
      "Read(//C:/work/target/**)",
      "Edit(//C:/work/target/**)"
    ]
  },
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash|PowerShell|Read|Grep|Glob|Edit|Write|NotebookEdit",
        "hooks": [
          {
            "type": "command",
            "command": "C:\\Users\\you\\airlock\\.venv\\Scripts\\python.exe",
            "args": [
              "-m", "airlock", "guard",
              "--deny-dir", "C:\\Users\\you\\airlock-projects\\demo\\dirty",
              "--deny-dir", "C:\\Users\\you\\AppData\\Local\\airlock",
              "--deny-dir", "C:\\work\\target",
              "--deny-file", "C:\\Users\\you\\airlock-projects\\demo\\airlock-project.jsonc",
              "--deny-file", "C:\\Users\\you\\AppData\\Roaming\\airlock\\config.jsonc"
            ],
            "timeout": 10
          }
        ]
      }
    ]
  }
}
```

The other files that `project_create` writes (output of the real code with placeholder paths). The OpenCode file:

```json
{
  "permission": {
    "external_directory": {
      "*": "deny"
    }
  }
}
```

The file `dirty\.claude\settings.json`, which keeps the file tools of the dirty agent out of `clean\`:

```json
{
  "permissions": {
    "deny": [
      "Edit(//C:/Users/you/airlock-projects/demo/clean/**)"
    ]
  }
}
```

Example of the merge rule. A user file `clean\.claude\settings.json` exists with its own entries. After `project_create`, the user entries stay first, the airlock rules follow, and a second run adds nothing (the `hooks` part is left out here):

```json
{
  "permissions": {
    "allow": ["Bash(ls)"],
    "deny": [
      "Read(secret)",
      "Read(//C:/Users/you/airlock-projects/demo/dirty/**)",
      "Edit(//C:/Users/you/airlock-projects/demo/dirty/**)",
      "Read(//C:/Users/you/airlock-projects/demo/airlock-project.jsonc)",
      "Edit(//C:/Users/you/airlock-projects/demo/airlock-project.jsonc)"
    ]
  }
}
```

### The guard hook

The deny rules of Claude Code cover its file tools, but not a shell. The `PreToolUse` hook adds a check before each call of `Bash`, `PowerShell`, `Read`, `Grep`, `Glob`, `Edit`, `Write` and `NotebookEdit`. The hook runs `airlock guard` with the same denied paths as the deny rules. See [CLI Reference](CLI-Reference#airlock-guard) for the flags and [MCP Client Setup](MCP-Client-Setup#the-claude-code-hook-airlock-guard) for the file shape.

What the hook blocks:

- A Bash or PowerShell command that names a denied path. The check handles Windows paths in any slash style and any case, relative paths and `..` (resolved against the folder of the session), the Git Bash forms `/d/...` and `/mnt/d/...`, `\\?\` prefixes, UNC admin shares, 8.3 short names, wildcards that can match a denied path and the PowerShell form `-Path:..\x`.
- A `Read`, `Edit`, `Write` or `NotebookEdit` call whose path is in a denied folder or is a denied file.
- A `Grep` or `Glob` call on such a path, or on a parent folder of a denied path.

Example. The clean agent tries to read the dirty folder with a shell command, and then with a file tool. Both calls are blocked, and the agent sees the line on stderr:

```
> type ..\dirty\notes.md
airlock guard: blocked, Bash reaches denied path c:/users/you/airlock-projects/demo/dirty. A clean session reads only the published specs.

> Read C:\Users\you\airlock-projects\demo\dirty\notes.md
airlock guard: blocked, Read reaches denied path c:/users/you/airlock-projects/demo/dirty. A clean session reads only the published specs.
```

Example. Calls that the hook allows: a read of `specs\file-format\header.md` in `clean\`, or the command `dir specs`. The hook prints nothing and the tool runs.

Rules of the hook:

- **It fails closed.** Input that is not JSON, an event with no `tool_input`, or an internal error blocks the call (exit code 2). The hook never exits with code 1, because Claude Code does not block on that code.
- **The merge replaces in place.** Your own hooks stay. The entry that airlock owns (`-m airlock guard` in `args`) is replaced, so a reinstall leaves one entry. A dirty `project_open` writes the entry again when the file differs.
- **It narrows Bash. It does not close it.** The hook reads the command text. A path that the command builds at run time passes, for example `p='di'+'rty'; cat ../$p/notes.md`, or an environment variable, or a script that the agent wrote earlier. The hook helps a clean agent that behaves. A real boundary is a separate OS user or sandbox (the Codex profile is one), or a clean session in a folder tree that does not contain `dirty\`.

### The Codex profile

The file follows the config reference of Codex. `default_permissions` names the profile. In `[permissions.airlock-clean.filesystem]`, each key is a path or a special token, and the value is `read`, `write` or `deny`. The key `":root" = "read"` is required, because the elevated Windows sandbox does not start without it. The key `":workspace_roots"` takes a table of sub-paths. The denied paths are plain absolute directory or file keys with forward slashes (no `/**`).

The Codex file:

```toml
# airlock: keep the clean session out of dirty data. Rewritten by airlock until you remove this line.
default_permissions = "airlock-clean"

[permissions.airlock-clean.filesystem]
":root" = "read"
":workspace_roots" = { "." = "write" }
"C:/Users/you/airlock-projects/demo/dirty" = "deny"
"C:/Users/you/airlock-projects/demo/airlock-project.jsonc" = "deny"
"C:/Users/you/AppData/Local/airlock" = "deny"
"C:/work/target" = "deny"
"C:/Users/you/AppData/Roaming/airlock/config.jsonc" = "deny"
```

- **Checked with `codex sandbox`** (Codex CLI 0.172.0, Windows). A shell read of a denied folder or file fails with `access denied`, and the workspace stays writable. The sandbox enforces `deny` on every process that it runs, so the profile covers shell commands too.
- **The first line is a marker.** airlock writes the file when it is missing, or when it still starts with the first line above. In that case each `project_create` writes it again. A file without that line is never changed. Remove the line to keep your own edits.
- **Codex must trust the folder.** Codex applies a project file `.codex\config.toml` only in a trusted folder. In a folder that is not trusted, the profile is ignored and the clean session can read the dirty folder. When airlock writes the deny rules (`project_create`, and a dirty `project_open` that finds the trust missing), it also adds the folder to your Codex config. The file is `config.toml` in the folder that `CODEX_HOME` names, or in `~\.codex`. airlock writes nothing when that folder does not exist (Codex is not installed). All other bytes of the file stay as they are. The entry is a table with the lower-case path of the clean folder, a comment line before it, and `trust_level = "trusted"`.
- **Check and repair.** `airlock doctor` prints a `[WARN ] codex trust` line for each project that has a Codex profile and no trust entry. `airlock doctor --fix` writes the entry and prints `[FIXED] codex trust`.
- **Not verified:** that Codex then loads the profile in every version of Codex. `codex sandbox` ignores the project file. The check of the sandbox used the same table on the command line.

Example. The entry that airlock adds to the Codex config of the user (the path is a placeholder):

```toml
# airlock: Codex applies the clean folder's .codex/config.toml only when the folder is trusted.
[projects.'c:\users\you\airlock-projects\demo\clean']
trust_level = "trusted"
```

Example. You add the path `"C:/work/notes" = "deny"` and delete the first line of the file. The next `project_create` leaves the file as it is. If you keep the first line, the next `project_create` writes the file again and the added path is lost.

## The audit trail

The table `audit` is append-only. Each row has the time, the profile (the role of the session, or `person` for `spec-approve`), the tool, a digest of the arguments, the result kind and a detail such as `file-format/document/record-header v2 final`.

| Event | Rows written |
|---|---|
| `spec_write` | One row. Result kind `ok` or `unchanged` |
| `spec_export` | One row for each published spec (`published`), and one summary row |
| `airlock spec-approve --yes` | One row for each approved spec, with profile `person` |
| An accepted prompt in the client | The same row (`spec_approve`, profile `person`). The detail ends with `via elicitation` |

Example. The `audit` rows after four `spec_write` calls (one unchanged), one `spec_export` and one `spec-approve --yes` (rows 1 to 6 are real rows of a test project; rows 7 and 8 show the layout of an approval row, which has the profile `person`: row 7 is from the CLI, row 8 from a prompt in the client):

```sql
SELECT id, profile, tool, result_kind, detail FROM audit ORDER BY id;
```

| id | profile | tool | result_kind | detail |
|---|---|---|---|---|
| 1 | dirty | spec_write | ok | fmt/header v1 draft |
| 2 | dirty | spec_write | unchanged | fmt/header v1 |
| 3 | dirty | spec_write | ok | fmt/header v2 reviewed |
| 4 | dirty | spec_write | ok | fmt/a v1 final |
| 5 | dirty | spec_export | published | fmt/a v1 |
| 6 | dirty | spec_export | ok | published 1 withdrawn 0 skipped 1 |
| 7 | person | spec_approve | approved | file-format/document/record-header v2 |
| 8 | person | spec_approve | approved | file-format/document/record-header v3 via elicitation |

Clean sessions never open the index, so their reads are not logged there. Audit of all tool calls is a stated goal of the design. The current code writes spec writes, publishes and approvals.

## A worked two-team example

A small company must read and write the files of an old desktop program. Team D (dirty) analyses the program. Team C (clean) writes the new reader.

### Setup

1. The lead registers `airlock serve` in the MCP client of each team.
2. The lead sets `require_spec_review` to `true`, because a lawyer wants a person to read each spec:

```powershell
airlock config --set require_spec_review true
```

### Team D, session 1 (dirty)

1. Agent D: `projects` shows no project.
2. Agent D: `program_scan(path="C:\work\oldapp")` shows options A to D.
3. The user picks B and the name `oldapp`. Agent D calls `project_create(path="C:\work\oldapp", name="oldapp", option="B")`.
4. The queue runs. Agent D follows it with `index_status` and works on binaries as they become `ready`.
5. Agent D finds the file reader with `strings`, `function` and `xrefs`, and records findings with `annotate`.

### Team D writes specs

Agent D writes one spec for each topic as prose and tables:

```
spec_write(topic="file-format/document/record-header", title="Document record header",
           body="... table of fields ...", sources="decompile:oldapp.exe!LoadRecord",
           status="draft")
spec 1 file-format/document/record-header v1 draft
```

A rejected attempt, with the fix:

```
spec_write(topic="algorithm/checksum", ..., body="... for (i = 0; i < n; i++) sum += buf[i]; ...")
error spec_has_code: line 3 is a one-line code block ('for (i = 0; i < n; i++) sum += buf[i];'). ...
```

Agent D rewrites the line: "The checksum is the sum of all payload bytes, modulo 65536."

When the draft is complete, a reviewer on team D reads it and agent D sets the status to `reviewed`:

```
spec_write(topic="file-format/document/record-header", title="Document record header",
           body="...", sources="decompile:oldapp.exe!LoadRecord", status="reviewed")
spec 2 file-format/document/record-header v2 reviewed
```

An attempt to set `final` is refused:

```
error needs_approval: config require_spec_review is on; the user must approve final specs with `airlock spec-approve oldapp`.
```

### The review step

The lawyer or the lead runs:

```powershell
airlock spec-approve oldapp
```

The command prints each reviewed spec and ends with `1 specs read above. Run again with --yes to approve and publish them.` After the person has read the text:

```powershell
airlock spec-approve oldapp --yes
approved 1; published 1 specs to C:\Users\you\airlock-projects\oldapp\clean\specs
```

### Team C (clean), a new conversation

The clean agent must start in a new conversation. The team opens the MCP client in the `clean\` folder of the project. The deny-rule files in this folder keep the client's file tools out of `dirty\`.

1. Agent C: `projects`:

```
oldapp | specs 1
```

2. Agent C: `project_open(name="oldapp", role="clean")`:

```
session clean for oldapp: write the implementation under C:\Users\you\airlock-projects\oldapp\clean; Specs: 1 published in C:\Users\you\airlock-projects\oldapp\clean\specs
```

3. Agent C: `spec_list` and `spec_read(topic="file-format/document/record-header")`.
4. Agent C writes the new reader in `clean\` from the spec. Agent C can call no tool that shows code.
5. If a spec is not clear, team C asks team D for a better spec. Questions travel as spec requests, never as code.

### Later changes

- Team D finds a mistake and writes version 3 of the spec with status `reviewed`. After `spec-approve --yes` the published file is version 3.
- If team D sets a topic back to `draft`, the next `spec_export` withdraws the published file.
- The audit summary in `clean\specs\audit-summary.md` shows how many writes and publishes took place.

## Checklist for a team

- The two sides use two separate conversations (and preferably two people or teams).
- The dirty agent never writes into `clean\`. The deny rules stop it.
- The clean agent starts a new session. It calls `project_open` with `clean` first.
- Specs describe formats and behaviour in prose and tables. They hold no code and no addresses.
- A person reads the specs before publication (`require_spec_review`).
- Keep `clean\` as a git repository of the new implementation. Never commit `dirty\.airlock\`.
- Keep the audit summary with the project records.

## Legal note

This is information, not legal advice. Ask a lawyer about your case.

EU Directive 2009/24/EC, Article 6, permits decompilation where it is indispensable to obtain the information necessary to achieve the interoperability of an independently created program. The information must not be readily available. The decompilation must be confined to the parts of the original program that are necessary for interoperability. Article 8 makes contract terms that conflict with Article 6 null and void.

Interoperability with file formats is the main use case of airlock. Other jurisdictions have other rules. The clean-room method documents the independence of the new work. airlock gives tools for the method. It does not give a legal result.

## See also

- [Sessions and Projects](Sessions-and-Projects)
- [Tools Specifications](Tools-Specifications)
- [MCP Client Setup](MCP-Client-Setup)
- [Output Conventions](Output-Conventions)
- [Legal and FAQ](Legal-and-FAQ)
