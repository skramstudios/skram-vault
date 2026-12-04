# Skram Vault

A git-backed folder of markdown you and your agents share: lore (what you learned the hard way), specs, and tickets.

![An agent writes a lore topic, search finds it, a ticket is filed, and git log shows who wrote each commit](docs/demo.gif)

One command, `skram-vault`, reads and writes the vault, and one MCP server hands the same tools to Claude Code. Every write is one git commit, so the vault is history you can review, sync and roll back. You need only this binary. No other Skram product has to be installed.

## 30-second setup

1. Install it.

   On macOS, Homebrew also installs the bash, zsh and fish completions. Homebrew 7 loads a cask only from a tap you trust:

   ```bash
   brew trust skramstudios/tap
   brew install skramstudios/tap/skram-vault
   ```

   Anywhere else, the install script downloads the latest release, checks it against `checksums.txt` and puts `skram-vault` in `~/.local/bin`, which must be on your `PATH`:

   ```bash
   curl -fsSL https://raw.githubusercontent.com/skramstudios/skram-vault/main/install.sh | sh
   skram-vault version
   ```

2. Create a vault and cover this checkout with a namespace, a folder of topics, specs and tickets for one project. `~/vault` and `my-app` are your choice. `init` writes a `vault:` block into `~/.config/skram/config.yaml`, and `--dry-run` shows the change first:

   ```bash
   skram-vault init ~/vault --namespace my-app --yes
   ```

3. Register the MCP server once, for every project:

   ```bash
   claude mcp add --scope user skram-vault -- skram-vault mcp
   ```

`skram-vault doctor` reports what is still missing. [Set up a vault](docs/setup.md) covers `init`, the `repos:` block and adopting a vault you already have. [Let an agent set it up](docs/agent-setup.md) is a prompt that does these steps with you.

## Tour by problem

### What you learned the hard way keeps getting relearned

Write it as lore, a markdown topic in the vault. Any agent on any machine finds it by search, through the CLI or the MCP server.

```console
$ echo "A compose bind mount of a missing file becomes a directory." | skram-vault lore write api mounts --summary "A missing bind-mount file becomes a directory"
wrote ~/vault/api/mounts.md (5891393)
$ skram-vault search mount
lore  api/mounts  Explored  Mounts    mounts
lore  api/mounts  Explored  Mounts:2  title: Mounts
lore  api/mounts  Explored  Mounts:3  summary: A missing bind-mount file becomes a directory
lore  api/mounts  Explored  Mounts:8  A compose bind mount of a missing file becomes a directory.
```

[The shape of a vault](docs/vault-shape.md) describes topics, namespaces and what `uses` does.

### Claude Code's memory holds facts a sub-agent never sees

Memory belongs to one machine and one checkout, and a sub-agent never reads it. `promote-memory` lists a checkout's memories and moves the ones you name into lore, where every agent reads them. Memory keeps the per-session handoff notes.

```console
$ skram-vault agent promote-memory --here
  NAME                TYPE      IN LORE  SUMMARY
  next-session        project   -        Where I stopped
  pin-the-base-image  feedback  -        Unpinned base images break the build without a code change
  2 memories; 0 already in lore.
$ skram-vault agent promote-memory --here pin-the-base-image
  promote (1) → api
    pin-the-base-image
Promoted 1 topic(s) to api in one commit (1bbfa48).
```

