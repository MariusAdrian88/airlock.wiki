airlock runs as two processes: an MCP server written in plain Python, and a worker that holds the Ghidra JVM. This page explains why, how the two processes talk, and how airlock keeps them under control on Windows.

## Overview

```mermaid
flowchart TD
    C["MCP client<br/>(Claude Code, OpenCode, Codex, ...)"]
    S["airlock server<br/>CPython, no JVM"]
    W["airlock worker<br/>CPython + PyGhidra + JVM"]
    I[("index.sqlite<br/>derived cache, notes, specs")]
    G[("Ghidra project<br/>airlock_ghidra")]
    F["Non-Ghidra backends<br/>pefile, dnfile, olefile, ilspycmd"]
    C -- "stdio, MCP" --> S
    S -- "stdin/stdout, JSON lines" --> W
    S --> I
    S --> F
    W --> G
```

| Process | Runs | Owns |
|---|---|---|
| Server (`airlock serve`) | CPython, the MCP SDK, no JVM | Config, tool registry, budgets and cursors, the SQLite index, the analysis queue, the non-Ghidra backends |
| Worker (`python -m airlock.worker`) | CPython, PyGhidra, the JVM | The open Ghidra project, import, analysis, decompilation, Ghidra writes |

The worker is a child process of the server. The MCP client never talks to the worker.

## Why two processes

- A JVM crash, a hung decompile or an out-of-memory error stops the worker. It does not stop the MCP server. The server reports the failure and starts a new worker on the next request.
- The server answers questions from the index while the worker is busy with a long analysis or with the background decompile pass.
- The server starts without a JVM. Tool listing and index-only queries are fast.

PyGhidra lets the worker call the Ghidra API directly. There is no GUI, no `analyzeHeadless` script loop and no port to discover.

## The rule: the server never imports pyghidra

The MCP server code in `src/airlock/server` must never import `pyghidra` and must never touch the JVM. All Ghidra API calls live in `src/airlock/worker`. The server reaches them only through the JSON-lines protocol (`worker/protocol.py`).

This rule has three effects:

1. The server process is small and starts fast.
2. A crash inside Ghidra cannot damage the server state (cursors, queue, index connections).
3. The code is easy to test. Tests can replace the worker with a fake.

## Package layout

| Folder | Purpose |
|---|---|
| `src/airlock/cli.py` | The `airlock` command: `serve`, `init`, `config`, `doctor`, `spec-approve`, `delphi-sigs` |
| `src/airlock/config/` | JSONC loading, the key table (`keys.py`), the tool catalog (`catalog.py`), the generated template, upgrade |
| `src/airlock/server/` | MCP server, tool registry, budgets, selectors, indexer queue, roles, spec storage |
| `src/airlock/server/tools/` | One module per tool set |
| `src/airlock/index/` | `schema.sql`, `migrations/`, `store.py` (the SQLite access layer) |
| `src/airlock/worker/` | Worker entry (`main.py`), client (`client.py`), protocol, thread pool, read/write lock |
| `src/airlock/worker/ghidra_ops/` | The Ghidra operations: import, analysis, extraction, decompile, annotate, dataflow |
| `src/airlock/win/` | Windows helpers: the kill-on-close job object and the network-drive check |
| `src/airlock/projects.py` | Project folders, manifest, deny-rule files, PE detection |
| `src/airlock/logs.py` | Rotating log files |

## The JSON-lines protocol

The server and the worker talk over the worker's standard input and output. The format is UTF-8 text with one JSON object per line. The code is in `src/airlock/worker/protocol.py`.

| Message | Direction | Shape |
|---|---|---|
| Request | server to worker | `{"id": 17, "op": "<name>", "args": {...}}` |
| Success response | worker to server | `{"id": 17, "ok": true, "data": {...}}` |
| Error response | worker to server | `{"id": 17, "ok": false, "error": {"code": "...", "message": "..."}}` |
| Event | worker to server | `{"event": "<name>", ...}` with no `id` |

The server writes compact JSON with no spaces. The worker answers each request with the same `id`. A message without an `id` is an event.

