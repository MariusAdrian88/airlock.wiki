The set `map` gives the agent a view of the whole program: purpose, features, call chains and graphs. The set `admin` creates and opens projects, shows the analysis state and groups the functions into subsystems.

Samples use placeholder values. See [Tools-Overview](Tools-Overview) for the set model, [Sessions-and-Projects](Sessions-and-Projects) for the session model, [Storage-and-Index](Storage-and-Index) for the files, and [Troubleshooting](Troubleshooting) for the error codes.

## Common behaviour

- **Role.** `overview`, `project_describe`, `features`, `feature`, `feature_define`, `path`, `graph_export`, `function_map`, `cluster_label`, `reindex` and `frontier` need a project bound to the session. They are not clean-safe. A clean session gets `error wrong_role`.

```
overview()
error unbound: no project is open. projects: demo, other.

features()
error wrong_role: features is not available in a clean-room session (clean tools: spec_read, spec_list, spec_export).
```
- **Unbound sessions.** Before a project is bound, only `projects`, `project_open`, `project_create`, `program_scan` and `project_info` work. The tool `index_status` is always on, but it needs a bound session like the other tools.
- **Always-on tools.** `index_status`, `program_scan`, `project_create`, `projects`, `project_open` and `project_info` cannot be disabled.
- **Budget and paging.** The default budget is `token_budget` (2000 tokens). `budget=` overrides it for one call (`max_budget` caps it). A cut result ends with `… N more lines. cursor=<id>`.
- **Writes of these tools.** `project_describe`, `feature_define` and `cluster_label` write agent data into the index and rewrite the project maps `PROJECT.md` in `dirty\` and `clean\`. `reindex` rebuilds derived data and rewrites the same maps. These tools do not change the Ghidra project and do not need `allow_writes`.
- **Background jobs.** `reindex` starts a job and returns a job id. `index_status` shows the progress of the job. Jobs run one at a time.

## Set map

### overview

Returns the project map: purpose, binaries, relations, features with coverage, subsystems, knowledge, frontier and where to write.

Set: map. Flags: none (dirty session only).

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `cursor` | string | empty | Continue a cut result. |
| `budget` | integer | 0 | Token budget. 0 means the default. |

The map has these sections, in this order: `Purpose`, `Binaries`, `Relations`, `Features`, `Subsystems`, `Knowledge`, `Frontier`, `Where to write`. A `Frameworks` section is inserted before `Features` when the program uses a known framework. It lists the tools for that framework and, when a tool is hidden by the configuration, the `airlock config --set` command that shows it. The Frontier section lists the first 10 functions of the ranking of the tool `frontier`: functions that still have a Ghidra default name and that other functions call often, with the strings and imports that hint at their purpose. Each line carries identifiers for the next call.

Example 1, the full map. The text is cut here. Each `<...>` is a placeholder:

```
overview()
```

```
## Purpose
A document editor.
source <program folder> | root app.exe | option B
## Binaries
app.exe | core | ready | code 1.2MB | functions 120/2310 named | msvc | main program
plugin.dll | own_plugin | ready | code 240KB | functions 3/410 named | msvc | plugin: exports PlugOpen; used by app.exe
## Relations
app.exe -> plugin.dll: 2 imports
plugin.dll -> app.exe: 1 imports
## Features
open-document [agent] | Open a document | seeds 5, total 14 | named 3 of 14 (21%)
## Subsystems
coverage: 237 visible functions (runtime excluded: 0 in 0 clusters); unclassified 7 = 3% of the 237 visible functions (misc and util count in the total)
C1 config  5 fns (0 named)  key: app.exe!Boot 0x00001000, app.exe!Menu 0x00001400  → C3 2  features: open-document
C3 file-io  3 fns (0 named)  key: app.exe!Read 0x00001300, app.exe!Parse 0x00001200  → C1 2
util  1 fns (0 named)  key: app.exe!util_log 0x00001700  → M1 20, → C2 2
## Knowledge
notes 0 | specs 0 | published specs 0 | open questions 0
recently named: none yet
Detail: spec_list, annotate(...) adds notes; a feature key is a topic prefix.
## Frontier
FUN_00001700 (0x00001700) in app.exe | 21 callers
FUN_00001100 (0x00001100) in app.exe | 1 caller | "brew.cfg"
FUN_00001300 (0x00001300) in app.exe | 2 callers | calls ReadFile
## Where to write
Your own files: <project>\dirty\work (create it). Never write inside <project>\dirty\.airlock.
Names, types, comments: rename / retype / comment / annotate (they update Ghidra).
Specs for the clean side: spec_write(topic, ...). Features: feature_define. Purpose: project_describe.
```

The section `Purpose` shows `(not set)` until `project_describe` sets it. The `Features` section shows `(no features derived yet. They appear when a binary is ready.)` until a binary is ready. The section `Frameworks` appears before `Features` when the program uses a known framework.

Example 2, a bigger budget:

```
overview(budget=6000)
```

Example 3, a small budget. The map is cut, and a call with the cursor shows the rest:

```
overview(budget=300)
overview(cursor="c_42d1")
```

```
## Purpose
A document editor.
...
… 38 more lines. cursor=c_42d1
```

```
## Features
...
```

Example 4, the error line of a cursor:

```
overview(cursor="c_zz")
error bad_cursor: cursor 'c_zz' is unknown or expired.
```

Errors: `unbound`, `wrong_role`, `bad_cursor`.

### project_describe

Sets the purpose paragraph of the project map. The text must say what the program does and must contain no binary names or addresses.

Set: map. Flags: none (dirty session only).

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `purpose` | string | empty | The purpose text. Whitespace is joined. At most 1500 characters. |

The tool checks the text with the clean-room filter. A text that holds code, addresses or other protected content is refused. On success it rewrites both `PROJECT.md` files.

Example:

```
project_describe(purpose="A document editor. It opens, edits and saves text documents in a binary format.")
```

```
purpose set (86 chars). Maps updated: <project>\dirty\PROJECT.md, <project>\clean\PROJECT.md.
```

Example 2, the error lines. The filter refuses code. The reason and the first bad line are in the answer:

```
project_describe(purpose="")
error empty_purpose: purpose is empty.

project_describe(purpose="<1600 characters>")
error too_long: purpose has 1599 characters, the limit is 1500.

