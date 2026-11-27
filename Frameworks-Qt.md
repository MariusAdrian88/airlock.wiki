airlock reads the Qt metaobject tables of Qt 5 and Qt 6 programs (32-bit and 64-bit, MSVC and MinGW builds). It lists classes, signals, slots, properties and enums, maps each method to its function, and resolves `connect` calls. The tool is `qt_metaobjects` in the `cpp` set, which is on by default.

## What airlock detects

| Item | Where it comes from |
|---|---|
| Qt classes that use `Q_OBJECT` | The `QMetaObject` structure of each class (`staticMetaObject`) |
| Parent class | The `superdata` field. For a parent in another DLL the field is empty in the file, so airlock reads the start-up code that stores it. |
| Signals, slots, invokable methods, constructors | The method records in the metaobject data, with parameter types and names |
| Properties | The property records, with flags (read, write, constant) and the notify signal |
| Enums and flags | The enum records |
| `Q_CLASSINFO` | The class info records |
| Function behind each method | The `static_metacall` dispatcher of the class |
| String connections | `QObject::connect` calls with `SIGNAL("2name(args)")` and `SLOT("1name(args)")` strings |
| Pointer-to-member connections | Call sites of `QObject::connectImpl` with the slot object |

A binary counts as a Qt binary when its toolchain is `qt` (it imports `Qt5Core.dll` or `Qt6Core.dll`) or when its file name matches `Qt<n>*.dll`.

## How it works

airlock parses the tables on the server side from the PE bytes. A worker step then finds the functions. See [Architecture](Architecture) for the two processes.

1. **Scan.** airlock looks for every pointer-sized word in the data sections that starts a plausible `QMetaObject` and whose class name decodes. It reads the Qt 5 layout (six pointers) and the Qt 6 layout (seven pointers, with the `metaTypes` field). It reads the Qt 5 string data (`QByteArrayData` entries) and the Qt 6 string data (offset and size pairs). It tries both and keeps the one that decodes.
2. **Method to function.** The worker decompiles the `static_metacall` function of each class. The `InvokeMetaMethod` switch has one case per method. The first call to a program function in each case is the method. For a small class without a switch it reads the `if (id == K)` blocks. A case where the compiler inlined the body maps nothing.
3. **Parent class.** For a class whose parent is in another DLL, the worker finds the store to the `superdata` field and reads the imported `staticMetaObject` name.
4. **String connections.** Each `connect` call takes the two nearest signal and slot strings of its function. Where airlock cannot identify the call edges, it pairs adjacent strings. A guessed pair has a `~` before `signal`.
5. **Pointer-to-member connections.** Ghidra files a C++ import under the namespace of the external library. A call through the import slot is then a read edge to the slot. airlock finds the call sites from these edges. It follows the member pointer, the slot object (`QSlotObject`) and the sender signal. It handles member functions, signals as slots, lambdas and functors (the address is the implementation function of the slot object). A virtual member pointer resolves through the vtable of the receiver class when the class is known and unique. Both the MSVC and the Itanium (MinGW) member pointer forms are handled.

The step is verified on Qt 6 and Qt 5 with MSVC x64, and on Qt 5 with MinGW (32-bit and 64-bit).

## What it adds to the index and to other tools

Nothing is renamed in Ghidra. The data is stored in derived tables (`qt_class`, `qt_method`, `qt_prop`, `qt_enum`, `qt_connect`). Other tools use it:

- Tools that take a target accept the form `Class::method` for a Qt method. See [Output-Conventions](Output-Conventions).
- `function` shows hints for Qt functions. The dispatcher and the vtable slots 0 to 2 of every Qt class (`metaObject`, `qt_metacast`, `qt_metacall`) are marked as boilerplate. The call graph marks them as runtime family `Qt`.
- The slot of a connect becomes a seed of a feature. A slot that is connected to `QAction::triggered`, `QMenu::triggered` and similar signals seeds `ui-menu`. A slot connected to `QAbstractButton::clicked` and similar signals, or to `QDialog::accepted`, seeds `ui-dialog`. See [Tools-Map-and-Admin](Tools-Map-and-Admin).

## Tool

### qt_metaobjects

List Qt classes with signals, slots, properties and the functions behind them. With a class name it shows that class and its connections.

Set `cpp`. Not clean safe. No write.

