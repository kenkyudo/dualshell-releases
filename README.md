# dualshell

A remote shell and a local shell in one terminal, with file transfers between
them.

- **Switch with one key.** F12, or a key of your choice, toggles between the two
  shells, even inside tmux or vim.
- **Transfer from where you are.** `:cp` copies between the current directories of
  the two shells, with Tab completion on both sides.
- **Keep your SSH setup.** dualshell runs the system's OpenSSH client, so your
  keys, agent, `ssh_config`, host key checks and two-factor logins work as usual.
- **Survive a lost connection.** It reconnects, and interrupted transfers
  continue.

## Install

You need OpenSSH (`ssh`), which Windows 10 and later and most Linux distributions
include.

Windows, in PowerShell:

```powershell
irm https://github.com/kenkyudo/dualshell-releases/releases/latest/download/install.ps1 | iex
```

Debian, Ubuntu and other Linux distributions:

```bash
curl -fsSL https://github.com/kenkyudo/dualshell-releases/releases/latest/download/install.sh | sh
```

Neither needs an administrator. dualshell is a single file, in
`%LOCALAPPDATA%\Programs\dualshell` or `~/.local/bin`. To remove it and what it has saved,
use `dualshell --uninstall`.

There are no downloads for macOS and other systems yet.

### Updates

dualshell looks for a new version once a day while you use it, and starts it the next time.
It only accepts versions with our signature. For this, it contacts GitHub, and nothing
about you or your servers is sent. To turn it off for all hosts, add this to
`~/.ssh/config`:

```text
IgnoreUnknown AutoUpdate

Host *
    AutoUpdate no
```

`ssh` only reads the first `IgnoreUnknown` line, so if you already have one, add
`AutoUpdate` to it, after a comma. You can then update with `dualshell --update`.

## Use

```text
dualshell prod                      # a Host from ~/.ssh/config
dualshell -p 2222 me@192.0.2.10     # or an address; see dualshell --help
```

| Type | To |
|---|---|
| `:switch` or F12 | Toggle between the remote and the local shell |
| `:cp <path>... [:<destination>]` | Copy files and directories to the other machine |
| `:cp :<path>... [<destination>]` | Copy them from the other machine |
| `:transfers` | List this session's transfers, including finished ones |
| `:transfers stop <number>` | Stop a transfer |
| `:transfers resume <number>` | Continue a stopped or failed transfer in the background |
| `:transfers clear` | Remove ended transfers from the list |
| `:help` | Show these commands |
| `exit` | Quit |

Both shells share one history on the screen, with a line where you have switched. These
commands work in either shell. You can edit them like any other, complete them
with Tab, and get them back with the Up key. If there are several ways to complete a
name, press Tab again to list them: remote names in magenta, and local ones in cyan.

On Windows, the local shell is the PowerShell that you started dualshell from, or
Windows PowerShell if there is none. Elsewhere, it is `$SHELL`.

### Copying files

`:cp` works like `cp`. A colon in front of a path means the other machine: the local one
when you are in the remote shell, and the server when you are in the local one.

```text
:cp a.log b.log          # both, to the current directory of the other machine
:cp *.log :logs/         # to a directory there
:cp a.log :old.log       # under another name
:cp :a.log :src .        # from the other machine to here
```

- Without a destination, all paths are sources, and go to the current directory. So
  `:cp a.log b.log` copies both files.
- With a slash at the end, the destination has to be an existing directory. So it does
  with `-t`, which gives it first: `:cp -t :logs a.log b.log`.
- A file that is newer than the one to be copied is not replaced before you have been
  asked. `-f` replaces it without asking. Background transfers leave it as it is.
- Directories are copied with everything in them. `-r` is accepted but not needed.
- For a file whose name starts with a colon, write `./:name`.
- Ctrl+C stops a transfer. Repeat the same command to resume it. If the source
  has changed in the meantime, the transfer starts over.
- Files that are already up to date (same size and modification time) are
  skipped.
- `-b` runs a transfer in the background. You can also press `b` while one is
  running. When it ends, the terminal shows a notice in its title. Quitting
  stops background transfers.
- `-C` compresses the transfer, which helps for text on a slow network. It uses
  a second connection, so OpenSSH may ask you to log in again.
- If you edited or recalled a transfer in the remote shell, dualshell shows its
  full paths and asks before starting it. [SECURITY.md](SECURITY.md) explains why.

### Logging in with a password

On Linux and macOS, you enter it once. On Windows, OpenSSH cannot share a login between
the remote shell and file transfers, so it asks twice at the start: first for file
transfers, then for the shell. You can skip either one with Ctrl+C:

- Without the first, `:cp` asks when you first use it, and Tab does not know remote names
  until then.