### Sample exchange

A health check:

```json
{"id":1,"op":"hello","args":{}}
{"id":1,"ok":true,"data":{"airlock":"0.1.0","pid":4242,"python":"3.13.0","ghidra_started":false,"processors":16}}
```

An analysis request, a progress event and the final answer:

```json
{"id":9,"op":"analyze","args":{"program":"app.exe","project":"C:\\Users\\you\\airlock-projects\\demo\\dirty\\airlock_ghidra","timeout_min":60,"parameter_id":true}}
{"event":"progress","job":"analysis","program":"app.exe","state":"running","pct":62}
{"event":"progress","job":"analysis","program":"app.exe","state":"done"}
```

An error response:

```json
{"id":12,"ok":false,"error":{"code":"not_analysed","message":"'engine.dll' is still being analysed. Poll status and retry when state is ready."}}
```

The values above are illustrative. The field names are the real ones.

### Operations (ops)

The ops are internal. They are not one-to-one with the MCP tools. The worker registers these ops:

| Group | Ops |
|---|---|
| Lifecycle | `hello`, `start_ghidra`, `shutdown`, `status` |
| Project and import | `open_project`, `close_project`, `import_binary`, `analyze`, `cancel_analysis`, `save`, `link_externals`, `external_paths` |
| Extraction | `extract`, `extract_at`, `create_functions`, `name_functions`, `apply_fixups` |
| Decompile and disassemble | `decompile`, `decompile_batch`, `bulk_decompile`, `cancel_bulk`, `disassemble` |
| Writes | `rename_function`, `rename_label`, `rename_variable`, `retype_variable`, `set_comment`, `annotate_function`, `define_struct`, `patch_bytes` |
| Dataflow | `switch_tables`, `trace_values`, `constants` |
| Framework helpers | `qt_dispatch`, `qt_connects`, `warp_blocks` |

An unknown op returns the error code `unknown_op`. A line that is not valid JSON returns `bad_request`. An unexpected exception returns `internal` and the traceback goes to `worker.log`.

Examples of the three error responses. The `message` of `unknown_op` is the op name. The `id` of `bad_request` is `null`, because the line has no readable id:

```json
{"id":5,"ok":false,"error":{"code":"unknown_op","message":"does_not_exist"}}
{"id":null,"ok":false,"error":{"code":"bad_request","message":"Expecting value: line 1 column 1 (char 0)"}}
{"id":6,"ok":false,"error":{"code":"internal","message":"KeyError: 'entry'"}}
```

A write op and its answer (values are placeholders):

```json
{"id":14,"op":"rename_function","args":{"program":"app.exe","entry":4198912,"new_name":"ParseHeader"}}
{"id":14,"ok":true,"data":{"entry":4198912,"name":"ParseHeader","namespace":null,"signature":"void ParseHeader(void)","calling_conv":"__cdecl","old":"FUN_00401200"}}
```

### Events

| Event | Fields | Sent when |
|---|---|---|
| `progress` | `job`, `program`, `state` (`running`, `done`, `error`, `cancelled`), `pct`, `message`, `elapsed_s` | Analysis of a program advances or ends. `done` and `error` are final |
| `decompile_results` | `program`, `job`, `ast_columns`, result rows | The background decompile pass has a batch of at most 50 results (about 512 KB) |
| `decompile_progress` | `program`, `job`, `state`, `done`, `total`, `rate`, `threads`, `processors` | Once per second during the pass; the last event has a final state |

The server keeps the latest `progress` event of each program. `index_status` shows it.

The two decompile events during the background pass (the values are placeholders; the field names are the real ones):

```json
{"event":"decompile_results","program":"app.exe","job":1,"ast_columns":["kind","start_off","end_off","address","target","text"],"results":[{"entry":4198400,"status":"ok","s":0.04,"c_text":"void main(void)\n{\n  return;\n}\n","ast":[]},{"entry":4198656,"status":"timeout","s":15.0,"error":"Decompiler timed out"}]}
{"event":"decompile_progress","program":"app.exe","job":1,"state":"running","done":1200,"total":3700,"ok":1195,"failed":5,"rate":41.0,"threads":6,"processors":16}
{"event":"decompile_progress","program":"app.exe","job":1,"state":"done","done":3700,"total":3700,"ok":3690,"failed":10,"rate":40.2,"threads":6,"processors":16}
```

