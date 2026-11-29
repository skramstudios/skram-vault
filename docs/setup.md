# Set up a vault

The README's three steps install the binary, create a vault and register the MCP server. This page covers what `init` does, the `repos:` block that covers checkouts with namespaces, checking the install, and adopting a vault you already have.

## Create a vault: `skram-vault init`

```bash
skram-vault init ~/vault --namespace my-app --dry-run   # show exactly what would change
skram-vault init ~/vault --namespace my-app --yes       # do it
```

`init` creates the directory, runs `git init`, creates `shared/` and the `my-app/` namespace, commits the generated indexes, and writes a `vault:` block into `~/.config/skram/config.yaml` (creating the file if you have none) with specs and tickets turned on. Standing in a git checkout, it also offers a `repos:` entry for that checkout.

It is additive only. It writes on `--yes` or when you answer `y` at a terminal, never from a pipe; `--dry-run` prints the YAML diff and writes nothing. Your comments and key order in an existing config survive, and the result is parsed before the file is replaced. Run it twice and the second run says there is nothing to do.

Until a config has a `vault:` block, every command that touches the vault refuses to run, exits non-zero, and points you back here.

## Cover your checkouts: the `repos:` block

The `repos:` block says which namespaces apply inside which checkout. If you already have one to copy, paste it under the top level of `~/.config/skram/config.yaml`; otherwise write one:

```yaml
repos:
  my-app:
    remote: my-org/my-app            # owner/name or any git URL; every checkout with this origin matches
    paths: [~/Dev/my-app]            # checkouts on this machine (~ and globs); the fallback when there is no origin
    namespaces: [my-app]             # vault namespaces in scope here; `shared` is always in scope
vault:
  path: ~/vault                      # the git repo from `init`
  specs: {}                          # turn on `skram-vault spec` and the spec_* tools
  tickets: {}                        # turn on `skram-vault ticket` and the ticket_* tools
```

Lore is always on. Specs and tickets are each on only when their key is present; `init` writes both, and a `vault:` block you wrote by hand needs them added.

From inside `~/Dev/my-app`, `skram-vault index` and `skram-vault lore search` cover `my-app` and `shared`. Elsewhere they cover every namespace.

The file is read for exactly three top-level keys, `repos:`, `vault:` and `secrets:` (see [Dev secrets](secrets.md)). Every other key is ignored, so a config file shared with other tools, or one holding nothing but these blocks, both work. A malformed `repos:` or `vault:` block is a hard error rather than a silent skip.

## Check the install

```bash
skram-vault doctor
```

Prints `[ok]` / `[--]` / `[!!]` lines. The vault line gives its path, namespaces, spec and ticket counts and every lint problem, the root index included. Each `repos:` entry that names namespaces gets a line. A namespace the vault does not have is an issue. A remote no checkout on this machine matches, or a path spelled in a different case than on disk, is a note. The MCP line says whether the server is registered at user scope, with the exact `claude mcp add` line when it is not, and flags a registration that launches something other than `skram-vault mcp`. Each covered checkout gets a line saying whether its agent files are current. `doctor` exits 1 when any `[!!]` line is printed. Missing agent files are a note and a stale one is an issue; both come from the same plan as `agent install-rules --check`.

## Adopt a vault you already have

Point the config at it. `init` on an existing path adopts it and never modifies what is inside:

```bash
skram-vault init ~/existing-vault --dry-run
```

An existing `.git` and `shared/` are kept, an existing `vault:` block is printed and left alone, and a `repos:` entry you wrote is never edited; if it lacks the `namespaces:` line, `init` prints the line to add.

**A vault built by hand.** Each namespace directory has an `index.md` whose first line is the `<!-- generated` marker, and there is no `lore.md`. Tell the vault to keep using that file name rather than starting a second index beside it:

```yaml
vault:
  path: ~/existing-vault
  lore:
    index_name: index.md
```

`init` proposes this line when it finds that shape. It never regenerates anything for you. Before your first write, read the vault's own report:

```bash
skram-vault lint          # missing summaries, bad statuses, broken links, stale indexes
```

then run `skram-vault regen` when you are happy with it and look at the `git diff` it leaves. (`index_name: vault.md` is rejected: that name belongs to the root index.)

Topics are any `.md` file with a frontmatter block:

```markdown
---
title: Webhook retries
summary: The gateway retries three times, then drops silently.
status: Confirmed
related: [gateway-timeouts]
updated: 2026-01-01
---
Body in plain markdown.
```

`title`, `summary`, `status`, `related`, and `updated` are the ones the vault reads; any other keys you add pass through untouched.