- Without the second, you get the prompt for
  [servers that only allow SFTP](#servers-that-only-allow-sftp).

With a key, in `ssh-agent` or without a passphrase, there is nothing to enter.

### When the connection is lost

dualshell notices within about a minute, unless you have set your own
`ServerAliveInterval`, and keeps trying to log in again, at first every few seconds
and later once a minute. The local shell stays usable. If logging in needs a
password, dualshell stops trying, so that the server does not block you. Press Enter
in the remote shell to let OpenSSH ask for it. You then get a new remote shell. Programs that were running in
the old one are gone, unless you ran them in tmux or the like.

### Servers that only allow SFTP

If the server refuses a shell but allows file transfers, dualshell shows a prompt of
its own instead of the remote shell, such as `sftp:~/logs>`. It has `:cp` and the other
commands from above, and these, which work like those of a
shell:

| Type | To |
|---|---|
| `cd [directory]`, `pwd` | Change or show the remote directory; `cd -` goes back |
| `ls [-alhtSrR1] [path]...` | List files, sorted by time with `-t` or size with `-S` |
| `cat <file>...` | Print text files of up to 256 KB |
| `less <file>` | View a text file of any size, and search in it with `/` |
| `tail [-n <lines>] [-f] <file>` | Print the end of a file; `-f` keeps following it |
| `mkdir [-p]`, `rmdir` | Create directories, or delete empty ones |
| `mv <path>... <to>` | Move or rename, never replacing anything |
| `rm [-r] <path>...` | Delete, after showing what and asking |
| `chmod`, `chown`, `ln [-s]` | As usual, but `chown` only knows numbers, not names |
| `df [path]` | Show the free space, if the server tells |

- Tab completes commands and remote paths. Paths can be patterns.
- Up and Ctrl+R find earlier commands, also from other sessions. They are kept in
  `dualshell/sftp_history` below `%LOCALAPPDATA%` or `~/.local/state`. Start a line
  with a space to leave it out.
- Ctrl+C stops anything that takes too long.
- There are no pipes, variables or other programs, as there is no shell.

dualshell finds out by itself. To skip asking for a shell, use `--sftp-only`.

## Set up

### Prompt tags

Tags label the prompts so that you can tell the shells apart. Set them in
`~/.ssh/config`:

```text
IgnoreUnknown LocalTag,RemoteTag,SwitchKey,ProbeShell,RemoteHistory,AutoUpdate

Host prod
    HostName 192.0.2.10
    User me
    LocalTag HOST
    RemoteTag PROD
```

`IgnoreUnknown` must come first; it keeps plain `ssh` from rejecting dualshell's own
settings. `--local-tag` and `--remote-tag` override the file.

### Another key than F12

Add `SwitchKey` to `~/.ssh/config`, with the `IgnoreUnknown` line from above, or use
`--switch-key`:

```text
Host *
    SwitchKey Ctrl+]
```

It can be F1 to F12, also with Ctrl, Alt or Shift, or a letter or symbol with Ctrl or
Alt. Keys that terminals cannot tell from others, such as Ctrl+M (Enter), are
rejected.

### Completing host names and options

PowerShell, in `$PROFILE`:

```powershell
$env:COMPLETE = "powershell"; dualshell | Out-String | Invoke-Expression; Remove-Item Env:\COMPLETE
```

Bash, in `~/.bashrc` (for zsh, use `COMPLETE=zsh` in `~/.zshrc`):

```bash
source <(COMPLETE=bash dualshell)
```

### The remote shell's current directory

Relative remote paths start at the remote shell's current directory. dualshell learns it
in one of these ways, neither of which needs any setup:

1. The shell reports its directory with every prompt (OSC 7, 9;9 or 3008). Bash does on
   recent systems with systemd, such as Arch Linux.
2. On Linux servers that accept `LC_*` variables, as Debian and Ubuntu do by default,
   dualshell finds the shell's process.

Otherwise, relative remote paths start at your home directory. When Tab lists names for
`:cp`, the line above them says which directory they are in.

For other servers, turn on `ProbeShell`, with `--probe-shell` or in `~/.ssh/config`, with
the `IgnoreUnknown` line from above:

```text
Host prod
    ProbeShell yes
```

If nothing else has worked, dualshell then types a command into the remote shell and
removes it from the screen. It does so after the login, unless you are already typing,
and otherwise when you use `:switch`, or `:cp` or Tab with a relative remote path. On
Linux, once is usually enough. It is off by default because:

- The server may log the command like any other.
- dualshell cannot tell a shell from other programs with a prompt. If the login starts a
  menu, or you type `:cp` in Python, say, the command ends up there.

Inside tmux or a shell started from another one, such as with `sudo -s`, dualshell may
only see `cd` if the inner shell reports its directory.

### History

In Bash, zsh and the local PowerShell, dualshell's commands are part of the shell's
own history. In other shells, Up only finds those entered since the last other
command.

dualshell adds them by running a command of its own, which it hides. In zsh, the first
hidden command stays in the history of each session, unless you have set
`HIST_IGNORE_SPACE`.

The server may log that command. To do without it in the remote shell, use
`--no-remote-history`, or `RemoteHistory no` in `~/.ssh/config`, with the `IgnoreUnknown`
line from above. Up then works there as in other shells.

## More

Please report problems in the
[issues of dualshell-releases](https://github.com/kenkyudo/dualshell-releases/issues), but
vulnerabilities as described in [SECURITY.md](SECURITY.md). dualshell is available under
the [MIT License](LICENSE), which `dualshell --license` also shows. If you pass dualshell
on, the license and its copyright notice have to go with it.
