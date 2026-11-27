This page tells you how to make the data that names the Delphi and Free Pascal runtime routines. Without this data, the RTL and VCL routines of a program have `FUN_` names. With it, `function`, `callgraph`, `xrefs` and `search` show names such as `System.Sysutils.FileExists`. For the tools and the display, see [Frameworks: Delphi](Frameworks-Delphi). For a short list of all optional programs, see [Optional Programs](Optional-Programs).

All commands are for Windows PowerShell. The command `airlock delphi-sigs` makes the databases. It needs the Python package `capstone` for every build action. See [Optional Programs](Optional-Programs#capstone-x86-decoder-for-the-database-builds).

## The sources and their order

airlock has five sources of names for the runtime library. One more source, the extended RTTI of the program, names the program's own methods directly. This is stronger than all five.

| Order | Source | Made from | File | Config key |
|---|---|---|---|---|
| 1 | Exact-version signature database | The runtime packages of a Delphi install, and optionally compiled units and map files | `<compiler>-<32\|64>.sigdb` | `delphi_sigdb_dir` |
| 2 | RTTI consensus database | Your own Delphi programs (Delphi 2010 or later) | `rtti-<compiler>-<32\|64>.sigdb` | `delphi_sigdb_dir` |
| 3 | WARP libraries | The delphinja files, or your own library from a Delphi install | `delphi-rtl-*.warp`, `airlock-rtl-win<32\|64>.warp` | `warp_dir` |
| 4 | IDR knowledge bases | The IDR project | `kb<year>.bin`, `syskb<year>.bin` | `idr_kb_dir` |
| separate | Free Pascal signature database | A Free Pascal and Lazarus install | `fpc-<version>-<32\|64>.sigdb` | `delphi_sigdb_dir` |

Rules for the order:

- A function gets the name from the first source that names it. A later source names only the functions that the earlier sources left.
- The IDR file is chosen on the functions that no earlier source named. WARP cannot change that choice.
- A Free Pascal program uses only its own Free Pascal database. A Delphi program never uses it. IDR, WARP and the Delphi databases never apply to a Free Pascal program.
- A name that you or an agent set with `rename` always wins.
- A routine whose code matches more than 3 functions of one binary is not used. Very short routines are not used either, unless the calls that they make give the name.

## How airlock picks the database

airlock reads two facts from the program:

- The compiler version. The `System` unit of Delphi 2009 and later contains the text `Embarcadero Delphi for Win32 compiler version N.0` (or `Win64`, or `CodeGear`). The number `N` is the compiler version. Delphi 10 Seattle is compiler 30.
- The bit size, from the pointer size of the program.

Then it uses these files:

| Program | File that is used |
|---|---|
| Delphi, compiler 30, 32-bit | `30-32.sigdb`, then `rtti-30-32.sigdb` |
| Delphi, compiler 30, 64-bit | `30-64.sigdb`, then `rtti-30-64.sigdb` |
| Delphi, any compiler, 64-bit | `airlock-rtl-win64.warp` (also for a compiler with no database) |
| Delphi, any compiler, 32-bit | the delphinja files for that compiler, and `airlock-rtl-win32.warp` if you built it |
| Free Pascal 3.2.2, 32-bit | `fpc-3.2.2-32.sigdb` only |

If the exact compiler has no database, the other sources name the functions: the databases of other versions and the IDR files compete and the one with the most matches wins. The analysis note then reads `compiler <N>, no knowledge base for it` for IDR.

The delphinja files are chosen by compiler version:

| Compiler | Files used |
|---|---|
| 30 and newer | `delphi-rtl-10.4-only.warp`, `delphi-rtl-core-11.warp`, `delphi-rtl-xe2plus-only.warp` |
| 26 to 29 | `delphi-rtl-core-11.warp`, `delphi-rtl-xe2plus-only.warp` |
| older | `delphi-rtl-<year>-only.warp` and `delphi-rtl-core-8.warp` |
| unknown | none |

## Files that you need from a Delphi install

You need a licensed Delphi install. The install is a commercial product. You make the databases on your machine and you keep them local. A database is derived data of the install. Do not publish it or commit it to a repository.

The folder for `build` is the install folder, the one that has `bin` and `Redist`. A typical path is `C:\Embarcadero\Studio\<version>`. The compiler version and the folder version match like this: compiler 30 is folder `17.0`, 33 is `20.0`, 34 is `21.0`, 35 is `22.0`.

| Input | Folder | Needed for |
|---|---|---|
| Runtime packages (`rtl*.bpl`, `vcl*.bpl`, `vclx*.bpl`, `dbrtl*.bpl` and the others) | `Redist\win32` and `Redist\win64`. The RTL and VCL packages of `bin` (32-bit) and `bin64` (64-bit) are added when `Redist` lacks them. | `build`. This is the base of the database. |
| Compiled units (`.dcu`) | `lib\win32\release` and `lib\win64\release` | `build --units`, `kit`, `warp-build` |
| Command line compilers | `bin\dcc32.exe` for 32-bit, `bin\dcc64.exe` for 64-bit | `build --units`, `kit`, `warp-build` |
| Resource files (`.res`, `.dfm`, `.fmx`, `.rc`) | any folder below `source` | `build --units`: units name them in `$R` clauses |
| Packages of your own, with a detailed map file | any folder | `build --map` |

Notes:

- airlock reads the folder `lib\<platform>\release`. It does not read `lib\...\debug`.
- airlock reads no Pascal source code (`source\rtl`, `source\vcl`). It uses the compiled units. Only resource files under `source` are used.
- The supported compiler versions are 30 to 37 (Delphi 10 Seattle and later). Older compilers have IDR files.
- The command reads the compiler version from the packages. If it finds none, it stops with `no compiler version string found in the packages`.

### An edition without Win64 libraries

Some editions have no 64-bit packages or no 64-bit compiled units.

- `build` tries both bit sizes by default. For a size with no packages it prints one line and goes on with the other size: `64-bit: no .bpl packages for 64-bit in <install> (looked in Redist, bin)`. The command exits with code 0 if it built at least one database.
- With `--units`, the 64-bit step needs `bin\dcc64.exe` and `lib\win64\release`. If they are missing, the step fails with `no compiler dcc64.exe in <install>\bin` or `no compiled units (.dcu) in <folder>`. The command then writes the database from the package exports only and prints `64-bit: warning: the units step failed, the database has the package exports only (<reason>)`.
- To skip the missing size, give `--bits 32`.
- A 64-bit program then has no exact database. Use your own 64-bit WARP library (`warp-build`), the RTTI database and IDR 64-bit system units.

## Exact-version signature database

**What it names.** The routines that the runtime packages export, with the code bytes of each routine. airlock masks the bytes that depend on the position: relocations, `rel32` operands that leave the routine and RIP-relative operands in 64-bit code. Code that is linked into a program is the same code with the same bytes masked, so the database matches it.

Two optional steps add routines that the packages do not export:

- `--units` builds a package of all compiled units with `dcc32` or `dcc64` and a detailed map file. The map names the private routines.
- `--map BINARY MAP` adds a program of your own with its map file.

**Build steps, basic.**

1. Install capstone (`pip install -e .[sigs]`).
2. Run:

   ```powershell
   airlock delphi-sigs build "C:\Embarcadero\Studio\<version>" -v
   ```

   Options: `--bits {32,64,both}` (default `both`), `--jobs N` (default 4), `--out <folder>`, `-v` for progress lines.
3. The command prints one line for each file:

   ```text
   <folder>\30-32.sigdb: compiler 30, 32-bit, <packages> packages, <names> names, <routines> distinct routines, <size> KB, <seconds> s
   ```

   The export tables alone name the public routines. The design notes measure about 60% of the routines of a 32-bit static program and about 79% of a 64-bit program.

**Build steps, with the private routines (`--units`).**

1. Run:

   ```powershell
   airlock delphi-sigs build "C:\Embarcadero\Studio\<version>" --units --jobs 8 --work D:\airlock-data\work -v
   ```

2. airlock plans one package for each shipped package. It builds them with the compiler of the install, with the options `-B -GD`. Units that the compiler refuses are handled in steps: a resource file that the install lacks gets an empty stub, units that cannot be in a package go into one console program, and units whose own dependencies the install lacks are left out.
3. The work folder is `<out>\work` unless you set `--work`. airlock deletes it at the end. Use `--keep-work` to keep the package and map files. A lock file in the work folder stops a second run on the same folder.
4. The command prints a line for the units step and then the line for the file:

   ```text
   64-bit units: <packages> packages, <units> units, <excluded> left out, <stubbed> resource files stubbed, <program units> units in a program, <rounds> rounds, <seconds> s
   <folder>\30-64.sigdb: compiler 30, 64-bit, <packages> packages, <names> names, <n> from maps, <routines> distinct routines, <size> KB, <seconds> s
   ```

   If some packages fail, a line `<bits>-bit: warning: <n> packages failed: <list>` follows. The build goes on with the others.

Time and disk: the design notes measure about 1 minute for each bit size. The help text says that the step takes many minutes. A package binary of 70 to 100 MB and its map file are in the work folder during the build.

**Build steps, with a map of your own program (`--map`).**

1. Build a Delphi program with the compiler of the same version and no runtime packages. Use the options `-B -GD`. The option `-GD` makes the detailed map file.

   ```powershell
   & "C:\Embarcadero\Studio\<version>\bin\dcc32.exe" -B -GD D:\samples\mini\Mini.dpr
   & "C:\Embarcadero\Studio\<version>\bin\dcc64.exe" -B -GD D:\samples\mini\Mini.dpr
   ```

2. Give each pair of program and map to `build`. The bit size of the program decides which database gets the names.

   ```powershell
   airlock delphi-sigs build "C:\Embarcadero\Studio\<version>" --map D:\samples\mini\Mini32.exe D:\samples\mini\Mini32.map --map D:\samples\mini\Mini64.exe D:\samples\mini\Mini64.map
   ```

3. A name from the packages wins over a name from a map for the same code.

**Kit: remove the install afterwards.**

The command `kit` copies only the files that `build --units` needs. Then you can remove the install. `build` and `warp-build` work on the kit like on the install.

1. Run:

   ```powershell
   airlock delphi-sigs kit "C:\Embarcadero\Studio\<version>" D:\Tools\DelphiKit22 -v
   ```

   The destination must be outside the install folder. The kit has `dcc32.exe`, `dcc64.exe`, the `dcc` libraries, `borlndmm.dll`, `rlink32.dll`, `lnkdfm*.dll`, `cgrc.exe`, the `dcc32.cfg` and `dcc64.cfg` files (rewritten to name the kit), the `bin*\*.bpl` packages, `lib\win32|win64\release`, `Redist\win32|win64` and the resource files under `source`.
2. The command prints `<destination>: kit of <size> MB; use it like the install: delphi-sigs build`.
3. Build from the kit:

   ```powershell
   airlock delphi-sigs build D:\Tools\DelphiKit22 --units
   ```

**Where the output goes.** Into `delphi_sigdb_dir`. The default is `%LOCALAPPDATA%\airlock\sigdb`. Use `--out <folder>` for another folder.

**Config key.**

```jsonc
"delphi_sigdb_dir": "D:\\airlock-data\\sigdb",
```

You can also use `airlock config --set delphi_sigdb_dir D:\airlock-data\sigdb`.

**Check.**

```powershell
airlock delphi-sigs list
airlock doctor
```

```text
30-32.sigdb: compiler 30, 32-bit, <names> names, <size> KB, built <date> from <install folder name>
30-64.sigdb: compiler 30, 64-bit, <names> names, <size> KB, built <date> from <install folder name>
[OK   ] delphi sigdb: D:\airlock-data\sigdb: 30-32.sigdb, 30-64.sigdb
```

With an empty folder `list` prints `no signature databases in <folder>`.

**Measure the result (optional).** The action `oracle` compares the names with a map file of a program that you built with `-B -GD`:

```powershell
airlock delphi-sigs oracle D:\samples\mini\Mini32.exe D:\samples\mini\Mini32.map --own D:\samples\mini
```

The output lists, for the routines of the library, how many have a right name, a wrong name or no name. `--own <folder>` names the folder with the `.dcu` files of the program's own units. The option `--hide-exact` hides the database of the exact compiler and measures the other databases with and without WARP (use `--warp-dir <folder>`).

## RTTI consensus database

**What it names.** Delphi 2010 and later programs carry an extended method table. It gives the names of the methods of every class that the program links, including RTL and VCL classes, with the code addresses. airlock reads these names from many programs. It keeps a pair of code shape and name only when different files agree. Only classes of runtime units go in (`System.*`, `Vcl.*`, `Winapi.*`, `Data.*`, `Xml.*` and so on). Classes of the program never go in. Indy units (`Id*`) go in only with `--indy`.

Use this database when you have no Delphi install for the compiler of the target.

**Inputs.** Folders with Delphi programs. One folder is one product. All programs of one product share one runtime build, so agreement across products is stronger evidence. The programs need the extended RTTI of Delphi 2010 or later. The programs must not be packed.

**Build steps.**

1. Collect programs of the same compiler version in folders, one folder for each product.
2. Run:

   ```powershell
   airlock delphi-sigs rtti-build D:\samples\product-a D:\samples\product-b D:\samples\product-c --min-products 2 -v
   ```

   Options:

   | Option | Default | Meaning |
   |---|---|---|
   | `--min-binaries N` | 3 | Distinct files that must agree. Identical files count once. |
   | `--min-products N` | 1 | Distinct products that must agree. |
   | `--exclude FILE` | none | Leaves a file out. Repeat the option for more files. |
   | `--indy` | off | Also keeps `Id*` units. |
   | `--jobs N` | 4 | Worker processes. |

3. The command prints one line for each file:

   ```text
   <folder>\rtti-30-32.sigdb: compiler 30, 32-bit, <binaries> binaries, <names> names, <shapes> code shapes (<n> names agreed by several products, <n> by one), <n> stub shapes dropped, <size> KB, <seconds> s
   ```

4. If too few files agree, the command prints `no database written: no Delphi program with extended RTTI, or too few binaries agree` and exits with code 1.

**Where the output goes.** `rtti-<compiler>-<32|64>.sigdb` in `delphi_sigdb_dir` (or `--out`).

**Check.** `airlock delphi-sigs list` and `airlock doctor` list the file. The doctor line is the same `delphi sigdb` line as above.

**What it gives.** The design notes measure on a held-out build: 29% (32-bit) and 39% (64-bit) of all routines named, and 99% of them right. The program's own extended RTTI already names its own routines. So the database adds most when the program has no such table, or when you analyse a program of another compiler.

**Licence.** The database holds names of RTL classes only. It comes from your programs. Do not commit it. The method follows the idea of the delphinja project (MIT). airlock contains no code of delphinja.

## IDR knowledge bases

**What they name.** The RTL and VCL routines of one Delphi release, from the IDR project. The files cover Delphi 2 to XE4 for 32-bit programs. For 64-bit there are only system units (`syskb2012` to `syskb2014`). For a newer compiler the files match in part. airlock picks the file of the compiler version when it exists. If not, it picks the file with the most matches on a sample of the functions.

**Inputs.** The files `kb<year>.bin` and `syskb<year>.bin`. For a year with both files, airlock uses the `kb` file, because it also has the system units.

**How the files are used.**

- **The system file goes first.** The full `kb` file of the most similar year can have a System unit of another compiler. airlock also tries the `syskb` file that matches most. Its names come first. The full file names the rest. The analysis note shows `<file> first: <n> system routines`.
- **Rules for tiny routines.** A few central routines are too short to match a signature. For 32-bit programs airlock names them by exact code: `@LStrLen` and `@DynArrayLength` (the same code, two candidates), the `@DynArraySetLength` thunk (when its call target is named `DynArraySetLength`), `@LStrToPChar` and `@LStrFromString`. The analysis note shows `rules <n>`.
- **Split routines.** The size check is off for a routine with 64 or more compared bytes, because Ghidra can split such a routine (for example `@LStrCat3`) and the first part is shorter than the routine.

**Install steps.**

1. Get the files from the IDR repositories:

   ```powershell
   git clone https://github.com/crypto2011/IDR D:\Tools\idr-src
   git clone https://github.com/crypto2011/IDR64 D:\Tools\idr64-src
   ```

2. Unpack the `kb*.7z` archives with a tool that reads 7z.
3. Make the folder `D:\Tools\idr-kb`. Copy the 32-bit files into it (or into `D:\Tools\idr-kb\x86`). Copy the 64-bit files into `D:\Tools\idr-kb\x64`.
4. Set the key:

   ```jsonc
   "idr_kb_dir": "D:\\Tools\\idr-kb",
   ```

**Check.**

```text
[OK   ] idr_kb_dir: D:\Tools\idr-kb: 3 knowledge base file(s)
```

**Licence.** The IDR projects are MIT licensed. airlock reads the file layout and does not ship the files. Never commit the `kb*.bin` files. See `THIRD_PARTY_NOTICES.md` in the repository.

## WARP libraries

**What they name.** Delphi RTL and VCL routines, by the WARP function GUID. The GUID comes from the code of the function with the variable bytes set to zero. The matcher reads functions of 16 bytes or more and keeps at most 3 names for a GUID. Two kinds of file work:

- delphinja files, `delphi-rtl-*.warp`, for 32-bit programs.
- Own files, `airlock-rtl-win32.warp` and `airlock-rtl-win64.warp`, from `warp-build`. One file holds all the compiler versions that you give. airlock uses an own file for any compiler version, also for an unknown one.

**Install steps, delphinja files.** See [Optional Programs](Optional-Programs#warp-libraries-delphinja-and-your-own).

**Build steps, own libraries.**

1. Make or select a Delphi install or kit for each compiler version that you want in the library. A kit made by `delphi-sigs kit` works.
2. Run:

   ```powershell
   airlock delphi-sigs warp-build D:\Tools\DelphiKit17 D:\Tools\DelphiKit22 --bits 64 --jobs 8 -v
   ```

   `warp-build` runs the units build for each bit size and each install. It then writes one library for each bit size. `--bits` is `32`, `64` or `both` (default `both`). `--out <folder>` replaces `warp_dir`. `--work` and `--keep-work` work like in `build`. `--map BINARY MAP` adds a program of your own with its map.
3. The command prints, for each install and then for the file:

   ```text
   D:\Tools\DelphiKit22: 64-bit, <packages> packages, <units> units, <excluded> left out
   <warp_dir>\airlock-rtl-win64.warp: <guids> function GUIDs, <names> names, <size> KB
   ```

   The design notes give a size of 7.0 MB and about 90 seconds for each kit with 8 jobs, for 64-bit libraries of four compiler versions.

**Config key.**

```jsonc
"warp_dir": "D:\\airlock-data\\warp",
```

The default `null` means `%LOCALAPPDATA%\airlock\warp`.

**Check.**

```text
[OK   ] warp libraries: D:\airlock-data\warp: delphi-rtl-core-11.warp, airlock-rtl-win64.warp
```

**Licence.** delphinja is MIT. The WARP format is Apache-2.0. airlock reads the format and ships no WARP files. Do not commit the files that you build.

## Free Pascal signature databases

**What they name.** The routines of the Free Pascal RTL, the FCL and, with Lazarus, the LCL. airlock compiles reference programs with `-g` that use all the units of your install. It keeps every routine of the units. The symbol table of the program gives the true names. It masks the code like the Delphi routines.

**Inputs.**

| Input | Meaning |
|---|---|
| FPC install folder, or `fpc.exe` | The folder must have `bin\<target>\fpc.exe` or `fpc\<version>\bin\<target>\fpc.exe`. The target must be Windows. The RTL units must be near the compiler. |
| `--lazarus <folder>` | The Lazarus folder. It adds the LCL. |
| `--source <folder>` (repeatable) | A Pascal source folder. The identifiers in it restore the case of the names. The `source` folder of the install is also used when it exists. |

**Build steps.**

1. Install capstone.
2. Run:

   ```powershell
   airlock delphi-sigs fpc-build "C:\fpc\<version>" --lazarus "C:\lazarus" --jobs 4 -v
   ```

   `--bits 32` or `--bits 64` builds only the compilers of that bit size. The default is `both`. `--work <folder>` sets the work folder (the default is `work` in the output folder).
3. The command prints one line for each compiler:

   ```text
   <folder>\fpc-3.2.2-32.sigdb: FPC 3.2.2, 32-bit, <programs> programs, <names> names, <routines> distinct routines, <size> KB, <seconds> s
   ```

   The design notes give about 26 000 names for 32-bit and 28 000 for 64-bit, in files of about 2 MB, for FPC 3.2.2 with Lazarus.
4. The command also writes `fpc-<version>-names.json`. It holds the virtual slot names of the RTL and LCL classes.

**Where the output goes.** `delphi_sigdb_dir`, like the Delphi databases. The key is the same.

**Selection.** A Free Pascal program has the toolchain `fpc` and the version from the string `FPC 3.2.2 [...]` in the RTL. airlock uses only `fpc-<that version>-<bits>.sigdb`. Only exact bytes match. A different FPC patch level, other compiler options or an LCL that Lazarus built with other flags gives other code and fewer names.

**Check.**

```powershell
airlock delphi-sigs list
```

```text
fpc-3.2.2-32.sigdb: FPC 3.2.2, 32-bit, <names> names, <size> KB, built <date> from <install folder name>
```

The `airlock doctor` line `delphi sigdb` lists the file too. To measure the result, build a program with `-g` and run:

```powershell
airlock delphi-sigs fpc-oracle D:\samples\hello\hello.exe --own-units hello
```

## What you see when the names apply

The names are hints. airlock does not rename functions in Ghidra. The tools `function`, `callgraph`, `xrefs` and `search` show the name for a function that has a `FUN_` name and exactly one library name. `delphi_classes` lists the classes of the program from the VMTs. It does not show library names.

`function` lists the hint. A call in the C shows the name and the address in a comment:

```text
idr: System.@LStrAsg
```

```c
System.Sysutils.FileExists/*0x0047b330*/(local_10);
```

When a function has several candidate names, the hint lists them and the C keeps `FUN_`. The names of the exact database also help to name callers by the calls they make (the analysis note reads `sigdb<compiler>-<bits> <named>/<tried> +<n> by calls`).

## Worked example: from a Delphi install to named routines

Goal: name the RTL and VCL routines in a 32-bit Delphi program built with compiler 30.

1. Install Delphi 10 Seattle. The install folder is `C:\Embarcadero\Studio\17.0`.
2. Install capstone in the airlock environment:

   ```powershell
   pip install -e .[sigs]
   ```

3. Make a folder for the databases and build:

   ```powershell
   New-Item -ItemType Directory -Force D:\airlock-data\sigdb
   airlock delphi-sigs build "C:\Embarcadero\Studio\17.0" --units --out D:\airlock-data\sigdb -v
   ```

   Wait for the lines for the units step and for both files.
4. Set the key and check the file:

   ```powershell
   airlock config --set delphi_sigdb_dir D:\airlock-data\sigdb
   airlock config validate
   airlock delphi-sigs list
   airlock doctor
   ```

   Expected: `30-32.sigdb: compiler 30, 32-bit, ...` and `[OK   ] delphi sigdb: D:\airlock-data\sigdb: 30-32.sigdb, 30-64.sigdb`.
5. Show the Delphi tools. Remove `"delphi",` from `disabled_sets` in `config.jsonc` (see [Frameworks: Delphi](Frameworks-Delphi)) and restart the MCP client.
6. In the MCP client, make a project with the program (see [Quickstart](Quickstart)). Wait until the program is ready. airlock computes the names when the program is ready and when a database file changes.
7. Call `function` for a routine that calls the runtime:

   ```text
   function target="TMainForm.Button1Click"
   ```

   The C now shows names such as `System.Sysutils.FileExists/*0x0047b330*/(local_10)` where it showed `FUN_0047b330(local_10)` before.
8. If the C still shows `FUN_`, check that the compiler version of the program is the one of the database name. The program carries the text `Embarcadero Delphi for Win32 compiler version 30.0`. Then see [Troubleshooting](Troubleshooting).

## Limits

- The databases name a routine only when its code equals the code of the reference build. A program built with other compiler options, or with other library units, gets fewer names.
- Generic instances for types that the RTL never uses (`TList<TFoo>`) are not found.
- Two routines with the same code get the same candidates, for example `Exception.Create` and `CreateFmt`.
- A routine with fewer than 10 compared bytes cannot be named by code. The call context can name some of them.
- A database is local data. It holds names and masked code of licensed software. Never commit it. Do not publish it.

## Related pages

- [Optional Programs](Optional-Programs) lists all optional programs and the install steps for ilspycmd, IDR and the delphinja files.
- [Frameworks: Delphi](Frameworks-Delphi) describes the tools and the display of the names.
- [Configuration](Configuration) describes the config keys.
- [CLI-Reference](CLI-Reference) describes `airlock doctor` and `airlock config`.
