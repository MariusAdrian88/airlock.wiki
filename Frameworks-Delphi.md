airlock reads the metadata of Delphi and Free Pascal (FPC, Lazarus) programs. It recovers classes from the VMTs, published methods, fields, properties, DFM forms and event handlers. It names Delphi runtime routines from signature databases, and it improves the decompiled C for Pascal strings and the Pascal calling convention. The tools are in the `delphi` set, which is **off by default**.

## Enable the set

The default value of `disabled_sets` in `%APPDATA%\airlock\config.jsonc` is `["delphi", "dotnet"]`. The generated file lists every set on its own line. A line without `//` hides the set. A line that starts with `//` shows the set.

```jsonc
"disabled_sets": [
    // "delphi",     // shown
    "dotnet",        // hidden
],
```

1. Comment out the `"delphi",` line, or remove it from the list.
2. Run `airlock config validate` to check the file.
3. Restart the MCP client, so that it starts a new `airlock serve` process. airlock has no runtime switch for sets.

After the restart, the three tools `delphi_classes`, `delphi_forms` and `delphi_events` are in the tool list of the client. You can also change the key from the command line. The command `airlock config --set` writes the value to `config.jsonc`. A list is a comma separated value. The value `dotnet` leaves only `dotnet` hidden:

```powershell
airlock config --set disabled_sets dotnet
airlock config validate
```

```text
disabled_sets = ["dotnet"]
config ok
```

See [Configuration](Configuration) for the file format. The `vtable` tool is in the `cpp` set and works for Delphi classes also when the `delphi` set is off.

The set only controls which tools the agent sees. airlock reads the Delphi metadata when a binary becomes ready, whatever the set. The hints in other tools such as `function` use this data.

## What airlock detects

| Item | Source in the file |
|---|---|
| Delphi and FPC toolchain | `TPF0` form resources, Delphi or Embarcadero strings, or the FPC version string `FPC x.y.z [date] for <cpu> - Win32` |
| Classes | The VMT. airlock finds the self pointer slot, then reads `IntfTable`, `AutoTable`, `InitTable`, `TypeInfo`, `FieldTable`, `MethodTable`, `DynamicTable`, `ClassName`, `InstanceSize` and `Parent`. |
| Unit of a class | The class type info, which ends with the unit name |
| Published methods | The method table: name and code address |
| Extended method RTTI (Delphi 2010 and later) | Records with the kind, dispatch type, visibility and virtual index of every method that has RTTI, also private and protected ones |
| Published fields | The field table: offset, type and name |
| Properties and accessors | `TPropInfo` records in the class type info |
| Forms and components | `RT_RCDATA` resources that start with `TPF0` (binary DFM) |
| Event handlers | DFM properties that start with `On` and name a method |
| Dynamic and message methods | The dynamic table (Delphi) and the message tables (FPC) |
| Interfaces | The interface table, with the GUID and the method table of each interface |
| String literals | The constant headers of `UnicodeString`, `AnsiString` and `WideString` |
| FPC classes | The FPC VMT, which has its own layout |

## How it works

### VMTs and RTTI

The reader runs on the server side from the PE bytes. It scales with the pointer size. The self pointer pattern finds the classes. The longest layout that passes the name check wins. A class from Delphi 2009 and later is read with the positive-offset layout. A Delphi 2007 or older layout is accepted by the same scan, but it is not verified on a real file.

The method table gives the names and addresses of published methods. The extended method table (Delphi 2010 and later) gives every method with RTTI, with these facts:

- the kind: static class method, method, class method, constructor or destructor;
- the dispatch type: static, virtual, dynamic or message;
- the visibility: private, protected, public or published;
- the virtual index, or the message number.

Property accessors are read from the `TPropInfo` records. A field accessor and a virtual accessor are decoded. The accessor name is not in the file. airlock shows `Get<Prop>` or `Set<Prop>` and says that the name is by convention.

The tool `function` shows these data as hints for a function. Each line below is one hint (placeholder names):

```text
TMainForm.Button1Click (published)
rtti: Main.TMainForm.Helper
rtti: System.Classes.TComponent.Create
prop: Main.TMainForm.GetTitle (getter of Title, name by convention)
TMainForm::vslot 2
TMainForm::vslot 5 (Refresh)
shared stub of virtual slots 3, 4, 7: an abstract or empty method; the slots have no common method name
```

The first line is a published method. The next two lines come from the extended method RTTI (Delphi 2010 and later), also for private and protected methods. The `prop:` line is a property accessor. A `vslot` line is a virtual method of a class. The name in brackets appears when every class that uses the code gives the same name. The last line is a code address that sits in several virtual slots. This code is a shared stub, not a method.

### DFM forms

A DFM is a resource that starts with `TPF0`. airlock reads each component with its class, name and properties, and the child components. An event is a property whose name starts with `On` and an upper-case letter and whose value is an identifier. airlock looks up the handler name in the published methods of the form class and its ancestors. For a component inside an inherited frame it uses the class of the nearest `inline` ancestor. A form whose class is not linked into the binary stays unresolved.