## Lanes: which requests run in parallel

The worker has two lanes. Slow work must not block cheap requests.

| Lane | Ops | How it runs |
|---|---|---|
| Concurrent | `hello`, `status`, `cancel_analysis`, `cancel_bulk`, `decompile`, `decompile_batch`, `bulk_decompile`, `external_paths`, `disassemble` | Each request gets its own thread. It answers while other work runs |
| Serial | All other ops | One at a time on the main thread, in the order of arrival |

The serial lane runs on the main thread because PyGhidra must start the JVM there. Responses carry the request id and can arrive in any order. All protocol writes share one lock, so lines never mix.

So `status` and a foreground `decompile` answer while a long `analyze` or `extract` runs.

Example. The lines are in the order in which they cross the pipe. The `analyze` request (id 9) is on the serial lane. The two later requests are on the concurrent lane, so their answers arrive before the answer of id 9:

```json
{"id":9,"op":"analyze","args":{"program":"app.exe","timeout_min":60}}
{"id":10,"op":"status","args":{}}
{"id":10,"ok":true,"data":{"project":{"name":"airlock_ghidra"},"programs":[{"program":"app.exe","analysis_profile":"9f2c41ab"}]}}
{"id":11,"op":"decompile","args":{"program":"engine.dll","entry":268439552}}
{"id":11,"ok":true,"data":{"status":"ok","c_text":"..."}}
{"id":9,"ok":true,"data":{"state":"done"}}
```

## Worker pool and the read/write lock

Each program that the worker has open has one reader/writer lock (`worker/rwlock.py`).

| Operation | Lock side |
|---|---|
| Decompile of different functions, extraction reads, disassembly | Read. Any number of readers run together |
| Analysis, `link_externals`, `save`, renames and other writes, closing the project | Write. One writer, exclusive |

Rules of the lock:

- A writer is preferred. When a writer waits, new readers queue behind it. A write never starves behind a stream of decompiles.
- A writer can take the read side while it holds the write side.
- A reader must not take the read side again while it holds it.
- A request for a program that is not `ready` is refused with `not_analysed` before it takes the lock. Requests never queue behind a running analysis.

Every write runs in one Ghidra transaction. The worker commits the transaction and saves the program before it replies. The server updates the index only after the worker has answered.

Example of the lock rules for one program, in time order:

1. Requests `decompile` A and `decompile` B run together (two readers).
2. A `rename_function` request arrives (a writer). It waits for A and B to end. New readers queue behind it.
3. A `decompile` C arrives. It waits behind the writer, so the writer does not starve.
4. The writer runs alone, commits the transaction and saves the program. Then C runs.
5. A `decompile` for `engine.dll` while `engine.dll` is still analysing gets the error below at once and never takes the lock:

```json
{"id":12,"ok":false,"error":{"code":"not_analysed","message":"'engine.dll' is still being analysed. Poll status and retry when state is ready."}}
```

### Decompiler threads

The background pass uses a pool of decompiler threads. Each thread has its own Ghidra `DecompInterface`.

1. At start, the worker reads the number of processors available to its own process (`os.process_cpu_count()`, then `os.cpu_count()`, then 1).
2. The number of threads N is `max(1, floor(share x processors))`.
3. The share is `decompile_cpu_max` (default 0.75) when nothing else runs. It is `decompile_cpu_min` (default 0.5) while analysis of another binary or a foreground request runs.
4. One decompiler is reserved for foreground requests. The background pass uses `max(1, N - 1)` threads.
5. After an out-of-memory error the worker lowers the cap on N for the rest of its life.

Example: with 16 processors, N is 12 when idle and 8 while busy. `index_status` shows `threads 8 of 16`.