| Name | Type | Default | Meaning |
|---|---|---|---|
| `class_` | string | empty | A class name, or the address of the metaobject, its dispatcher or its data. The match is exact first, then by part of the name. The form `binary!Class` selects a binary. |
| `limit` | integer | 50 | Maximum number of class lines in the list. The value must be at least 1. |
| `connections` | boolean | false | With no class: list all string connects and `connectImpl` call sites. With a class: connections are always shown. |
| `binary` | string | empty | The binary to use. Only binaries that have Qt tables are used. |
| `cursor` | string | empty | Continue a capped result. |
| `budget` | integer | 0 | Token budget. 0 means the configured default. |

The parameter is named `class_` in the code, because `class` is a reserved word in Python.

#### Example: list the classes

```text
qt_metaobjects limit=3
```

```text
MainWindow : QMainWindow meta 0x00453a20 signals 1 slots 4 methods 7 (mapped 6) props 0
SettingsDialog : QDialog meta 0x00453b60 signals 0 slots 2 methods 3 (mapped 3) props 1 enums 1
TableModel : QAbstractTableModel meta 0x00453c80 signals 0 slots 0 methods 1 (mapped 1) props 0
```

`mapped` is the number of methods for which airlock found a function. In the first line, 6 of 7 methods have a function. The seventh method has no function, for example because the compiler inlined its body into the dispatcher.

The result is cut at `limit` lines and ends with a cursor line. A call with only `cursor=` continues the result:

```text
qt_metaobjects limit=1
```

```text
MainWindow : QMainWindow meta 0x00453a20 signals 1 slots 4 methods 7 (mapped 6) props 0
… 2 more lines. cursor=<id>
```

```text
qt_metaobjects cursor="<id>"
```

With several Qt binaries in the project, each line starts with `binary!`. The parameter `binary` limits the list to one binary:

```text
qt_metaobjects binary="app.exe" limit=1
```

#### Example: show one class

```text
qt_metaobjects class_="MainWindow"
```

```text
MainWindow : QMainWindow meta 0x00453a20 Qt5 rev 8 dispatcher 0x00401500
signals:
  [0] public void fileOpened(QString)
slots:
  [1] private void onOpen() -> 0x00401620 MainWindow::onOpen
  [2] private void onSave() -> 0x00401700
properties:
  zoom: int rw notify zoomChanged
connections:
  signal QAbstractButton::clicked -> slot 0x00401620 MainWindow::onOpen at 0x00402055 in 0x00402000 MainWindow::MainWindow
```

A method line has this form: `[index] access return-type name(parameters)`. A function name appears when the function has a name that is not an automatic Ghidra name. A parameter list ends with `(default args)` when the method has default arguments. In the property line, `r` means read, `w` means write and `c` means constant.

The method sections are `signals:`, `slots:`, `invokable:` (methods that use `Q_INVOKABLE`), and `constructors:`. The sections `properties:` and `enums:` follow. A `Q_CLASSINFO` entry shows as `info Key=value`. A flag enum shows with the prefix `flags`. A section that is empty does not print.

#### Example: a Qt 6 class with all sections

```text
qt_metaobjects class_="TableModel"
```

```text
TableModel : QAbstractTableModel meta 0x00453c80 Qt6 rev 12 dispatcher 0x00401900
  info Author=nobody
constructors:
  [0] public TableModel(QObject *parent) (default args)
signals:
  [1] public void rowsChanged(int)
slots:
  [2] public void refresh() -> 0x00401a20 TableModel::refresh
invokable:
  [3] public bool exportTo(QString path) -> 0x00401b10
properties:
  count: int rw notify rowsChanged
enums:
  Mode: Fast=0,Slow=1
  flags Options: Sort=1,Filter=2
```

The header shows `Qt5 rev 8` for a Qt 5 class and `Qt6 rev 12` for a Qt 6 class. The tool reads both layouts from the same call.

#### Example: select a class in other ways

```text
qt_metaobjects class_="0x00453a20"
qt_metaobjects class_="app.exe!MainWindow"
qt_metaobjects class_="Settings"
```

The first call gives the address of the metaobject, of its dispatcher or of its data. The second call selects the binary. The third call matches a part of the name and works when one class matches. When a name matches exactly in more than 3 metaobjects (the same class name in several binaries), the tool shows the first 3. A last line lists the others:

```text
… 2 more classes match: lib.dll!Item, plugin.dll!Item
```

#### Example: all connections

```text
qt_metaobjects connections=true
```

```text
signal clicked() [QPushButton] -> slot onOpen() [MainWindow 0x00401620] in 0x00402000 MainWindow::MainWindow
signal QAction::triggered -> fn 0x00401700 at 0x00402090 in 0x00402000 MainWindow::MainWindow
3 pointer connect call sites not resolved
```