project_describe(purpose="int x = foo(a, b); return x;")
error spec_has_code: line 1 is an assignment statement ('int x = foo(a, b); return x;'). allowed: prose and field/offset/size/meaning tables.
```

Errors: `empty_purpose`, `too_long`, `unbound`, and the filter refusal lines (the reason is in the line).

### features

Lists the features of the program with entry-point counts and coverage. Features are derived from the call graph and from evidence such as strings, menus, dialogs and exports. You can also define your own with `feature_define`.

Set: map. Flags: none (dirty session only).

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `refresh` | boolean | false | Derive the automatic features again. The tool also derives them when the index has none or when they are stale. |
| `cursor` | string | empty | Continue a cut result. |
| `budget` | integer | 0 | Token budget. |

Line format: `<key> [agent] | <title> | <size> | <coverage>`. The tag `[agent]` marks a feature that the agent defined.

Example 1:

```
features()
```

```
open-document | Open a document | seeds 5, total 14 in 2 binaries | named 3 of 14 (21%)
save-document [agent] | Save a document | seeds 6, total 6 in 1 binary | named 6 of 6 (100%)
```

The size text is `seeds <n>, total <n>` and `in <n> binaries` when the feature has entry points in more than one binary. A list that the tool had to cut reads `seeds 41, total at least 2100, ranked top 1500 listed (cap 1500)`.

Example 2, derive again after many renames:

```
features(refresh=true)
```

The output has the same form. If no feature exists yet the answer is `no features yet. They are derived when a binary is ready.`

Example 3, a page with a small budget, and the next page:

```
features(budget=100)
features(cursor="c_5d20")
```

```
open-document | Open a document | seeds 5, total 14 in 2 binaries | named 3 of 14 (21%)
… 1 more lines. cursor=c_5d20
```

Errors: `unbound`, `bad_cursor`.

```
features(cursor="c_zz")
error bad_cursor: cursor 'c_zz' is unknown or expired.
```

### feature

Lists the entry points of one feature: binary, function, address, name state, reason and evidence. Seed functions come first.

Set: map. Flags: none (dirty session only).

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `key` | string | empty | The feature key (lower case). Required. |
| `depth` | integer | 0 | 0 shows seed functions only. 1 or 2 add callers of the seeds (maximum 2). |
| `binary` | string | empty | Show only the entry points in this binary. |
| `limit` | integer | 40 | Entry lines per page. |
| `cursor` | string | empty | Continue a cut result. |
| `budget` | integer | 0 | Token budget. |

The header lines give the counts (seeds and callers), the binaries, what depth is shown, the evidence and the topics. Entry lines are `binary | name (address) | name state | reason | evidence`. The head line ends with `named <n> of <total> (<percent>%)`.

Example 1, seeds only:

```
feature(key="open-document")
```

```
feature open-document: Open a document | 14 entry points (seeds 5, callers 9) in 2 binaries; named 3 of 14 (21%)
by binary: app.exe 12 (seeds 4), plugin.dll 2 (seeds 1)
showing depth 0 only: 5 seeds; depth=1 adds callers (6 more)
topics: open-document | notes 0 | specs 0 | ranked by depth, evidence, binary. Next: function(binary, target), rename/annotate, spec_write(topic)
app.exe | OpenFile (0x00401200) | user | menu File > Open | id 0x0e101
```

Example 2, with callers, in one binary:

```
feature(key="file-io", depth=1, binary="app.exe", limit=5)
```

```
feature file-io [agent]: File I/O | 1 entry point (seeds 1, callers 0) in 1 binary; named 0 of 1 (0%)
by binary: app.exe 1 (seeds 1)
showing depth 0-1: 1 entry points in app.exe
topics: file-io | notes 0 | specs 0 | ranked by depth, evidence, binary. Next: function(binary, target), rename/annotate, spec_write(topic)
app.exe | Read (0x00001300) | auto | test | agent
```

The line `showing depth 0-1` shows that the callers of the seeds are included. The parameter `limit` sets the entry lines per page. A cut result ends with a cursor line, and `feature(cursor="<id>")` shows the next page.

Example 3, an unknown key:

```
feature(key="open-doc")
```

```
error not_found: no feature 'open-doc' (have: open-document, save-document).
```

Example 4, a binary that does not exist, and a bad cursor:

```
feature(key="file-io", binary="zz")
error not_found: no binary 'zz' (have: app.exe, plug.dll).

feature(cursor="c_zz")
error bad_cursor: cursor 'c_zz' is unknown or expired.
```

Errors: `not_found` (unknown feature or binary), `unbound`, `bad_cursor`.

### feature_define

Adds a feature or refines one by key, title, functions and topics.

Set: map. Flags: none (dirty session only).

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `key` | string | required | Lower case letters, digits and `- : _ .`, at most 48 characters, starting with a letter or digit. Example `open-project-file`. |
| `title` | string | empty | The title. Required for a new feature. For an existing feature, empty keeps the old title. |
| `functions` | string | empty | Comma or newline separated list of functions (`binary!name` or address). They become seed entry points with the reason `agent: <title>`. |
| `topics` | string | empty | Comma separated topics. Empty keeps the old topics. |

Example 1, a new feature:

```
feature_define(key="save-document", title="Save a document", functions="app.exe!SaveFile, 0x00401400", topics="file-io")
```

```
feature save-document defined: Save a document | 2 functions added, 2 entry points.
```

Example 2, add a function to it:

```
feature_define(key="save-document", functions="CDoc::OnSave")
```

```
feature save-document updated: Save a document | 1 function added, 3 entry points.
```

Example 3, change the title and the topics of the feature. A call with no new function does not add entry points:

```
feature_define(key="save-document", title="Save and export", topics="file-io, export")
```

Example 4, the error lines:

```
feature_define(key="Save Doc")
error bad_key: 'save doc' is not a feature key (lowercase letters, digits and - : _ ., e.g. open-project-file).

feature_define(key="new-one")
error need_title: new feature 'new-one' needs a title.

feature_define(key="x2", title="X", functions="nothing_named")
error not_found: no function or import named 'nothing_named' in 2 ready binaries.

feature_define(key="x1", title="X", functions="Main")
error ambiguous: 'Main' matches 2 functions: host.exe!Main 0x00401000, tool.exe!Main 0x00501000.

