airlock reads the metadata of MSVC C++ programs and of MFC programs. It recovers classes, vtables and MFC message maps from the bytes of the PE file, and it joins the handlers to menus and dialogs. The tools are in the `cpp` set, which is on by default.

The set also holds `qt_metaobjects`. See [Frameworks-Qt](Frameworks-Qt). The Delphi form of `vtable` is explained in [Frameworks-Delphi](Frameworks-Delphi).

## What airlock detects

| Item | Source in the file | Tool |
|---|---|---|
| C++ classes with RTTI (32-bit and 64-bit MSVC) | Type descriptor, Complete Object Locator and Class Hierarchy Descriptor | `rtti_classes` |
| Virtual tables | The address that follows the locator pointer | `vtable` |
| Direct base classes | The class hierarchy descriptor | `rtti_classes`, `mfc_message_maps` |
| MFC message maps (`AFX_MSGMAP`) | `GetMessageMap` of each class | `mfc_message_maps` |
| MFC dispatch, interface, connection and event sink maps | `GetDispatchMap`, `GetInterfaceMap`, `GetConnectionMap`, `GetEventSinkMap` | `mfc_message_maps` |
| MFC classes without RTTI | `CRuntimeClass` structures, dialog ids in constructors, symbol names | `mfc_message_maps` |
| Route tables of MFC look-alike frameworks | Static route tables that keep the MFC command routing | `mfc_message_maps` |

## How it works

airlock parses these structures on the server side with `pefile`. It does not need the Ghidra worker for this step. It takes the sections, the image base and the pointer size from the PE header. The step runs when a binary becomes ready. For an old project it runs again when the project opens and the parser version has changed. See [Indexing-Pipeline](Indexing-Pipeline) and [Storage-and-Index](Storage-and-Index).

### RTTI and vtables

1. airlock finds each type descriptor (`.?AV...@@` for a class, `.?AU...@@` for a struct).
2. It finds the Complete Object Locator that points to the descriptor. In 32-bit files the locator holds absolute pointers. In 64-bit files it holds image-relative offsets.
3. It reads the vtable at the address after the locator pointer. The slots continue while they point into an executable section.
4. It reads the direct base classes from the class hierarchy descriptor.
5. It demangles the names to `A::B` form. Template names go through `dbghelp` on Windows, with a plain fallback.

A class with several vtables (multiple inheritance) has several rows. A class that was built without `/GR` has no locator and no RTTI row. Its message map is still found.

### MFC message maps

`GetMessageMap` is virtual in every class that derives from `CCmdTarget`. airlock does not look at a fixed slot. It decodes the target of every vtable slot as a small getter function and keeps the ones that return a valid `AFX_MSGMAP`. It reads the entries (`nMessage`, `nCode`, `nID`, `nLastID`, `nSig`, `pfn`) until the all-zero end entry. Statically linked MFC and the shared MFC DLL (`_AFXDLL`) are both handled.

A map belongs to the class whose vtable returns it. A derived class that only inherits the slot has no map line of its own. The tool follows the base classes to the nearest class that has a map.

### MFC classes without RTTI

Most program classes of an MFC application have no RTTI. airlock then uses other sources, in this order:

1. The class name in the `CRuntimeClass` structure (`DECLARE_DYNAMIC`, `DYNCREATE`, `SERIAL`).
2. The class name that Ghidra already gave to the functions of the class (from a PDB, exports or a rename).
3. `Dialog_<caption>` for a class whose constructor passes a dialog resource id to the base constructor, or whose map handles ids that exactly one dialog contains.
4. `anon_<Base>_<map address>` for a class that inherits the runtime class of a known base class.
5. `anon_<map address>` when nothing identifies the class.

### Route tables

Some programs drop MFC but keep its class names and command routing in their own route tables. airlock finds these tables from their initialiser code. The class shows `route table, vtable 0x..., base ...` on its map line. Only 64-bit invoker thunks are followed to the real handler.

### Dispatch, interface, connection and event sink maps

These maps belong to OLE automation. airlock finds them with the same getter method as the message maps. Each structure must parse up to its terminator. Names of automation methods and properties are read as ANSI or UTF-16 text.

## What it adds to the index and to other tools

The step does not rename functions in Ghidra. The names are hints that other tools show:

