# Security

## Reporting a vulnerability

Please [report it privately](https://github.com/kenkyudo/dualshell-releases/security/advisories/new),
not in a public issue.

## What dualshell protects

OpenSSH does the logging in, checks host keys and encrypts the connection.
dualshell only opens network connections of its own to look for updates, unless you turn
that off, and does not write your keystrokes to disk. Its own commands go into the shell's history. On servers without a
shell, it keeps a history of commands itself, in a file that only you can read. On
Windows, switching to PowerShell passes what is on the screen through a temporary file of
yours, which is deleted at once.

A malicious server can show you anything, as with `ssh`. Beyond that, it must not
be able to read or change files on your machine, or run commands there:

- **Starting transfers.** After keys such as Up or Left, dualshell has to read the
  line from the screen, which the server controls. In the remote shell, it then
  shows the full paths of a transfer on an otherwise empty screen and asks first.
  On servers without a shell, the prompt is dualshell's own, so it need not ask.
- **File names.** Tab completion leaves out names with control characters.
  Downloads are saved under the name that you asked for, inside the target
  directory.
- **Messages.** Control characters in names and errors from the server are not
  passed on to your terminal, nor are those in files shown with `cat`, `less` and
  `tail` on servers without a shell.

Updates come from GitHub through `curl`. dualshell only installs a file that is signed with
our key as a newer version for the same system, so nobody else can replace it, not even
with an older version. The first installation relies on HTTPS alone.

## Known limits

- The local shell does not ask before a transfer. If you run `ssh` inside it, that
  server controls the screen there. Check an edited or recalled transfer before
  pressing Enter, or connect with dualshell instead.
- A downloaded directory or pattern can contain files with any name. Download from
  a server that you do not trust into an empty directory.
- The contents of downloaded files are up to the server.