feature_define(key="x3", title="X", functions="KERNEL32!ReadFile")
error bad_target: 'KERNEL32!ReadFile' is an import (KERNEL32!ReadFile) with no code of its own, but this tool takes a function name or address.
```

Errors: `bad_key`, `need_title`, `not_found`, `ambiguous`, `bad_target` (an import), `unbound`.

### path

Finds the shortest call chains between two points across binaries. A point is a function, an import, a quoted string, a feature key or a cluster id.

Set: map. Flags: none (dirty session only).

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `from` | string | empty | Start. Required. The JSON name is `from`. |
| `to` | string | empty | End. Required. |
| `k` | integer | 3 | Number of chains to show, 1 to 10. |
| `max_depth` | integer | 8 | Longest chain in hops, 1 to 30. |
| `cursor` | string | empty | Continue a cut result or show more chains. |
| `budget` | integer | 0 | Token budget. |

A quoted string (`"open failed"`) means the functions that use the string. A feature key or a cluster id means all of its functions as one endpoint. Each step shows the call site (`call at 0xaddr`). A step through a function pointer is marked `(via pointer)`. A chain that passes a utility or runtime cluster is marked `[via util]` or `[via runtime]`. The tool also computes up to 7 more chains than `k` and serves them through the cursor.

Facts the tool reports in the head line: when no chain exists within `max_depth` but a longer one does, the tool raises `max_depth` and says `(max_depth 8 -> 11)`. When `from` is an import (an import has no callees), it swaps both ends and says so.

Example 1, two functions. The tool shows the shortest chain and the next chain with `also <n> hops`:

```
path(from="Boot", to="Read")
```

```
path Boot → Read, 3 hops
→ [app.exe] Boot 0x00001000
→ [app.exe] Load 0x00001100   call at 0x00001010
→ [app.exe] Parse 0x00001200   call at 0x00001110
→ [app.exe] Read 0x00001300   call at 0x00001210
also 4 hops
→ [app.exe] Boot 0x00001000
→ [app.exe] Menu 0x00001400   call at 0x00001010
→ [app.exe] Open 0x00001500   call at 0x00001410
→ [app.exe] Parse 0x00001200   call at 0x00001510
→ [app.exe] Read 0x00001300   call at 0x00001210
```

Example 2, one chain with `k=1`. The head line counts the other chains and gives a cursor. The next call shows them:

```
path(from="Boot", to="Read", k=1)
path(cursor="c_c4fe")
```

```
path Boot → Read, 3 hops (1 more paths: cursor=c_c4fe)
→ [app.exe] Boot 0x00001000
→ [app.exe] Load 0x00001100   call at 0x00001010
→ [app.exe] Parse 0x00001200   call at 0x00001110
→ [app.exe] Read 0x00001300   call at 0x00001210
… 6 more lines. cursor=c_c4fe
```

Example 3, a quoted string to an import. The chain ends in the import:

```
path(from="\"brew.cfg\"", to="KERNEL32!ReadFile", k=2)
```

```
path "brew.cfg" (string, exact match, 1 function) → KERNEL32!ReadFile (import KERNEL32!ReadFile, 1 node), 3 hops
→ [app.exe] Load 0x00001100
→ [app.exe] Parse 0x00001200   call at 0x00001110
→ [app.exe] Read 0x00001300   call at 0x00001210
→ import KERNEL32!ReadFile   call at 0x00001320
```

Example 4, an import as the start. An import has no callees, so the tool swaps both ends and says so:

```
path(from="KERNEL32!ReadFile", to="Boot")
```

```
path Boot → KERNEL32!ReadFile (import KERNEL32!ReadFile, 1 node), 4 hops (from and to swapped: an import has no callees)
→ [app.exe] Boot 0x00001000
→ [app.exe] Load 0x00001100   call at 0x00001010
→ [app.exe] Parse 0x00001200   call at 0x00001110
→ [app.exe] Read 0x00001300   call at 0x00001210
→ import KERNEL32!ReadFile   call at 0x00001320
also 5 hops
...
```

Example 5, a chain across two binaries:

```
path(from="Boot", to="plug_inner", k=1)
```

```
path Boot → plug_inner, 4 hops (1 more paths: cursor=c_9a01)
→ [app.exe] Boot 0x00001000
→ [app.exe] Load 0x00001100   call at 0x00001010
→ [app.exe] Parse 0x00001200   call at 0x00001110
→ [plug.dll] plug_open 0x00001000   call at 0x00001240
→ [plug.dll] plug_inner 0x00001100   call at 0x00001010
```

Example 6, a feature key and a cluster id as endpoints. A feature or a cluster is one endpoint that holds all of its functions:

```
path(from="odd", to="file-io", k=1)
path(from="C1", to="C3", k=1)
```

```
path odd → file-io, 2 hops
→ [app.exe] Load 0x00001100
→ [app.exe] Parse 0x00001200   call at 0x00001110
→ [app.exe] Read 0x00001300   call at 0x00001210
```

```
path C1 → C3, 1 hops (7 more paths: cursor=c_d360)
→ [app.exe] Load 0x00001100
→ [app.exe] Parse 0x00001200   call at 0x00001110
… 29 more lines. cursor=c_d360
```

Example 7, a name that matches functions in two binaries. The tool uses all of them as one endpoint and says so. A name with a binary uses one function:

```
path(from="dup_fn", to="Read")
path(from="app.exe!dup_fn", to="Read")
```

```
path dup_fn (2 functions in 2 binaries) → Read, 1 hops
→ [app.exe] dup_fn 0x00001c00
→ [app.exe] Read 0x00001300   call at 0x00001c10
```

Example 8, `max_depth`. With a value that is too small the tool raises it when a longer chain exists. The head line says so:

```
path(from="Boot", to="Read", max_depth=2)
```

```
path Boot → Read, 3 hops (max_depth 2 -> 3)
→ [app.exe] Boot 0x00001000
→ [app.exe] Load 0x00001100   call at 0x00001010
→ [app.exe] Parse 0x00001200   call at 0x00001110
→ [app.exe] Read 0x00001300   call at 0x00001210
```

Example 9, a small budget. The chains are cut and a cursor shows the rest:

```
path(from="Boot", to="Read", k=3, budget=100)
```

```
path Boot → Read, 3 hops (cut by budget: cursor=c_a20d)
→ [app.exe] Boot 0x00001000
→ [app.exe] Load 0x00001100   call at 0x00001010
→ [app.exe] Parse 0x00001200   call at 0x00001110
→ [app.exe] Read 0x00001300   call at 0x00001210
also 4 hops
→ [app.exe] Boot 0x00001000
→ [app.exe] Menu 0x00001400   call at 0x00001010
→ [app.exe] Open 0x00001500   call at 0x00001410
… 2 more lines. cursor=c_a20d
```

The marks `[via util]` and `[via runtime]` follow the hop count of a chain that passes a utility or runtime cluster. A step through a function pointer ends with `(via pointer)`, and its call site reads `ref at 0x...`.

Example 10, the error lines:

```
path(from="AppLog", to="Boot")
error no_path: no call chain from AppLog to Boot within 8 hops. Calls through function pointers are not in the graph.

path(from="Boot", to="DeepLeaf", max_depth=30)
error no_path: no call chain from Boot to DeepLeaf within 30 hops. A chain of 41 hops exists.

path(from="", to="Read")
error bad_args: from and to are required.

path(from="nothing_named_so", to="Read")
error not_found: no function, import, feature, cluster or string 'nothing_named_so'.

path(cursor="c_nope")
error bad_cursor: cursor 'c_nope' is unknown or expired.
```

The error `not_ready` has this line: `error not_ready: no analysed binary outside the runtime group.`

Errors: `bad_args` (`from` or `to` empty), `no_path`, `not_ready` (no analysed binary), `not_found`, `unbound`, `bad_cursor`. A name that matches several functions is not an error here (Example 7).

### graph_export

Writes a graph file for the user and returns the file path. It does not return the graph unless you ask.

Set: map. Flags: none (dirty session only).

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `scope` | string | required | `binaries`, `subsystems`, `cluster:C3`, `feature:<key>` or `path:<from>-><to>`. |
| `format` | string | `mermaid` | `mermaid`, `dot` or `graphml`. |
| `inline` | boolean | false | Also return the graph text, when it fits the budget. |
| `budget` | integer | 0 | Token budget for the inline text. |

The file goes to `<project>\dirty\diagrams\`. The extension is `.md` for Mermaid, `.dot` or `.graphml`. A large graph is capped, and the line says how many nodes were summarised.

Example 1:

```
graph_export(scope="subsystems")
```

```
wrote <project>\dirty\diagrams\subsystems.md (mermaid, 18 nodes, 31 edges)
```

Example 2, a path in DOT format:

```
graph_export(scope="path:Startup->ShowError", format="dot")
```

```
wrote <project>\dirty\diagrams\path-startup-showerror.dot (dot, 4 nodes, 3 edges)
```

The file name is the scope as a slug: `subsystems.md`, `binaries.md`, `cluster-c3.dot`, `feature-open-document.md`, `path-boot-read.dot`.

Example 3, a feature with the text in the answer:

```
graph_export(scope="feature:open-document", inline=true)
```

```
wrote <project>\dirty\diagrams\feature-open-document.md (mermaid, 9 nodes, 11 edges)
graph TD
  ...
```

If the graph is bigger than the budget the answer is the first line plus `inline omitted: the graph is larger than the response budget.`

Example 4, the scopes `binaries` and `cluster:<id>`, and the format `graphml`:

```
graph_export(scope="binaries", format="graphml", inline=true)
```

```
wrote <project>\dirty\diagrams\binaries.graphml (graphml, 2 nodes, 2 edges)
<?xml version="1.0" encoding="UTF-8"?>
<graphml xmlns="http://graphml.graphdrawing.org/xmlns">
  <key id="label" for="node" attr.name="label" attr.type="string"/>
  <key id="weight" for="edge" attr.name="label" attr.type="string"/>
  <graph id="G" edgedefault="directed">
    <node id="b1"><data key="label">app.exe</data></node>
    <node id="b2"><data key="label">plug.dll</data></node>
    <edge id="e0" source="b1" target="b2"><data key="weight">2</data></edge>
    <edge id="e1" source="b2" target="b1"><data key="weight">1</data></edge>
  </graph>
