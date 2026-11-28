This page shows how to register `airlock serve` with an MCP client. It covers Claude Code and OpenCode, the `--profile` option, the deny rules, the guard hook and the Codex profile that airlock writes for the clean folder, and how to check the connection.

airlock is an MCP server that talks over stdio. The client starts the command `airlock serve` and sends MCP messages to it. One registration is enough for all projects.

## The command to register

The command depends on the install way. See [Installation](Installation).

| Install way | MCP command |
|---|---|
| A. From a clone | `C:\path\to\airlock\.venv\Scripts\airlock.exe serve` |
| B. uvx | `uvx --python 3.13 --from git+https://github.com/MariusAdrian88/airlock --find-links <ghidra>/Ghidra/Features/PyGhidra/pypkg/dist --with pyghidra==3.1.0 airlock serve` |
| C. uv tool install | `airlock serve` |
| D. Wheel in a venv | `C:\Tools\airlock-venv\Scripts\airlock.exe serve` |

Add `--profile dirty` or `--profile clean` to the command. See [Profiles](#profiles-dirty-and-clean).

Example. The full command for each install way, with the profile `dirty`:

```powershell
C:\path\to\airlock\.venv\Scripts\airlock.exe serve --profile dirty                    # A. clone
uvx --python 3.13 --from git+https://github.com/MariusAdrian88/airlock --find-links C:/Tools/ghidra_12.1.4_PUBLIC/Ghidra/Features/PyGhidra/pypkg/dist --with pyghidra==3.1.0 airlock serve --profile dirty   # B. uvx
airlock serve --profile dirty                                                         # C. uv tool
C:\Tools\airlock-venv\Scripts\airlock.exe serve --profile dirty                       # D. wheel in a venv
```

If your config file is not in the default place, add the global option `--config` before `serve`:

```powershell
airlock --config D:\settings\airlock.jsonc serve --profile dirty
```

## Claude Code

From a clone (method A):

```powershell
claude mcp add airlock -- C:\path\to\airlock\.venv\Scripts\airlock.exe serve --profile dirty
```

After `uv tool install` (method C):

```powershell
claude mcp add airlock -- airlock serve --profile dirty
```

Start a new Claude Code session. The tools of airlock are now available. Check the registration:

```powershell
claude mcp list
```

In a session, call `project_info`. It shows the session role, the project, the version and the enabled tools. Call `project_info(check_ghidra=true)` to start Ghidra and verify it.

```
project_info()
```

```
airlock 0.1.0 | profile dirty (role dirty) | writes on
config  C:\Users\<user>\AppData\Roaming\airlock\config.jsonc
data    C:\Users\<user>\AppData\Local\airlock
projects C:\Users\<user>\airlock-projects
session role unbound | project -
ghidra  C:/Tools/ghidra_12.1.4_PUBLIC (Ghidra 12.1.4)
jdk     auto
logs    worker <data>\logs\worker.log; server <data>\logs\server.log
tools <the tools that this session can call>
worker  not started
```

```
project_info(check_ghidra=true)
```

The last line of the answer then reads:

```
worker  ok: Ghidra 12.1.4, Java 21.0.5, PyGhidra 3.1.0, started in <n>s
```

If Ghidra does not start, the line is `worker  error <code>: <message> (log: <path>\worker.log)`.

To remove the registration:

```powershell
claude mcp remove airlock
```

## OpenCode

Add the server to `opencode.json`. This example uses uvx (method B):

```jsonc
"mcp": {
  "airlock": {
    "type": "local",
    "command": ["uvx", "--python", "3.13",
                "--from", "git+https://github.com/MariusAdrian88/airlock",
                "--find-links", "C:/Tools/ghidra_12.1.4_PUBLIC/Ghidra/Features/PyGhidra/pypkg/dist",
                "--with", "pyghidra==3.1.0",
                "airlock", "serve", "--profile", "dirty"],
    "enabled": true
  }
}
```

After `uv tool install` (method C), the OpenCode command is only:

```jsonc
"command": ["airlock", "serve", "--profile", "dirty"]
```

From a clone (method A), use the full path of `airlock.exe` as the first item of the list, for example `["C:/path/to/airlock/.venv/Scripts/airlock.exe", "serve", "--profile", "dirty"]`.

For a clean session, add a second entry with another name and the profile `clean`:

```jsonc
"mcp": {
  "airlock":       { "type": "local", "command": ["airlock", "serve", "--profile", "dirty"], "enabled": true },
  "airlock-clean": { "type": "local", "command": ["airlock", "serve", "--profile", "clean"], "enabled": true }
}
```

## Other clients

Any MCP client that can start a local stdio server can use airlock. Register the command from the table above. airlock does not use MCP roots. It uses MCP elicitation for one purpose only: the approval of specifications when `require_spec_review` is on (`spec_write` with `status=final`, and `spec_export`). It works in both protocol eras (see [Clean Room Workflow](Clean-Room-Workflow#two-protocol-eras)). The agent asks all other questions in the chat, for example a project name or an analysis option. A client without elicitation can use `airlock spec-approve` (see [CLI Reference](CLI-Reference#airlock-spec-approve)).

Example. A client that reads a JSON file with a list of servers (the key names depend on the client; check its manual):

```json
{
  "mcpServers": {
    "airlock": {
      "command": "C:\\path\\to\\airlock\\.venv\\Scripts\\airlock.exe",
      "args": ["serve", "--profile", "dirty"]
    }
  }
}
```

The tool list does not depend on the client. Tool descriptions are one sentence and no tool has an output schema, so the tool list stays small.

## Profiles: dirty and clean

`--profile` picks the role of the server. The values are `dirty` and `clean`.

| Registration | Tool list | Roles allowed in `project_open` |
|---|---|---|
| `airlock serve --profile dirty` (the default role) | All tools that the config enables. | `dirty` only. `project_open(role="clean")` gives `error wrong_role: this server was started with --profile dirty.` |
| `airlock serve --profile clean` | Only the clean-safe tools: `spec_read`, `spec_list`, `spec_export`, `projects`, `project_open`, `project_info`. | `clean` only. |
| `airlock serve` (no `--profile`) | The same tool list as `dirty`. | The agent or user picks `dirty` or `clean` with `project_open`. |

Example. The clean tool list in `project_info` of a clean server:

```
airlock 0.1.0 | role clean | project -
tools spec_read spec_list spec_export projects project_open project_info
```

Example. A server with no `--profile`: the agent picks the role.

```
project_open(name="target", role="clean")
```

A server with `--profile dirty` answers with `error wrong_role: this server was started with --profile dirty.` An unknown role gives `error bad_role: role 'admin' is not dirty or clean.`

A clean profile never has a write tool. The loader enforces this. The config keys `disabled_tools` and `disabled_sets` can only remove more tools. See [Configuration](Configuration#profiles-and-roles).

For clean-room work, register two servers and use them in two separate sessions:

```powershell
claude mcp add airlock -- C:\path\to\airlock\.venv\Scripts\airlock.exe serve --profile dirty
claude mcp add airlock-clean -- C:\path\to\airlock\.venv\Scripts\airlock.exe serve --profile clean
```

The clean side only ever sees specifications. See [Clean-Room Workflow](Clean-Room-Workflow).

## The session role

Each session starts unbound. The agent must call `projects`, then `project_open(name, role)`. Both arguments can stay empty when the client runs in a project folder: the tool then takes them from that folder. The role is `dirty` or `clean` and cannot change in a session. A second `project_open` gives `error role_locked`:

```
project_open(name="target", role="dirty")
project_open(name="other", role="dirty")
```

```
error role_locked: this session is already dirty for target; other work needs a new session.
```

For this and the other session errors, see [Sessions and Projects](Sessions-and-Projects) and [Troubleshooting](Troubleshooting#session-and-role).

## Deny rules for the clean folder

`project_create` writes deny rules into the `clean\` folder of each project. They keep the file tools of a clean agent away from the sibling `dirty\` folder. Start the clean client in the `clean\` folder of the project.

| Client | File in `clean\` | What it denies |
|---|---|---|
| Claude Code | `.claude\settings.json` | `Read` and `Edit` of the `dirty\` folder, the project manifest, the data folder (logs), the original program folder and `config.jsonc`. It also has a `PreToolUse` hook that runs `airlock guard` (see [below](#the-claude-code-hook-airlock-guard)). |
| OpenCode | `opencode.json` | `permission.external_directory` set to `{"*": "deny"}`: paths outside the launch folder. |
| Codex | `.codex\config.toml` | A permission profile `airlock-clean` that denies the same paths as Claude Code: the `dirty\` folder, the project manifest, the data folder (logs), the original program folder and `config.jsonc`. The sandbox of Codex enforces the profile, so it also covers shell commands. See [below](#the-codex-profile). |

The `dirty\` folder gets `.claude\settings.json` with an `Edit` deny rule for the `clean\` folder. The dirty agent then cannot write text into `clean\` past the specification filter.

Example. `clean\.claude\settings.json` as `project_create` writes it (paths are placeholders; the `hooks` part is explained in the next section):

```json
{
  "permissions": {
    "deny": [
      "Read(//C:/Users/<user>/airlock-projects/target/dirty/**)",
      "Edit(//C:/Users/<user>/airlock-projects/target/dirty/**)",
      "Read(//C:/Users/<user>/airlock-projects/target/airlock-project.jsonc)",
      "Edit(//C:/Users/<user>/airlock-projects/target/airlock-project.jsonc)",
      "Read(//C:/Users/<user>/AppData/Roaming/airlock/config.jsonc)",
      "Edit(//C:/Users/<user>/AppData/Roaming/airlock/config.jsonc)",
      "Read(//C:/Users/<user>/AppData/Local/airlock/**)",
      "Edit(//C:/Users/<user>/AppData/Local/airlock/**)",
      "Read(//D:/work/target/**)",
      "Edit(//D:/work/target/**)"
    ]
  },
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash|PowerShell|Read|Grep|Glob|Edit|Write|NotebookEdit",
        "hooks": [
          {
            "type": "command",
            "command": "C:\\Users\\<user>\\airlock\\.venv\\Scripts\\python.exe",
            "args": [
              "-m", "airlock", "guard",
              "--deny-dir", "C:\\Users\\<user>\\airlock-projects\\target\\dirty",
              "--deny-dir", "C:\\Users\\<user>\\AppData\\Local\\airlock",
              "--deny-dir", "D:\\work\\target",
              "--deny-file", "C:\\Users\\<user>\\airlock-projects\\target\\airlock-project.jsonc",
              "--deny-file", "C:\\Users\\<user>\\AppData\\Roaming\\airlock\\config.jsonc"
            ],
            "timeout": 10
          }
        ]
      }
    ]
  }
}
```

Example. `clean\opencode.json`:

```json
{ "permission": { "external_directory": { "*": "deny" } } }
```

Example. `dirty\.claude\settings.json`:

```json
{ "permissions": { "deny": ["Edit(//C:/Users/<user>/airlock-projects/target/clean/**)"] } }
```

- Existing files are merged. Your own entries win. Your own hooks stay (see the merge rule below).
- After the merge, airlock reads each JSON file back. If a rule is missing, `project_create` reports `deny rules not applied: <file>` in place of the file name:

  ```
  deny rules not applied: C:\Users\<user>\airlock-projects\target\clean\.claude\settings.json
  ```

  In the normal case the output of `project_create` has the line `deny rules for the clean folder written in C:\Users\<user>\airlock-projects\target\clean`.
- The deny rules cover the file tools of the client. A shell command such as `type` on the path can still work in Claude Code. The hook and the Codex profile narrow this, as the next sections show. None of these is a guarantee. The separation of two sessions is what matters.

### The Claude Code hook: airlock guard

Claude Code runs the hook before each tool call that matches `matcher`. The hook starts `airlock guard` with the same denied paths as the deny rules. The command is the Python of the install that made the project, started with `args` (no shell quoting). The command reads the hook event from stdin. It blocks the call with exit code 2 and one line on stderr, which Claude Code shows to the agent. Each call costs about 0.13 s. For the flags and more examples, see [CLI Reference](CLI-Reference#airlock-guard).

What the hook blocks:

| Tool | Blocked when |
|---|---|
| `Bash`, `PowerShell` | The command text names a denied path. |
| `Read`, `Edit`, `Write`, `NotebookEdit` | The path lies in a denied folder, or is a denied file. |
| `Grep`, `Glob` | The path lies in a denied folder, is a denied file, or is a parent of one. |

The command text is checked in all these forms of one path:

| Form | Example |
|---|---|
| Windows path, any slash, any case | `type C:\Users\<user>\airlock-projects\target\DIRTY\a.c` |
| Relative path or `..`, resolved against the `cwd` of the hook | `cat ../dirty/a.c` |
| Git Bash and WSL forms | `cat /c/Users/<user>/airlock-projects/target/dirty/a.c` or `/mnt/c/...` |
| Long-path and UNC forms | `type \\?\C:\Users\<user>\...\dirty\a.c` or `\\localhost\c$\Users\<user>\...` |
| 8.3 short names, when the path exists | `type C:\Users\<user>\AIRLOC~1\target\dirty\a.c` |
| A wildcard that can match a denied path | `type ..\*\a.c` |
| The `-Path:` form of PowerShell | `Get-Content -Path:..\dirty\a.c` |

Example. The agent runs a command that names the dirty folder. The tool call does not run, and the agent sees this line:

```
airlock guard: blocked, Bash reaches denied path c:/users/<user>/airlock-projects/target/dirty. A clean session reads only the published specs.
```

Example. A read of a spec file in `clean\` passes. The hook prints nothing and exits with code 0.

Rules of the hook:

- **Fails closed.** Input that is not JSON, an event with no `tool_input`, or an internal error blocks the call (exit code 2). The hook never exits with code 1, because Claude Code does not block on that code.
- **Merge.** The hook entry is merged into your own `hooks.PreToolUse` list. Your hooks stay. The entry that airlock owns (the one with `-m airlock guard` in `args`) is replaced in place, so a reinstall that changes the Python path leaves one entry, not two. A dirty `project_open` writes the entry again when the file on disk differs from the expected one.
- **Limits.** The hook reads the command text. It narrows what a Bash command can reach. It does not close Bash. A path that the command builds at run time passes, for example `p='di'+'rty'; cat ../$p/a.c`, an environment variable, or a script that the agent wrote earlier. A separate OS user, or a clean session in a folder tree that does not contain `dirty\`, is a real boundary.

Example. Your file `clean\.claude\settings.json` has a hook of your own before `project_create`:

```json
{ "hooks": { "PreToolUse": [ { "matcher": "Bash", "hooks": [ { "type": "command", "command": "my-check.cmd" } ] } ] } }
```

After `project_create`, the list has your entry first and the airlock entry second. After a reinstall and a second `project_create`, the list still has two entries: yours, and the airlock entry with the new Python path.

### The Codex profile

The file follows the Codex config reference: `default_permissions` names the profile, and `[permissions.airlock-clean.filesystem]` gives `read`, `write` or `deny` for each path. The key `":root" = "read"` is required. Without it the elevated Windows sandbox does not start. The key `":workspace_roots"` gives write access to the workspace folder. The denied paths are plain absolute directory or file keys, with forward slashes.

Example. `clean\.codex\config.toml`:

```toml
# airlock: keep the clean session out of dirty data. Rewritten by airlock until you remove this line.
default_permissions = "airlock-clean"

[permissions.airlock-clean.filesystem]
":root" = "read"
":workspace_roots" = { "." = "write" }
"C:/Users/<user>/airlock-projects/target/dirty" = "deny"
"C:/Users/<user>/airlock-projects/target/airlock-project.jsonc" = "deny"
"C:/Users/<user>/AppData/Local/airlock" = "deny"
"D:/work/target" = "deny"
"C:/Users/<user>/AppData/Roaming/airlock/config.jsonc" = "deny"
```

- The sandbox enforces `deny` on every process that Codex starts. A shell read of a denied folder or file fails with `access denied`, and the workspace stays writable. airlock checked this with `codex sandbox` (Codex CLI 0.172.0 on Windows).
- **The first line.** airlock writes the file when it does not exist, or when it still starts with the first line above. A file that has that line is rewritten at each `project_create`. Remove the line (or write your own file) to keep your changes. A file without that line is never changed.
- **Codex must trust the folder.** Codex applies a project file `.codex\config.toml` only in a trusted folder. airlock adds the clean folder to your Codex config when it writes the deny rules: a table `[projects.'<lower-case path of the clean folder>']` with `trust_level = "trusted"`. The file is `config.toml` in the folder that `CODEX_HOME` names, or in `~\.codex`. airlock writes nothing when that folder does not exist. All other bytes of the file stay as they are, also a byte order mark and a hard link to the file. airlock reads the file as TOML and checks that its edit changes no other setting. If the file is not valid TOML, airlock does not write it: `airlock doctor` reports the error, and you repair the file. The same applies to a client settings file (`.claude\settings.json`) that is not valid JSON. `airlock doctor` warns (`[WARN ] codex trust`) when the entry is missing, and `airlock doctor --fix` writes it.
- **Not verified.** That Codex then loads the profile in every version of Codex. `codex sandbox` ignores the project file, so the check used the same table on the command line.

Example. Keep your own profile. You delete the first line of `clean\.codex\config.toml` and add a path. The next `project_create` leaves the file as it is.

## Check the connection

1. Run `airlock doctor --start` and check that every line shows `[OK   ]` (see [Installation](Installation#check-the-install-airlock-doctor) for the lines).
2. Start a new client session.
3. Ask the agent to call `project_info`. It must show the role (unbound), the version and the enabled tool names.

If the tools do not appear, see [Troubleshooting](Troubleshooting). The server logs to `%LOCALAPPDATA%\airlock\logs\server.log`. If the server starts with no `ghidra_dir` in a dirty profile, it writes `airlock: ghidra_dir is not set in config.jsonc; set it with airlock init --ghidra <path>` to stderr. If the config file is invalid, `airlock serve` prints `airlock: <message>` and stops with exit code 2.

Example. A config file with a syntax error stops `airlock serve`:

```
airlock: C:\Users\<user>\AppData\Roaming\airlock\config.jsonc: invalid JSONC at <line and column>. Fix the file, or run airlock init --force.
```

The exit code is 2. Run `airlock config validate` to see the problem.

After you change the config file, restart the client so that it starts a new `airlock serve` process.
