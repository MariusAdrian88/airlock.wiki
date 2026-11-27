airlock reads the metadata of .NET assemblies without Ghidra, lists types, methods, P/Invoke declarations and UI event wiring, and decompiles single types to C# with `ilspycmd`. The tools are in the `dotnet` set, which is **off by default**.

## Enable the set

The default value of `disabled_sets` in `%APPDATA%\airlock\config.jsonc` is `["delphi", "dotnet"]`. The generated file lists every set on its own line. A line without `//` hides the set. A line that starts with `//` shows the set.

```jsonc
"disabled_sets": [
    "delphi",        // hidden
    // "dotnet",     // shown
],
```

1. Comment out the `"dotnet",` line, or remove it from the list.
2. Run `airlock config validate` to check the file.
3. Restart the MCP client, so that it starts a new `airlock serve` process.

The `dotnet_decompile` tool also needs `ilspycmd`. Set the key `ilspycmd` to the path of `ilspycmd.exe` (version 11.2 or newer, a single file that needs no .NET runtime). `airlock doctor --fix` downloads it and sets the key. [Optional Programs](Optional-Programs#ilspycmd-c-decompiler) shows the manual install. The metadata tools `dotnet_types` and `dotnet_events` work without it, except that the WPF part of `dotnet_events` reads BAML through `ilspycmd` 11. See [Configuration](Configuration) and [Installation](Installation).

## What airlock detects

| Item | Source |
|---|---|
| .NET assembly | The CLI header of the PE file |
| Types, methods and signatures | The metadata tables (read with `dnfile`) |
| P/Invoke declarations | The `ImplMap` table: module, entry name or ordinal |
| COM import types | `ComImport` types, with the GUID from `GuidAttribute` |
| Base types and interfaces | The type definition and interface tables |
| Implementations and overrides | Explicit `MethodImpl` rows, then name and parameter list along the base chain |
| Fields with layout, constants | The field, field layout and constant tables |
| Properties and events | The property, event and method semantics tables |
| Calls between methods | The IL body of each method: `call`, `callvirt`, `newobj`, `jmp`, `ldftn`, `ldvirtftn` |
| Field reads and writes | The IL opcodes `ldfld`, `stfld` and the related ones |
| String literals | `ldstr` operands |
| WinForms control wiring | The IL of `InitializeComponent` and other methods that build controls |
| WPF event wiring | The BAML resources of the assembly, read as XAML |
| C++/CLI native methods | Methods that are native and have an RVA and no IL |

The scan also recognises these .NET file forms:

- A single-file bundle. The managed entries become virtual files named `Host.exe!Entry.dll` and are indexed as normal managed binaries. The host is not analysed unless you add it.
- An apphost. It names the managed DLL beside it, and that DLL is the root.
- A ReadyToRun assembly (an RTR header). airlock uses its IL and does not import it into Ghidra.
- A NativeAOT program. The toolchain is `nativeaot`. It has no CLI header.

Examples of how these forms look in a project:

```text
dotnet_types binary="Tool.exe!Tool.dll" query="Main"
```

The tool `program_scan` reports each form with one line (placeholder names):

```text
host Tool.exe: single-file bundle, 3 assemblies; starts Tool.dll; not analysed (add= to include)
host Tool.exe: apphost; starts Tool.dll; not analysed (add= to include)
ReadyToRun: 2 assemblies, read from IL and metadata; native code not imported
NativeAOT: aot.exe has no .NET metadata; names only from symbols
```

The first line is a bundle. The second line is an apphost. The third line counts ReadyToRun assemblies. The last line is a NativeAOT program. The managed entries of a bundle are binaries with the virtual file name `Host.exe!Entry.dll`. The call above uses such a name in `binary`.

The tool `outline` shows the entry point of a managed program. A library has no entry point:

```text
outline binary="m.exe"
```

```text
... entry P::Main 0x06000001 ...
```

```text
... entry none ...
```

## How it works

1. **Managed only.** An assembly with the IL-only flag is indexed on the server with `dnfile`. There is no Ghidra step and no analysis queue. The estimate is about one second per assembly.
2. **Mixed mode.** An assembly with a CLI header and native code takes the Ghidra path. It is also indexed with `dnfile`. Native methods of C++/CLI (a method with an RVA, no IL and no P/Invoke entry) get a function in the Ghidra program at image base plus RVA. The function is named after the method. The token function then forwards `function` calls to the native body. `function` on the token shows `// native body of <Module>::Name at 0x...`.
3. **Functions.** Every managed method is a function in the index. Its entry is the MethodDef token, and its namespace is the full type name. A P/Invoke method is a thunk plus an import row.
4. **Call graph.** The IL edges feed `xrefs`, `callgraph` and `path`. A reference to a method of another project assembly is bound by type name, method name and parameter list. A P/Invoke whose module is a binary of the project is bound to the export of that binary. A module that no project binary provides stays an unresolved import.
5. **Decompilation.** `dotnet_decompile` runs `ilspycmd` for one type or one member. The result is cached under the project in `cache\dotnet\`, keyed by the `ilspycmd` version. The first line of every result says that the C# is a reconstruction. The metadata is the fact.

Managed functions are not queued for Ghidra decompilation and are left out of the project map frontier.

## Effects on other tools

- `function` on a managed method with `view=c` returns the C# from `dotnet_decompile` when that tool is enabled and `ilspycmd` works. If not, it returns the IL listing with a first line that says so. With `view=asm` it always lists the IL (`IL_0000 opcode operand`). A P/Invoke thunk has no code. Both views answer `error managed` for it.
- `rename`, `retype`, `comment` and the rename part of `annotate` answer `error managed` for a managed method, a thunk or an external callee. In an assembly without a Ghidra program, `struct_define` and renames of labels and globals are refused. `annotate` still stores its note in the index. See [Tools-Annotate](Tools-Annotate).
- `xrefs` on a field shows readers and writers. On an interface or virtual method it adds the implementations and overrides. A handler that a UI control uses gets a `wired:` line. See [Tools-Core-and-Types](Tools-Core-and-Types).
- Selectors accept `Type::Name(params)` and the MethodDef token. See [Output-Conventions](Output-Conventions).

Examples (placeholder names):

```text
function target="app.dll!Demo.App::Run" view=asm
```

```text
; IL (MSIL), not machine code
IL_0000 nop
IL_0001 ldstr "a"
IL_0006 call System.String::Concat(string, string)
IL_000b br.s IL_000d
IL_000d ret
```

The IL listing names the enum member when an integer constant meets an enum-typed value in straight-line code: a call or `newobj` parameter, a compare, `and`, `or` or `xor` operand, a store target, or a return value. The model resets at branch targets, jumps, returns and throws, so it never guesses across a branch. The member names come from the Constant rows of the assembly, or from the local .NET Framework reference assemblies for a framework enum. A value that is not exactly one member gets no note. Real output from an open-source WinForms program:

```text
IL_0000 ldarg.0
IL_0001 ldc.i4.2 // FileMode.Create
IL_0002 ldc.i4.2 // FileAccess.Write
IL_0003 ldc.i4.0 // FileShare.None
IL_0004 newobj System.IO.FileStream::.ctor(string, FileMode, FileAccess, FileShare)
```

A compare:

```text
IL_0010 call KeePassLib.Native.NativeLib::GetPlatformID()
IL_0015 ldc.i4.6 // PlatformID.MacOSX
IL_0016 bne.un.s IL_001e
```

```text
function target="app.dll!Demo.App::Run" view=c
```

```text
// IL (MSIL), not machine code; no C# (dotnet_decompile unavailable)
```

The first call of `view=c` shows this line when the set is off or `ilspycmd` is missing. The IL listing follows it. With `ilspycmd` set, the call returns the decompiled C# of the method.

```text
function target="Demo.Native.Api::DoWork" view=c
```

```text
error managed: Demo.Native.Api::DoWork is a P/Invoke declaration with no machine code => nativelib.dll!DoWork.
```

```text
rename target="app.dll!Demo.App::Run" new_name="Start"
```

```text
error managed: Demo.App::Run is a .NET method; ...
```

The text after the semicolon says that the name comes from metadata. The tool `annotate` with `note` still saves a note for this method.

```text
xrefs target="Demo.MainForm::openButton_Click" direction=to
```

```text
wired: openButton.Click ("Open") in MainForm
```

The `wired:` line shows the control, the event, the caption and the form class. A command shows as `wired: command <command> <event> in <form>`. A handler with more than 4 wiring lines ends with `wired: +N more`.

```text
xrefs target="d.dll!D.ILog::Write" direction=to
```

```text
impl D.A::Write(string)
impl D.G`1::Write(string)
override D.B::Write(string)
```

A call on a field with `Type::Field` shows the methods that read and write it (see `kind=field` below).

## Tools

All three tools take `binary`, `cursor` and `budget`. They are for dirty sessions only. When the call names a binary that is not managed, the tool answers `error not_dotnet` and lists the managed assemblies. Without `binary` the tool uses all ready managed assemblies of the project.

### dotnet_types

List .NET types, methods, P/Invokes, fields with layouts, properties, events and interface implementations or overrides. The parameter `kind` selects the list.

Set `dotnet`. Not clean safe. No write.

| Name | Type | Default | Meaning |
|---|---|---|---|
| `query` | string | empty | A name or part of a name. For `kind=impl` an interface or a method such as `IStatusLogger::SetText`. For `kind=field` a type or `Type::Field`. |
| `limit` | integer | 50 | Maximum number of items. The value is clamped between 1 and 1000. |
| `binary` | string | empty | The assembly to use. |
| `kind` | string | empty | One of `type`, `method`, `pinvoke`, `com`, `impl`, `field`, `property`, `event`. Aliases such as `implementations` and `methods` are accepted. |
| `cursor` | string | empty | Continue a capped result. |
| `budget` | integer | 0 | Token budget. |

Without `kind`, the tool lists matching types. When `query` is set it also lists matching P/Invokes and methods. The first line gives the counts of each assembly.

Example call:

```text
dotnet_types query="Main"
```

```text
dotnet_types App.exe: 120 types, 800 methods, 4 pinvokes, 1 com | query 'Main': 3 matches
type Demo.MainForm class public : System.Windows.Forms.Form 12m
method Demo.MainForm::OnMainClosing void(object, EventArgs) private
pinvoke Demo.Native::MessageBoxW int(IntPtr, string, string, uint) -> user32.dll!MessageBoxW
```

A type line shows the kind, the flags, the base type and interfaces, and the method count (`12m`). A method line shows the signature in the form `return(params)` and the flags. A P/Invoke line shows the module and the entry name (or `#ordinal`). A P/Invoke bound to an export of a project binary ends with `=> binary!export`. With several assemblies each line starts with `[assembly] `.

Example for each value of `kind`. The first line of the answer always holds the counts of each assembly. Only the other lines differ. The values are placeholders.

```text
dotnet_types kind=type query="Api"
```

```text
type Demo.Native.Api class public,static 4m
```

```text
dotnet_types kind=method query="Run"
```

```text
method Demo.Native.Holder::Run void() public
```

```text
dotnet_types kind=pinvoke
```

```text
pinvoke Demo.Native.Api::DoWork int(int) -> nativelib.dll!DoWork ansi => nativelib.dll!DoWork
pinvoke Demo.Native.Api::ByOrdinal int(int) -> nativelib.dll!#3 => nativelib.dll!ThirdFn
pinvoke Demo.Native.Api::MessageBeep int(uint) -> user32.dll!MessageBeep
```

The first line is bound to an export of a project DLL. The second line uses an ordinal, and airlock names the export. The third line has a system DLL and has no binding.

```text
dotnet_types kind=com
```

```text
com Demo.Native.IFoo interface public,abstract,com,{6F0A1B2C-0000-0000-0000-000000000001} 0m
```

```text
dotnet_types kind=impl
```

```text
interface Demo.ILog 3 implementers
```

With a query that names a type, `kind=impl` lists the types that implement, extend or inherit it. With `Type::Member` it lists the implementations and overrides of the member, with the MethodDef token:

```text
dotnet_types kind=impl query="ILog"
```

```text
impl D.A class implements D.ILog
impl D.B class inherits D.A
```

```text
dotnet_types kind=impl query="ILog::Write"
```

```text
impl D.A::Write(string) 0x06000003
override D.B::Write(string) 0x06000009
impl D.G`1::Write(string) 0x06000012
```

```text
dotnet_types kind=field query="D.P"
```

```text
struct D.P explicit size=16
  +0x00 int X 0x04000001
  +0x08 ushort Y 0x04000002
```

An explicit layout shows the offset of each field. Flags such as `public` can follow the field name. A struct that has `size=` or `pack=` shows them in the first line.

A sequential layout also shows offsets and a size when airlock can compute them. airlock uses the .NET rules: each field aligns to min(natural size, pack), the default pack is 8, and the size rounds up to the widest alignment (or the ClassLayout size, if larger). It knows primitives, enums, `IntPtr`, pointers, value types of the same assembly, and `Guid`, `DateTime`, `TimeSpan` and `Decimal`. Real output from an open-source WinForms program:

```text
struct KeePass.Native.NativeMethods+RECT sequential size=16
  +0x00 int Left public 0x040018c3
  +0x04 int Top public 0x040018c4
  +0x08 int Right public 0x040018c5
  +0x0c int Bottom public 0x040018c6
```

airlock shows no offsets for a sequential type in these cases:

- A field has a reference type. The runtime then uses auto layout.
- The type is generic, or its base type is not `Object`.
- A nested struct is unknown.
- A field is a pointer and the pointer size is unknown (a PE32 AnyCPU assembly). PE32+ gives 8 and PE32 with 32BITREQUIRED gives 4.
- A field has 8 bytes, the pack is the default, and the target is not 64-bit.

An enum shows its values and leaves out `value__`:

```text
dotnet_types kind=field query="Color"
```

```text
enum D.Color : int
  Red = 1
  Green = 2
```

A `Type::Field` query adds the methods that read and write the field:

```text
dotnet_types kind=field query="C::F"
```

```text
class D.C
  int F 0x04000003
    read by D.C::Get()
    written by D.C::Use()
```

```text
dotnet_types kind=property query="A"
```

```text
property D.A::Count int get
property D.A::Name string get/set
```

```text
dotnet_types kind=event query="D.A"
```

```text
event D.A::Changed EventHandler add/remove
```

With several assemblies in the project, each line gets the prefix `[assembly] `:

```text
dotnet_types kind=impl query="ILog::Write"
```

```text
[d.dll] impl D.A::Write(string) 0x06000003
[o.dll] impl Other.Logger::Write(string) 0x06000005
```

The result is cut at `limit` items. A call with only `cursor=` continues it. `limit` is clamped between 1 and 1000:

```text
dotnet_types kind=method limit=2
```

```text
dotnet_types t.dll: 4 types, 8 methods, 3 pinvokes, 1 com | kind method: 8 matches
method Demo.Native.Api::DoWork int(int) ...
method Demo.Native.Api::Managed int(int) public
… 6 more lines. cursor=<id>
```

An alias works for `kind`. The call `kind=implementations` or `kind=methods` is read as `impl` or `method`. A fact line says so.

Example call for the type facts:

```text
dotnet_types query="IStatusLogger" kind=impl
```

The answer lists the types that implement the interface (also through base types), and the `impl` and `override` methods. `kind=field` with a type name prints the layout, for example the offset and size of an explicit-layout struct. `kind=com` lists COM import types with `{GUID}`.

Errors and replies, each with the call that causes it:

| Call | Reply |
|---|---|
| `dotnet_types query="zzz"` | The first line with the counts, then `no matches` as the last line. |
| `dotnet_types` in a project without a ready managed assembly | `error not_dotnet: project 'demo' has no ready managed assembly.` |
| `dotnet_types binary="nativelib.dll"` | `error not_dotnet: 'nativelib.dll' is a msvc binary without .NET metadata (managed assemblies: t.dll).` |
| `dotnet_types kind="bogus"` | `error bad_args: kind 'bogus' is not one of type, method, pinvoke, com, impl, field, property, event.` |
| `dotnet_types` on an assembly that `dnfile` cannot read | `error dotnet_failed: cannot read metadata of packed.dll (ValueError: ...).` |

For a native binary without a known toolchain the text says `native binary` in place of `msvc binary`. See [Troubleshooting](Troubleshooting).

### dotnet_decompile

Decompile one .NET type to C# with `ilspycmd`, or only one member.

Set `dotnet`. Not clean safe. No write.

| Name | Type | Default | Meaning |
|---|---|---|---|
| `type` | string | empty (an error) | The full type name, or a unique suffix such as `Api` for `Demo.Native.Api`. The match is exact, then ignores case, then uses the suffix. Nested types print with their outer type. |
| `member` | string | empty | A method or property name, or a MethodDef token such as `0x06000012`. Without it the whole type prints. |
| `binary` | string | empty | The assembly to use. |
| `cursor` | string | empty | Continue a capped result. |
| `budget` | integer | 0 | Token budget. 0 means the function budget (`function_budget`). |

Example call:

```text
dotnet_decompile type="Demo.MainForm" member="OnOpen"
```

```text
// RECONSTRUCTION by ilspycmd: decompiled C#, not the original source. Metadata is the fact.
// binary App.exe, type Demo.MainForm
// member OnOpen of Demo.MainForm: 1 method(s)
private void OnOpen(object sender, EventArgs e)
{
    ...
}
```

With `ilspycmd` 11 or newer the tool decompiles only the selected methods. A member name also finds the accessors `get_`, `set_`, `add_` and `remove_`. With an older `ilspycmd` the tool decompiles the whole type and cuts out the member.

Example of a whole type. The type name can be a suffix. The first lines say which binary and type were used:

```text
dotnet_decompile type="Api"
```

```text
// RECONSTRUCTION by ilspycmd: decompiled C#, not the original source. Metadata is the fact.
// binary t.dll, type Demo.Native.Api
public static class Api
{
    [DllImport("nativelib.dll")]
    public static extern int DoWork(int x);
    ...
}
```

Example of a member by token, and of a property. The token form is the way to select one overload. A property name selects its accessors:

```text
dotnet_decompile type="Demo.MainForm" member="0x06000012"
dotnet_decompile type="Demo.Settings" member="Title"
```

```text
// member Title of Demo.Settings: 2 method(s)
public string get_Title() { ... }
public void set_Title(string value) { ... }
```

The member name of a type is also its constructor: `member="MainForm"` selects `.ctor`. A name of a nested closure or a nested type selects the methods in the nested types.

Example of a type that has no exact name. One type contains the text, so airlock uses it and says so in the first line after the reminder:

```text
dotnet_decompile type="Worker"
```

```text
// type 'Worker' not found: Demo.Proc.WorkerBase used (the only name containing it)
```

Errors and replies, each with the call that causes it:

| Call | Reply |
|---|---|
| `dotnet_decompile` (no type) | `error bad_args: type is empty.` |
| `dotnet_decompile type="X"` with no `ilspycmd` key | `error tool_missing: "ilspycmd" is not set in config.jsonc (run airlock doctor --fix).` |
| `dotnet_decompile type="X"` with a wrong path in the key | `error tool_missing: ilspycmd not found at D:\tools\ilspycmd.exe ("ilspycmd" in config.jsonc); run airlock doctor --fix.` |
| `dotnet_decompile type="Demo.Nope"` | `error not_found: no type 'Demo.Nope' in t.dll.` |
| `dotnet_decompile type="Form"` (several types) | `error ambiguous: 'Form' matches 2 types: t.dll!Demo.MainForm, t.dll!Demo.AboutForm.` |
| `dotnet_decompile type="Demo.MainForm" member="Nope"` | `error not_found: no member 'Nope' in Demo.MainForm (members: OnOpen, OnSave, .ctor).` |
| a type that `ilspycmd` cannot decompile | `error decompile_failed: ilspycmd on Demo.MainForm: <reason>.` |

The list `members:` shows the first 20 methods and counts the rest (`, +N more`). See [Troubleshooting](Troubleshooting).

Notes: the output is a reconstruction. Names in the metadata are facts. Types from the .NET framework are not in the project. Decompile only types of the assemblies that you indexed.

### dotnet_events

List the controls of WinForms and WPF forms with their captions and the event handlers that are wired to them.

Set `dotnet`. Not clean safe. No write.

| Name | Type | Default | Meaning |
|---|---|---|---|
| `form` | string | empty | A form or window name. The match is exact, then by prefix, then by part of the name. |
| `component` | string | empty | A control name, a caption, a handler name or a command. |
| `event` | string | empty | An event name such as `Click`. |
| `binary` | string | empty | The assembly to use. |
| `cursor` | string | empty | Continue a capped result. |
| `budget` | integer | 0 | Token budget. |

The filters apply in the order form, component, event. A filter with no exact match widens to a prefix match and then to a partial match. A fact line says so.

Example call:

```text
dotnet_events form="MainForm" event="Click"
```

```text
Demo.MainForm events 2 of 9
  openButton Button "Open" Click -> openButton_Click 0x06000012
  exitMenuItem ToolStripMenuItem "Exit" Click -> exitMenuItem_Click 0x06000013
```

A line has these parts: the control name, the control type, the caption, the event, and the handler with its MethodDef token. The control name of an event on the form itself is `-` for a WPF window, and the form name for WinForms.

Example with no filter and several forms. The first line counts the forms and the events. Each line starts with the form class:

```text
dotnet_events
```

```text
dotnet_events 2 forms, 9 events
Demo.AboutForm okButton Button "OK" Click -> okButton_Click 0x06000020
Demo.MainForm openButton Button "Open" Click -> openButton_Click 0x06000012
...
```

Example with a part of a form name. A fact line says that the match was not exact:

```text
dotnet_events form="Main"
```

```text
form 'Main': no exact name; prefix match, 1 forms
Demo.MainForm events 9
...
```

How airlock reads the wiring:

- **WinForms:** the IL of `InitializeComponent` and of other methods of types that derive from `System.Windows.Forms`. It reads `ldftn`, `newobj`, `callvirt add_<Event>` and `set_Text`. Captions also come from the form `.resources`.
- **WPF:** BAML read as XAML through `ilspycmd` 11. It reads event attributes, `EventSetter`, and `Command` bindings. A `{Binding X}` command resolves to the getter of the view model. A lambda handler prints as `Type::<Outer>b__N (lambda in Outer)`.
- The BAML read starts on a background thread when a managed binary becomes ready. The first call is served from memory and from the per-file cache.

Examples of WPF lines. The handler of an event attribute, a menu item that has a command, and a command binding:

```text
dotnet_events form="MainWindow"
```

```text
Ok Button "OK" Click -> OnOk 0x06000011
OpenItem MenuItem "_Open" Command Open -> OnGenerate 0x06000012
- CommandBinding Executed for Open -> OnGenerate 0x06000012
```

A command with a view model binding, and a command that has no handler in the XAML:

```text
SaveItem MenuItem "_Save" Command {Binding SaveCmd} -> AppViewModel::Save 0x06000031 (via AppViewModel::get_SaveCmd)
Nothing MenuItem "Nothing" Command {Binding DoIt} -> no CommandBinding in the XAML
```

A lambda handler:

```text
ExitItem MenuItem "E_xit" Command {Binding ExitApplication} -> AppViewModel::<get_ExitApplication>b__0 0x06000040 (lambda in get_ExitApplication; via AppViewModel::get_ExitApplication)
```

Errors and replies, each with the call that causes it:

| Call | Reply |
|---|---|
| `dotnet_events` on an assembly without forms | `error not_found: no WinForms or WPF event wiring in t.dll.` |
| `dotnet_events form="Nope"` | `error not_found: no form 'Nope' with event wiring (forms: Demo.UI.MainForm).` |
| `dotnet_events component="Nope"` | `error not_found: no control, caption, handler or command 'Nope' (controls: btnOk, mnuGen).` |
| `dotnet_events event="Nope"` | `error not_found: no event 'Nope' (events: Click, Load).` |

When a part of the read fails, a fact line comes before the result. The result still has the rows that airlock could read:

```text
ui.dll: WinForms IL not read (ValueError: ...)
(1 XAML documents unreadable: a.baml)
```

With several assemblies the fact lines start with the assembly name. A failed WPF read gives `wpf: not read (...)`.

## Worked scenario: find the code behind a button in a WinForms program

Goal: find the code that runs when the user clicks the Open button.

1. Find the handler:

   ```text
   dotnet_events component="Open" event="Click"
   ```

   The answer is `openButton Button "Open" Click -> Demo.MainForm::openButton_Click 0x06000012`.

2. Decompile the method:

   ```text
   dotnet_decompile type="Demo.MainForm" member="openButton_Click"
   ```

3. Follow the calls. `callgraph` and `xrefs` work on managed methods. Use `dotnet_types kind=pinvoke` to see the native functions that the method can reach. If the P/Invoke module is a DLL of the project, the call graph continues into that DLL. See [Tools-Core-and-Types](Tools-Core-and-Types).

   ```text
   path from="app.dll!Run" to="nativelib.dll!DoWork"
   ```

   ```text
   path app.dll!Run → nativelib.dll!DoWork, 2 hops
   ```

   The next lines show each hop with its binary in brackets: `[app.dll]`, `[t.dll]`, `[nativelib.dll]`.

4. Record what you learn with `annotate`. A note is stored, but the name cannot change, because managed methods have no Ghidra function. See [Tools-Annotate](Tools-Annotate).

## Mixed native and .NET programs

A program can have a managed main assembly and native DLLs, or a mixed-mode C++/CLI assembly.

- Add all files to one project. airlock then links P/Invoke declarations to the exports of the native DLLs, and `callgraph` and `path` cross the border in both directions.
- The native DLLs go through the Ghidra analysis. See [Indexing-Pipeline](Indexing-Pipeline).
- A mixed-mode assembly goes through Ghidra and through `dnfile`. Its native methods are real functions. Use `function` on the token, or on the native address.
- COM interop declarations are listed with `dotnet_types kind=com`. They are not linked to native code.

Examples:

```text
dotnet_types kind=pinvoke binary="app.dll"
```

```text
pinvoke Demo.Native.Api::DoWork int(int) -> nativelib.dll!DoWork ansi => nativelib.dll!DoWork
```

The part `=> nativelib.dll!DoWork` shows that the module is a binary of the project. The call graph continues into that function. For a mixed-mode assembly, `function` on the token of a native method shows the native body:

```text
function target="mixed.dll!Demo.C::Pong" view=c
```

```text
// native body of Demo.C::Pong at 0x401220
```

The decompiled C of the native function follows this line.

## Limits

- Sequential layouts print offsets only where the rules give one answer (see `dotnet_types kind=field`). Most 32-bit and AnyCPU types show none.
- Enum notes in the IL listing name single members only. Flag combinations (`A | B`) and constants across a branch join get no note.
- Enum names do not replace integer arguments inside the IL listing.
- Call-site addresses are tokens, not addresses in a file.
- `calli` has no static target and no edge. `function view=asm` prints its signature.
- Types of the .NET framework that the program uses are looked up in the framework assemblies of the machine when a query names no project type. The first such call is slow.
- Obfuscated assemblies can have names that carry no meaning, or metadata that `dnfile` cannot read (`error dotnet_failed`).
- The WPF data comes from `ilspycmd` 11 or newer.

## Related pages

- [Tools-Overview](Tools-Overview) lists all tools.
- [Configuration](Configuration) describes the key `ilspycmd`.
- [Optional Programs](Optional-Programs) shows how to install `ilspycmd` and which .NET assemblies airlock reads for enum names.
- [Troubleshooting](Troubleshooting) lists the error codes.