</graphml>
```

```
graph_export(scope="cluster:C3", format="dot", inline=true)
```

```
wrote <project>\dirty\diagrams\cluster-c3.dot (dot, 3 nodes, 2 edges)
digraph "cluster C3" {
  rankdir=LR;
  node [shape=box];
  "f3" [label="app.exe!Read 0x1300"];
  "f2" [label="app.exe!Parse 0x1200"];
  "f12" [label="app.exe!dup_fn 0x1c00"];
  "f2" -> "f3" [label="1"];
  "f12" -> "f3" [label="1"];
}
```

Example 5, a path in Mermaid with the text in the answer, and a large graph. A large graph is capped. The line says how many nodes the tool summarised:

```
graph_export(scope="path:Boot->Read", inline=true)
```

```
wrote <project>\dirty\diagrams\path-boot-read.md (mermaid, 6 nodes, 6 edges)
flowchart LR
  n_f0["app.exe!Boot 0x1000"]
  n_f1["app.exe!Load 0x1100"]
  ...
  n_f0 -->|0x1010| n_f1
  ...
```

```
graph_export(scope="feature:bulk")
wrote <project>\dirty\diagrams\feature-bulk.md (mermaid, 150 nodes, 149 edges, 52 more nodes summarised)

graph_export(scope="feature:bulk", inline=true, budget=100)
wrote <project>\dirty\diagrams\feature-bulk.md (mermaid, 150 nodes, 149 edges, 52 more nodes summarised)
inline omitted: the graph is larger than the response budget.
```

Example 6, the error lines:

```
graph_export(scope="binaries", format="svg")
error bad_args: format 'svg' is not one of mermaid, dot, graphml.

graph_export(scope="bogus")
error bad_args: unknown scope 'bogus' (scopes: binaries, subsystems, cluster:C3, feature:<key>, path:<from>-><to>).

graph_export(scope="feature:nope")
error not_found: no feature 'nope' (have: bulk, file-io, odd).

graph_export(scope="cluster:C99")
error not_found: no cluster 'C99' (have: C1, C2, C3, C4, M1, M2, util).

graph_export(scope="path:AppLog->Boot")
error no_path: no call chain from AppLog to Boot within 8 hops.
```

Errors: `bad_args` (unknown format or scope; the line lists the scopes), `not_found`, `no_path`, `unbound`.

The config key `mermaid` (default `false`) writes Mermaid charts of the binaries, the subsystems and each feature after every map update. See [Configuration](Configuration).

## Set admin

### program_scan

Scans a program folder or one executable without Ghidra. It shows the file groups, the analysis options A to D with time estimates, and a recommendation.

Set: admin. Flags: always_on. Works in an unbound session.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `path` | string | required | A program folder or an executable. |
| `root_exe` | string | empty | The main executable, when the scan cannot decide. |

The first line has the folder, the counts of PE and data files, and the root executable with the reason. When several candidates are close, the line says `root unclear` and names them. Then follow the options, one line each: `<key>. <label> | <files> files | <code size> code | <time> | largest (added): <names>`.

| Option | Label | Contains |
|---|---|---|
| A | Core | The root executable and its core files. |
| B | Core + own plugins | A plus the plugins of the program. |
| C | + third party | B plus third-party files. |
| D | Everything | C plus separate executables. |

An option is shown as `omitted` with a reason when no file belongs to it. Further lines report .NET hosts, ReadyToRun and NativeAOT files, the runtime group (not analysed by default), the system DLLs and a summary of data files. The last line is `recommended: B (own plugins present)`.

Example 1, a folder:

```
program_scan(path="C:\programs\app")
```

```
C:\programs\app | 3 PE, 5 data | root: app.exe (<reason>)
A. Core | 1 files | 1.2 MB code | ~4 min | largest (added): app.exe
B. Core + own plugins | 3 files | 1.5 MB code | ~6 min | largest (added): plugin.dll, helper.dll
C. + third party | omitted: no third-party files found
D. Everything | omitted: no separate executables found
data: .dat 4 (2.0 MB), .ini 1 (0.0 MB)
recommended: B (own plugins present)
```

Example 2, one executable:

```
program_scan(path="C:\programs\app\app.exe")
```

Example 3, choose the root executable:

```
program_scan(path="C:\programs\suite", root_exe="editor.exe")
```

Example 4, a program with all four options. Each option adds one group of files. The file names and sizes are placeholders:

```
program_scan(path="C:\programs\app")
```

```
C:\programs\app | 5 PE, 2 data | root: app.exe (largest executable)
A. Core | 2 files | 4.0 MB code | ~4 min | largest (added): app.exe, core.dll
B. Core + own plugins | 3 files | 6.0 MB code | ~5 min | largest (added): plug.dll
C. + third party | 4 files | 8.0 MB code | ~12 min | largest (added): vendor.dll
D. Everything | 5 files | 10.0 MB code | ~13 min | largest (added): helper.exe
recommended: B (own plugins present)
```

Option A has the root executable and the files of its core. Option B adds `plug.dll`, a plugin of the same vendor. Option C adds `vendor.dll`, a file of a third party. Option D adds `helper.exe`, a separate executable. The numbers count the files of the option, not only the added files.

Example 5, a root that is not clear. The first line names the candidates. The call with `root_exe` in Example 3 solves it:

```
program_scan(path="C:\programs\suite")
```

```
C:\programs\suite | 4 PE, 2 data | root unclear: app.exe (score 1: largest code), core.dll (score 1: largest code), tools.exe (score 1: largest code) — root_exe= picks one
A. Core | 1 files | 0.0 MB code | ~6 s | largest (added): -
B. Core + own plugins | omitted: no own plugins found
C. + third party | omitted: no third-party files found
D. Everything | 4 files | 0.0 MB code | ~24 s | largest (added): -
data: .dat 1 (0.0 MB), .ini 1 (0.0 MB)
recommended: A after the root_exe choice
```

Example 6, the error and an empty folder:

```
program_scan(path="C:\programs\missing")
error not_found: C:\programs\missing does not exist.

program_scan(path="C:\programs\empty")
C:\programs\empty | 0 PE, 0 data | root: none (no executable found)
A. Core | omitted: no core files
B. Core + own plugins | omitted: no own plugins found
C. + third party | omitted: no third-party files found
D. Everything | omitted: no separate executables found
recommended: none (no analysable executables)
```

Errors: `not_found` (the path does not exist). The scan does not start Ghidra. It does not create a project.

### project_create

Creates a project for a program, queues the chosen files for analysis and binds the session as dirty.

Set: admin. Flags: always_on. Works in an unbound session only. In a bound session it returns `error role_locked`.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `path` | string | required | The program folder or executable. |
| `name` | string | empty | The project name. The name comes from the user. An empty name gives `error need_name`. |
| `option` | string | empty | `A`, `B`, `C` or `D` from the scan. Empty shows the scan table and does not create anything. |
| `add` | string | empty | Comma list of files (relative path or unique file name) to add to the option. |
| `remove` | string | empty | Comma list of files to remove from the selection. |
| `clean` | string | empty | An absolute path for the clean folder, with the same rules as `project_set_clean`. Empty: `<projects_root>\<name>\clean`. |

The tool does not ask the user by MCP elicitation (only `spec_write` with `status=final` and `spec_export` do, see [Tools-Specifications](Tools-Specifications#approval-in-the-client-elicitation)). It needs the project name in the call. A name is turned into a slug. A project folder `<projects_root>\<slug>\` gets the folders `dirty\` and `clean\`, a manifest, and deny rules for the clean folder. All selected PE files are queued. The analysis runs in the background.

Example 1, look at the options first (no `option`):

```
project_create(path="C:\programs\app", name="demo")
```

```
C:\programs\app | 3 PE, 5 data | root: app.exe (...)
A. Core | 1 files | 1.2 MB code | ~4 min | largest (added): app.exe
B. Core + own plugins | 3 files | 1.5 MB code | ~6 min | largest (added): plugin.dll, helper.dll
recommended: B (own plugins present)
option=A..B picks the files (recommended B); add= and remove= take comma lists
```

Example 2, create:

```
project_create(path="C:\programs\app", name="demo", option="B")
```

```
project demo created at <projects_root>\demo
option B: 3 files (3 executables), 1.5 MB code
root app.exe: analysing; 2 other executables (2 queued)
deny rules for the clean folder written in <projects_root>\demo\clean
session bound dirty by project_create; the role is locked for this session
session dirty for demo: write notes and scratch files only under <projects_root>\demo\dirty
binaries: 0 ready, 3 queued
```

Example 3, change the selection:

```
project_create(path="C:\programs\app", name="demo", option="A", add="plugin.dll", remove="helper.dll")
```

Example 4, the error lines:

```
project_create(path="C:\programs\app")
error need_name: the project name comes from the user.