- `function` shows `// Class::vslot N` for a vtable target and `// handler WM_COMMAND id N of Class` for a message map handler.
- `function` shows `// handler for menu "File > Open..."` or `// handler for button "OK" in dialog 101`.
- A handler without a name of its own gets a name in ClassWizard style, for example `OnCommand_57600_Open` or `OnBnClicked_OK`. Tools such as `function` and `xrefs` accept this name as a target, for example `CMainFrame::OnCommand_57600_Open`.
- `menus` and `dialogs` show the handler next to each item. See [Tools-Resources-and-File-Formats](Tools-Resources-and-File-Formats).
- The features `ui-menu` and `ui-dialog` use the handlers as seeds. See [Tools-Map-and-Admin](Tools-Map-and-Admin).
- Handlers and vtable targets that are not function entries in the index are code that Ghidra did not reach. airlock creates functions at these addresses in the Ghidra project. This is the only write that the step makes.

## Tools

### rtti_classes

List C++ classes recovered from MSVC RTTI: name, vtable address, slot count and direct base classes.

Set `cpp`. Not clean safe. No write.

| Name | Type | Default | Meaning |
|---|---|---|---|
| `query` | string | empty | Keep only classes whose name contains this text. The match ignores case. |
| `limit` | integer | 50 | Maximum number of lines. The value must be at least 1. |
| `binary` | string | empty | The binary to use. The default is all ready binaries of the project. |
| `cursor` | string | empty | Continue a capped result. |
| `budget` | integer | 0 | Token budget for this call. 0 means the configured default. |

Example call:

```text
rtti_classes query="Frame" limit=3
```

Example response (placeholder values):

```text
CChildFrame vtable 0x0045a1c0 slots 64 bases CMDIChildWnd
CMainFrame vtable 0x0045a3e8 slots 62 bases CMDIFrameWnd
CMDIChildWnd vtable 0x0045a590 slots 61 bases CMDIChildWndEx
```

The RTTI reader handles the 32-bit form (absolute pointers in the locator) and the 64-bit form (image-relative offsets). The line format is the same for both. A struct (`.?AU...@@`) and a class (`.?AV...@@`) both give a row.

Example with a limit. The result is cut and ends with a cursor line. A call with only `cursor=` continues the result:

```text
rtti_classes limit=2
```

```text
CAboutDlg vtable 0x0045a010 slots 63 bases CDialog
CChildFrame vtable 0x0045a1c0 slots 64 bases CMDIChildWnd
… 22 more lines. cursor=<id>
```

```text
rtti_classes cursor="<id>"
```

Example with several binaries in the project. Each line starts with `binary!`:

```text
rtti_classes query="Doc"
```

```text
app.exe!CMyDoc vtable 0x0045b100 slots 70 bases CDocument
core.dll!CDocStore vtable 0x10012340 slots 6
```

A class that has an RTTI record but no vtable address shows `vtable no-vtable`:

```text
CAbstractBase vtable no-vtable slots 0
```

Errors and replies, each with the call that causes it:

| Call | Reply |
|---|---|
| `rtti_classes` on a binary without `/GR` | `no RTTI classes: the binary has no MSVC RTTI (built without /GR) or no C++ classes.` |
| `rtti_classes query="Zzz"` | `no RTTI class matches 'Zzz' (24 classes).` |
| `rtti_classes limit=0` | `error bad_args: limit must be at least 1.` |

The codes `error not_analysed` and `error ambiguous_binary` come from the binary lookup. See [Troubleshooting](Troubleshooting).

Notes: the result is cut at the token budget and ends with a cursor line. The reader handles MSVC RTTI only.

### vtable

Show the slots of a C++ vtable or of a Delphi or Free Pascal VMT, by class name or by address.

Set `cpp`. Not clean safe. No write.

| Name | Type | Default | Meaning |
|---|---|---|---|
| `target` | string | empty (an error) | A class name or an address. An address inside a vtable marks its slot with `<-`. |
| `binary` | string | empty | The binary to use. |
| `cursor` | string | empty | Continue a capped result. |
| `budget` | integer | 0 | Token budget. 0 means the function budget (`function_budget`). |

Example call:

```text
vtable target="CMainFrame"
```

Example response (placeholder values):

```text
CMainFrame vtable 0x0045a3e8 slots 4
[0] 0x00401a10 CMainFrame::GetRuntimeClass
[1] 0x00401a40
[2] 0x00401b00 CMainFrame::~CMainFrame
[3] 0x00401c20 CMainFrame::OnCreate
```

Example call with an address that points into the table, and its response:

```text
vtable target=0x0045a3ec
```

```text
CMainFrame vtable 0x0045a3e8 slots 4
[0] 0x00401a10 CMainFrame::GetRuntimeClass
[1] 0x00401a40 <-
[2] 0x00401b00 CMainFrame::~CMainFrame
[3] 0x00401c20 CMainFrame::OnCreate
```

A class with multiple inheritance has one locator for each base subobject, with its own vtable. The tool prints one block for each vtable of the class:

```text
vtable target="CDerived"
```