A thread checks the current N before it takes the next function. A thread above N closes its decompiler and parks. A cancel stops in-flight functions through the Ghidra task monitor, in about 0.1 seconds.

## The worker stdout rule

The worker's real standard output is the protocol stream. Nothing else may write to it.

Before anything else runs, the worker:

1. Duplicates its standard output file descriptor (`os.dup(1)`) for the protocol.
2. Points file descriptor 1 at standard error (`os.dup2(2, 1)`).
3. On Windows, also sets `STD_OUTPUT_HANDLE` to standard error, so native code (the JVM) writes to standard error.
4. Replaces `sys.stdout` with `sys.stderr`.

A `print()` call therefore goes to standard error and ends in `worker.log`. This is safe. The rule for developers: never write to the real stdout except through the protocol functions.

Example. The worker code calls `print("scan done")` and `emit("progress", job="analysis", program="app.exe", state="done")`. The first text ends in `worker.log`. The second text is the only text on the protocol stream:

```
# worker.log
scan done

# protocol stream (the real stdout)
{"event":"progress","job":"analysis","program":"app.exe","state":"done"}
```

The worker also moves its request pipe off file descriptor 0 and points fd 0 at NUL. A thread that blocks on the pipe would make `start_ghidra` hang on Windows.

## Server-side view of the worker

The class `WorkerClient` (`worker/client.py`) is the server's handle.

- It starts the worker on the first request, with `python -I -m airlock.worker` and the flag `CREATE_NO_WINDOW` on Windows.
- Several server threads can send requests at the same time. Responses are matched to requests by id.
- A reader thread dispatches events and responses.
- The caller gives a timeout for each request. When the worker does not answer in time, the server kills it and the call fails with the error code `timeout`. The next request starts a new worker.
- When the worker exits, every waiting request fails with `worker_exited`. During a normal stop the code is `worker_stopped`.
- When the worker ends with a non-zero exit code while requests wait, the server writes one line into `worker.log`, for example `[server] worker pid 4242 exited with code 0xc0000005 (-1073741819) while 2 request(s) were pending`. A code such as `0xC0000005` points to a native crash.
- `stop()` sends `shutdown`, waits up to 5 seconds and then kills the process.

The tool layer turns each worker error into one error line with the code and a pointer to the log. Examples:

```
error timeout: 'decompile' did not answer within 60s; worker was restarted. details in logs\worker.log.
error worker_exited: worker process exited. details in logs\worker.log.
error project_locked: LockException: Unable to lock project. Close the project in the Ghidra GUI. details in logs\worker.log.
```

Example of the crash line that the server writes into `worker.log` (placeholder values):

```
[server] worker pid 4242 exited with code 0xc0000005 (-1073741819) while 2 request(s) were pending
```

There is one worker for each server process. The worker has one Ghidra project open at a time. The indexer switches the open project under a lock. A session that needs a project while the queue works on another project waits up to `session_wait_s` seconds (default 120). Then it gets `error busy`. The queue gives way to a waiting session between jobs.

## Windows lifecycle