project_create(path="C:\programs\app", name="demo")
error exists: project 'demo' already exists at <projects_root>\demo.

project_create(path="C:\programs\missing", name="demo", option="A")
error not_found: C:\programs\missing does not exist.

project_create(path="C:\programs\empty", name="demo", option="A")
error no_binaries: no analysable executable found under C:\programs\empty.

project_create(path="C:\programs\app", name="demo", option="Z")
error bad_option: option 'Z' is not offered (options: A, B, C, D).

project_create(path="C:\programs\app", name="demo", option="A", add="nope.dll")
error bad_file: 'nope.dll' is not a file of the scan (add=).

project_create(path="C:\programs\app", name="demo", option="A", remove="nope.dll")
error bad_file: 'nope.dll' is not in the selection (remove=).
```

A name with spaces or other signs becomes a slug (`my prog!` gives `my_prog`), and a second call with the same slug gives `exists`. The line `error no_binaries: the selection has no executable.` appears when `remove` takes out every executable.

In a session that is bound already, and with a clean profile:

```
project_create(path="C:\programs\app", name="x", option="A")
error role_locked: this session is already dirty for demo; other work needs a new session.

project_create(path="C:\programs\app", name="x", option="A")
error wrong_role: this server was started with --profile clean.
```

Errors: `need_name`, `wrong_role` (server started with a clean profile; also a bound session gives `role_locked`), `exists`, `not_found`, `no_binaries`, `bad_option`, `bad_file`.

### projects

Lists the projects with their state. Call it first to choose a project for `project_open`.

Set: admin. Flags: clean_safe, always_on.

No parameters.

Example, dirty or unbound view:

```
projects()
```

```
demo | root app.exe | binaries 3 ready/0 queued | specs 2 | <projects_root>\demo
```

In a clean session, in an unbound session and with a clean profile, the output is redacted to `<name> | specs <n>`. The tool prints `no projects` when none exists.

```
projects()
```

```
demo | root app.exe | binaries 2 ready/1 queued/1 failed | specs 2 | <projects_root>\demo
other | root ? | binaries 0 ready/0 queued | specs 0 | <projects_root>\other
```

The same call in an unbound session, in a clean session and with a clean profile:

```
demo | specs 2
other | specs 0
```

```
projects()
no projects
```

### project_open

Binds this session to a project as `dirty` (analysis) or `clean` (implementation). The role cannot change afterwards.

Set: admin. Flags: clean_safe, always_on.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `name` | string | empty | The project name. Empty: the project of the client folder. |
| `role` | string | empty | `dirty` or `clean`. Empty: the role of the client folder. |

A dirty session returns the session line, the binary counts and the first sections of the project map (Purpose, Binaries, Features, up to 1500 tokens). A clean session returns one session line and the clean map (purpose and published specifications). It never opens the index. A server started with a clean profile accepts only `clean`.

When `name` or `role` is empty, the tool takes it from the folder where the client runs. The tool finds that folder in this order:

1. The first `file://` root that the MCP client sends.
2. The environment variable `CLAUDE_PROJECT_DIR`.
3. The working folder of the airlock server process.

| Client folder | Detected project and role |
|---|---|
| `<projects_root>\<name>\clean` or a folder in it | `<name>`, `clean` |
| `<projects_root>\<name>` or another folder in it | `<name>`, `dirty` |
| Outside all projects | None. An empty `name` gives `error need_name`, an empty `role` gives `error need_role`. |

A detected value adds a first line to the answer, for example `detected: project demo, role clean (from <projects_root>\demo\clean)`. The folder in parentheses is shown only for a clean folder, so a clean answer never shows a dirty path.

A client that runs in the clean folder of any project cannot open a dirty session, also not with an explicit `role="dirty"` or the name of another project: the call gives `error wrong_folder`. The deny rules of the clean folder protect only a client that started there, and dirty data must not enter that client. An explicit `role="clean"` from a dirty folder is allowed, because a clean session sees only clean data.

Example 1:

```
project_open(name="demo", role="dirty")
```

```
session dirty for demo: write notes and scratch files only under <projects_root>\demo\dirty
binaries: 3 ready, 0 queued
## Purpose
A document editor.
## Binaries
...
## Features
...
```

Example 2:

```
project_open(name="demo", role="clean")
```

```
session clean for demo: write the implementation under <projects_root>\demo\clean; Specs: 2 published in <projects_root>\demo\clean\specs
# demo (clean map)
## Purpose
...
## Specs
...
```

Example 3, a client started in `<projects_root>\demo\clean`:

```
project_open()
```

```
detected: project demo, role clean (from <projects_root>\demo\clean)
session clean for demo: write the implementation under <projects_root>\demo\clean; Specs: 2 published in <projects_root>\demo\clean\specs
# demo (clean map)
...
```

Example 4, the error lines:

```
project_open()                       # client folder outside all projects
error need_name: the client folder C:\work is in no project folder. projects: demo, other.

project_open(name="demo")            # same folder, no role
error need_role: role is dirty or clean; the client folder C:\work is in no project folder.

project_open(role="dirty")           # client started in <projects_root>\demo\clean
error wrong_folder: the client runs in the clean folder <projects_root>\demo\clean; a dirty session needs a client started outside clean folders.

project_open(name="demo", role="admin")
error bad_role: role 'admin' is not dirty or clean.

project_open(name="zzz", role="dirty")
error not_found: no project 'zzz' (have: demo, other).

project_open(name="demo", role="clean")
error role_locked: this session is already dirty for demo; other work needs a new session.

project_open(name="demo", role="dirty")
error wrong_role: this server was started with --profile clean.
```

A session that has shown paths or file names of the program cannot become clean. The tool `project_info` and the tool `program_scan` in an unbound session show such paths. After them the call returns:

```
project_open(name="demo", role="clean")
error role_locked: this session already showed paths or file names of the analysed program, so it cannot become clean; a clean session needs a new session.
```

Errors: `bad_role`, `role_locked` (the session is bound already, or it showed paths), `not_found` (lists the projects), `wrong_role` (profile mismatch).

### project_set_clean

Moves the clean folder of the open project to another folder. By default the clean folder is `<projects_root>\<name>\clean`.

