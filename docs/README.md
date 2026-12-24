# Skram Vault documentation

A git-backed folder of markdown you and your agents share: lore (what you learned the hard way), specs, and tickets.

![An agent writes a lore topic, search finds it, a ticket is filed, and git log shows who wrote each commit](demo.gif)

These pages are written for someone who has only the binary. Each is published from the same release, so it describes the version you are running.

## 30-second setup

1. Install it. On macOS, Homebrew also installs the bash, zsh and fish completions. Homebrew 7 loads a cask only from a tap you trust:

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

`skram-vault doctor` reports what is still missing, and `skram-vault lint` what the vault itself still needs.

An agent with only the binary starts with `skram-vault --skill`: the rules it needs, printed as markdown.

## Start

- **[Set up a vault](setup.md)**: `init`, the `repos:` block, `doctor`, and adopting a vault you already have.
- **[Let an agent set it up](agent-setup.md)**: a prompt for your coding agent. It installs the binary, creates the vault, covers the checkout and proves the loop, and asks before it writes.

## Tour by problem

- **What you learned the hard way keeps getting relearned**: lore topics, namespaces and their frontmatter are in [The shape of a vault](vault-shape.md).
- **Claude Code's memory holds facts a sub-agent never sees**: [From Claude Code's memory](mcp.md#from-claude-codes-memory) promotes the ones worth keeping.
- **What is left to do lives in a chat that ends**: specs, tickets and the frontier are in [The shape of a vault](vault-shape.md#tickets).
- **Nobody can see what blocks what**: [The ticket graph and viewer](viewer.md).
- **You want the issue tracker for Matt Pocock's skills**: [With Matt Pocock's skills](mcp.md#with-matt-pococks-skills) and the [Specs to shipped](https://skramstudios.com/walkthroughs/specs-to-shipped) walkthrough.
- **You need to know who wrote what**: [History, sync and sharing](vault-shape.md#history-sync-and-sharing).
- **Dev keys end up in `.env` files**: [Dev secrets](secrets.md) and the [Secrets in every worktree](https://skramstudios.com/walkthroughs/secrets-in-every-worktree) walkthrough.

## Reference

- **[Commands](commands.md)**: every `skram-vault` command in one table.
- **[The ticket graph and viewer](viewer.md)**: what blocks what, as a report and in a terminal viewer.
- **[Receive a secret from a browser](secret-receiver.md)**: `secret receive`, for a token a signed-in page holds.
- **[The MCP server and agent files](mcp.md)**: registering it, the tools, and what `install-rules` writes.
- **[Troubleshooting sync](troubleshooting.md)**: conflicts, a write refused mid-merge, and what `doctor` and `lint` catch.

## Works with

- **[skram](https://github.com/skramstudios/skram)**: the job queue gives a job a vault secret by name, as in [Secrets in every worktree, no .env files](https://skramstudios.com/walkthroughs/secrets-in-every-worktree).
- **[skram-tunnel](https://github.com/skramstudios/skram-tunnel)**: shares a local build on one public link. The vault keeps the spec and tickets in the same loop on [Skram Studios](https://skramstudios.com).
- **[skram-chat](https://github.com/skramstudios/skram-chat)**: an Ask reaches you and waits for one Reply. The vault keeps the spec and tickets in the same loop on [Skram Studios](https://skramstudios.com).

## Reporting a problem

Open an issue on the [public repository](https://github.com/skramstudios/skram-vault/issues) with the output of `skram-vault version` and `skram-vault doctor`, your operating system, and what you expected instead.
