# Changelog

What changed in each skram-vault release, for someone running the binary.
Versions follow semver.

## [0.10.2] — 2026-11-29

- The README is rewritten around what the vault does for you: a 30-second setup, then a tour by problem with real commands and output, including Matt Pocock's skills and `promote-memory`. The comparison section is gone.
- New docs pages: [Set up a vault](docs/setup.md) (`init`, the `repos:` block, `doctor`, adopting a vault) and [Commands](docs/commands.md), which hold what the README used to carry.

## [0.10.1] — 2026-11-28

- Upgrading: `brew upgrade skramstudios/tap/skram-vault`, then run
  `skram-vault agent install-rules` in your checkouts. The section it writes
  is unchanged apart from its version stamp, so existing checkouts read as
  stale under `--check` and `doctor` until `install-rules` runs there again.
- The README now shows a short recording: an agent writes a lore topic, search finds it,
  a ticket is filed, and `git log` shows who wrote each commit.

## [0.10.0] — 2026-11-28

- Upgrading: `brew upgrade skramstudios/tap/skram-vault`, then run
  `skram-vault agent install-rules` in your checkouts. The Knowledge vault
  section it writes now names `secret generate` in its line on dev secrets.
  Existing checkouts read as stale under `--check` and `doctor` until
  `install-rules` runs there again.
- New `skram-vault secret generate <namespace/NAME>` makes a passphrase such
  as `Lantern-Copper7-Harbor` and stores it like `secret set`. It prints the
  name, the length and the word count, never the value. An existing name is
  refused unless you pass `--rotate`. `--show` prints the value once, and only
  to a terminal. `--words` takes 3 to 10 (default 3); each word adds about
  12.9 bits, and `--words 4` suits anything that matters more than a dev key.
  With no name, `secret generate` prints one value and stores nothing, for a
  pipe or a script. The MCP server gains `secret_generate`, which never
  returns the value. See `docs/secrets.md`.
- `secret generate` stores nothing unless the provider says the name is
  missing: a locked vault or an unreachable server stops it. A `command`
  provider needs `not_found` or `verify_exact` set to tell a missing name from
  a failure. With neither, `generate` stops and names those two keys;
  `docs/secrets.md` explains both and gives values for `rbw`.
- New `sync:` key for a `command` provider: a command skram-vault runs once
  when a name looks missing (`not_found` matches, or `verify_exact` finds no
  row), before asking again. It is for a tool that answers from a local
  cache, such as `rbw`. Without it, a secret made elsewhere a moment ago reads
  as missing, and `secret generate` stores a second entry beside it. If your
  provider follows the `rbw` example in `docs/secrets.md`, add
  `sync: [rbw, sync]`.

## [0.9.0] — 2026-11-27

- Upgrading on macOS: install with `brew install skramstudios/tap/skram-vault`.
  The cask ships bash, zsh and fish completions, and the release archives
  include them too. A `~/.local/bin/skram-vault` left from a dev build comes
  before Homebrew's copy on `PATH` and shadows it: delete it, then check
  `skram-vault version` shows the release.
- New `secrets.production:` config list of namespaces and repo names whose secrets
  are never set or read here. The `secret` commands and MCP secret tools refuse a listed
  namespace before any provider runs, and `secret set` refuses every name from inside
  a checkout of a listed repo. See `docs/secrets.md`.
- Fixed `secret pinentry <provider>` failing with `unknown flag` when a client
  such as `rbw` passes its own options (`--timeout 0`); they are now ignored, so
  `rbw unlock` works through the documented wrapper.
- New `skram-vault search <query...>` (and the MCP `search` tool) searches lore
  topics, specs and tickets, titles and bodies, closed tickets included, across
  every namespace. `--ns` and `--kind lore|spec|ticket` narrow it, `--limit`
  caps it, `--json` prints `{"hits": [...]}`. `lore search` is unchanged.
- `skram-vault ticket new <namespace> --batch <manifest>` creates a linked set
  of tickets in one commit from a YAML manifest (`-` reads stdin). Each entry
  has a `key`; `{key}` in a title, summary or body becomes that ticket's id and
  a key in `blocked_by` links to it. Any error writes nothing, including a
  `blocked_by` that names a ticket of the namespace that does not exist. The MCP
  `ticket_new` tool takes the same entries as a `tickets` list, and a top-level
  `spec` there is the default for entries naming none.
- `ticket new` now refuses a `--spec` that is not a spec of the namespace, as
  `ticket set` already did, and a bad `--category` error names the value you
  gave.
- Reads pull first. `lore index|search|read`, `spec list|show`, `ticket
  list|show`, `index`, `search`, and the matching MCP tools and resources pull the
  vault's remote when the last pull is more than `vault.sync.read_window`
  old (default `60s`; `0` pulls on every read), so another machine's tickets
  appear without a manual `sync`. An unreachable remote never fails a read: it
  answers from the local copy and prints one stderr line with the copy's age;
  it does not retry the network again inside the window. A `ticket show`,
  `spec show` or `lore read` that misses its id pulls once and looks again
  before saying unknown. `search` pulls first too. `--no-sync` and
  `SKRAM_VAULT_SYNC=0` turn it off.