Components of one class that share a handler form one hint, for example `handler OnExecute of 6 TAction: actA "A", actB "B", ... in form TMainForm`.

Example of the hints that `function` shows for a handler. The first line has one binding. The second line has several components of one class that use the same handler:

```text
handler OnClick of Button1 (TButton "Run") in form TMainForm
handler OnExecute of 6 TAction: actFlushHosts "Hosts", actFlushLogs "Logs", actFlushStatus "Status", +3 more in form TMainForm
```

A group that has more than 24 components names the first 24 and counts the rest (`+N more`).

A form that uses an inline frame shows the events of the frame components under the class of the nearest `inline` ancestor. A component whose event name has no match in the published methods of the form class or its ancestors shows `(not in the published methods)` in `delphi_events`.

### Strings

A Delphi 2009 and later string literal has a constant header (code page, element size, reference count and length) followed by the characters. The code passes the address of the characters. The worker step `delphistr` does this:

- It types the characters as string data.
- It follows each reference to the call that uses it, and it changes the type of the register or stack parameter of the callee to `wchar_t *` or `char *`. Signatures that you or an agent set are kept.
- It finds ShortString literals through the references from code and types them.
- It finds concatenation routines (`UStrCatN`, `LStrCatN`, `WStrCatN`) by the shape of their calls, and it makes the decompiler list every piece in order. Each such call points to a small helper function in a hidden memory block. The block and the helpers never show in tool output. A call of a helper shows as a call of the real routine.
- It reads the old formats of Delphi 7 to 2007 (`AnsiString` and `WideString`) where code references them.

The decompiled C then shows `L"text"` instead of a hex constant. Illustration (placeholder values):

```c
/* without the step */ FUN_0047b330(0x0047c0f4);
/* with the step    */ System.Sysutils.FileExists/*0x0047b330*/(L"config.ini");
```

A concatenation call lists every piece in order:

```c
System.@UStrCatN/*0x0040a1c0*/(&local_c, 3, L"Name: ", name, L"\r\n");
```

A ShortString literal (a length byte and the characters, used in Delphi 7 and older code) is typed as a string where the code references it. The old formats of `AnsiString` and `WideString` (Delphi 7 to 2007) are read where code references them.

### Calling conventions

32-bit Delphi and 32-bit Free Pascal code use the `register` convention. The first three arguments are in EAX, EDX and ECX (`Self` first). The other arguments are on the stack and the callee removes them. Ghidra lists the stack arguments in the wrong order for Delphi, and it loses `Self` for Free Pascal. The step `pascalconv` gives each 32-bit Pascal function a full prototype with custom storage, so that the C shows the arguments in source order. 64-bit Delphi uses the standard Win64 convention and needs no change.

Example. A 32-bit method in Pascal source:

```pascal
procedure TMainForm.Move(X, Y, Z: Integer);
```

The arguments use these places: `Self` in EAX, `X` in EDX, `Y` in ECX and `Z` on the stack. The step gives the function this prototype, so that the C shows the arguments in source order:

```c
void TMainForm_Move(TMainForm *Self, int X, int Y, int Z)
```

Without the step, Ghidra lists the stack arguments in the wrong order for Delphi (`param_4` is the last argument). For Free Pascal it loses `Self` and shows `in_EAX` and `in_ECX` in the body. A 64-bit program shows the normal Win64 prototype, without a change.

The decompiler shows a call of a dynamic method as `/*dynamic <index> -> Class.Method*/`. airlock reads the index from the load before the dispatcher call and finds the method in the dynamic table.

### Names for the runtime library

[Delphi Databases](Delphi-Databases) shows how to build each source, step by step. [Optional Programs](Optional-Programs) shows how to get the IDR and delphinja files.

The VCL and RTL routines in a program have no names. airlock gives them names from four sources, in the order of the table. A function that has no name of its own gets the name of the first source that matches. A name that you or an agent set always wins.

| Order | Source | What it is | Config key |
|---|---|---|---|
| 1 | Exact-version signature database | Built from a local Delphi install for the compiler version of the program. Names come from the RTL and VCL packages. | `delphi_sigdb_dir` |
| 2 | RTTI consensus database | Built from Delphi programs. A name is kept when independent files agree. | `delphi_sigdb_dir` |
| 3 | WARP libraries | Binary Ninja WARP files for the Delphi RTL. Your own 64-bit library from `warp-build` or the delphinja files for 32-bit programs. | `warp_dir` |
| 4 | IDR knowledge bases | `kb*.bin` files from the IDR project. 32-bit and 64-bit. | `idr_kb_dir` |

The extended RTTI of the program also names its own functions directly. This is stronger than any database.

The IDR source has three extra steps:

