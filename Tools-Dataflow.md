The dataflow set has three tools. They use the decompiler p-code of Ghidra to trace values, show switch tables and find constants. All three are dirty-role tools: they return addresses and decompiler-derived data, so a clean session cannot call them.

For the output rules that all tools share (budget, cursor, error lines), see [Output-Conventions](Output-Conventions). For the other sets, see [Tools-Overview](Tools-Overview).

## Set facts

| Tool | Set | clean_safe | writes | always_on | Default state |
|---|---|---|---|---|---|
| `trace_values` | dataflow | no | no | no | on |
| `switch_tables` | dataflow | no | no | no | on |
| `constants` | dataflow | no | no | no | on |

- The set is on by default. You can switch it off with `disabled_sets` or `disabled_tools` in `config.jsonc` (see [Configuration](Configuration)).
- All three tools need an analysed native binary. They send one request to the worker and read the p-code of the function. They do not change the Ghidra project.
- Managed .NET code has no native code. `trace_values` and `switch_tables` return `error not_native` for a .NET binary or for an imported (external) function. `constants` skips .NET binaries.
- Addresses use the format `0x` plus lowercase hex, zero-padded to the pointer size of the binary.

## Common parameters

These parameters have the same meaning in all three tools.

| Name | Type | Default | Meaning |
|---|---|---|---|
| `binary` | string | `""` | The binary to use. Empty means the default binary of the session (for `constants`: every binary of the project). |
| `cursor` | string | `""` | The cursor id from a `… N more lines. cursor=<id>` footer. Pass only the cursor to read the next page. |
| `budget` | int | `0` | Token budget for this response. `0` means the value of `defaults.token_budget` (2000 tokens). |

When the output is longer than the budget, the tool cuts it at a line boundary and ends with `… N more lines. cursor=<id>`. The rest is stored under the cursor.

## Tools

### trace_values

Trace a variable or parameter of a function through the decompiler def-use chains and into the callees.

Set: dataflow. Flags: none (not clean_safe, no writes, not always_on).

| Name | Type | Default | Meaning |
|---|---|---|---|
| `function` | string | `""` | The function to analyse: a name, an address, or a `binary!function` target. |
| `variable` | string | `""` | A variable name as it appears in the decompiled C, for example `local_10` or `iVar2`. |
| `param` | int | `0` | The number of the parameter. `1` is the first parameter. |
| `depth` | int | `2` | How many call levels to follow into callees. Allowed values: 0 to 5. |
| `binary` | string | `""` | The binary that holds the function. |
| `cursor` | string | `""` | Cursor of a cut result. |
| `budget` | int | `0` | Token budget for this response. |

You must give `variable`, or a `param` of 1 or more.

Output: the first line names the traced value and the function. Each next line is one fact, indented by call level (two spaces per level). A line has a kind, an address when one is known, and the p-code text. The kinds are `def` (a definition), `use`, `alias`, `call`, `store`, `cmp` (a compare), `return`, `into` (the value enters a callee, shown with the callee parameter) and `note`. The worker returns at most 120 rows.

Example 1: trace the first parameter (default depth 2).

```
trace_values(function="parse_header", param=1)
```

```
param 1 in parse_header 0x00401000
  def 0x00401000 = param_1
  use 0x00401012 iVar1 = *(param_1 + 0x4)
  call 0x00401020 read_field param_1, iVar1
    use 0x00402100 uVar2 = *(param_1 + 0x8)
    store 0x00402110 *(param_1 + 0xc) = uVar2
```

Example 2: trace a named variable and do not follow the callees (`depth=0`).

```
trace_values(function="parse_header", variable="local_10", depth=0)
```

```
local_10 in parse_header 0x00401000
  def 0x00401030 = read_field(param_1, iVar1)
  use 0x00401040 local_14 = local_10 + 0x1
```

Example 3: trace deeper, select the binary, and limit the response size.

```
trace_values(function="parse_header", param=2, depth=4, binary="app.exe", budget=600)
```

```
param 2 in parse_header 0x00401000
  def 0x00401000 = param_2
  use 0x00401058 call copy_buf param_2, iVar1
… 14 more lines. cursor=c7
```

Example 4: read the next page.

```
trace_values(cursor="c7")
```

Example 5: a trace with call levels. The row kinds `call`, `into` and `cmp` show how the value reaches a callee and a compare. A row without a known address has no address field. The trace stops at the row limit.