| Topic | What airlock does |
|---|---|
| Job object | The server creates a job object with `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE` and assigns the worker to it. This uses `ctypes`, not pywin32 (`win/jobobject.py`). When the server dies for any reason, Windows ends the worker and its JVM |
| Other platforms | The job object is a no-op. The worker exits when its stdin closes |
| Project lock | Ghidra locks the project with an operating system file-channel lock. When the holder dies, the system frees the lock. The next open takes the project over. airlock needs no lock removal. If a live Ghidra GUI holds the project, the open fails and airlock reports the holder |
| Private artifact copy | airlock copies each imported file into `.airlock\artifacts\` by SHA-256 first. A running or updating program is no problem |
| JDK discovery | When `jdk_dir` is set, the worker gives it to PyGhidra as the Java home and skips discovery. When `jdk_dir` is null, PyGhidra runs `java -version` from PATH. If `java` is not on PATH, or the command fails, PyGhidra uses `%JAVA_HOME%\bin\java`. PyGhidra then runs `support\LaunchSupport.jar` of the Ghidra install with that `java`. LaunchSupport selects the JDK (Java 21 or newer for Ghidra 12.1.4), and PyGhidra uses the folder that it returns. If neither `java` nor `JAVA_HOME` works, the start fails. `airlock doctor` checks only `jdk_dir`, or `java` on PATH when `jdk_dir` is null. airlock sets no environment variables |
| Paths | `pathlib` everywhere. Ghidra receives absolute paths with forward slashes |
| Data location | `%LOCALAPPDATA%` on a local NTFS disk. `airlock doctor` warns if the data folder or `projects_root` is on a network drive (`win/drives.py`), because SQLite WAL and Ghidra projects are not reliable there |
| Defender | Real-time scanning slows the Ghidra project writes. Add an exclusion for the data folder. airlock never changes security settings |
| stdio | UTF-8 and binary-safe for both the MCP transport and the worker pipe. No newline translation |

The Ghidra project cannot be open in the Ghidra GUI and in the worker at the same time. Close the GUI project before you start an airlock session on it.

Examples for the rows of the table:

```jsonc
// config.jsonc: an explicit JDK. The worker passes it to PyGhidra and PyGhidra runs no discovery.
{ "jdk_dir": "C:\\Tools\\jdk-21" }
```

```
# airlock doctor with jdk_dir null and java on PATH
[OK   ] jdk: Java 21 from PATH (C:\Tools\jdk-21\bin\java.EXE)
# airlock doctor with jdk_dir null and no java on PATH
[WARN ] jdk: java not on PATH; set jdk_dir to a JDK 21+ folder (or PyGhidra falls back to JAVA_HOME)
# airlock doctor with the data folder on a network drive
[WARN ] data dir: \\server\share\airlock is on a network drive; SQLite WAL needs a local disk; move index_dir to a local disk
```

```
# Job object: the server dies, Windows ends the worker and its JVM
python.exe (server, pid 3100)  -> job object KILL_ON_JOB_CLOSE
  python.exe -I -m airlock.worker (pid 4242)
    java.exe (JVM)
# Private artifact copy: the original file may change or run while airlock reads it
C:\work\target\app.exe  ->  <project>\dirty\.airlock\artifacts\9f2c41ab...   (named by SHA-256)
# Ghidra path rule: absolute, forward slashes
C:/Users/you/airlock-projects/demo/dirty/airlock_ghidra
```

## Logs

All logs rotate by size: 2 MB for each file and 3 backup files (`<name>.1` to `<name>.3`). The limits are constants in `logs.py`. They are not config keys.

| File | Location | Content |
|---|---|---|
| `server.log` | `%LOCALAPPDATA%\airlock\logs\` (the data folder, or `index_dir` if set) | The `airlock` logger of the server process |
| `worker.log` | `%LOCALAPPDATA%\airlock\logs\` | The worker's standard error, piped through the server so that it rotates too. Includes the startup line and `print()` output |
| `project.log` | `<projects_root>\<name>\dirty\.airlock\logs\` | Per-project events: queue state changes, creation of missing functions, relink, map and feature refresh errors |

The first line of a worker run looks like this:

```
[worker] airlock 0.1.0 pid 4242 python 3.13.0 processors 16
```

`server.log` and `project.log` lines use the format `<time> <LEVEL> <message>`. Example lines (placeholder values):

```
2026-11-05 09:12:04,123 WARNING relink: 3 binaries
2026-11-05 09:12:09,481 INFO queue: app_exe -> ready
```

The rotation of one log file after it reaches 2 MB:

```
logs\
  server.log        newest lines
  server.log.1      previous file
  server.log.2
  server.log.3      oldest file; the next rollover deletes it