- **The system knowledge base runs first.** A full knowledge base of the most similar year knows the VCL, but its System unit can come from another compiler. airlock also tries the `syskb` file that matches most. Its names come first, and the full knowledge base names the rest. The analysis note shows `<file> first: <n> system routines`.
- **Rules for tiny routines.** Some central RTL routines are too short for any signature (under 10 compared bytes). airlock names them by their exact code, for 32-bit programs only: `@LStrLen` and `@DynArrayLength` (the same code, so both names are candidates), `@DynArraySetLength` (the 11-byte thunk, when its call target already has the name `DynArraySetLength`), `@LStrToPChar` and `@LStrFromString` (a jump to `@LStrFromPCharLen`). The analysis note shows `rules <n>`.
- **Long routines that Ghidra split.** The size check of a match is off for a routine with 64 or more compared bytes. Ghidra can split such a routine with a jump into its middle (for example `@LStrCat3`), so the Ghidra function is shorter than the routine.

Example. The hint of a function that a rule named:

```text
idr: System.@LStrLen | System.@DynArrayLength
```

The names are hints. airlock does not rename functions in Ghidra. Tools such as `function`, `callgraph`, `xrefs` and `search` show a name for a function that still has a `FUN_` name and has exactly one library name. A call `FUN_x(` shows as `Unit.Proc/*0x...*/(`. If a name has several candidates, the function keeps `FUN_`. A rename by a user or an agent removes the library name.

Without a configured database nothing is computed for that source. Without any of the four sources, the program still gets names from its own RTTI.

Example of the display. Before a database is present, a call shows the Ghidra name. After the database names the function, the call shows the library name with the address in a comment:

```c
/* no database */ FUN_0047b330(local_10);
/* with database */ System.Sysutils.FileExists/*0x0047b330*/(local_10);
```

The tool `function` also lists the name of the source as a hint:

```text
idr: System.@RtlThing
```

When a function has several candidate names, the hint lists them with `|` or a count `(+N)`. The function keeps its `FUN_` name in the C.

The label of a published method is the same. A published method of a Delphi class, event handlers included, is shown by its name (`TMainForm.Button1Click`) in `callgraph`, `xrefs`, `search` and `function`, in place of `FUN_`. This name wins over a library name. An address that two classes name differently is left out.

A field of a form is labelled in the C. When a variable has the type of a class that has a published field at a byte offset, the access gets a comment with the field name. The offset counts elements of the pointer type (`int *p` and `p[0x128]` is byte 0x4a0). Both forms work, `*(int *)(this + 0x4a0)` and `p[0x128]`:

```c
/* before */ *(int *)(this + 0x4a0)
/* after  */ *(int *)(this + 0x4a0)/*OpenDialog1*/
```

A rename removes the library name:

```text
rename target="0x0047b330" new_name="FileExistsWrapper"
```

After this call the C shows `FileExistsWrapper(local_10)`.

### Calls of runtime routines in the decompiled C

A worker pass (`delphirtl`) runs for 32-bit Delphi programs after the register prototypes are set. It looks at code shapes, not at names, so it works with the names of any database. It fixes four shapes that the decompiler reads wrong:

| Shape | What the pass does |
|---|---|
| The `@DynArraySetLength` thunk (`push esp; add [esp], 4; call; ret`) | The caller pushes the new length and pops it itself. The thunk gets a fourth, stack, parameter, so that the C shows the length of `SetLength`. The thunk is varargs. |
| A routine that returns its result in the flags and whose calls are followed by a conditional jump (`@LStrCmp`, `@PStrCmp`, `@AStrCmp`, `@WStrCmp`, `@SetEq`) | If only equality is tested, the routine returns a `bool` in ZF. If an ordered test follows (`jl`, `jb`, `setg`), it returns the struct `/airlock/cmpflags` with the fields `cf`, `zf`, `sf`, `of`, and the C reads `r.cf` and `r.zf`. A routine that ends with `CMP` or `TEST` before `RET` needs one call site. Other routines need three. |
| A nested procedure (a procedure inside a procedure) | The compiler passes the frame pointer of the parent as the last argument. The pass names it `parent_frame` and types it as a pointer to a struct of the stack frame of the parent. The C then reads `ADJ(parent_frame)->local_150`. The nested procedure gets a plate comment. |
| The parent of a nested procedure | It gets a plate comment: the decompiler does not see the writes of the nested procedure to the locals of the parent, so a local can show a stale value. |

When you rename or retype a local of the parent (`rename` with a variable), airlock rebuilds the frame struct. The names in the C of the nested procedures change too, and the cached C of those functions is invalidated. The pass stores its version in the program, so an older project runs it again.

Example. The C of a nested procedure before and after the pass (placeholder names):

```c
/* before */ param_4 + -0x14c
/* after  */ &ADJ(parent_frame)->local_150
```

The test program `tests/data/rtltest.dpr` of the repository is a small generic Delphi program with `SetLength` of two and three dimensions, ordered string compares and nested procedures. The Ghidra tests use it.

## Config keys

All keys are optional. Set them in `config.jsonc`. See [Configuration](Configuration).