```text
CDerived vtable 0x0045a600 slots 3
[0] 0x00401100 CDerived::~CDerived
[1] 0x00401140
[2] 0x00401180
CDerived vtable 0x0045a620 slots 2
[0] 0x00401200
[1] 0x00401240
```

The lookup of a name is exact (ignoring case) first. When nothing matches exactly, the tool matches a part of the name. A part that matches one class works as a name:

```text
vtable target="mainframe"
```

For a Delphi or Free Pascal class the answer starts with `Name : Parent unit Unit vmt 0x... size N virtual V`. One line per virtual slot follows. The dynamic methods and the interfaces come last. See [Frameworks-Delphi](Frameworks-Delphi).

Errors, each with the call that causes it:

| Call | Reply |
|---|---|
| `vtable` (no target) | `error bad_target: target is empty: a class name or an address is needed.` |
| `vtable target=0x10` | `error not_found: no vtable at or around 0x10.` |
| `vtable target="CMainFrme"` | `error not_found: no class 'CMainFrme' with a vtable. close names: CMainFrame.` |
| `vtable target="C"` | `error ambiguous: 'C' matches 3 classes: CAboutDlg, CChildFrame, CMainFrame.` |

The part `close names: ...` is present only when airlock finds close names. See [Troubleshooting](Troubleshooting).

Notes: a slot target that is not a function in the index shows the address only.

### mfc_message_maps

List MFC message maps and automation maps (dispatch, interface, event sink, connection). Without a class it lists the classes. With a class it lists each entry with its handler.

Set `cpp`. Not clean safe. No write.

| Name | Type | Default | Meaning |
|---|---|---|---|
| `target` | string | empty | A class name. Exact match first, then a part of the name. A class without its own map shows the nearest base class that has one. |
| `binary` | string | empty | The binary to use. |
| `cursor` | string | empty | Continue a capped result. |
| `budget` | integer | 0 | Token budget. 0 means the function budget. |

Example call without a class:

```text
mfc_message_maps
```

```text
CAboutDlg map 0x0046c120 entries 1 dialog 100 "About"
CMainFrame map 0x0046c1a0 entries 9
CChildView map 0x0046c2b0 entries 4
CMainFrame dispatch map 0x0046c400 entries 3
```

Example call with a class:

```text
mfc_message_maps target="CMainFrame"
```

```text
CMainFrame map 0x0046c1a0 entries 3
WM_CREATE -> 0x00401c20 CMainFrame::OnCreate
WM_COMMAND id 57600 -> 0x00401d90 as OnCommand_57600_Open  // menu "File > Open..."
UPDATE_COMMAND_UI id 57600 -> 0x00401df0  // menu "File > Open..."
```

An entry label has one of these forms:

| Label | Meaning |
|---|---|
| `WM_COMMAND` | A command from a menu, an accelerator or a button click (notification code 0). |
| `UPDATE_COMMAND_UI` | The handler that enables or disables the item. |
| `EVENT`, `OLECOMMAND`, `OLE_UNREGISTER` | Other command codes that airlock names. |
| `WM_COMMAND code 0x300` | A control notification code that has no name in the table. The code is in hex. |
| `WM_NOTIFY NM_CLICK` | A `WM_NOTIFY` entry with the notification name. `WM_NOTIFY code 0x...` for a code without a name, and `WM_NOTIFY` for code 0. |
| `WM_PAINT`, `WM_TIMER`, ... | The name of a window message. |

A range of ids shows as `id 100-110`. The ` as OnXxx` part appears when the handler function has no name of its own. The comment after `//` names the menu path or the dialog control that has this id.

Automation lines have this form:

```text
method Name(long, LPCSTR) -> void dispid 2 -> 0x00402000 CMyCtl::Name
property Name BSTR dispid 5 get 0x00402100 set 0x00402140
stock BackColor dispid -501 long
interface IDispatch offset 0x10
connection IPropertyNotifySink offset 0x2c
event dispid 7 ctrl 1000 -> 0x00402200
```

Example of a class that has no message map of its own. The tool follows the base classes and says so in the first line:

```text
mfc_message_maps target="CPlainView"
```

```text
// CPlainView has no message map of its own; inherited from CBaseView
CBaseView map 0x0046c2b0 entries 4
WM_PAINT -> 0x00402100 CBaseView::OnPaint
WM_SIZE -> 0x00402160 as OnSize
WM_COMMAND id 200 -> 0x004021c0 as OnCommand_200
WM_TIMER -> 0x00402220
```

A handler without a name of its own gets ` as OnXxx` with a ClassWizard style name, for example `OnSize` or `OnCommand_200`.