(The checkout and `memory dir` header lines are left out.) [From Claude Code's memory](docs/mcp.md#from-claude-codes-memory) explains how to choose.

### What is left to do lives in a chat that ends

Tickets are markdown files in the same vault, with blockers, a claim and a resolution. `--frontier` lists open, unclaimed, unblocked work, so an agent picks the next ticket without asking.

```console
$ skram-vault ticket new api "Pin the base image"
wrote ~/vault/api/tickets/T-0001-pin-the-base-image.md (46f8d68)
$ skram-vault ticket list api --frontier
ID   NS   STATUS        ASSIGNEE  SPEC  TITLE
T-1  api  needs-triage                  Pin the base image
$ skram-vault ticket set api T-1 --claim
wrote ~/vault/api/tickets/T-0001-pin-the-base-image.md (4f7ad9b)
$ skram-vault ticket close api T-1 --resolution "Pinned to 3.21"
wrote ~/vault/api/tickets/T-0001-pin-the-base-image.md (c29ff82)
```

Specs sit beside tickets, and `ticket new --batch <manifest>` creates a linked set in one commit.

### Nobody can see what blocks what

`graph` sorts a spec's or a namespace's open tickets by depth, the number of rounds of open blockers before each. It also names what each one unblocks.

```console
$ skram-vault graph api S-1
ID   STATE    DEPTH  TITLE                            UNBLOCKS
T-3  ready    0      Totals column in the cart table  T-4
T-4  blocked  1      Cart totals endpoint             T-5, T-6
T-5  blocked  2      Show server totals
T-6  blocked  2      Checkout copy for discounts
```

`skram-vault tui api S-1` opens the same graph in a terminal viewer that redraws as tickets change, and `--json` gives the report to an agent. [The ticket graph and viewer](docs/viewer.md) covers the states and the keys.

### You want the issue tracker for Matt Pocock's skills

[Matt Pocock's skills](https://github.com/mattpocock/skills) read `docs/agents/issue-tracker.md` to find the tracker. `install-rules` writes that file, machine-locally, and nothing is added to the skills or committed to your repo. Then `/to-spec` publishes a spec to the vault and `/to-tickets` publishes tickets with their blockers. `/implement` takes one from the frontier, claims it and closes it with a resolution.

```console
$ skram-vault agent install-rules
  ~/dev/api  (repo api)
    OK   AGENTS.local.md
    OK   CLAUDE.local.md
    OK   docs/agents/issue-tracker.md
    OK   docs/agents/triage-labels.md
    OK   .git/info/exclude

Installed 5 artifact(s) (engine v0.11.0).
```

The [Specs to shipped](https://skramstudios.com/walkthroughs/specs-to-shipped) walkthrough runs the three skills on a real feature and ends on what they left in the vault. [With Matt Pocock's skills](docs/mcp.md#with-matt-pococks-skills) lists the setup details.

### You need to know who wrote what

Every write is one commit by the actor that made it (`claude-code` here, set with `SKRAM_ACTOR`), so `git log` in the vault is the audit trail.

```console
$ git -C ~/vault log --format='%h %an  %s'
c29ff82 claude-code  tickets(api): T-1 — close
4f7ad9b claude-code  tickets(api): T-1 — claim
46f8d68 claude-code  tickets(api): T-1 — new ticket
5891393 claude-code  lore(api): mounts — new topic
a693e82 claude-code  vault: regen indexes
```

(The commit for a second ticket is left out.) [History, sync and sharing](docs/vault-shape.md#history-sync-and-sharing) covers `sync` and conflicts.

### Dev keys end up in `.env` files

A dev key has one name, `<namespace>/<NAME>`, and its value lives in a provider you configure, never in the vault's git repo. A program receives it by name. Name the provider in `~/.config/skram/config.yaml` first. Here it is `age`, the built-in encrypted file on this machine:

```yaml
secrets:
  default: local
  providers:
    local:
      type: age
```

```console
$ skram-vault secret init
root key created at ~/.config/skram/secrets.key
$ skram-vault secret generate api/SESSION_SECRET
api/SESSION_SECRET: generated, 22 chars, 3 words
$ skram-vault secret list
api/SESSION_SECRET	local	2026-11-29T20:45:36Z
```

The [Secrets in every worktree](https://skramstudios.com/walkthroughs/secrets-in-every-worktree) walkthrough gives every git worktree its secrets this way. [Dev secrets](docs/secrets.md) covers the `secrets:` block and the `age` and `command` providers.

## Reference

- **[Commands](docs/commands.md)**: every `skram-vault` command in one table.
- **[Set up a vault](docs/setup.md)**: `init`, the `repos:` block, `doctor`, and adopting a vault you already have.
- **[The shape of a vault](docs/vault-shape.md)**: layout, namespaces, the frontmatter of topics, specs and tickets, the frontier, history and sync.
- **[The ticket graph and viewer](docs/viewer.md)**: what blocks what, as a report and in a terminal viewer.
- **[The MCP server and agent files](docs/mcp.md)**: registering it, the tools, what `install-rules` writes, memory, and Matt Pocock's skills.
- **[Dev secrets](docs/secrets.md)**: the `secret` commands, the `secrets:` block and providers.
- **[Let an agent set it up](docs/agent-setup.md)**: a prompt for your coding agent that does the setup with you.
- **[Troubleshooting sync](docs/troubleshooting.md)**: conflicts, a write refused mid-merge, and what `doctor` catches.

## Works with

- **[skram](https://github.com/skramstudios/skram)**: the job queue gives a job a vault secret by name, as in [Secrets in every worktree, no .env files](https://skramstudios.com/walkthroughs/secrets-in-every-worktree).
- **[skram-tunnel](https://github.com/skramstudios/skram-tunnel)**: shares a local build on one public link. The vault keeps the spec and tickets in the same loop on [Skram Studios](https://skramstudios.com).
- **[skram-chat](https://github.com/skramstudios/skram-chat)**: an Ask reaches you and waits for one Reply. The vault keeps the spec and tickets in the same loop on [Skram Studios](https://skramstudios.com).

## Docs

The product's section of the site is [skramstudios.com/vault](https://skramstudios.com/vault), and the same pages are in this repo's [docs/](docs/README.md) folder. Report problems on the [issue tracker](https://github.com/skramstudios/skram-vault/issues). The source is not published, so there are no pull requests.

## Licence

The binaries are free to use and to redistribute under Apache-2.0, see [LICENSE](LICENSE). The licences of the Go modules built into them are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