| Key | Default | Use |
|---|---|---|
| `idr_kb_dir` | null (not used) | Folder with IDR knowledge base files. 32-bit files go in the folder or in `x86\`. 64-bit files go in `x64\`. |
| `delphi_sigdb_dir` | null (the `sigdb` folder in the data directory) | Folder with the `.sigdb` files from `airlock delphi-sigs`. |
| `warp_dir` | null (the `warp` folder in the data directory) | Folder with the `.warp` libraries. |
| `disabled_sets` | `["delphi", "dotnet"]` | Remove `delphi` to show the tools. |

Example of the keys in `config.jsonc`:

```jsonc
"idr_kb_dir": "D:\\Tools\\idr-kb",
"delphi_sigdb_dir": "D:\\airlock-data\\sigdb",
"warp_dir": "D:\\airlock-data\\warp",
```

Layout of the folders:

```text
D:\Tools\idr-kb\            32-bit files: kb2007.bin, kb2010.bin, syskb2006.bin
D:\Tools\idr-kb\x86\       32-bit files (alternative place)
D:\Tools\idr-kb\x64\       64-bit files
D:\airlock-data\sigdb\      30-32.sigdb, rtti-30-32.sigdb, fpc-3.2.2-32.sigdb
D:\airlock-data\warp\       delphi-rtl-<name>.warp (32-bit), airlock-rtl-win64.warp
```

The name of an IDR file is `kb<year>.bin` or `syskb<year>.bin`. For a year with both files, airlock uses the `kb` file, because it also holds the system units.

`airlock doctor` lists the databases that it finds. The lines have this form:

```text
[OK   ] idr_kb_dir: D:\Tools\idr-kb: 3 knowledge base file(s)
[OK   ] delphi sigdb: D:\airlock-data\sigdb: 30-32.sigdb, rtti-30-32.sigdb
[OK   ] warp libraries: D:\airlock-data\warp: airlock-rtl-win64.warp
```

When a folder has no files, the line says so: `no kb*.bin / syskb*.bin found` (status `WARN`), `none in <folder>; build them from your own install with ...` and `none in <folder>; optional, delphi-rtl-*.warp from ...`.

The knowledge bases, the signature databases and the WARP libraries are derived data. The signature databases come from licensed software. Never commit them to a repository.

## The command `airlock delphi-sigs`

The command builds and checks the signature databases. It needs `capstone` for the build steps. Install it with `pip install -e .[sigs]` or `pip install capstone`. The build needs the install of the compiler. The finished database does not need the install.

```text
airlock delphi-sigs <action> [paths...] [options]
```

| Action | Arguments | What it does |
|---|---|---|
| `build` | `<Delphi install folder>` (the one with `bin` and `Redist`) | Reads the RTL and VCL packages, masks the address-dependent bytes and writes one database per compiler version and bit size. |
| `list` | none | Lists the databases in the output folder. |
| `kit` | `<install folder> <destination>` | Copies the minimal files that `build` needs, so that you can remove the install. `build` works on the kit like on the install. |
| `rtti-build` | one or more folders with Delphi programs (one folder is one product) | Builds the RTTI consensus database from the extended RTTI of the programs. |
| `warp-build` | installs or kits | Builds your own WARP library from rebuilt reference programs. |
| `oracle` | `<binary> <map file>` | Measures how well the databases name the routines of a program that has a linker map. |
| `fpc-build` | FPC install folders or `fpc.exe` files | Builds the databases for Free Pascal. |
| `fpc-oracle` | a program built with `-g` | Measures the Free Pascal databases. |

Options:

| Option | Applies to | Meaning |
|---|---|---|
| `--bits {32,64,both}` | `build`, `warp-build` | The platform. The default of `build` is `both`. |
| `--out OUT` | all build actions | The output folder. The default is `delphi_sigdb_dir` (for `warp-build`: `warp_dir`). |
| `--jobs N` | `build` | Number of worker processes. |
| `--units` | `build` | Also builds a package of all compiled units with `dcc` and reads its map file. This adds the private routines. It takes many minutes. |
| `--map BINARY MAP` | `build`, `warp-build` | Adds the routine names of a program and its linker map (`-GD`). Can repeat. |
| `--work WORK`, `--keep-work` | `build --units` | Work folder, and keep the files. |
| `--min-binaries N` | `rtti-build` | Distinct files that must agree. The default is 3. |
| `--min-products N` | `rtti-build` | Distinct products that must agree. The default is 1. |
| `--exclude FILE` | `rtti-build` | Leave a file out. Can repeat. |
| `--indy` | `rtti-build` | Also keep the Indy (`Id*`) units. |
| `--own DIR` | `oracle` | The folder with the `.dcu` files of the program's own units. |
| `--hide-exact`, `--warp-dir DIR` | `oracle` | Hide the database of the exact compiler and measure the others, with and without WARP. |
| `--lazarus DIR` | `fpc-build` | The Lazarus folder. This adds the LCL. |
| `--source DIR` | `fpc-build` | A Pascal source folder whose identifiers restore the case of names. Can repeat. |
| `--own-units a,b` | `fpc-oracle` | The units that are the program's own code. |
| `-v` | all | Verbose output. |

Example commands:

```powershell
airlock delphi-sigs build "D:\Tools\DelphiInstall"
airlock delphi-sigs build "D:\Tools\DelphiInstall" --bits 64 --units
airlock delphi-sigs list
airlock delphi-sigs kit "D:\Tools\DelphiInstall" "D:\Tools\DelphiKit"
airlock delphi-sigs rtti-build "D:\samples\product-a" "D:\samples\product-b" --min-products 2
airlock delphi-sigs warp-build "D:\Tools\DelphiKit" --bits 64
airlock delphi-sigs fpc-build "C:\fpc\3.2.2" --lazarus "C:\lazarus"
```

Each action prints one summary line for each file that it writes. The numbers below are placeholders:

```text
# build
D:\airlock-data\sigdb\30-32.sigdb: compiler 30, 32-bit, <packages> packages, <names> names, <routines> distinct routines, <size> KB, <seconds> s
# build with --map: the text ", N from maps" follows the names
# build --units: a line for the units step
64-bit units: <packages> packages, <units> units, <excluded> left out, <stubbed> resource files stubbed, <program units> units in a program, <rounds> rounds, <seconds> s
# list
30-32.sigdb: compiler 30, 32-bit, <names> names, <size> KB, built <date> from <install folder>
fpc-3.2.2-32.sigdb: FPC 3.2.2, 32-bit, <names> names, <size> KB, built <date> from <install folder>
# list with an empty folder
no signature databases in D:\airlock-data\sigdb
# kit
D:\Tools\DelphiKit: kit of <size> MB; use it like the install: delphi-sigs build
# rtti-build
D:\airlock-data\sigdb\rtti-30-32.sigdb: compiler 30, 32-bit, <binaries> binaries, <names> names, <shapes> code shapes (<n> names agreed by several products, <n> by one), <n> stub shapes dropped, <size> KB, <seconds> s
# warp-build
D:\Tools\DelphiKit: 64-bit, <packages> packages, <units> units, <excluded> left out
D:\airlock-data\warp\airlock-rtl-win64.warp: <guids> function GUIDs, <names> names, <size> KB
# fpc-build
D:\airlock-data\sigdb\fpc-3.2.2-32.sigdb: FPC 3.2.2, 32-bit, <programs> programs, <names> names, <routines> distinct routines, <size> KB, <seconds> s
```

The lines that start with `#` are comments for this page. airlock does not print them.

