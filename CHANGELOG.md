# Changelog

## 0.13.4

For Blood 0.0.26. It does the same as 0.13.3, which is the one for Blood 0.0.23.

## 0.13.3

For Blood 0.0.23. It does the same as 0.13.2, which is the one for Blood 0.0.19.

## 0.13.2

- Fixed: a wildcard of `Include`, `Host` or `Match` over a name with accents ended the program. They go by characters now, so `?` is a whole letter.
- A wildcard with many `*` took a time that grew without limit.
- A startup command that ends in `&` or in a comment kept the login shell from starting.

## 0.13.1

For Blood 0.0.23. It does the same as 0.13.0, which is the one for Blood 0.0.19.

## 0.13.0

- `folders`, `add_folder` and `rename_folder`: folders that can be empty.
- `parse_mobaxterm` reads the SSH bookmarks of MobaXterm.
- `Session` has `x11_forwarding`. It is neither exported nor imported.

## 0.12.1

- An `IdentityFile` with `~` gives a path that is right on Linux too.
- `append` and `put` keep `last_used` and `use_count` of a new session.

## 0.12.0

- `Session` has `last_used` and `use_count`, and `mark_used` notes that one was opened.

## 0.11.0

- `put` adds a session, or updates the one that has its id.

## 0.10.0

- A jump host can be the name of a saved session, which can have its own: `jump_chain`, `target_in`
  and `ssh_args_in`.
- `update` changes a whole entry and keeps what it doesn't know, such as dates.
- Local sessions: `shell`, `cwd` and `color`, also in the exported file. `parse` returns them too.

## 0.9.0

- `read_ssh_config` follows `Include`, with wildcards, and knows about this computer: environment
  variables and the tokens `%u`, `%l` and `%L`.
- `Match` by `user`, `localuser`, `tagged`, `command`, `version`, `sessiontype`, `canonical` and
  `final`, written with a blank or with `=`; the tokens `%j` and `%k`.

## 0.8.0

Read against ssh_config(5) and ssh(1), and compared with what `ssh -G` says:

- `parse_ssh_config` applies the settings of `Host *`, of other patterns, of `Match` by host and of
  the lines before the first `Host`; the first value wins, as in `ssh`. They were skipped before.
- It also reads `ForwardAgent`, quotes, escapes and the tokens `%%`, `%d`, `%h`, `%n`, `%p`, `%r`.
- `from_address` reads IPv6 addresses (`[::1]:2222`), which it used to cut wrongly, and `ssh://`.

## 0.7.0

- `known_hosts`: a file with the server keys of one session. It is not read from, or written to, an exchange file, so that nobody else chooses which servers you trust.

## 0.6.0

- `parse_ssh_config` reads the hosts of `~/.ssh/config`.
- `to_json` and `from_json`: the file ams-term exports and imports.
- `merge` adds sessions to a file, skipping the ones it already has.
- `append` also writes the key, jump host, folder and the other optional fields.

## 0.5.0

- `rename`, `move_to` and `set_favorite` change one session in place.

## 0.4.0

- `remove` deletes one session, leaving the rest of the file as it was.

## 0.3.0

- `from_address` and `append`: add a session without touching the existing ones.

## 0.2.0

- `target` returns the connection options and destination on their own.

## 0.1.0

First version: parse `sessions.toml` and build OpenSSH arguments.