```

`project_info` and `index_status` print the paths of the log files. See [Troubleshooting](Troubleshooting) for what to look for.

## The source-of-truth rule

airlock keeps two stores. Each fact has one home.

| Store | Holds | Rebuildable? |
|---|---|---|
| Ghidra project (`dirty\airlock_ghidra`) | Analysis results, names, types, comments | It is the source of truth. Renames and retypes go here, because only there do they improve the decompilation of other functions |
| SQLite index (`dirty\.airlock\index.sqlite`) | Functions, strings, imports, edges, decompiled text, framework tables, features | Yes, from the Ghidra project and the stored files |
| SQLite index, agent data | Notes, specs, spec provenance, the audit log | No. These are never dropped by re-extraction or rebuild |

Notes and specs are backed up by publishing specs (`spec_export`) and, when `mirror_notes_to_ghidra` is on (the default), as plate comments in the Ghidra project. See [Storage and Index](Storage-and-Index).

### How a write keeps both stores in line

1. The tool sends one write op to the worker.
2. The worker takes the write lock, opens one Ghidra transaction, changes the program and saves it.
3. The worker replies.
4. The server updates the index row (`name_state` becomes `user`) and raises `function.version` of the function and of its direct callers.
5. The next request for those functions decompiles them again. airlock never does this eagerly.

If the Ghidra write fails, the index does not change and no note is stored.

Example. The agent renames `FUN_00401200`, which `main` and `OnFoo` call. The tool answers with the facts, and the `function` table shows the effect:

```
rename(target="FUN_00401200", new_name="ParseHeader")
renamed FUN_00401200 -> ParseHeader at 0x00401200; invalidated 3 cached decompiles (the function and 2 callers)
```

```sql
SELECT f.entry, f.name, f.name_state, f.version, d.fn_version
FROM function f LEFT JOIN decomp d ON d.function_id = f.id
WHERE f.is_external = 0 ORDER BY f.entry;
```

| entry | name | name_state | version | fn_version |
|---|---|---|---|---|
| 4198400 | main | user | 1 | 0 |
| 4198656 | OnFoo | auto | 1 | NULL |
| 4198912 | ParseHeader | user | 1 | 0 |
| 4199168 | CreateFileW | library | 0 | NULL |

The rows for `main` and `ParseHeader` have `version` 1 and `fn_version` 0. The cached text is therefore stale. The next `function` call decompiles the two functions again. A failed write looks like this, and the index stays as before:

```
error bad_name: InvalidInputException: invalid characters.
```

### Cache validity

A cached decompile row is valid only when its `fn_version` and its `analysis_profile` match the function. The analysis profile is a short SHA-256 over the Ghidra version, the airlock collector version and the analyzer option values. A mismatch means the row is stale. airlock recomputes it on the next request.

A query that lists the stale functions of one binary (a row is valid only when `fn_version` equals `function.version` and the profiles are equal):

```sql
SELECT f.name FROM function f
JOIN binary b ON b.id = f.binary_id
LEFT JOIN decomp d ON d.function_id = f.id
WHERE f.is_external = 0 AND f.is_thunk = 0
  AND (d.function_id IS NULL OR d.fn_version <> f.version OR d.analysis_profile <> b.analysis_profile);
```

## Tool surface and roles

The server builds the tool list at start from the catalog and the config. Every tool has a one-sentence description and no output schema. A server that starts without `--profile` lists the same tools in every session role, and the session role gates the call. A server that starts with `--profile clean` lists only six tools: `projects`, `project_open`, `project_info`, `spec_read`, `spec_list` and `spec_export`. A call outside the role returns an error line and does nothing. Example:

```
error wrong_role: function is not available in a clean-room session (clean tools: spec_read, spec_list, spec_export).
```

See [Clean-Room Workflow](Clean-Room-Workflow) and [Sessions and Projects](Sessions-and-Projects).

Each tool call runs in a thread of the server, not in the event loop. A slow call, such as a JVM start, does not block the other calls.

## See also

- [Storage and Index](Storage-and-Index)
- [Indexing Pipeline](Indexing-Pipeline)
- [Output Conventions](Output-Conventions)
- [Configuration](Configuration)
- [DESIGN.md](https://github.com/MariusAdrian88/airlock/blob/main/docs/DESIGN.md), the design source of truth