Examples of the messages when the call is wrong:

| Call | Message |
|---|---|
| `airlock delphi-sigs build` | `airlock: give the Delphi install folder (the one with bin and Redist)` |
| `airlock delphi-sigs kit D:\Tools\DelphiInstall` | `airlock: kit needs <install folder> <destination folder>` |
| `airlock delphi-sigs rtti-build` | `airlock: give one or more folders with Delphi programs (one product per folder)` |
| `airlock delphi-sigs oracle prog.exe` | `airlock: oracle needs <binary> <map file>` |
| `airlock delphi-sigs fpc-build` | `airlock: give the FPC install folder (or fpc.exe)` |
| `airlock delphi-sigs fpc-oracle` | `airlock: fpc-oracle needs <binary built with -g>` |
| `airlock delphi-sigs rtti-build D:\samples\a` (too few files agree) | `no database written: no Delphi program with extended RTTI, or too few binaries agree` |

The action `oracle` compares the names from the databases with the names in a linker map. The output has this form (the values are placeholders):

```text
compiler <n>, <bits>-bit, <n> database names, <n> map routines, <n> library (<pct>%)
[sigdb] all: <n> routines, right <n> (<pct>%), exact <n> (<pct>%), wrong <n> (<pct>%), none <n> (<pct>%)
[sigdb] >=<bytes> bytes: <n> routines, right ...
[+calls] all: ...
[+calls] newly named: ...
own code named: <n> of <n>
```

`oracle --hide-exact` leaves out the database of the exact compiler. It then measures the other databases without WARP and with WARP (`--warp-dir`). The action `fpc-oracle` prints the same form for a Free Pascal program that you built with `-g`. Use `--own-units a,b` to name the units that are the program's own code, and `--own DIR` for `oracle`.

The files in the output folder are named by compiler and bit size, for example `30-32.sigdb`, `rtti-30-32.sigdb` and `fpc-3.2.2-32.sigdb`. The WARP library from `warp-build` is `airlock-rtl-win64.warp` or `airlock-rtl-win32.warp`. Compilers 30 to 37 are supported by `build`.

The 64-bit packages export Itanium-style names. airlock reads them with its own demangler. It reads the routine sizes from the `.pdata` table. The 32-bit packages export C++ Builder style names.

Selection rules:

- The database of the exact compiler version names the functions first. Another database, or an IDR file, names the rest.
- A Free Pascal program uses only the database for its own version and bit size. A Delphi program never uses an FPC database.
- A routine that matches the code of more than 3 functions of one binary is not used. Very short routines are not used either, except with the context of the calls that they make.

## Tools

All three tools take `binary`, `cursor` and `budget`. They are for dirty sessions only. They work on Delphi and Free Pascal binaries. Other binaries get `error not_delphi: ... frameworks: ...`, and the reply lists the frameworks that the project has, for example `qt (app.exe)`. See [Troubleshooting](Troubleshooting).