The first line is a string connect. In the code of the program the call is `connect(button, SIGNAL(clicked()), this, SLOT(onOpen()))`. The class names in brackets are the classes that have a signal or slot with this signature. A `~` before `signal` means a guess. The second line is a pointer-to-member connect. The slot kind is `slot`, `signal`, `fn` (a plain member function), `functor` (a lambda or functor) or the name of an imported function. The last line counts call sites that airlock could not resolve. A line `N pointer connect call sites in functions nobody calls (skipped)` counts sites in code that no function calls.

#### Example: guessed pairs and pointer connects

When airlock cannot identify the call edges, it pairs the strings of a function by order. A `~` marks the pair as a guess. A pointer connect to a lambda shows the kind `functor`, and a pointer connect to a plain member function shows `fn`:

```text
qt_metaobjects connections=true
```

```text
~signal progress(int,int) [MainWindow] -> slot onOpenClicked() [MainWindow 0x00401620] in 0x00402000 MainWindow::MainWindow
signal MainWindow::progress(int,int) -> slot 0x00401800 MainWindow::onProgress at 0x00402040 in 0x00402000 MainWindow::MainWindow
signal QAction::triggered -> functor 0x00401a00 at 0x00402090 in 0x00402000 MainWindow::MainWindow
signal QAbstractButton::clicked -> fn 0x00401700 at 0x004020b0 in 0x00402000 MainWindow::MainWindow
2 pointer connect call sites not resolved
1 pointer connect call sites in functions nobody calls (skipped)
```

With `class_` set, only the connections that name a signal or a slot of that class appear.

#### Hints in other tools

The tool `function` shows these hints for a Qt function (the first for a mapped method, the others for the moc code):

```text
MainWindow::onOpen() (Qt slot)
MainWindow::qt_static_metacall (moc dispatcher)
MainWindow::qt_metacall (moc generated)
```

Errors and replies, each with the call that causes it:

| Call | Reply |
|---|---|
| any call in a project without a Qt binary | `error not_qt: the project has no Qt binary.` |
| any call on a Qt binary that is linked statically | `no Qt metaobjects: no QMetaObject found in the binary (a static Qt build is not detected).` |
| `qt_metaobjects connections=true` when no connect is found | `no connections found: no SIGNAL()/SLOT() string pairs and no connectImpl call sites.` |
| `qt_metaobjects class_="Nope"` | `error not_found: no Qt class 'Nope'.` |
| `qt_metaobjects class_="Dlg"` (a part that matches 2 classes, none exactly) | `error ambiguous: 'Dlg' matches 2 classes: AboutDlg, SettingsDlg.` |
| `qt_metaobjects limit=0` | `error bad_args: limit must be at least 1.` |

If one class name matches exactly, airlock uses it and gives no ambiguity error. See [Troubleshooting](Troubleshooting).

## Worked scenario: find the slot of a button

Goal: find the function that runs when the user clicks the Open button of the main window.

1. List the Qt classes and find the window class:

   ```text
   qt_metaobjects limit=10
   ```

   The list shows `MainWindow : QMainWindow ...`.

2. Show the class with its connections:

   ```text
   qt_metaobjects class_="MainWindow"
   ```

   The `slots:` block shows `onOpen()` with its address. The `connections:` block shows which signal drives it, here `QAbstractButton::clicked -> slot 0x00401620 MainWindow::onOpen`.

3. Read the slot. The form `Class::method` is a target:

   ```text
   function target="MainWindow::onOpen"
   ```

4. Check who connects to a slot with `xrefs`, or follow the calls with `callgraph`. See [Tools-Core-and-Types](Tools-Core-and-Types).

5. If the button text is in the program, find it with `strings` and follow its references to the function that builds the window.

## Limits

- A statically linked Qt build is not detected. The tool answers that no QMetaObject was found.
- A class without `Q_OBJECT` has no metaobject and no row.
- A method whose body the compiler inlined into the dispatcher has no function (`mapped` counts fewer than `methods`).
- A pointer-to-member connect can stay unresolved when the signal or the slot cannot be traced from the call site. The summary line counts these sites.
- A lambda connect resolves to the implementation function of the slot object. This function holds or calls the lambda body.
- The tool is for dirty sessions. A clean session has no access to it. See [Clean-Room-Workflow](Clean-Room-Workflow).

## Related pages

- [Frameworks-CPP-MFC](Frameworks-CPP-MFC) covers `rtti_classes` and `vtable` for C++ classes.
- [Tools-Overview](Tools-Overview) lists all tools.