- `skram-vault agent install-rules` now exits 0 with a `SKIP` line when there
  is nothing of the vault's to write, with and without `--check`: no `vault:`
  block or no `repos:` entry naming a namespace, no checkout of a covered entry
  on this machine, `--repos` naming only repos with none, or `--here` in a git
  checkout no namespace covers. `--check --json` reports it as `"ok": true`,
  `"checked": 0`, with the reason in `skipped`; an entry there has a `root` only
  when it is about one checkout or directory. An unknown repo name, `--here`
  outside any git checkout, and a missing or broken config still fail.
- `skram-vault agent install-rules --here` now writes a linked worktree exactly
  as a run without `--here` does.
- `skram-vault agent install-rules` now exits non-zero when any file cannot be
  written or removed, even if the others were written. It used to exit 0.
- New `skram-vault secret` commands keep dev keys out of `.env` files. A secret
  is named `<namespace>/<NAME>`; `secret init` creates this machine's key,
  `secret set` stores a value from stdin, `secret get` prints it, `secret list`
  shows names, provider and last change (never values), and `secret env
  <name>... --json` resolves several at once for another tool. A `secrets:`
  block in the config file chooses where each namespace's values live; the
  built-in `age` provider keeps them in an encrypted file per namespace. The
  MCP server gains `secret_get`, `secret_set` and `secret_list`. Only the
  namespaces listed under `vault.namespaces` are served, and a value is never
  written to the vault's git repository. See `docs/secrets.md`.
- A lore, spec or ticket write that contains the value of a secret you have
  fetched or stored on this machine is now refused (exit status 2, naming the
  secret, never its value). `skram-vault secret forget <name>` lifts it for a
  name whose old values no longer matter.