### delphi_classes

List Delphi classes recovered from the VMTs: name, parent, unit, VMT address, sizes and counts.

Set `delphi`. Not clean safe. No write.

| Name | Type | Default | Meaning |
|---|---|---|---|
| `query` | string | empty | Keep only classes whose name or unit name contains this text. |
| `limit` | integer | 50 | Maximum number of lines. At least 1. |
| `binary` | string | empty | The binary to use. |
| `cursor` | string | empty | Continue a capped result. |
| `budget` | integer | 0 | Token budget. 0 means the default. |

Example call:

```text
delphi_classes query="Main" limit=2
```

```text
TMainForm : TForm unit Main vmt 0x0045a000 size 812 published 5 virtual 62 fields 4
TMainFrame : TFrame unit MainFrame vmt 0x0045b120 size 540 published 2 virtual 60 fields 2
```

`published` is the number of published methods, `virtual` the number of virtual slots and `fields` the number of published fields. A class without a parent, unit or fields leaves out the matching part.

The result is cut at `limit` lines and ends with a cursor line. A call with only `cursor=` continues the result:

```text
delphi_classes limit=2
```

```text
TAboutBox : TForm unit About vmt 0x00459f00 size 760 published 1 virtual 62 fields 2
TMainForm : TForm unit Main vmt 0x0045a000 size 812 published 5 virtual 62 fields 4
… 4 more lines. cursor=<id>
```

```text
delphi_classes cursor="<id>"
```

With several Delphi binaries each line starts with `binary!`. The parameter `binary` limits the list to one binary:

```text
delphi_classes binary="app.exe" query="Main"
```

Errors and replies, each with the call that causes it:

| Call | Reply |
|---|---|
| `delphi_classes` on a binary with an older VMT layout, or a packed binary | `no Delphi classes: no VMT found (a Delphi version older than 2009 with another layout, or packed).` |
| `delphi_classes` on an FPC binary with no VMT | `no Free Pascal classes: no VMT found (packed, or an FPC version with another table layout than 3.x).` |
| `delphi_classes query="zzz"` | `no Delphi class matches 'zzz' (6 classes).` |
| `delphi_classes limit=0` | `error bad_args: limit must be at least 1.` |
| `delphi_classes binary="helper.dll"` (an MSVC DLL) | `error not_delphi: 'helper.dll' is not a Delphi binary; frameworks: none (msvc: helper.dll).` |
| `delphi_classes` in a project with a Qt program and an MSVC DLL | `error not_delphi: no Delphi binaries; frameworks: qt (app.exe), none (msvc: helper.dll).` |

The `frameworks:` part lists what the project has, as data. It uses the names `qt`, `mfc`, `.net` and `c++ rtti`. See [Troubleshooting](Troubleshooting).

### delphi_forms

List the DFM forms, or show the component tree of one form.

Set `delphi`. Not clean safe. No write.

| Name | Type | Default | Meaning |
|---|---|---|---|
| `form` | string | empty | A form: the resource name, the class name or the form name. The form `binary!form` selects a binary. Without it the tool lists all forms. |
| `binary` | string | empty | The binary to use. |
| `cursor` | string | empty | Continue a capped result. |
| `budget` | integer | 0 | Token budget. |

Example call without a form:

```text
delphi_forms
```

```text
TAboutBox AboutBox "About" components 6 events 1
TMainForm MainForm "Demo" components 14 events 7
```

Example call with a form:

```text
delphi_forms form="TMainForm"
```

```text
TMainForm MainForm "Demo" components 3 events 2
  Panel1: TPanel
    Button1: TButton "Run" events 1
    Edit1: TEdit
  MainMenu1: TMainMenu
```

Each line shows the component name, its class, its caption in quotes and its event count. The tree has no addresses. Use `delphi_events` for the handlers.

After the event count, a component line also shows selected property values from the DFM (stored in the column `dl_component.props`). The properties of the form itself come on one line below the first line. These values are shown: strings (`Name='text'`, a line break becomes `|`), numbers, booleans, identifiers and enums, sets (`Options=[a,b]`), lists and collections as a count (`Items=[3 items]`), and binary data as its size (`Glyph=<120 bytes>`). These are left out: layout properties (`Left`, `Top`, `Width`, `Height`, `TabOrder` and similar), `Font.*`, the event properties, and the caption property that the line already shows (`Caption`, `Text`, `Title` or `Hint`). A string longer than 1000 characters is cut with `…`, but a property whose name ends in `Filter` is never cut. The values of one component use at most 6000 characters. The tool cuts a long line by the token budget.

Example. A form with a dialog component (placeholder values):

```text
delphi_forms form="TMainForm"
```

```text
TMainForm MainForm "Demo" components 3 events 2
  Position=poScreenCenter
  Panel1: TPanel
    Button1: TButton "Run" events 1 Default=True
  OpenDialog1: TOpenDialog Filter='Text files|*.txt|All files|*.*' FilterIndex=1 Options=[ofHideReadOnly,ofFileMustExist]
```

