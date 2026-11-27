airlock needs Ghidra, a JDK and Python. See [Installation](Installation) for them. This page describes the optional programs and data sets. airlock works without them. Each one adds names or code to a part of the output.

Every section has the same parts: what it gives, where to get it, how to install it, the config key and how to check it. The summary table is at the end of the page.

All commands are for Windows PowerShell. Config keys live in `%APPDATA%\airlock\config.jsonc`. You can also set a key from the command line:

```powershell
airlock config --set <key> <value>
airlock config validate
```

See [Configuration](Configuration) for the file format.

## ilspycmd (C# decompiler)

**What it gives.** The tool `dotnet_decompile` runs `ilspycmd` to make C# for one .NET type or one member. The WPF part of `dotnet_events` reads BAML (compiled XAML) through `ilspycmd --resource`. airlock needs version 11 or newer. Version 11.2 or newer is the documented minimum.

**Without it.** The metadata tools `dotnet_types` and the WinForms part of `dotnet_events` work. `dotnet_decompile` returns one of these lines:

```text
error tool_missing: "ilspycmd" is not set in config.jsonc (run airlock doctor --fix).
error tool_missing: ilspycmd not found at <path> ("ilspycmd" in config.jsonc); run airlock doctor --fix.
```

**Where to get it.** ILSpy is an open-source project (MIT licence, see `THIRD_PARTY_NOTICES.md` in the repository): [github.com/icsharpcode/ILSpy](https://github.com/icsharpcode/ILSpy). airlock does not ship it. airlock downloads the package `ilspycmd.win-x64` version `11.2.0.10050` from nuget.org. This is a single `ilspycmd.exe` that needs no .NET runtime.

**Install, way 1: `airlock doctor --fix`.**

1. Run the command:

   ```powershell
   airlock doctor --fix
   ```

2. If the key `ilspycmd` is not set, airlock downloads the package from this address:

   ```text
   https://api.nuget.org/v3-flatcontainer/ilspycmd.win-x64/11.2.0.10050/ilspycmd.win-x64.11.2.0.10050.nupkg
   ```

3. airlock takes the file `tools/any/win-x64/ilspycmd.exe` out of the package. It writes the file to `%LOCALAPPDATA%\airlock\tools\ilspycmd.exe` (the `tools` folder in the data directory).
4. airlock writes the path to the key `ilspycmd` in `config.jsonc`. The output is:

   ```text
   [FIXED] ilspycmd: installed ilspycmd 11.2.0.10050 at C:\Users\<user>\AppData\Local\airlock\tools\ilspycmd.exe
   ```

If the key is set and the file is missing or older than version 11, `--fix` downloads the file to the path in the key. If the download fails, the line is `[WARN ] ilspycmd: <problem>; install failed: <reason>`.

**Install, way 2: manual.**

1. Open the address above in a browser, or download it with PowerShell:

   ```powershell
   Invoke-WebRequest -Uri "https://api.nuget.org/v3-flatcontainer/ilspycmd.win-x64/11.2.0.10050/ilspycmd.win-x64.11.2.0.10050.nupkg" -OutFile "$env:TEMP\ilspycmd.zip"
   ```

2. A `.nupkg` file is a zip file. Unpack it:

   ```powershell
   Expand-Archive "$env:TEMP\ilspycmd.zip" -DestinationPath "$env:TEMP\ilspycmd-pkg"
   ```

3. Copy `tools\any\win-x64\ilspycmd.exe` from the unpacked folder to a folder of your choice, for example `C:\Tools\ilspy\ilspycmd.exe`.
4. Set the key:

   ```powershell
   airlock config --set ilspycmd C:\Tools\ilspy\ilspycmd.exe
   ```

   or edit `config.jsonc`:

   ```jsonc
   "ilspycmd": "C:/Tools/ilspy/ilspycmd.exe",
   ```

**Check.** Run `airlock doctor`. A good install shows:

```text
[OK   ] ilspycmd: C:\Tools\ilspy\ilspycmd.exe (<version>)
```

Other lines: `[WARN ] ilspycmd: not set; optional, for .NET; run airlock doctor --fix` and `[WARN ] ilspycmd: <path> is version <v>: no per-method decompile, fails on .NET 9 and 10 assemblies; run airlock doctor --fix`.

See [Frameworks: .NET](Frameworks-DotNet) for the tools.

## .NET reference assemblies (names of enum members)

**What it gives.** The IL listing of `function` on a managed method names an enum member when an integer constant meets an enum type. The listing shows the member name instead of the integer. For enums of the framework, airlock reads the assemblies of an installed .NET runtime.

**Without it.** The IL listing shows the integer value. The tools still work.

**Where to get it.** airlock reads these assemblies from fixed folders. It uses the first folder that exists:

| Order | Folder | Part of |
|---|---|---|
| 1 | `C:\Windows\Microsoft.NET\Framework64\v4.0.30319` | .NET Framework 4.x. Windows includes it. |
| 2 | `C:\Program Files\dotnet\shared\Microsoft.NETCore.App\<version>` | A .NET (Core) runtime. airlock takes the newest version folder. |

**Install.**

1. On Windows 10 and Windows 11 the first folder exists. You do not need to do anything.
2. If your machine has neither folder, install a .NET runtime from the .NET project. The runtime must write to the second folder.
3. airlock has no config key for this. The folders are fixed in the code.

airlock reads these files in the folder: `mscorlib.dll`, `System.dll`, `System.Core.dll`, `System.Windows.Forms.dll`, `System.Drawing.dll`, `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`, `System.Diagnostics.Process.dll`. It reads only the files that exist.

**Check.** `airlock doctor` has no line for this. Call `function` on a managed method of a .NET Framework program and look for an enum member name in the IL listing. See [Frameworks: .NET](Frameworks-DotNet).

## capstone (x86 decoder for the database builds)

**What it gives.** The Python package `capstone` decodes x86 instructions. The commands `airlock delphi-sigs build`, `rtti-build`, `warp-build` and `fpc-build` need it. The matching of WARP libraries also uses it. Matching of signature databases and IDR files does not need it.

**Without it.** The build commands stop with this message:

```text
the build needs the capstone package (pip install capstone)
```

A WARP library gives no names. The note `warp: <reason>` appears in the analysis notes.

**Where to get it.** [github.com/capstone-engine/capstone](https://github.com/capstone-engine/capstone) (BSD-3-Clause). The Python package is on PyPI as `capstone` (version 5 or newer).

**Install.**

1. Activate the environment that has airlock. For a clone this is `.venv`:

   ```powershell
   .venv\Scripts\activate
   ```

2. Install the extra `sigs` of airlock, or the package itself:

   ```powershell
   pip install -e .[sigs]
   ```

   ```powershell
   pip install capstone
   ```

3. For an install with `uv tool install`, add `--with capstone` to the command. See [Installation](Installation).

**Config key.** None.

**Check.**

```powershell
python -c "import capstone; print(capstone.__version__)"
```

## Delphi signature databases (exact compiler version)

**What it gives.** Names for the RTL and VCL routines that a Delphi program links. This source has the highest rank. It reads the runtime packages of a Delphi install for the compiler version of the program. `function`, `callgraph`, `xrefs` and `search` show the names. See [Delphi Databases](Delphi-Databases) for the full guide.

**Without it.** The routines keep their `FUN_` names, unless another source names them. `airlock doctor` prints:

```text
[OK   ] delphi sigdb: none in <folder>; build them from your own install with `airlock delphi-sigs build <Delphi install folder>` or `airlock delphi-sigs fpc-build <FPC install folder>` (they cannot be downloaded)
```

**Where to get it.** You build the databases yourself. You need a licensed Delphi install on the machine. The install is a commercial product of Embarcadero. airlock does not download databases. A database holds data that comes from a licensed install. Do not publish it or commit it to a repository.

**Install.**

1. Install Delphi (RTL and VCL packages, compiled units and the command line compilers).
2. Install capstone (see the section above).
3. Build the databases:

   ```powershell
   airlock delphi-sigs build "C:\Embarcadero\Studio\<version>"
   ```

4. The command writes `<compiler>-<bits>.sigdb` files, for example `30-32.sigdb` and `30-64.sigdb`.

**Config key.** `delphi_sigdb_dir`. The default `null` means the `sigdb` folder in the data directory (`%LOCALAPPDATA%\airlock\sigdb`).

```jsonc
"delphi_sigdb_dir": "D:\\airlock-data\\sigdb",
```

**Check.**

```powershell
airlock delphi-sigs list
airlock doctor
```

```text
30-32.sigdb: compiler 30, 32-bit, <names> names, <size> KB, built <date> from <install folder>
[OK   ] delphi sigdb: D:\airlock-data\sigdb: 30-32.sigdb, 30-64.sigdb
```

## RTTI consensus database (Delphi programs without a local install)

**What it gives.** Names for RTL and VCL routines when you have no Delphi install for the compiler version. airlock reads the method names that Delphi 2010 and later programs state about their own classes. It keeps a name when independent files agree. It uses the idea of the delphinja project (MIT). See [Delphi Databases](Delphi-Databases).

**Without it.** No names from this source. The sources before and after it still work.

**Where to get it.** You build it from your own Delphi programs. No download exists. The input is a set of folders with Delphi programs. One folder is one product.

**Install.**

1. Install capstone.
2. Put at least 3 different Delphi programs (compiled with extended RTTI, Delphi 2010 or later) in one or more folders.
3. Build:

   ```powershell
   airlock delphi-sigs rtti-build "D:\samples\product-a" "D:\samples\product-b"
   ```

4. The command writes `rtti-<compiler>-<bits>.sigdb` to the output folder.

**Config key.** `delphi_sigdb_dir` (same folder as the other `.sigdb` files).

**Check.** `airlock delphi-sigs list` and `airlock doctor` list the file, for example `rtti-30-32.sigdb`. If the command prints `no database written: no Delphi program with extended RTTI, or too few binaries agree`, add more programs or lower `--min-binaries`.

## Free Pascal signature databases

**What it gives.** Names for the RTL and LCL routines of Free Pascal and Lazarus programs. A Free Pascal program uses only the database of its own FPC version and bit size.

**Without it.** The routines keep their `FUN_` names. The class tables of the program still give the class names.

**Where to get it.** You need a local Free Pascal install (the compiler `fpc.exe`). For the LCL you also need a Lazarus folder. Both are open-source projects. airlock has no download address for them.

**Install.**

1. Install Free Pascal and, if you need the LCL, Lazarus.
2. Install capstone.
3. Build:

   ```powershell
   airlock delphi-sigs fpc-build "C:\fpc\<version>" --lazarus "C:\lazarus"
   ```

4. The command writes `fpc-<version>-<32|64>.sigdb`, for example `fpc-3.2.2-32.sigdb`.

**Config key.** `delphi_sigdb_dir`.

**Check.** `airlock delphi-sigs list` prints `fpc-3.2.2-32.sigdb: FPC 3.2.2, 32-bit, ...`. `airlock doctor` lists the file in the `delphi sigdb` line. See [Delphi Databases](Delphi-Databases).

## IDR knowledge bases (Delphi RTL and VCL)

**What it gives.** Names for the RTL and VCL routines of Delphi programs from the IDR project (Interactive Delphi Reconstructor). The files are for compilers from Delphi 2 to XE4 (32-bit) and system units for XE2 to XE4 (64-bit). Newer compilers match in part. IDR names have the lowest rank.

**Without it.** No names from this source. `airlock doctor` prints no line when `idr_kb_dir` is `null`.

**Where to get it.** The IDR projects are open source (MIT). They are in the repositories [github.com/crypto2011/IDR](https://github.com/crypto2011/IDR) (32-bit) and [github.com/crypto2011/IDR64](https://github.com/crypto2011/IDR64) (64-bit). The knowledge base files are `kb<year>.bin` and `syskb<year>.bin`. Some are in `kb*.7z` archives. airlock reads the file layout only. It does not include or ship the files. Do not commit them (see `THIRD_PARTY_NOTICES.md`).

**Install.**

1. Download the knowledge base files from the two repositories. For example, clone them with Git:

   ```powershell
   git clone https://github.com/crypto2011/IDR D:\Tools\idr-src
   git clone https://github.com/crypto2011/IDR64 D:\Tools\idr64-src
   ```

2. Unpack the `kb*.7z` archives with a tool that reads the 7z format.
3. Make a folder for the files, for example `D:\Tools\idr-kb`. Copy the files like this:

   ```text
   D:\Tools\idr-kb\         32-bit files (or in D:\Tools\idr-kb\x86\)
   D:\Tools\idr-kb\x64\     64-bit files
   ```

4. Set the key.

**Config key.** `idr_kb_dir`. The default is `null` (not used).

```jsonc
"idr_kb_dir": "D:\\Tools\\idr-kb",
```

**Check.** Run `airlock doctor`:

```text
[OK   ] idr_kb_dir: D:\Tools\idr-kb: 3 knowledge base file(s)
[WARN ] idr_kb_dir: D:\Tools\idr-kb: no kb*.bin / syskb*.bin found
```

The count is the number of files in the 32-bit and 64-bit folders. The second line shows a folder with no usable file.

## WARP libraries (delphinja and your own)

**What it gives.** Names for the Delphi RTL and VCL routines from Binary Ninja WARP libraries. There are two kinds:

- The delphinja libraries `delphi-rtl-*.warp`. They are for 32-bit programs.
- Your own libraries `airlock-rtl-win32.warp` and `airlock-rtl-win64.warp`, built with `airlock delphi-sigs warp-build` from a Delphi install or kit. This is the only way to get a 64-bit library.

WARP names rank after the signature databases and before IDR.

**Without it.** No names from this source. `airlock doctor` prints:

```text
[OK   ] warp libraries: none in <folder>; optional, delphi-rtl-*.warp from github.com/psifertex/delphinja (signatures)
```

**Where to get it.** delphinja: [github.com/psifertex/delphinja](https://github.com/psifertex/delphinja) (MIT, the files are in its `signatures` folder). airlock expects the files of the commit `b2952e99`. WARP: [github.com/Vector35/warp](https://github.com/Vector35/warp) (Apache-2.0, format reference only). airlock does not ship the files.

**Install, delphinja files.**

1. Clone the project and select the commit:

   ```powershell
   git clone https://github.com/psifertex/delphinja D:\Tools\delphinja
   git -C D:\Tools\delphinja checkout b2952e99
   ```

2. Make the warp folder and copy the files:

   ```powershell
   New-Item -ItemType Directory -Force D:\airlock-data\warp
   Copy-Item D:\Tools\delphinja\signatures\*.warp D:\airlock-data\warp\
   ```

3. Set the key (below).

**Install, own libraries.**

1. Install capstone and a Delphi install (or a kit made with `delphi-sigs kit`).
2. Run:

   ```powershell
   airlock delphi-sigs warp-build "C:\Embarcadero\Studio\<version>" --bits 64
   ```

3. The command writes `airlock-rtl-win64.warp` to `warp_dir`. You can give several installs or kits. All compiler versions go into one file.

**Config key.** `warp_dir`. The default `null` means the `warp` folder in the data directory.

```jsonc
"warp_dir": "D:\\airlock-data\\warp",
```

**Check.**

```text
[OK   ] warp libraries: D:\airlock-data\warp: delphi-rtl-core-11.warp, airlock-rtl-win64.warp
```

See [Delphi Databases](Delphi-Databases) for the details.

## Test tools (for developers only)

These programs are only for the test suite. See [Development](Development).

| Tool | Use | Where |
|---|---|---|
| `csc.exe` (C# compiler of .NET Framework 4) | The .NET tests compile small test assemblies. | `C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe`. Windows includes it. |
| A program to analyse | The Ghidra tests need one: `pytest -q -m ghidra --binary <path-to-exe>`. | Your own file. |
| The extra `dev` of airlock | `pytest`, `pytest-xdist` and `capstone`. | `pip install -e .[dev]` |

## Summary

| Program or data set | Needed for | Config key | Check |
|---|---|---|---|
| ilspycmd | `dotnet_decompile`, WPF events in `dotnet_events` | `ilspycmd` | `airlock doctor` line `ilspycmd` |
| .NET reference assemblies | Enum member names in IL listings | none (fixed folders) | enum names in `function` IL |
| capstone | `delphi-sigs build`, `rtti-build`, `warp-build`, `fpc-build`, WARP matching | none | `python -c "import capstone"` |
| Delphi install | Building the signature databases and own WARP libraries | none (passed on the command line) | `airlock delphi-sigs build` |
| Delphi signature databases | Exact names for RTL and VCL routines | `delphi_sigdb_dir` | `airlock delphi-sigs list`, line `delphi sigdb` |
| RTTI consensus database | Names without a local install | `delphi_sigdb_dir` | `airlock delphi-sigs list`, line `delphi sigdb` |
| Free Pascal signature databases | RTL and LCL names in FPC programs | `delphi_sigdb_dir` | `airlock delphi-sigs list`, line `delphi sigdb` |
| IDR knowledge bases | Names for older Delphi compilers | `idr_kb_dir` | line `idr_kb_dir` |
| WARP libraries | Names from delphinja and own libraries | `warp_dir` | line `warp libraries` |
| `csc.exe` | .NET tests | none | `Test-Path C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe` |