```
trace_values(function="parse_header", variable="local_8", depth=1)
```

```
local_8 in parse_header 0x00401000
  def 0x00401002 = FUN_00401500(param_1, 0x5)
  call 0x00401009 FUN_00401800(param_1, local_8) arg 2
    into FUN_00401800 param_2
    cmp 0x00401030 param_2 == 0x20
… trace cut at the line limit (depth 1)
```

Example 6: no result.

```
trace_values(function="parse_header", variable="unused_var")
```

```
unused_var in parse_header 0x00401000
  no definition or use found
```

Notes:

- If the trace finds nothing, the output has the line `  no definition or use found`.
- If the trace is cut at the row limit, the last line is `… trace cut at the line limit (depth N)`. Use a lower `depth` or a more specific `variable`.
- Names such as `local_10` and `iVar2` come from the decompiled C of the function. Read the C first with `function` (see [Tools-Core-and-Types](Tools-Core-and-Types)).

Errors: `bad_args` (neither `variable` nor `param` given, or `depth` outside 0 to 5), `not_native`, `not_found`, `ambiguous`, `bad_target`, `unbound`, `bad_cursor` and worker errors. See [Troubleshooting](Troubleshooting).

Each error with the call that causes it:

```
trace_values(function="parse_header")
```

```
error bad_args: needs variable= (a name from the decompiled C, e.g. local_10 or iVar2) or param= (1 for the first parameter).
```

```
trace_values(function="parse_header", param=1, depth=9)
```

```
error bad_args: depth must be 0 to 5.
```

```
trace_values(function="imported_api", param=1)
```

```
error not_native: 'imported_api' has no native code to analyse.
```

```
trace_values(function="no_such_function", param=1)
```

```
error not_found: no function or import named 'no_such_function'. close names: no_such_func 0x00401200.
```

In a project with several binaries and no `binary=`, the text is `error not_found: no function or import named 'no_such_function' in 2 ready binaries.`

```
trace_values(function="init", param=1)
```

```
error ambiguous: 'init' matches 2 functions: a.exe!init 0x00401000, b.dll!init 0x10001000.
```

```
trace_values(function="parse_header", param=1)
```

```
error unbound: no project is open.
```

The last call is made in a session that did not call `project_open`. The error line may add `projects: <names>.`

```
trace_values(cursor="c99")
```

```
error bad_cursor: cursor 'c99' is unknown or expired.
```

A worker error has the same form. The decompiler can fail on a function:

```
error decompile_failed: cannot decompile parse_header: timeout. details in logs\worker.log.
```

### switch_tables

Show the switch tables that the decompiler recovered in a function: case values and their target addresses.

Set: dataflow. Flags: none.

| Name | Type | Default | Meaning |
|---|---|---|---|
| `function` | string | `""` | The function to analyse: a name, an address, or a `binary!function` target. |
| `binary` | string | `""` | The binary that holds the function. |
| `cursor` | string | `""` | Cursor of a cut result. |
| `budget` | int | `0` | Token budget for this response. |

Output: a first line with the function name and entry address. Then, for each switch, one line `switch at <address>: <N> entries`, one line per target address with its case values, and a `default` line when the switch has one. Consecutive case values are shown as a range (`0..2`). Cases that go to the same target are joined on one line. Values with the high bit set are shown as negative numbers.

Example 1: a function with one switch table.

```
switch_tables(function="dispatch_cmd")
```

```
dispatch_cmd 0x00403000
switch at 0x0040301a: 6 entries
  case 0..2 -> 0x00403040
  case 3 -> 0x00403060
  case 4,5 -> 0x00403080
  default -> 0x004030a0
```

Example 2: a function without a table, in a named binary.

```
switch_tables(function="init_ui", binary="app.exe")
```

```
init_ui 0x00405000
no switch table recovered (compare chains and tables the decompiler did not resolve are not listed).
```

Notes:

- The tool lists only tables that the decompiler resolved. A chain of `if` compares is not a switch table.

Example 3: a switch with negative case values. A value with the high bit set is shown as a negative number.

```
switch_tables(function="dispatch_cmd")
```

```
dispatch_cmd 0x00403000
switch at 0x0040301a: 3 entries
  case -1,0 -> 0x00403040
  case 5 -> 0x00403060
  default -> 0x004030a0
```

Example 4: a function in a project with several binaries. The binary name is in a fact note after the address.

```
switch_tables(function="dispatch_cmd")
```