Errors and replies:

| Call | Reply |
|---|---|
| `delphi_forms` on a Delphi binary without forms | `no DFM forms: the binary has no TPF0 form resources.` |
| `delphi_forms` on an FPC binary without forms | `no forms: the binary has no TPF0 form resources (Lazarus forms linked as .lrs data are not read).` |
| `delphi_forms form="zzz"` | `error not_found: no form 'zzz' (have: TAboutBox, TMainForm).` |
| `delphi_forms form="Form"` (matches two forms) | `error ambiguous: 'Form' matches 2 forms: TAboutBox, TMainForm.` |

The list in `have:` shows the first 12 forms and counts the rest (`, +N more`). The match of `form` is exact (resource name, class name or form name, ignoring case) first. Then it matches a part of the name:

```text
delphi_forms form="mainform"
```

### delphi_events

Show the event handlers of a form or a component: the event, the handler method, its address and its function.

Set `delphi`. Not clean safe. No write.

| Name | Type | Default | Meaning |
|---|---|---|---|
| `form` | string | empty | A form name, as in `delphi_forms`. |
| `component` | string | empty | A component or action name. The match is exact first, then by prefix. With `form` the component must be in that form. A dotted name `Form.Component` also works. Without `form` the tool searches all forms. |
| `binary` | string | empty | The binary to use. |
| `cursor` | string | empty | Continue a capped result. |
| `budget` | integer | 0 | Token budget. |

With neither `form` nor `component` the tool lists the events of all forms.

Example call:

```text
delphi_events form="TMainForm" component="Button1"
```

```text
TMainForm events 1 of 7 (component 'Button1')
  Button1.OnClick -> TMainForm.Button1Click 0x0045a120 TMainForm.Button1Click
```

When the component has property values, a line with the component, its class and its values comes before the events (`  Button1: TButton Default=True`). It uses the same format as `delphi_forms`.

A handler that is not in the published methods shows `(not in the published methods)`. When no form is given and the component name has no exact match, a fact line says `no exact name; prefix match, N events`.

Example with a form and no component. The first line gives the number of events. An event of the form itself has the name `MainForm` (the form name):

```text
delphi_events form="TMainForm"
```

```text
TMainForm events 3
  MainForm.OnCreate -> TMainForm.FormCreate 0x0045a0c0 FUN_0045a0c0
  Button1.OnClick -> TMainForm.Button1Click 0x0045a120 TMainForm::Button1Click
  Button2.OnClick -> NoSuchHandler (not in the published methods)
```

Example with a component and no form. The tool searches all forms and adds the form class to each line. A name with a dot gives the form and the component in one argument:

```text
delphi_events component="Button1"
delphi_events component="MainForm.Button1"
```

```text
TMainForm Button1.OnClick -> TMainForm.Button1Click 0x0045a120 TMainForm::Button1Click
```

Example with a part of a component name:

```text
delphi_events component="Butt"
```

```text
component 'Butt': no exact name; prefix match, 2 events
TMainForm Button1.OnClick -> TMainForm.Button1Click 0x0045a120 TMainForm::Button1Click
TMainForm Button2.OnClick -> NoSuchHandler (not in the published methods)
```

Example with neither `form` nor `component`. The tool lists the events of all forms, one line each:

```text
delphi_events
```

Errors, each with the call that causes it:

| Call | Reply |
|---|---|
| `delphi_events` on a binary whose forms have no events | `error not_found: no event handlers in the forms.` |
| `delphi_events form="TMainForm" component="Nope"` | `error not_found: no component 'Nope' with event handlers in TMainForm (components: Panel1, Button1, Edit1).` |
| `delphi_events component="Nope"` | `error not_found: no component 'Nope' with event handlers.` |
| `delphi_events form="zzz"` | `error not_found: no form 'zzz' (have: TAboutBox, TMainForm).` |
| `delphi_events form="Form"` | `error ambiguous: 'Form' matches 2 forms: TAboutBox, TMainForm.` |

### vtable (in the cpp set)

For a Delphi or FPC class, `vtable` shows the virtual slots with their addresses, functions, RTTI names and origin (`inherited from X`). It also shows the dynamic methods and the interfaces with their slots. The `target` can be a class name, a VMT address, an interface table address, or an address in the header before the VMT. See [Frameworks-CPP-MFC](Frameworks-CPP-MFC) for the parameters.

```text
vtable target="TMainForm"
```

```text
TMainForm : TForm unit Main vmt 0x0045a000 size 812 virtual 62
[0] 0x00401100 TObject::SafeCallException (SafeCallException); inherited from TObject
[40] 0x0045a300 TMainForm::FormCreate rtti: Main.TMainForm.FormCreate
dynamic [-3] 0x0045a400 TMainForm::WMSize
interface IGreeter {GUID} imt 0x0045a500 offset 12 slots 2
  [3] 0x0045a540 Greet -> 0x0045a600 TMainForm.Greet
```

