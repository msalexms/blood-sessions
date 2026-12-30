<p align="center"><img src=".github/header.svg" alt="blood-sessions: Saved SSH sessions, ssh_config reading and ssh arguments" width="100%"></p>

# blood-sessions

[![CI](https://github.com/msalexms/blood-sessions/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/msalexms/blood-sessions/actions/workflows/test.yml) [![Release](https://img.shields.io/github/v/release/msalexms/blood-sessions?color=d3202f)](https://github.com/msalexms/blood-sessions/releases) ![Blood 0.0.26](https://img.shields.io/badge/Blood-0.0.26-d3202f) ![Platforms: Windows and Linux](https://img.shields.io/badge/platforms-Windows%20%7C%20Linux-grey) [![Licence: MIT](https://img.shields.io/badge/licence-MIT-grey)](LICENSE)
[![BloodPkg](https://bloodpkg.org/badge/msalexms/blood-sessions.svg)](https://bloodpkg.org/pkg/msalexms/blood-sessions/)

**Saved SSH sessions for Blood.**

Reads a `sessions.toml` (the format [ams-term](https://github.com/msalexms/ams-term) writes) or an OpenSSH `~/.ssh/config`, edits the file without rewriting the rest of it, and gives the `ssh` arguments that open each entry.

Requires Blood 0.0.26. With Blood 0.0.23, use [`v0.13.3`](https://github.com/msalexms/blood-sessions/tree/v0.13.3); with Blood 0.0.19, [`v0.13.2`](https://github.com/msalexms/blood-sessions/tree/v0.13.2). Blood is pre-alpha, so expect this library to change with it.

## Features

- Parses `sessions.toml` and builds the arguments for OpenSSH.
- Adds, changes and removes one entry, leaving the other bytes of the file as they were.
- Reads `~/.ssh/config`, with `Include`, `Host` and `Match`.
- Jump hosts can be addresses or the names of other saved sessions.
- Imports and exports the JSON file of ams-term, and merges without duplicates.
- Imports the SSH bookmarks of MobaXterm.
- Folders, which can be empty: list, add, rename and remove.
- Values that `ssh` could read as options are refused.

## Install

In your `package.blood`:

```blood
deps: [
    Dep { name: "sessions", source: .Git { url: "https://github.com/msalexms/blood-sessions", tag: "v0.13.4" }, caps: [.Fs] }
]
```

Then run `blood pkg lock`.

`.Fs` is only for `ConfigFiles.Disk()`. Without it a program that does not use that still builds, but
`blood check` refuses the library.

## Quick start

Turn a session file into `ssh` command lines:

```blood
namespace app

const FILE: str = """
[[sessions]]
id = "1"
name = "web"
host = "example.com"
username = "deploy"
"""

pub fn main() -> u8 {
    provide { std.sys.Host } {
        let list = try { sessions.parse(FILE)? } catch { _ => return 1 }
        for session in list {
            if sessions.ssh_args(session) is .Some(args) {
                let line = std.text.join(args, " ")
                say("ssh $line\n")
            }
        }
    }
    0
}

fn say(text: str) needs { std.sys.Stdio } {
    let _ = try { std.sys.Stdio.write_out(std.bytes.of_str(text))?; true } catch { _ => false }
}
```

## Guide

The library does not start `ssh` and, apart from `read_ssh_config`, touches no file or network: you read
the text, pass it in and write the result. Passwords are not part of the file; `ssh` asks for them in
the terminal.

- **Editing.** `from_address` makes a session from `user@host:port`; `put`, `append`, `update`, `rename`,
  `move_to`, `set_favorite`, `mark_used` and `remove` return the new file text. Changes to one entry keep
  its other fields. A change that would not read back fails.
- **Jump hosts.** `ssh_args_in(session, list)` also takes names of sessions in the list, up to three hops;
  `jump_chain` gives the servers on the way.
- **OpenSSH configuration.** `parse_ssh_config(text, home)` reads the text alone.
  `read_ssh_config(path, computer)` also follows `Include`, given a `ConfigFiles`: `ConfigFiles.Disk()`
  reads this computer's.
- **Exchange.** `from_json` and `to_json` read and write the file ams-term exports. `merge(text, found,
  id_prefix)` adds the sessions of either source to a `sessions.toml`, skipping those it already has.

## API

| Item | What it does |
| --- | --- |
| `Session`, `Invalid` | One entry; the error of parsing and editing |
| `parse(text)` | The sessions of a `sessions.toml` |
| `ssh_args`, `target` | Arguments for `ssh`, or options and destination alone |
| `ssh_args_in`, `target_in`, `jump_chain` | The same with jump hosts by session name |
| `from_address(text, id)` | A new session from an address or `ssh://` URI |
| `put`, `append`, `update`, `remove` | Add, change or delete an entry |
| `rename`, `move_to`, `set_favorite`, `mark_used` | Change one thing of an entry |
| `parse_ssh_config`, `read_ssh_config`, `Computer` | Hosts of an OpenSSH configuration |
| `ConfigFiles.Disk()`, `ConfigFiles.None()` | Where included files come from |
| `from_json`, `to_json`, `merge` | Exchange with ams-term |
| `parse_mobaxterm` | The SSH bookmarks of a `.mxtsessions` or `MobaXterm.ini` |
| `folders`, `add_folder`, `rename_folder` | The folders, also the empty ones |

## Platforms

Windows and Linux; CI runs the tests on Linux.

## Standards

`read_ssh_config` follows ssh_config(5) for `HostName`, `User`, `Port`, `IdentityFile` (the first
one), `ProxyJump`, `ForwardAgent`, `Include`, `Host` and `Match`, with tokens and environment
variables. `parse_ssh_config` is the same for a text alone, without `Include` or this computer's
names. Not covered: `Match exec`, which would run a command just to list hosts, and
`Match localnetwork` (those blocks are skipped); `CanonicalizeHostname`; `ProxyCommand`; the tokens
`%C` and `%i`; and tokens that depend on the server in an `Include`.
`from_address` reads the destinations of ssh(1), except `ssh://` ones with encoded characters.

## Limits

- Editing an entry needs an `id` that no other entry has.
- A `startup_command` assumes a POSIX shell on the server.

## Development

```sh
blood pkg fetch
blood test
```

## Related

- [blood-ssh](https://github.com/msalexms/blood-ssh): an SSH client written in Blood, for opening a session without the `ssh` program.
- [blood-tunnel](https://github.com/msalexms/blood-tunnel): port forwarding rules for a session.
- [blood-credentials](https://github.com/msalexms/blood-credentials): store passwords outside the session file.
- [blood-sessionwatch](https://github.com/msalexms/blood-sessionwatch): know when a dropped connection is worth reopening.

## Licence

MIT, see [LICENSE](LICENSE).