- A `command` secret provider reads and writes values through any
  command-line tool (examples for Vaultwarden with `rbw` and for AWS Secrets
  Manager are in `docs/secrets.md`). `secret credential set|get <provider>`
  stores a provider's own credential encrypted on this machine, and `secret
  pinentry <provider>` lets `rbw` read it without a prompt. The `command`
  provider takes single-line values: `secret set` refuses one holding a
  newline before running the tool.
- `skram-vault secret init --rotate` never leaves a file readable only by a
  key you no longer have: if anything fails part-way, the old key and every
  file stay as they were. Provider credentials are re-encrypted to the new
  root key alone.
- A value shorter than 8 bytes is neither recorded nor guarded by the lore,
  spec and ticket write check.

## [0.8.0] — 2026-09-25

- `skram-vault ticket set` can now change a ticket's spec, title, and
  summary: `--spec S-2` sets the spec it serves, `--spec ""` clears it,
  `--title` retitles it, and `--summary` rewrites (or with `""` clears) its
  summary. `skram-vault spec set` gains `--title` and `--summary` too. The
  `ticket_set` and `spec_set` MCP tools take the same fields (`spec` sets
  it; `spec_set` with an empty `spec` clears it, like `blocked_by`). A spec
  id that doesn't exist in the namespace is refused and nothing is written.
  Retitling keeps the file name, so links to it keep working.
- **Breaking:** `skram-vault ticket list` and the `ticket_list` MCP tool now
  show open tickets by default, instead of every ticket ever filed. A
  namespace with a long history of closed tickets used to return a huge
  list; now you see the work that's left. Pass `--closed` (CLI) or
  `include_closed` (MCP) to see closed tickets too, or ask for
  `--status done` directly. `--frontier` and `--all` already only showed
  open work, so they behave the same as before.
- Each ticket in that list is now a shorter summary (id, status, title,
  summary, spec, blockers, assignee, category) instead of the full record;
  `ticket show` still gives you everything. `spec list` still shows specs
  of every status, just without the file path on each one.

## [0.7.0] — 2026-09-23

- **Breaking:** `skram-vault agent import-memory` is now
  `skram-vault agent promote-memory`, and it no longer promotes memories in
  bulk by their type label. Run without names, it only lists each memory
  with its type label, its summary, and `IN LORE`: where a lore topic with
  the same id already exists, in any namespace. It never writes. `--json`
  gives the same listing as one document. To promote, name the memories:
  `promote-memory --here <name>... [--yes] [--prune]` promotes exactly
  those, whatever their type. A named memory that is already in lore
  anywhere is refused and the existing topic is named; the other names
  still go ahead. `--yes` or `--prune` without names is now an error that
  says what to do. `import-memory` still works for this release: it prints
  `import-memory is now promote-memory` and runs.
- Memory files with an unquoted `": "` in their description (the shape
  Claude Code writes, such as "React 19 replaces javascript: hrefs …") are
  now read instead of reported "unreadable": when strict parsing fails,
  `promote-memory` falls back to reading the name, description and type
  directly. A file whose name still cannot be recovered stays unreadable.
- `skram-vault doctor` no longer notes a checkout's unpromoted memories.
  Deciding what to promote is now entirely `promote-memory`'s job.
- `promote-memory`'s listing now hints when a memory's id is close to, but
  not exactly, an existing lore topic — for example
  `react19-javascript-href-blocked` next to
  `shared/react19-blocks-javascript-href`. The `IN LORE` column shows the
  best match as `<namespace>/<id>?   (similar id)`, and `--json` adds
  `similar: ["<namespace>/<id>", ...]` to the memory. This is informational
  only: naming a memory with a similar id still promotes it.

## [0.6.0] — 2026-09-23

- `skram-vault agent import-memory` promotes the durable half of Claude
  Code's per-checkout memory (`feedback` and `reference` memories) into lore
  topics. It is a dry run by default: it reports what it would promote, what
  it leaves alone and why, and any id that already names a topic, which is
  reported as a conflict and never overwritten. `--yes`, or answering the
  prompt at a terminal, writes one commit per namespace; `--prune` then
  deletes the memory files that commit promoted and their `MEMORY.md` lines.
- `skram-vault doctor` notes a checkout whose memory holds durable memories
  not yet in lore. The note is informational and never changes the exit code.
- The Knowledge vault section `agent install-rules` writes gains a line
  sending durable facts to lore rather than editor memory. Existing checkouts
  read as stale under `--check` and `doctor` until `install-rules` runs there
  again.
- `agent install-rules --here` works from a linked worktree of a checkout
  whose `repos:` entry matches by `paths:` alone.

## [0.5.0] — 2026-09-22

- `skram-vault agent install-rules` (and `--check` and `doctor`) also covers
  each checkout's linked worktrees: a `git worktree add` beside a covered
  checkout gets the Knowledge vault section on the next run, with the same
  namespaces as the checkout it came from. A worktree whose directory is
  gone is skipped.

## [0.4.0] — 2026-09-22

- Every write (lore, spec, ticket) syncs with the vault's remote: it pulls
  before it allocates an id or commits and pushes after, so two machines
  writing to one shared vault no longer hand out the same `T-<n>` or `S-<n>`.
  An unreachable remote warns and the write still commits locally.
  `--no-sync` (or `SKRAM_VAULT_SYNC=0`) turns it off.
- `skram-vault lint` and `doctor` report `duplicate-id` when two files in one
  namespace claim the same id, and a sync merge that conflicts on
  `.vault-ids.json` keeps the higher counter.
- `skram-vault doctor` reports a vault left mid-merge or mid-rebase as a
  problem, and ahead, behind, or diverged from its remote as a note. `lint`
  and `doctor` report a git conflict marker left in a file. A write on a
  vault mid-merge says how to finish or abort it. Before this, all of these
  reported ok.

## [0.3.0] — 2026-09-21

- Documentation, in `docs/`: an index (`docs/README.md`), and
  `docs/vault-shape.md` now covers every `vault:` config key with its default,
  the `spec` and `ticket show` commands, how the `lore` subcommands relate to
  the root ones, and how the commit author is chosen (`SKRAM_ACTOR`). Every
  command you can see, every `SKRAM_*` variable, and every config key is in
  the docs; a release cannot be tagged otherwise.
- `docs/troubleshooting.md`: what to do when a sync merge conflicts in a
  generated index or in a topic, spec, or ticket, why a write is refused
  mid-merge, and what `doctor` and `lint` do and do not catch.
- `skram-vault --help` opens with the same sentence as the README.
- `ticket list --frontier --spec S-n` (and the `ticket_list` tool with both)
  now lists that spec's own frontier instead of the whole namespace's.
  `--all` with `--spec` or `--status` is refused instead of silently ignoring
  them.
- The release page on GitHub shows its notes.

## [0.2.1] — 2026-09-21

First public release.

- `skram-vault`, a single binary for macOS and Linux (amd64 and arm64): a
  git-backed folder of markdown lore, specs, and tickets, with a CLI and an
  MCP server over the same vault.
- `install.sh` downloads the latest release for your machine, verifies it
  against `checksums.txt`, and installs to `~/.local/bin` (`VERSION`,
  `BIN_DIR`). No GitHub login is needed.
- `skram-vault init` creates a vault and its config block, additively, with
  `--dry-run` to see the change first.
- Docs: the shape of a vault (`docs/vault-shape.md`), the MCP server and agent
  files (`docs/mcp.md`), and a prompt that has a coding agent do the setup
  with you (`docs/agent-setup.md`).
- `THIRD_PARTY_NOTICES.md`, in the repository and in every release archive.