The listing has more forms. A table with 64 slots or more collapses a run of 4 or more inherited slots into one line. A slot whose code is a bare return shows `empty`, and a slot whose code is a shared stub shows `abstract`:

```text
vtable target="TMainForm"
```

```text
TMainForm : TForm unit Main vmt 0x0045a000 size 812 virtual 66
[0-7] inherited from TObject, 8 slots
[8] 0x00402200 FUN_00402200 (AfterConstruction) empty
[9] 0x00402300 FUN_00402300 (Dispatch) abstract
```

An address in the header before the VMT, in the interface table or in the method table of a class also works as a target. The tool then shows the class that owns the address and marks the slot with `<-`:

```text
vtable target=0x0045a50c
```

```text
TMainForm : TForm unit Main vmt 0x0045a000 size 812 virtual 62
interface IGreeter {GUID} imt 0x0045a500 offset 12 slots 2
  [3] 0x0045a540 Greet -> 0x0045a600 TMainForm.Greet <-
```

The lines for dynamic methods are left out of this example. They follow the class line.

## Worked scenario: find the code behind a button

Goal: find the code that runs when the user clicks the button `Run` of the main form.

1. List the forms:

   ```text
   delphi_forms
   ```

   The list shows `TMainForm MainForm "Demo" components 14 events 7`.

2. Find the handler of the button:

   ```text
   delphi_events form="TMainForm" component="Button1"
   ```

   The answer is `Button1.OnClick -> TMainForm.Button1Click 0x0045a120 ...`.

3. Read the handler:

   ```text
   function target="TMainForm.Button1Click"
   ```

   The form `TClass.Method` is a valid target. The C shows string literals as `L"..."` and the library calls with their names, for example `System.Sysutils.FileExists/*0x0047b330*/(...)`.

4. If the call names stay `FUN_`, build or add a signature database for the compiler version of the program. See the command `airlock delphi-sigs` above.

5. Name the function with `rename`. See [Tools-Annotate](Tools-Annotate).

## Free Pascal and Lazarus

The same three tools work for Free Pascal programs. Example of the tools on an FPC program (placeholder values):

```text
delphi_classes query="TMain"
```

```text
TMainForm : TForm unit mainform vmt 0x00480100 size 360 published 3 virtual 55 fields 2
```

```text
vtable target="TMainForm"
```

```text
TMainForm : TForm unit mainform vmt 0x00480100 size 360 virtual 55
[0] 0x00410100 FUN_00410100 (Destroy); inherited from TObject
[12] 0x00481200 FUN_00481200
```

The tool `function` shows these hints for the FPC tables (a message handler by integer id, a message handler by string, and an interface method):

```text
message handler WMSize (0x5) of TMainForm
message handler 'MyMessage' of TMainForm
Greet (interface slot 3) of TMainForm
TObject::vslot 0 (Destroy)
```

A call of `delphi_forms` on an FPC binary that has only `.lrs` forms answers `no forms: the binary has no TPF0 form resources (Lazarus forms linked as .lrs data are not read).`

Differences:

- The toolchain is detected from the FPC version string, and it wins over the `TPF0` resources.
- The VMT has its own layout: the class reference points at the start of the table. airlock reads the method table, the field table, the property table, the dynamic table (message handlers with an integer id), the string message table, the interface table and the init table.
- Virtual slot names for the RTL and LCL classes come from the file `fpc-<version>-names.json` that sits next to the signature databases. The hint reads `TClass::vslot N (Name)`.
- The databases are built with `airlock delphi-sigs fpc-build`. They are per exact FPC version.
- IDR, WARP and the Delphi databases are never applied to FPC programs.
- Lazarus forms that are linked as `.lrs` data are not read. Binary `TPF0` resources are read.
- The automation table is not read.

## Limits

- A VMT that another compiler version lays out differently is not found. The tool then answers that no VMT was found.
- A packed or protected binary can hide the VMTs and the forms.
- Virtual methods that have no RTTI have no name. They show as `Class::vslot N`.
- Accessor names for properties are by convention. Some accessors have another name, or belong to an ancestor.
- The signature databases name a routine only when its code equals the code of the reference build. A program built with other compiler options, or with other library units, gets fewer names. Generic instances for program types are not found.
- Two routines with the same code get the same candidates, for example `Create` of two exception classes. airlock drops names with more than 3 matches in one binary.
- WARP libraries from the delphinja project name routines of 32-bit programs. 64-bit programs need your own library from `warp-build`.
- Nothing is renamed in Ghidra. Output hints depend on the databases that are present.

## Related pages

- [Delphi-Databases](Delphi-Databases) for the build steps of the databases.
- [Optional-Programs](Optional-Programs) for IDR, delphinja and capstone.
- [Configuration](Configuration) for the config keys.
- [CLI-Reference](CLI-Reference) for `airlock doctor` and `airlock config`.
- [Frameworks-CPP-MFC](Frameworks-CPP-MFC) for `vtable`.
- [Legal-and-FAQ](Legal-and-FAQ) for the sources of the databases.
