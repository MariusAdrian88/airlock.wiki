This page is for people who change airlock. It explains how to set up a development copy, how to run the tests, how to add a tool, which rules the tests enforce, and how a release is made.

The rules for contributors are in [CLAUDE.md](https://github.com/MariusAdrian88/airlock/blob/main/CLAUDE.md) and [docs/DESIGN.md](https://github.com/MariusAdrian88/airlock/blob/main/docs/DESIGN.md). The design file is the source of truth. The file [docs/HANDOVER.md](https://github.com/MariusAdrian88/airlock/blob/main/docs/HANDOVER.md) holds the current state and the next steps.

## Set up a development copy

You need Windows x64, Python 3.13, Ghidra 12.1.4 and JDK 21 or newer. See [Installation](Installation). The package declares Python 3.12 or newer, and CI runs the unit tests on Python 3.12 and 3.13.

```powershell
git clone https://github.com/MariusAdrian88/airlock
cd airlock
py -3.13 -m venv .venv
.venv\Scripts\activate
pip install -e .[dev]
airlock init --ghidra C:/Tools/ghidra_12.1.4_PUBLIC
airlock doctor --fix
airlock doctor --start
```

- The extra `dev` installs `pytest`, `pytest-xdist` and `capstone`.
- The extra `sigs` installs `capstone` only. The command `airlock delphi-sigs build` needs it. See [Frameworks-Delphi](Frameworks-Delphi).
- `pyghidra` is not a pip dependency. It must match the Ghidra install. `airlock doctor --fix` installs it from the wheels that Ghidra bundles.
- The paths of Ghidra and the JDK come from `%APPDATA%\airlock\config.jsonc`. Do not hard-code them and do not add environment variables. All configuration lives in `config.jsonc`. See [Configuration](Configuration).

## Tests

All test commands run in the activated `.venv`.

### Unit tests

```powershell
pytest -q
```

The unit tests need no Ghidra. They use synthetic byte images and a fake worker. The setting `addopts = "-n auto --maxprocesses=8"` in `pyproject.toml` runs them in parallel with `pytest-xdist`, with at most 8 workers. To run in one process, add `-n 0`.

No test writes to your real Codex config. A session fixture in `tests/conftest.py` sets `CODEX_HOME` to a folder that does not exist, before all other fixtures, so airlock writes no Codex trust entry. A test that needs a Codex config sets its own `CODEX_HOME` with `monkeypatch`, as `tests/test_codex_trust.py` does.

Run only the files of the module that you changed:

```powershell
pytest -q tests/test_cpp.py
pytest -q tests/test_cpp.py tests/test_mfc.py -k "message_map"
```

Tests that carry the marker `ghidra` skip without `--binary` or `--xbin`. The skip reason is `needs --binary <exe> or --xbin <folder> (Ghidra integration test)`. To see the skip reasons, add `-rs`:

```powershell
pytest -q -rs tests/test_tools_ghidra.py
```

```text
SKIPPED [<n>] tests/test_tools_ghidra.py:<line>: needs --binary <exe> or --xbin <folder> (Ghidra integration test)
```

Examples of the test selection:

```powershell
pytest -q -n 0 tests/test_qt.py          # one process, for a clean traceback or a debugger
pytest -q -m "not ghidra and not realdata"   # skip both marked groups by name
pytest -q tests/test_roles.py::test_clean_profile_lists_session_tools_only
```

The file `pyproject.toml` sets `testpaths = ["tests"]` and `pythonpath = ["."]`. Tests import each other as `tests.<module>`, so run `pytest` and not `python -m pytest` from a folder other than the repository root.

### Ghidra integration tests

These tests start a real worker (a JVM with Ghidra). The first analysis takes minutes. They run one at a time: the options `--binary`, `--xbin` and `--realdata` switch off parallel runs.

```powershell
pytest -q -m ghidra --binary=C:\path\to\app.exe
pytest -q -m ghidra --xbin=C:\path\to\folder
```

- `--binary=<exe>` gives one PE file to the tests.
- `--xbin=<folder>` gives a folder with an exe and a DLL that it imports. Cross-binary tests use it.
- Write the option with the equals sign. With `--binary <exe>` pytest takes the file as a test path and does not load `pyproject.toml` or `conftest.py`. The error is `unrecognized arguments: --binary`.

Examples of the wrong and the right form:

```powershell
pytest -q -m ghidra --binary C:\path\to\app.exe
```

```text
pytest: error: unrecognized arguments: --binary
```

```powershell
pytest -q -m ghidra --binary=C:\path\to\app.exe tests/test_tools_ghidra.py
```

A test that needs `--binary` and runs without it skips with `needs --binary <exe>`. A cross-binary test that runs without `--xbin` skips with `needs --xbin=<folder with an exe and a DLL it imports>`.

Use a program that you may analyse. Never commit it.

### Real-data suite

The real-data suite checks airlock on real open-source programs with real Ghidra. It is off by default. Without the option all its tests skip, with no download and no Ghidra.

```powershell
pytest -q -m realdata --realdata
pytest -q --realdata --realdata-cache=D:\cache\realdata
pytest -q --realdata tests/realdata/test_rd_<target>.py
```

- The option `--realdata` switches the suite on. The option `--realdata-cache=<folder>` sets the download folder. Without `--realdata`, the marker `realdata` alone does not run the tests. The call `pytest -q -m realdata` skips them.
- Every target is downloaded from a pinned URL. The test checks the SHA-256 of the archive. A mismatch fails the test and never skips it.
- The default download folder is `<airlock data dir>\realdata` (`%LOCALAPPDATA%\airlock\realdata`).
- The targets are listed in `tests/realdata/targets.json`. The suite has three open-source targets. See [tests/realdata/README.md](https://github.com/MariusAdrian88/airlock/blob/main/tests/realdata/README.md).
- A full run takes several minutes, mostly Ghidra analysis. Do not run two real-Ghidra runs at the same time.

### Test policy

- Write one regression test for each real fix.
- Run the test files of the changed modules while you work.
- Run the full suite before merges, after changes to the schema or to version keys, after changes to shared core modules, and before releases.
- CI runs the full unit suite on every push and pull request, on Windows, with Python 3.12 and 3.13.

## Rules for the code

### Two processes

The MCP server (`src/airlock/server`) never imports `pyghidra` and never touches the JVM. All Ghidra calls live in the worker (`src/airlock/worker`). The server reaches the worker through the JSON-lines protocol in `worker/protocol.py`. The real stdout of the worker is the protocol stream. Never write to it except through the protocol. `print()` goes to stderr and to `logs\worker.log`, which is fine. See [Architecture](Architecture).

### Storage

The Ghidra project is the source of truth for names, types and comments. The SQLite index is a derived cache, plus agent notes and specifications. Anything in the index except notes and specifications must be rebuildable. See [Storage-and-Index](Storage-and-Index).

### Output rules

The aim of the project is a small agent context. See [Output-Conventions](Output-Conventions).

- A tool description is one sentence. Tools have no output schemas (`structured_output=False`).
- A response is compact plain text, one item per line. It is not JSON. The default budget is `defaults.token_budget` (2000 tokens). A longer result is cut and ends with `… N more lines. cursor=<id>`.
- An error is one line: `error <code>: <what happened>. <what to do next>.`
- A tool does the next step itself. It does not tell the agent what to do. It retries, widens or forwards, and states that in one fact line. "What to do next" is only data (candidates, a cursor) or a fix that only the user can make.
- An address is `0x` plus lowercase hex, zero-padded to the pointer size.

### Clean-room rules

- A profile with `"role": "clean"` may only expose tools that have the catalog flag `clean_safe`. The loader skips every other tool for the clean role. Six tools have the flag: `spec_read`, `spec_list`, `spec_export`, `projects`, `project_open` and `project_info`.
- The tools `spec_read`, `spec_list`, `projects`, `project_open` and `project_info` also have the flag `always_on`. A deny list cannot hide them. `spec_export` has no `always_on` flag, so `disabled_tools` can remove it.
- The three spec tools return no code. The three session tools (`projects`, `project_open`, `project_info`) are role aware. In a clean session they redact their output. They give only the role, the project name, the version, the number of published specifications and the tool names.
- Nothing that a clean profile can reach may return decompiled code, assembly, addresses, bytes, notes or `spec_provenance`.

What the rule permits and what a clean session lists are two different sets:

| | Tools |
|---|---|
| Permitted by the clean role (`clean_safe`) | `spec_read`, `spec_list`, `spec_export`, `projects`, `project_open`, `project_info` |
| Listed in a clean session by default | The same six tools |
| Listed in a clean session when `disabled_tools` has `spec_export` | `spec_read`, `spec_list`, `projects`, `project_open`, `project_info` |
| Listed in a clean session when config tries to add a tool | Nothing is added. Config can only remove tools from the clean role. |

The test `test_clean_profile_lists_session_tools_only` checks the first list. The tool `project_info` in a bound clean session shows five of the six names, because `project_open` is locked after the role is set. A session that has no role yet (an unbound session) can call `projects`, `project_open`, `project_create`, `program_scan` and `project_info`. Tools such as `open_binary` and `function` answer `error unbound: no project is open.`

See [Clean-Room-Workflow](Clean-Room-Workflow).

### Verify before you build

Check the behaviour of the Ghidra and PyGhidra API by running it. Use a scratch script in the worker, or `python -c` with `pyghidra`. Mark every fact in `docs/DESIGN.md` that you did not check with **[verify]**. Replace the mark with **[verified]** after you check it.

## Tests that guard the rules

| Test file | What it checks |
|---|---|
| `tests/test_no_hints.py` | Scans every string literal of the server modules (not docstrings, tool descriptions, log calls or SQL) for hint phrases. A phrase that starts with an order, such as `Call ...`, `Use ...` or `Retry ...`, or a text such as `pass x=`, fails the test. A new hint needs an entry on the allowlist with a reason. The offline builders for signature databases are exempt, because their messages go to a console. |
| `tests/test_docs.py` | `docs/TOOLS.md` follows the catalog. `docs/TROUBLESHOOTING.md` names every error code. `docs/QUICKSTART.md` names only real tools. |
| `tests/test_roles.py`, `tests/test_cleanroom_audit.py` | The clean role exposes only the clean-safe tools and returns no code. |

Examples of what the guards report.

The test `tests/test_no_hints.py` fails for a literal like this one in a server module:

```python
return "no match. Use search with a shorter query."
```

```text
tool output gives advice; do the step, list the data or name the user's fix:
```

The accepted form states a fact or lists the data:

```python
return "no match for 'abc' (12 functions). closest: abcd, abce."
```

A hint that only the user can act on goes on the allowlist `ALLOW` in the test, with a reason. One entry has a file, a text that occurs in the literal and the reason:

```python
("warp.py", "pip install airlock[sigs]",
 "a missing optional package; only the user can install it"),
```

An entry that matches nothing fails the second test of the file: `allowlist entries match nothing (remove them):`.

The test `tests/test_docs.py` has three checks:

```text
docs/TOOLS.md is out of date: move docs/TOOLS.md.new over it.
docs/TROUBLESHOOTING.md lacks these error codes: my_new_code
```

The third check reads the line that starts with `Tools:` in `docs/QUICKSTART.md`. Every name in backticks on that line must be a tool of the catalog.

The tests `tests/test_roles.py` and `tests/test_cleanroom_audit.py` give these results:

```text
# clean profile: the tool list of the server
{"projects", "project_open", "project_info", "spec_read", "spec_list", "spec_export"}
# a tool call before the session has a role
error unbound: no project is open.
# a tool call in a clean session, for a tool that is not clean safe
error wrong_role: function is not available in a clean-room session (clean tools: spec_read, spec_list, spec_export).
```

The text of `wrong_role` names the three spec tools. The three session tools are also allowed.

### Docs generated by the tests

`docs/TOOLS.md` is generated from `src/airlock/config/catalog.py`. Do not edit it by hand. After a change to the catalog:

1. Run `pytest -q tests/test_docs.py`. The test writes `docs/TOOLS.md.new` and fails.
2. Move the new file over the old one:

   ```powershell
   Move-Item -Force docs\TOOLS.md.new docs\TOOLS.md
   ```

3. Run the test again. It passes.

A new error code needs a row in `docs/TROUBLESHOOTING.md`.

## Add a tool: worked example

This example adds a tool `section_names` that lists the section names of a binary. The tool is a sketch to show the steps. It uses a derived value from `pefile`. The tool goes into the existing set `core`.

### Step 1. Put the tool in the catalog

Edit `src/airlock/config/catalog.py`. Add the name to the set, and add a one-sentence summary to `TOOL_SUMMARIES`:

```python
*_set("core", ["open_binary", "list_binaries", "outline", "search",
               "function", "xrefs", "callgraph", "strings", "section_names"]),
```

```python
TOOL_SUMMARIES: dict[str, str] = {
    ...
    "section_names": "List the section names of a binary.",
}
```

Set the flags that apply: `writes=True` for a tool that changes the Ghidra project, `clean_safe=True` only for a tool that never returns code, addresses or bytes, `always_on=True` only for a tool that must not be hidden. A new tool has none of these flags in most cases. A new set needs an entry in `SET_SUMMARIES`.

Examples of the flags in the catalog:

```python
*_set("spec_read", ["spec_read", "spec_list"], clean_safe=True, always_on=True),
*_set("spec_read", ["spec_export"], clean_safe=True),
*_set("admin", ["index_status", "program_scan", "project_create"], always_on=True),
*_set("annotate", ["rename", "retype", "comment", "annotate",
                   "struct_define", "patch_bytes"], writes=True),
```

The first line makes two tools visible to the clean role and impossible to hide. The second line makes one tool visible to the clean role. A deny list can hide it. The third line makes three tools impossible to hide. The last statement makes six tools that need `allow_writes`. A tool that is not in the catalog fails at start-up, because the decorator `tool(name, description)` refuses its name. A tool in the catalog without a summary fails the test `test_every_tool_has_a_summary`.

### Step 2. Write the tool with `@tool`

Add the function to a module under `src/airlock/server/tools/`. The decorator `tool(name, description)` refuses a name that is not in the catalog.

```python
@tool("section_names", "List the section names of a binary.")
def section_names(ctx: ServerContext, binary: str = "", cursor: str = "", budget: int = 0) -> str:
    got = bind_many(ctx, binary)
    if isinstance(got, str):          # a one-line error from the binary lookup
        return got
    bounds, _skipped = got
    lines: list[str] = []
    for bd in bounds:
        art = ctx.indexer.paths(bd.project).artifacts / bd.binary.sha256
        pe = pefile.PE(str(art), fast_load=True)
        for s in pe.sections:
            name = s.Name.rstrip(b"\0").decode("ascii", "replace")
            lines.append(f"{name} {bd.addr(pe.OPTIONAL_HEADER.ImageBase + s.VirtualAddress)}")
    bud = budget_for(ctx, budget)
    return fit_lines(lines, bud, "code", tool="section_names", args={"binary": binary})[0]
```

The pieces come from the shared helpers:

- `bind_many` and `Bound` (in `server/tools/common.py`) resolve the `binary` argument and give the store.
- `budget_for` reads the budget from the config.
- `fit_lines` and `resume_lines` (in `server/budget.py`) cut the result at the budget and write the `cursor=` line. A call with only `cursor=` continues the stored query.
- `bd.addr(...)` formats an address with the right width.

If the function is in a new module, import it in `registry.load_tool_modules()` in `src/airlock/server/registry.py`:

```python
from airlock.server.tools import section_tools  # noqa: F401
```

If the function goes into an existing module, nothing else is needed, because that module is already imported.

### Step 3. Test the tool

Write a test file or add a test to an existing file. Use the synthetic helpers `make_ctx` and `fill` from `tests/test_tools.py`, as `tests/test_cpp.py` does. Check the output text and one error line.

```powershell
pytest -q tests/test_section_names.py
pytest -q tests/test_no_hints.py tests/test_docs.py tests/test_server.py
```

Example of a call of the sketch tool and its response (placeholder values):

```text
section_names
```

```text
.text 0x00401000
.rdata 0x0040a000
.data 0x0040c000
.rsrc 0x00410000
```

An unknown binary gives the one-line error of the lookup, for example `error not_found: ...`. Check this line in the test.

### Step 4. Refresh the docs

1. Run `pytest -q tests/test_docs.py` and move `docs/TOOLS.md.new` over `docs/TOOLS.md` (see above).
2. Add the tool to `docs/DESIGN.md` section 6, in the table of its set.
3. Add a row to `docs/TROUBLESHOOTING.md` for every new error code.
4. Update `docs/HANDOVER.md`.

### Step 5. Check the rules

- The description is one sentence and has no output schema.
- The result is plain text, one item per line, inside the token budget.
- Every error is one line with the form `error <code>: <what happened>.` and has no advice to the agent.
- The code of a clean-safe tool never returns code, addresses or bytes.
- Run `pytest -q` before you commit.

## Change the index schema

The SQLite index has a schema version. The constant `SCHEMA_VERSION` is in `src/airlock/index/store.py` (now 17). The folder `src/airlock/index/migrations/` has one function for each step. A new index file gets the full `schema.sql` and the current version. An old file gets the functions one after the other, each in one transaction. A file with a newer version than the code stops with `index schema 17 is newer than supported 16`. A missing step stops with `no migration to schema version 17`.

Steps for a new table or column (the example adds a derived column to the table `edge`):

1. Change `src/airlock/index/schema.sql` so that a new index is correct.
2. Raise `SCHEMA_VERSION` in `src/airlock/index/store.py`.
3. Add the step in `src/airlock/index/migrations/__init__.py`. The step must be safe to run twice:

   ```python
   def _v18(db: sqlite3.Connection) -> None:
       """Edge column ``weight``: derived, rebuilt with the call graph."""
       if not any(r[1] == "weight" for r in db.execute("PRAGMA table_info(edge)")):
           db.execute("ALTER TABLE edge ADD COLUMN weight INTEGER")


   MIGRATIONS.setdefault(18, _v18)
   ```

4. Keep anything except notes and specifications rebuildable. A derived table is filled again by the code that owns it, for example `server/dotnet_meta.py` for the `.NET` tables.
5. Add a test that checks the step. The tests of the Delphi and MFC tables show the form: they check `SCHEMA_VERSION >= 14 and 14 in MIGRATIONS`, they check the columns with `PRAGMA table_info`, they set the version in an old file back, they open it with `Store` and they check that `schema_version` is current.
6. Run the full suite (`pytest -q`). A change of the schema is one of the cases for a full run.

## Commit rules

- Commit in small steps with clear messages.
- Run `pytest -q` before each commit.
- Never commit analysed third-party binaries, Ghidra projects or index files. The file `.gitignore` excludes `tests/fixtures/`, `*.gpr`, `*.rep/`, `*.sqlite` and related files.
- Never commit signature databases, IDR knowledge bases or WARP libraries. They come from licensed software or from other projects.
- Do not write the names of commercial programs that you analysed, or strings or addresses from them, in files that you push. The repository is public.
- Keep `docs/HANDOVER.md` current at the end of a work session: the state, what you verified and what is next.

## Release process

The workflow `.github/workflows/release.yml` builds the wheel and the source archive. To make a release:

1. Run the full test suite: `pytest -q`.
2. Change `__version__` in `src/airlock/__init__.py` (for example `0.1.0`), update `docs/HANDOVER.md`, and commit.
3. Create a tag with the same version and a `v` in front:

   ```powershell
   git tag v0.1.0
   git push origin v0.1.0
   ```

   If the tag and the version differ, the workflow stops with this line:

   ```text
   error: tag v0.1.1 does not match __version__ 0.1.0 in src/airlock/__init__.py
   ```

   To correct a wrong tag, delete it and create it again:

   ```powershell
   git tag -d v0.1.1
   git push origin :refs/tags/v0.1.1
   ```

4. The workflow checks that the tag and `__version__` agree. It builds the wheel and the source archive with `uv build`, starts `airlock --version` from the wheel, and runs the unit tests on Windows. Then it creates a GitHub release with the two files.

To build the files without a release, start the workflow by hand (Actions, release, Run workflow). The files then go to the run as the artifact `dist`. The GitHub CLI starts the same run:

```powershell
gh workflow run release.yml
gh run list --workflow release.yml
```

The release workflow has three jobs. The job `build` builds the files on Linux. The job `test` runs `pytest -q` on Windows with Python 3.13. The job `release` runs only for a tag. It needs both other jobs and publishes the release with generated notes. The CI workflow `ci.yml` runs `pytest -q` on Windows with Python 3.12 and 3.13 for every push and pull request.

After the release, check the wheel:

```powershell
uvx --python 3.13 --from dist/airlock-0.1.0-py3-none-any.whl airlock --version
```

To build the wheel on your machine:

```powershell
uv build              # or: pip install build; python -m build
```

The files go to `dist\`. See [Installation](Installation) for the install ways.

## Repository layout

| Path | What it holds |
|---|---|
| `src/airlock/` | The package. Top-level modules: `cli.py` (the `airlock` command), `doctor.py` (install checks), `ghidra_install.py` (finds the Ghidra and JDK install), `logs.py`, `paths.py` (data folders) and `projects.py` (project folders, scan, toolchain detection). |
| `src/airlock/config/` | The config file: the key list (`keys.py`), the tool catalog (`catalog.py`), the loader, the generated template, editing, upgrade and report code. |
| `src/airlock/index/` | The SQLite index: `schema.sql`, `store.py` and the migrations. |
| `src/airlock/index/migrations/` | The schema migrations from one version to the next. |
| `src/airlock/server/` | The MCP server and everything that runs without Ghidra: the app, the budget and cursor code, selectors, the registry, the indexer, the parsers for C++, MFC, Qt, Delphi and .NET metadata, PE resources, features, clusters, specifications, roles and file formats. |
| `src/airlock/server/tools/` | One module per group of tools. Each tool is registered with `@tool`. |
| `src/airlock/worker/` | The worker process: the request loop, the protocol, the client and the pool. |
| `src/airlock/worker/ghidra_ops/` | The Ghidra operations: extraction, decompile, annotate, data flow, disassembly, fixups, Qt dispatch, Delphi strings, Pascal conventions and WARP block data. |
| `src/airlock/win/` | Windows helpers: the kill-on-close job object and the network drive check. |
| `tests/` | The tests, with the options in `conftest.py`. |
| `tests/realdata/` | The real-data suite (off by default). |
| `docs/` | `DESIGN.md`, `HANDOVER.md`, `INSTALL.md`, `QUICKSTART.md`, `REFERENCE.md`, `TOOLS.md` (generated) and `TROUBLESHOOTING.md`. |
| `.github/workflows/` | `ci.yml` (tests on every push) and `release.yml` (wheel, tests and GitHub release on a tag). |

## Related pages

- [Architecture](Architecture) explains the two processes.
- [Tools-Overview](Tools-Overview) lists the tools.
- [Legal-and-FAQ](Legal-and-FAQ) has the license and the legal note.
