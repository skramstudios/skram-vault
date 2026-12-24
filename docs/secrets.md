# Dev secrets

A dev key (an API key, a test-mode token) is known everywhere by one name,
`<namespace>/<NAME>`: `my-app/STRIPE_TEST_KEY`. The namespace is a vault
namespace; `NAME` is a letter or underscore followed by letters, digits and
underscores, and is the variable a program reads (`$STRIPE_TEST_KEY`). Where
the value lives is configuration, not part of the name, so moving keys to
another place never changes what uses them.

These are dev keys. Values are never written to the vault's git repository,
and nothing here is meant for production secrets.

```bash
skram-vault secret init                              # once per machine: writes the root key
printf %s "$KEY" | skram-vault secret set my-app/STRIPE_TEST_KEY
skram-vault secret get my-app/STRIPE_TEST_KEY
```

## Commands

| Command | What it does |
| --- | --- |
| `skram-vault secret init` | Writes this machine's root key (an age X25519 identity) to `$XDG_CONFIG_HOME/skram/secrets.key`, default `~/.config/skram/secrets.key`, mode 0600. Keeps an existing key, so it is safe to run again. `--print-public` prints the key's recipient (`age1…`) on stdout. `--rotate` replaces the key and re-encrypts this machine's age files to the new one: every file is re-encrypted aside first and swapped in only when all of them are ready, the key last, so a failure leaves the old key and every file as they were. |
| `skram-vault secret get <name>` | Prints the value, with no trailing newline unless stdout is a terminal. `--json` gives `{"name", "value"}`. |
| `skram-vault secret set <name>` | Stores the value read from stdin. There is no argument form, so a value never reaches shell history or a process list. One trailing newline is dropped; an empty value is refused. On a terminal the value is read without echo. |
| `skram-vault secret receive` | Stores an allow-listed value posted from a browser over your tailnet. See [Receive a secret from a browser](secret-receiver.md). |
| `skram-vault secret generate [<name>] [--words N] [--show] [--rotate]` | Makes a `Word1-Word-Word` passphrase. See [Generating a value](#generating-a-value). |
| `skram-vault secret list [namespace]` | Names, provider, and when each last changed; never a value. With no namespace, every namespace this machine subscribes to. `--json` gives `{"secrets": [...]}`, plus `errors` when a namespace could not be listed (the exit status is then 1). |
| `skram-vault secret env <name>... --json` | One JSON object mapping each bare `NAME` to its value, for a tool that starts a program with those variables. All or nothing: when any name fails the exit status is 1 and stdout is `{"failures": [{"name", "namespace", "provider", "error", "next"}]}`, one entry per bad name. Two names with the same bare `NAME` both fail. Requires `--json`. |
| `skram-vault secret forget <name>` | Forgets the values recorded for the name, so writes may contain them (see below). The stored secret is untouched. |

The MCP server offers `secret_get`, `secret_set` (the value is a parameter),
`secret_generate` (never returns the value) and `secret_list`, with the same JSON.

A machine only serves the namespaces it lists under `vault.namespaces`; a name
in any other namespace is refused with that namespace's name. That is a
filter, not a security boundary.

### Generating a value

`secret generate` makes a passphrase: three words from the EFF large word list, each capitalised and joined by `-`, with one random digit on one random word (`Lantern-Copper7-Harbor`). Every draw comes from the operating system's random source (`crypto/rand`).

```bash
skram-vault secret generate my-app/DEV_KEY            # stores it, prints only the name, the length and the word count
skram-vault secret generate my-app/PHONE --show       # also prints the value, once, and only to a terminal
skram-vault secret generate my-app/DEV_KEY --rotate   # replaces an existing value; the old one stays blanked
skram-vault secret generate | some-command            # no name: prints one fresh value, stores nothing
```

With a name the value goes through the same path as `secret set`: the namespace's provider, the `production:` refusal, and the recorded hashes, so the value is blanked in job output. An existing name is refused unless `--rotate` is given. Only the provider's own not-found answer counts as absent: any other error (a locked vault, an unreachable server) stops the command before anything is stored. `--show` to a pipe is refused. With no name the value is printed without a trailing newline unless stdout is a terminal, and `--show` and `--rotate` are refused. With a name, `--json` gives `{secret, provider, length, words, rotated}`, never the value, and no output form carries a hash of it: a passphrase is short enough to be guessed from one. With no name, `--json` gives `{value, words}`, since the value is the output. A command provider with neither `not_found` nor `verify_exact` cannot tell an absent name from a failure, so `generate` stops and names those two keys.

`--words N` takes 3 to 10 (default 3). Each word adds about 12.9 bits: three words are about 39 bits, and the digit and its place add about 5 more. Use `--words 4` for anything that matters more than a dev key.

The word list is the EFF large list (CC BY 3.0) without its four hyphenated words, 7772 words.

## Keeping values out of lore, specs and tickets

`get`, `env`, `set` and the provider credential commands record each value of 8 or more bytes. They keep its SHA-256 and length, never the value. A 16-bit fingerprint (`fp16`) lets the check skip most of a long text quickly. Both are kept in `$XDG_STATE_HOME/skram/secret-hashes.json`, default `~/.local/state/skram/`, mode 0600. A lore, spec or ticket write whose text contains a recorded value is refused, from the CLI or MCP. The exit status is 2 and nothing is written. A value inside a longer word or path counts too. A rotated key's old value stays refused until you run `skram-vault secret forget <name>`.

The message names each secret found and where it is, never the value or the text around it:

```text
refused: the text contains the value of secret my-app/DB_USER, in title; body lines 3, 7-8
and of secret my-app/API_TOKEN, in body line 12
Fix: rephrase there and name the secret instead, or, if the value is not sensitive (a username, a host name), run `skram-vault secret forget my-app/DB_USER`, `skram-vault secret forget my-app/API_TOKEN` (it sticks until the value changes).
```

Line numbers count within the text you sent, its frontmatter included: the `body`, or the `section` for a `--section` write. A title, summary, resolution or section heading is named without a number, and a batch of tickets names the entry too. A claim or a close can be refused for text the file already held. The message then says so and gives the lines of that file.

If a value is not sensitive, such as a username kept as a secret, run `skram-vault secret forget <name>` once. `forget` drops every value recorded for the name. When the same value is read, set or resolved again, it is not recorded under that name. A new value for the name is recorded and guarded as usual. The same value under another name is still guarded there, so forget that name too. A provider credential is forgotten as `credential:<provider>`.

`secret list` marks a name that has a forgotten value (`forgotten_value` in JSON), and `doctor` names every one, including credentials. The forgotten values are kept as hashes and lengths in `secret-forgotten.json`, beside the cache. If that file cannot be read, every write is refused and no new value is recorded. `doctor` names the file: repair it, or remove it and run `forget` again.

A value shorter than 8 bytes is neither recorded nor guarded: a bare hash of a value that short could be reversed by trying every possibility, and matching it would refuse ordinary text.

## The `secrets:` block

`secrets:` sits at the top level of `~/.config/skram/config.yaml`, beside
`vault:`. It says which provider holds each namespace's values. A mistake
here is reported by the `secret` commands that need it and never breaks the
lore, spec or ticket commands, with one exception: a `production:` that is
not a list of strings fails config load for every command.

```yaml
secrets:
  default: local                 # provider for namespaces not listed below
  providers:
    local:
      type: age                  # the built-in encrypted-file provider
      recipients: [age1...]      # optional: extra recipients every write also encrypts to
      dir: ~/.config/skram/secrets   # optional: where the files live (this is the default)
  namespaces:
    my-app: local                # namespace -> provider name
  production: [my-prod-ns, my-prod-repo]   # names whose secrets are never set or read here
  # receive: ...               # for `secret receive`, see secret-receiver.md
```

An unknown provider `type`, a namespace mapped to a provider that is not
defined, and a namespace with neither a mapping nor a `default` are each an
error that names the namespace and says what to set.

### Keeping production out

Dev secrets are keys nobody would miss. `production:` lists the names whose
secrets must never be set or read here; each is a vault namespace, a repo's
short name, or both. It is a list of strings; anything else fails config
load with the key named. A namespace matches exactly; a repo name matches
without regard to case, as GitHub repo names do.

- **A listed namespace** is refused by `secret get`, `set` and `env` and by
  the MCP `secret_get`, `secret_set` and `secret_list` tools, before any
  provider runs. The error names the secret, the `production:` entry and the
  config file. `secret list <namespace>` refuses the same way, and a plain
  `secret list` leaves that namespace out. `secret env` with one listed name
  fails the whole call and names it.
- **A listed repo** makes `secret set` (and `secret_set`) refuse every name,
  in any namespace, when the working directory is inside a git checkout with
  a remote, under any remote name, whose repo name is listed. A linked
  worktree counts. `get`, `env` and `list` are not refused there, so a job
  or agent in that checkout can still read an unrelated dev key. A checkout
  with no remote, and a directory outside any checkout, are not refused.
- **The MCP `secret_set` checkout check** looks at the directory the MCP
  server was started in, not the checkout an agent is working in. The
  namespace list holds for MCP as it does for the CLI; the checkout check is
  the second net.

### The `age` provider

One file per namespace, `<dir>/<namespace>.age`, holding a JSON object of
names to `{"value", "changed"}` encrypted with age to this machine's root key
plus any `recipients`. Writes are atomic and serialised by a file lock, and
the files are mode 0600. A machine whose key is listed in `recipients` can
decrypt a copy of the file; nothing else about the file is secret-bearing.

### The `command` provider

`type: command` runs programs you name, so any password manager or cloud
store with a command-line client can hold a namespace's values. Every setting
is an argument list, run directly with no shell. Inside each element,
`{namespace}`, `{name}` (the bare `NAME`) and `{secret}` (`namespace/NAME`)
are replaced; the program also gets `SKRAM_SECRET_NAMESPACE` and
`SKRAM_SECRET_NAME` in its environment.

```yaml
secrets:
  providers:
    store:
      type: command
      get:    [my-store, get, "{secret}"]          # prints the value on stdout
      set:    [my-store, put, "{secret}"]          # value on stdin; leave out for a read-only provider
      update: [my-store, replace, "{secret}"]      # optional: used instead of set when get finds the name
      list:   [my-store, list]                     # optional: one row per secret
      list_columns: [namespace, name]              # tab-separated columns of the list output
      not_found: "no such entry"                   # optional: regexp on get's stderr meaning "not there"
      verify_exact: false                          # optional: see below
      sync:   [my-store, sync]                     # optional: run once on a not-found, then ask again
```

- The value is the program's stdout with one trailing newline removed. A
  non-zero exit is an error that carries the program's last 20 lines of
  stderr. With `not_found`, a matching stderr means the name does not exist.
- A value is only ever sent on stdin, never in an argument list.
- Values are single-line: `secret set` refuses a value holding a newline
  (after dropping one trailing newline) before running anything. Keep a
  multi-line value, such as a PEM key, in an `age` provider, or encode it on
  one line (`base64 < key.pem | tr -d '\n'`).
- A provider with no `set:` is read-only; `secret set` refuses it and names
  the provider.
- `list_columns` names the columns of each tab-separated row: `namespace`,
  `name`, or `secret` (a whole `namespace/NAME`). Rows of other namespaces
  and names that are not a valid `NAME` are dropped. `secret list` needs
  `list` on this provider.
- `verify_exact: true` (needs `list`) checks the name against the listed rows
  before `get` or `set`. Use it when the program matches names by substring,
  so asking for `API_KEY` can never answer with `API_KEY_2`.
- `sync` is an argument list run once when `get` answers not-found (after
  `verify_exact`'s check too), after which `get` asks again; only the second
  answer counts. Use it for a tool that answers from a local cache, so a name
  made elsewhere a moment ago is not taken for absent (and `secret generate`
  does not store a second entry beside it). A `sync` that fails is an error,
  never "absent".

### Provider credentials

Some providers need a credential of their own, such as a password manager's
master password. It is kept age-encrypted to this machine's root key alone (never to an `age`
provider's `recipients`, even across `secret init --rotate`) in
`$XDG_CONFIG_HOME/skram/secrets/credentials.age`, mode 0600, so the age
provider cannot use `credentials` as a namespace name.

| Command | What it does |
| --- | --- |
| `skram-vault secret credential set <provider>` | Stores the credential read from stdin (an empty one is refused; on a terminal it is read without echo). Creates the root key if this machine has none. The provider need not be configured yet; its name is lower-case letters, digits and hyphens. |
| `skram-vault secret credential get <provider>` | Prints it, with no trailing newline unless stdout is a terminal. |
| `skram-vault secret pinentry <provider>` | Speaks the Assuan pinentry protocol on stdin and stdout for a client such as `rbw` or `gpg`: it greets with `OK`, answers `GETPIN` with the credential and `OK`, ends on `BYE`, and answers any other command `OK`. With no credential stored, `GETPIN` is answered `ERR`, so the client fails instead of waiting. Options a pinentry client passes after the provider (`--timeout 0`, `-T <tty>`, `--display`) are ignored. |

### Example: Vaultwarden through `rbw`

[`rbw`](https://github.com/doy/rbw) is a command-line client for Bitwarden
and Vaultwarden. Each namespace is a folder, each secret an entry named
`NAME` in it. This setup relies on how `rbw` behaves: `rbw add` and `rbw
edit` read the new password from stdin when stdin is not a terminal (the
first line is the password, later lines become the entry's notes) and sync
afterwards; `rbw add --folder` creates the folder when it is missing; a
failed lookup exits 1 with `couldn't find entry for '...': no entry found`.

```yaml
secrets:
  default: vaultwarden
  providers:
    vaultwarden:
      type: command
      get:    [rbw, get, --folder, "{namespace}", "{name}"]
      set:    [rbw, add, --folder, "{namespace}", "{name}"]
      update: [rbw, edit, --folder, "{namespace}", "{name}"]
      list:   [rbw, list, --fields, "folder,name"]
      list_columns: [namespace, name]
      not_found: "couldn't find entry for .*no entry found"
      verify_exact: true
      sync: [rbw, sync]
```

`rbw` looks a name up by exact match first and then by substring, and keeps
only the first line of a value as the password, which is why the command
provider takes single-line values; keep `verify_exact: true`. Store the
master password once, then give `rbw` a pinentry that reads it:

```bash
printf %s "$MASTER_PASSWORD" | skram-vault secret credential set vaultwarden

mkdir -p ~/.local/bin
printf '%s\n' '#!/bin/sh' 'exec skram-vault secret pinentry vaultwarden "$@"' > ~/.local/bin/skram-vault-pinentry
chmod +x ~/.local/bin/skram-vault-pinentry

rbw config set base_url https://vault.example.com
rbw config set email me@example.com
rbw config set pinentry ~/.local/bin/skram-vault-pinentry
rbw config set sync_interval 60
rbw register && rbw login
```

`rbw config set pinentry` takes a program path with no arguments, which is
why the wrapper script exists.

### Example: AWS Secrets Manager

Secrets are stored under the name `namespace/NAME`. The value goes to the
`aws` CLI through `file:///dev/stdin`, so it never appears in an argument
list.

```yaml
secrets:
  providers:
    aws:
      type: command
      get:    [aws, secretsmanager, get-secret-value, --secret-id, "{secret}", --query, SecretString, --output, text]
      set:    [aws, secretsmanager, create-secret, --name, "{secret}", --secret-string, "file:///dev/stdin"]
      update: [aws, secretsmanager, put-secret-value, --secret-id, "{secret}", --secret-string, "file:///dev/stdin"]
      list:   [aws, secretsmanager, list-secrets, --filters, "Key=name,Values={namespace}/", --query, "SecretList[].[Name]", --output, text]
      list_columns: [secret]
      not_found: ResourceNotFoundException
```

Credentials come from the usual AWS CLI configuration (a profile, or
`AWS_PROFILE` in the environment), not from this block.