Set: admin. Flags: none (not clean_safe, not always_on). Works in a dirty session only. A clean session gets `error wrong_role`, an unbound session gets `error unbound`.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `path` | string | required | The new clean folder: an absolute path to a folder that does not exist yet or is empty. |

The manifest key `clean_dir` holds the chosen folder. Without the key, the project uses the default. Everything that uses the clean folder follows the key: the published specs, the deny rules, the Codex trust, the clean map and the folder detection of `project_open`.

The tool does these steps:

1. It checks the path. The new folder may not be inside or around the project folder, the program folder, the airlock data folder or another project, and it may not contain the projects folder. The default folder `<projects_root>\<name>\clean` is the one allowed exception, so you can move the folder back. On a refusal nothing changes.
2. It moves the current clean folder, with the specs, the client settings and your implementation files. On the same disk this is one rename. If the rename fails (for example, a client or an editor holds the folder open), the tool returns `error move_failed` and nothing changes. On another disk the tool copies the folder, saves the manifest, then deletes the old folder. If that delete fails, the answer has the line `old clean folder <old> not fully removed: <error>`.
3. It saves the folder in the manifest. A move back to the default removes the key.
4. It writes the deny rules and the Codex trust again for the new folder.

```
project_set_clean(path="D:\work\demo-impl")
```

```
clean folder of demo: D:\work\demo-impl (moved from <projects_root>\demo\clean)
```

The error lines:

```
project_set_clean(path="demo-impl")
error bad_path: 'demo-impl' is not an absolute path.

project_set_clean(path="<projects_root>\demo\dirty\impl")
error overlaps: <projects_root>\demo\dirty\impl is inside or contains the project folder <projects_root>\demo.

project_set_clean(path="D:\work\full")
error not_empty: D:\work\full is not empty.
```

`project_create` takes the same choice at creation, with the parameter `clean`.

Close the clean client before the move. On Windows, a client that runs in the folder holds it open, and the move then fails with `error move_failed`. After the move, start the clean client in the new folder.

### project_info

Shows the session role, the project, the version and the enabled tools.

Set: admin. Flags: clean_safe, always_on.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `check_ghidra` | boolean | false | Start Ghidra and check it. A clean session ignores it. |

Example 1:

```
project_info()
```

```
airlock 0.1.0 | profile dirty (role dirty) | writes on
config  C:\Users\user\AppData\Roaming\airlock\config.jsonc
data    C:\Users\user\AppData\Roaming\airlock
projects <projects_root>
session role dirty | project demo
ghidra  <ghidra_dir> (Ghidra <version>)
jdk     <jdk_dir>
logs    worker <data>\logs\worker.log; server <data>\logs\server.log
        project <project>\logs\project.log
tools (N): open_binary list_binaries outline ...
worker  not started
```

Example 2, verify Ghidra:

```
project_info(check_ghidra=true)
```

```
worker  ok: Ghidra <version>, Java <version>, PyGhidra <version>, started in 8.2s
```

In an unbound session the tool list ends with `(+N more after project_open)`. A clean session shows only `airlock <version> | role clean | project <name>` and the clean-safe tools. Configuration warnings appear as extra lines.

Example 3, an unbound session. The `session` line has `unbound`, and the tool list is short:

```
project_info()
```

```
airlock 0.1.0 | profile dirty (role dirty) | writes on
config  C:\Users\user\AppData\Roaming\airlock\config.jsonc
data    C:\Users\user\AppData\Roaming\airlock
projects <projects_root>
session role unbound | project -
ghidra  <ghidra_dir> (Ghidra <version>)
jdk     <jdk_dir>
logs    worker <data>\logs\worker.log; server <data>\logs\server.log
tools (5): program_scan project_create projects project_open project_info (+48 more after project_open)
worker  not started
```

Example 4, a clean session. The paths and the Ghidra lines are not shown:

```
project_info()
```

```
airlock 0.1.0 | role clean | project demo
tools (5): spec_read spec_list spec_export projects project_info
```

Example 5, a configuration warning, and a failed Ghidra start. The `<...>` parts are placeholders:

```
project_info(check_ghidra=true)
```

```
...
tools (51): open_binary list_binaries ...
warning: config: spec_list is always on and cannot be disabled (ignored)
worker  error <code>: <message> (log: <data>\logs\worker.log)
```

The word `error` also appears at the start of a line when `ghidra_dir` is not set: `error: ghidra_dir is not set; run airlock init --ghidra <path>`. A `ghidra` line with an invalid path reads `ghidra  <path> (invalid: <reason>)`.

Errors: none of its own. A failed Ghidra start shows `worker  error <code>: <message> (log: <path>)`.

### index_status

Shows the state of the worker and, per binary, the analysis progress or the index counts.

Set: admin. Flags: always_on (needs a bound session).

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `project` | string | empty | One project. Empty means the open project, or every project. |

Output: the worker state, the log paths, then one block per project. The block has the queue summary with the time estimate, the current file, and one line per binary (up to 16, then `+N more`). A ready binary shows the counts of functions, strings, imports and edges, the decompile progress (`decompiled X/Y`, the rate and the number of threads while the background pass runs), the cross-binary links and the analysis time.

After the binary lines, the block lists the jobs of `reindex` for that project: the unfinished jobs and the last 5 finished jobs. A job has one line. Fact lines (at most 6) follow it, with four spaces of indent. Example 5 shows the lines.

Example 1, during analysis:

```
index_status()
```

```
worker running, ghidra started
logs worker <data>\logs\worker.log; server <data>\logs\server.log
project demo: 3 binaries | log <project>\logs\project.log
  queue: 1 ready, 1 analysing, 1 queued | remaining ~5 min (6 s/binary + 40 s/MB), then decompile ~12 min (3500 fn)
  current: plugin.dll analysing 40s of ~90s
  #1 app.exe ready: 2310 functions, 5400 strings, 640 imports, 18200 edges; decompiled 120/2310, 8.5 fn/s, threads 4 of 8; links out 4 in 0; analysed in 3 min
  #2 plugin.dll analysing: 62%
  #3 helper.dll queued: waiting, est ~30s
```

Example 2, one project, when all is done:

```
index_status(project="demo")
```

```
project demo: 3 binaries | log <project>\logs\project.log
  #1 app.exe ready: 2310 functions, ...; decompiled 2310/2310
```

Example 3, no projects, and a project that does not exist:

```
index_status()
worker not started, ghidra not started
logs worker <data>\logs\worker.log; server <data>\logs\server.log
no projects

index_status(project="nope")
error no_project: project 'nope' does not exist (have: demo, other).
```

Example 4, a binary that waits and a binary that failed. The `+N more` line shows when a project has more than 16 binaries:

```
  #3 helper.dll queued: waiting, position 1 of 1, est ~30s
  #4 broken.dll error: <reason from the worker>
  +20 more
```