Example of classes without RTTI. The names are generated: `Dialog_<caption>` for a class that is tied to a dialog, `anon_<Base>_<map address>` for a class with a known base runtime class, and `anon_<map address>` for the rest. The address has 8 hex digits in a 32-bit file and 16 in a 64-bit file. A generated name works as `target`:

```text
mfc_message_maps
```

```text
Dialog_About_Box map 0x0046c340 entries 1 dialog 1001 "About Box"
anon_CFoo_0046c3a0 map 0x0046c3a0 entries 2
anon_0046c3f0 map 0x0046c3f0 entries 3
```

Example of a map of an MFC look-alike framework. The map line has the route table note:

```text
CMainWnd map 0x0046d100 entries 4 route table, vtable 0x0045b000, base CFrameBase
```

Example of the automation maps of a class. With `target` set, each map prints a header line and its entries:

```text
mfc_message_maps target="COleThing"
```

```text
COleThing dispatch map 0x0046c400 entries 3
method Ping() -> BOOL dispid 1 -> 0x00402000 COleThing::Ping
property Name BSTR dispid 5 get 0x00402100 set 0x00402140
stock BackColor dispid -501 long
COleThing interface map 0x0046c460 entries 1
interface IDispatch offset 0x10
COleThing connection map 0x0046c4a0 entries 1
connection IPropertyNotifySink offset 0x30
```

A property that has a member offset shows `property Count long dispid auto offset 0x20`, and ` notify <address> <function>` when it has a notify function. A dispatch id of -1 shows as `auto`.

Errors and replies, each with the call that causes it:

| Call | Reply |
|---|---|
| `mfc_message_maps` on a binary without MFC | `no MFC message maps found in the binary (a layout this decoder does not know, or no MFC).` |
| `mfc_message_maps target="CNope"` | `error not_found: no message map for 'CNope'. classes with a map: CAboutDlg, CChildView, CMainFrame.` |
| `mfc_message_maps target="anon_"` | `error ambiguous: 'anon_' matches 2 classes with message maps: anon_0046c3f0, anon_CFoo_0046c3a0.` |

The part `classes with a map: ...` is present when the binary has at least one map. See [Troubleshooting](Troubleshooting).

Notes:

- Entries of the framework with a huge id range (for example tooltip handlers for ids 0 to 0xFFFF) are listed here. They are left out of the `menus` and `dialogs` joins and of the feature seeds.
- A class that handles single ids of one dialog gets that dialog in its map line (`dialog 101 "Caption"`). This is a best effort result.
- Nothing is renamed in Ghidra. Use `rename` to put a name in the project. See [Tools-Annotate](Tools-Annotate).

## Worked scenario: find the handler of a menu command

Goal: find the code that runs for the menu item `File > Open...` of an MFC program.

1. Call `menus` to list the menu. See [Tools-Resources-and-File-Formats](Tools-Resources-and-File-Formats). The line of the item shows its id and the handler that airlock found. Assume the id is 57600 and the class is `CMainFrame`.

2. Show the map of the class to see the entries for this id:

   ```text
   mfc_message_maps target="CMainFrame"
   ```

   ```text
   CMainFrame map 0x0046c1a0 entries 2
   WM_COMMAND id 57600 -> 0x00401d90 as OnCommand_57600_Open  // menu "File > Open..."
   UPDATE_COMMAND_UI id 57600 -> 0x00401df0  // menu "File > Open..."
   ```

   The `WM_COMMAND` entry is the command. The `UPDATE_COMMAND_UI` entry only enables or disables the item.

3. Read the handler. The generated name works as a target:

   ```text
   function target="CMainFrame::OnCommand_57600_Open"
   ```

   The decompiled C shows the hint `// handler for menu "File > Open..."`.

4. Put a real name in the project with `rename`, or add a note with `annotate`, so that later sessions see it. See [Tools-Annotate](Tools-Annotate).

## Limits

- The RTTI reader handles MSVC RTTI only.
- A 32-bit MFC DLL of the Visual Studio 2005 to 2015 generation has type descriptors but no locators. These classes get no RTTI row.
- A map that no vtable getter returns is not found.
- A class without RTTI and without any naming source keeps the name `anon_<map address>`. Window sub-classes (edit, static and list box bases) with no command ids often stay anonymous.
- The 32-bit route table handlers stay at the address of the invoker thunk. Only 64-bit invokers are followed.
- Names are hints. A name that you set with `rename` always wins over a generated name.

## Related pages

- [Tools-Overview](Tools-Overview) lists all tools and sets.
- [Tools-Core-and-Types](Tools-Core-and-Types) describes `function`, `xrefs` and `search`.
- [Frameworks-Qt](Frameworks-Qt), [Frameworks-Delphi](Frameworks-Delphi) and [Frameworks-DotNet](Frameworks-DotNet) cover the other toolchains.
