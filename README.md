# blood-sessions

Saved SSH sessions for [Blood](https://github.com/anomalyco/blood): read a `sessions.toml`
(the format [ams-term](https://github.com/OWNER/ams-term) writes) and get the arguments that open
each entry with OpenSSH.

```
Dep { name: "sessions", source: .Git { url: "https://github.com/OWNER/blood-sessions", tag: "v0.8.0" } }
```

```
let list = sessions.parse(text)?
if sessions.ssh_args(list[0]) is .Some(args) {
    // run `ssh` with `args` inside a PTY
}
```

- `from_address("user@host:port", id)` and `append(text, session)` add a session without
  rewriting the entries already there.
- `remove(text, id)` deletes one entry and refuses when it cannot do it cleanly.
- `rename`, `move_to` and `set_favorite` edit one entry and keep its other fields.
- `parse_ssh_config(text, home)` reads the hosts of an OpenSSH `~/.ssh/config`; `from_json` and
  `to_json` read and write the file ams-term exports. `merge(text, found, id_prefix)` adds either
  to a `sessions.toml`, skipping sessions it already has.
- Pure functions, no file or network access: you read the file and you start `ssh`.
- Passwords are not part of the file; `ssh` asks for them in the terminal.
- Values that `ssh` could read as options are refused.
- A `startup_command` assumes a POSIX shell on the server.

## Standards

`parse_ssh_config` follows ssh_config(5) for `HostName`, `User`, `Port`, `IdentityFile` (the first
one), `ProxyJump` and `ForwardAgent`. Not covered: `Include`, because it takes reading files;
`Match` by anything but `all`, `host` and `originalhost`; `ProxyCommand`; environment variables, and
tokens such as `%u` that depend on this computer. A value that uses one of the last two is left out.
`from_address` reads the destinations of ssh(1), except `ssh://` ones with encoded characters.

`blood test` runs the tests. MIT license.