Example 5, the lines of a `reindex` job (see [reindex](#reindex)). The line shows the step number and name while the job runs, and the step count and the time when it ends. A failed step adds `, N failed` and a fact line:

```
  reindex r1 (all, 1 binary): queued, step 1/8, 0s
  reindex r1 (all, 1 binary): running, step 3/8 fixups, 12s
  reindex r1 (all, 1 binary): done, 8/8 steps in 35s
  reindex r2 (stale, 1 binary): done, 3/3 steps, 1 failed in 4s
    resources app.exe: error <code>: <message>
```

A call in an unbound session returns `error unbound: no project is open. projects: demo, other.` A call in a clean session returns `error wrong_role`.

Errors: `no_project` (a project name that does not exist), `unbound`, `wrong_role`.

### program_add

Queues more files of the project's program folder for analysis. It adds only files that are not in the project yet.

Set: admin. Flags: none.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `option` | string | empty | An option letter from the scan table. |
| `files` | string | empty | Comma list of file paths (relative path or unique file name). |

With neither parameter the tool reports what each option still lacks.

Example 1:

```
program_add()
```

```
files not yet in the project per option: B +2, C +5
```

Example 2:

```
program_add(option="C")
```

```
queued 5 files, 3.4 MB code, ~9 min: codec.dll, net.dll, ui.dll, util.dll, zip.dll
```

Example 3:

```
program_add(files="tools/helper.exe")
```

```
queued 1 files, 0.5 MB code, ~1 min: helper.exe
```

Example 4, nothing new, and the error lines:

```
program_add()
nothing to add: every file of the scan is already in the project.

program_add(files="app.exe")
nothing to add: those files are already in the project.

program_add(option="Z")
error bad_option: option 'Z' is not offered (options: A, B).

program_add(files="nope.dll")
error bad_file: 'nope.dll' is not a file of the scan.

program_add()
error no_manifest: project 'demo' has no manifest.

program_add()
error no_source: the program folder C:\programs\app is not available.
```

The last line appears when the folder that the project was created from is moved or deleted. A call with `option` and `files` together adds both.

Errors: `no_project` or `ambiguous_project` (the project cannot be chosen), `no_manifest`, `no_source` (the program folder is not available), `bad_option`, `bad_file`. If nothing is new the answer is `nothing to add: those files are already in the project.`

### open_binary and list_binaries

These two tools are in the set `core`. See [Tools-Core-and-Types](Tools-Core-and-Types).

### function_map

Lists the subsystem clusters of the program, or the functions of one cluster. Clusters group functions by their call relations. Each cluster has an id (`C1`, `C2`, ..., `util` and `misc` groups) and a label that you can set with `cluster_label`.

Set: admin. Flags: none (dirty session only).

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `scope` | string | empty | Narrow the list to the clusters of a feature key, a binary, a function (the clusters of its callers and callees) or an import (the clusters of its callers). |
| `cluster` | string | empty | A cluster id such as `C3`. Lists the functions of that cluster, ranked. |
| `limit` | integer | 30 | Lines per page. |
| `cursor` | string | empty | Continue a cut result. |
| `budget` | integer | 0 | Token budget. |
| `include_runtime` | boolean | false | Also list the clusters of runtime libraries. They are hidden by default and counted in a last line. |

Cluster line: `<id> <label>  <n> fns (<named> named)  key: <functions>  → <other cluster> <links>  features: <keys>`. Member line: `[binary] name address callers N callees M  evidence: ...`. A scope that matches nothing shows the whole map and says so in the first line.

Example 1, the map:

```
function_map()
```

```
coverage: 1800 visible functions (runtime excluded: 500 in 6 clusters); unclassified 120 = 7% of the 1800 visible functions (misc and util count in the total)
C1 document  420 fns (60 named)  key: CDoc::Load, ParseHeader  → C2 14  features: open-document, save-document
C2  310 fns (10 named)  key: ...
6 runtime clusters (500 fns) hidden: C9, C10, ...
```

Example 2, the functions of one cluster:

```
function_map(cluster="C1", limit=10)
```

```
C1 document: 420 fns (60 named)
[app.exe] CDoc::Load 0x00402300 callers 4 callees 12  evidence: "open failed"
```

Example 3, scope by feature, runtime included:

```
function_map(scope="open-document", include_runtime=true)
```

Example 4, the scope as a binary, a function, an import and a name that does not exist. The first lines are:

```
function_map(scope="plug.dll")
function_map(scope="Parse")
function_map(scope="KERNEL32!ReadFile")
```

```
C4 unclassified  3 fns (0 named)  key: plug.dll!plug_inner 0x00001100, app.exe!AppLog 0x00001600, plug.dll!plug_open 0x00001000  → C3 1
M2 misc plug.dll  1 fns (0 named)  key: plug.dll!dup_fn 0x00001200
```

```
Parse (0x00001200) is in C3 file-io; neighbours: C1 (2 callers, 0 callees)
C1 config  5 fns (0 named)  key: app.exe!Boot 0x00001000, ...  → C3 2  features: save-document, odd
C3 file-io  3 fns (0 named)  key: app.exe!Read 0x00001300, ...  → C1 2, → C4 1  features: file-io
```

```
KERNEL32!ReadFile is called from C3 (1 callers)
C3 file-io  3 fns (0 named)  key: app.exe!Read 0x00001300, ...  → C1 2, → C4 1  features: file-io
```

Each answer starts with the `coverage:` line (not shown here). The scope `file-io` (a feature key) shows `C3 file-io` and the other clusters of the feature.

Example 5, the error lines and a page:

```
function_map(cluster="C99")
error not_found: no cluster 'C99' (have: C1, C2, C3, C4, M1, M2, util).

function_map(scope="zzzz")
error not_found: no function or import named 'zzzz' in 2 ready binaries.

function_map(cluster="C1", limit=3)
C1 config: 5 fns (0 named)
[app.exe] Boot 0x00001000 callers 0 callees 3
[app.exe] Menu 0x00001400 callers 1 callees 1
[app.exe] Load 0x00001100 callers 1 callees 1  evidence: "brew.cfg"
… 2 more lines. cursor=c_0377

function_map(cursor="c_zz")
error bad_cursor: cursor 'c_zz' is unknown or expired.
```

The error `not_clustered` has this line: `error not_clustered: <function> is a thunk, external or in a runtime binary, and no clustered function calls it.` With no analysed binary outside the runtime group the answer is `no subsystem map yet: no analysed binary outside the runtime group.`

Errors: `not_found` (unknown cluster, function or import; the line lists the ids), `not_clustered` (a scope function that no cluster contains), `unbound`, `bad_cursor`.

### cluster_label

Names a subsystem cluster. The name survives a new computation of the clusters. An empty label clears it.

Set: admin. Flags: none (dirty session only).

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `cluster` | string | required | The cluster id, for example `C3`. |
| `label` | string | empty | The label. Whitespace is joined. An empty label clears it. |

Example 1 and 2:

```
cluster_label(cluster="C3", label="document parser")
cluster_label(cluster="C3")
```

```
C3 labeled "document parser" (42 fns).
C3 label cleared (auto label: ...).
```

Example 3, the error lines:

```
cluster_label(cluster="C99", label="x")
error not_found: no cluster 'C99' (have: C1, C2, C3, C4, M1, M2, util).

cluster_label(cluster="C1", label="<200 characters>")
error too_long: label has 200 characters, the limit is 60.
```

Errors: `not_found`, `too_long`, `unbound`.

### reindex

Rebuilds derived parts of the index in the background and returns a job id. The call returns at once. The job runs on a background thread.

Set: admin. Flags: none (dirty session only). The tool does not change the Ghidra project names, types or comments, and it does not need `allow_writes`.

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `binary` | string | empty | One binary (name or sha256 prefix). Empty means every ready binary of the open project. |
| `scope` | string | `stale` | `stale`, `analyzers` or `all`. The value ignores case. |

The scopes:

| Scope | What it rebuilds |
|---|---|
| `stale` | Only the parts whose version key changed: resources, .NET, C++, Delphi (IDR) and Qt tables, missing functions, cross-binary links and features. It also queues the decompiles of functions whose version or analysis profile changed. The collector fixups run only when the stored collector version differs from the worker version. |
| `analyzers` | Every analyzer again, from the stored file and the existing Ghidra project: resources, .NET, C++, Delphi (IDR), Qt, links and features, and the collector fixups. The tool first marks the analyzer version keys as invalid. |
| `all` | The extraction tables (functions, edges, strings, imports, exports) are read again from the Ghidra project. Then it does everything `analyzers` does. Functions are updated in place, so their ids, decompiles and notes stay. The edges, strings, imports and exports are replaced. |

Kept in every scope: notes, specs and agent features (`feature_define`). They are not in the rebuilt tables. The Ghidra project is the source of truth and is not changed.

Rules of the job:

- Jobs run one at a time. A second job waits for the first one to end. The job ids are `r1`, `r2` and so on.
- The progress is in `index_status` (see below). The last 5 finished jobs stay in that list.
- A step that fails does not stop the others. The failure shows as a fact line under the job in `index_status`. The job state is `failed` only when every step failed.
- A binary that is not ready (still analysing or failed) is skipped. A line says so. With `binary=` the tool returns the `not_analysed` error instead.
- A binary with no Ghidra program in the project cannot be read again. With `scope=all` the tool adds a fact line and leaves its extraction tables as they are. A managed-only .NET binary has no Ghidra program. Its tables are rebuilt from the metadata.
- If no step is needed, the tool starts no job and says so.

Example 1, `scope=all` for one binary (real output from the open-source program `WinMTR64.exe`):

```
reindex(scope="all")
```

```
reindex r1 queued: scope all, 1 binary, 8 steps (re-read, invalidate, fixups, resources, C++, relink, links, features); progress in index_status.
```

Example 2, the progress while the job runs and after it:

```
index_status()
```

```
  reindex r1 (all, 1 binary): running, step 3/8 fixups, 12s
```

```
  reindex r1 (all, 1 binary): done, 8/8 steps in 35s
```

Example 3, the default scope `stale` for one binary (placeholder numbers):

```
reindex(binary="app.exe")
```

```
reindex r2 queued: scope stale, 1 binary, <N> steps (resources, features and map); progress in index_status.
```

Example 4, scope `analyzers` for the whole project. A binary that is not ready gets a line (placeholder text):

```
reindex(scope="analyzers")
```

```
reindex r3 queued: scope analyzers, 2 binaries, <N> steps (invalidate, fixups, resources 2, C++ 2, links 2, features and map); progress in index_status.
plug.dll: 62%, 41s; skipped.
```

Example 5, nothing to rebuild. Every derived part is current:

```
reindex()
```

```
reindex stale: nothing to rebuild in 1 binary; every derived part is current.
```

Example 6, a binary with no Ghidra program. The fact line comes after the first line:

```
reindex(binary="app.exe", scope="all")
```

```
reindex r4 queued: scope all, 1 binary, <N> steps (<step kinds>); progress in index_status.
app.exe: no Ghidra program in the project; the extraction tables need a full re-analysis and stay as they are.
```

Example 7, a failed step, as it shows in `index_status` (placeholder text):

```
  reindex r1 (all, 1 binary): done, 8/8 steps, 1 failed in 35s
    <step> <binary>: error <code>: <message>
```

Example 8, error lines. Each line comes from the call above it:

```
reindex(scope="everything")
error bad_scope: scope 'everything' is not one of stale, all, analyzers.

reindex(binary="nope.exe")
error not_found: no binary 'nope.exe' in project 'proj' (have: host.exe, plug.dll, tool.exe).

reindex(binary="plug.dll")
error not_analysed: binary 'plug.dll' is analysing (62%, 41s).

reindex()
error no_binary: project 'proj' has no binaries.

reindex()
error not_analysed: no binary of the project is ready.
```

The last two lines show a project with no binary and a project whose binaries are all not ready.

Errors: `bad_scope`, `not_found`, `ambiguous_binary`, `no_binary`, `not_analysed`, `unbound`, `wrong_role`.

Notes: use `scope=stale` after you update airlock. Use `analyzers` when a framework table looks wrong. Use `all` when the extraction tables are wrong or out of date. See [Storage-and-Index](Storage-and-Index) for the files and [Indexing-Pipeline](Indexing-Pipeline) for the steps.

### frontier

Ranks the unnamed functions that other functions call. The agent uses it to choose which function to reverse next. The `Frontier` section of `overview` shows the first 10 lines of the same ranking.

Set: admin. Flags: none (dirty session only).

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `limit` | integer | 20 | Lines per page. A value below 1 is read as 1. |
| `binary` | string | empty | One binary (name or sha256 prefix). Empty means every ready binary of the open project that is not in the runtime group. |
| `cursor` | string | empty | Continue a cut result. |
| `budget` | integer | 0 | Token budget. |

Which functions are ranked: only functions that still have a Ghidra default name (`FUN_` and an address). A function that has a library name, a demangled name or a name that you set with `rename` is not in the list. Thunks, imports, functions outside normal memory and managed .NET methods are not in the list. A function must have at least one caller that is a different function.

The tool takes the 120 most called functions of each binary, then the 120 best of all of them, and gives each a score:

`score = callers + 3 (if the function uses strings or imports) + 2 (if it has a UI link)`

Output: a head line, then one line per function, best score first:

`[<binary>] <address> <name> | score <n> | callers <n> callees <n> | <evidence>`

The evidence is up to 2 strings that the function uses, `calls <import>` for up to 3 imports, and `ui <hint>` for a UI link (for example a dialog or a menu command). The evidence part is missing when there is none. The head line is:

`frontier: <N> ranked of <M> unnamed called functions; score = callers + 3 for strings or imports + 2 for a UI link`

Example 1, the default call (real rows from the open-source program `WinMTR64.exe`, without their evidence parts; `N` and `M` are placeholders):

```
frontier()
```

```
frontier: N ranked of M unnamed called functions; score = callers + 3 for strings or imports + 2 for a UI link
[WinMTR64.exe] 0x000000014000b804 FUN_14000b804 | score 1176 | callers 1176 callees 1
[WinMTR64.exe] 0x0000000140006560 FUN_140006560 | score 613 | callers 613 callees 0
[WinMTR64.exe] 0x0000000140001000 FUN_140001000 | score 476 | callers 476 callees 2
```

Example 2, a row with evidence (placeholders):

```
[app.exe] 0x00401100 FUN_00401100 | score 12 | callers 7 callees 3 | "brew.cfg"; calls ReadFile; ui <hint>
```

Example 3, a short page and the next page:

```
frontier(limit=2)
frontier(cursor="c_0377")
```

```
frontier: N ranked of M unnamed called functions; score = ...
[app.exe] 0x00401100 FUN_00401100 | score ...
[app.exe] 0x00401200 FUN_00401200 | score ...
… 18 more lines. cursor=c_0377
```

Example 4, one binary and a larger budget:

```
frontier(binary="app.exe", limit=50, budget=4000)
```

Example 5, no result, and the error lines. Each line comes from the call above it:

```
frontier()
no unnamed called functions yet: needs a ready binary outside the runtime group.

frontier(binary="nope.exe")
error not_found: no binary 'nope.exe' in project 'proj' (have: host.exe, plug.dll, tool.exe).

frontier(binary="plug.dll")
error not_analysed: binary 'plug.dll' is analysing (62%, 41s).

frontier(cursor="c_nope")
error bad_cursor: cursor 'c_nope' is unknown or expired.
```

The first line also shows when every called function already has a name.

Errors: `not_found`, `ambiguous_binary`, `no_binary`, `not_analysed`, `bad_cursor`, `unbound`, `wrong_role`.

Notes: after you name a function with `rename`, it leaves the ranking. Related tools: `function`, `xrefs`, `function_map`, `overview`.