```
dispatch_cmd 0x00403000 (binary app.exe)
no switch table recovered (compare chains and tables the decompiler did not resolve are not listed).
```

Example 5: a cut result with `budget=` and the next page.

```
switch_tables(function="big_dispatch", budget=300)
```

```
big_dispatch 0x00404000
switch at 0x00404010: 120 entries
  case 0 -> 0x00404100
… 118 more lines. cursor=c4
```

```
switch_tables(cursor="c4")
```

Errors: `not_native`, `not_found`, `ambiguous`, `bad_target`, `unbound`, `bad_cursor` and worker errors. See [Troubleshooting](Troubleshooting). The lines have the same form as in `trace_values`.

```
switch_tables(function="imported_api")
```

```
error not_native: 'imported_api' has no native code to analyse.
```

```
switch_tables(function="")
```

```
error bad_target: empty target.
```

### constants

Find the functions that use an immediate constant, such as a magic number or a record tag.

Set: dataflow. Flags: none.

| Name | Type | Default | Meaning |
|---|---|---|---|
| `value` | string | `""` | The constant. Decimal (`1234`) or hex (`0x4d5a`). Underscores are ignored. A negative value is allowed. |
| `limit` | int | `30` | The maximum number of functions on a page. The minimum is 1. |
| `binary` | string | `""` | The binary to search. Empty means every native binary of the project. |
| `cursor` | string | `""` | Cursor of a cut result. |
| `budget` | int | `0` | Token budget for this response. |

Rule: the absolute value must be 0x80 or more. Smaller values fit in one byte and occur in nearly every function.

Output: a first line `<value in hex> used by <N> functions`. Then one line per function: the name, the entry address, how many instructions use the constant, and the address of the first use. When the search covers more than one binary, each name has the prefix `binary!`. A use outside any function is shown as `(no function)`.

Example 1: find a magic number.

```
constants(value="0x4d5a")
```

```
0x4d5a used by 2 functions
check_header 0x00401000 uses 1 first 0x00401024
load_module 0x00402200 uses 2 first 0x00402230
```

Example 2: search one binary with a decimal value and a lower limit. The first page has one function. The cursor gives the next page.

```
constants(value="65536", limit=1, binary="app.exe")
```

```
0x10000 used by 3 functions
alloc_pool 0x00403400 uses 3 first 0x00403411
… 2 more lines. cursor=c3
```

Example 3: no match.

```
constants(value="0xdeadbeef")
```

```
no function uses 0xdeadbeef as an immediate.
```

Notes:

- The search finds an instruction that holds the scalar. It does not find a constant that the compiler computed at run time.

Example 4: a project with several binaries. Each name has the prefix `binary!`.

```
constants(value="0x4d5a")
```

```
0x4d5a used by 3 functions
app.exe!check_header 0x00401000 uses 1 first 0x00401024
lib.dll!load_module 0x10002200 uses 2 first 0x10002230
lib.dll!(no function) 0x10009000 uses 1
```

Example 5: a negative value.

```
constants(value="-0x1000")
```

```
-0x1000 used by 1 functions
mask_addr 0x00406000 uses 1 first 0x00406011
```

Errors: `bad_args` (the value is not a number, is below 0x80, or `limit` is below 1), `not_native` (no native binary to search), `unbound`, `bad_cursor`, and worker errors. See [Troubleshooting](Troubleshooting).

```
constants(value="abc")
```

```
error bad_args: value must be a number like 0x4d5a or 1234.
```

```
constants(value="0x10")
```

```
error bad_args: values below 0x80 are encoded in one byte and occur in every function.
```

```
constants(value="0x4d5a", limit=0)
```

```
error bad_args: limit must be at least 1.
```

```
constants(value="0x4d5a", binary="managed.exe")
```

```
error not_native: no native binary to search.
```

```
constants(value="0x4d5a", binary="missing.exe")
```

```
error not_found: no binary 'missing.exe' in project 'proj' (have: app.exe, lib.dll).
```

```
constants(value="0x4d5a", binary="app")
```

```
error ambiguous_binary: 'app' matches 2 binaries: app.exe (0123456789ab), app.dll (ba9876543210).
```

## Related

- [Tools-Core-and-Types](Tools-Core-and-Types) for `function`, `xrefs` and `callgraph`.
- [Indexing-Pipeline](Indexing-Pipeline) for how the binaries are analysed before these tools run.
