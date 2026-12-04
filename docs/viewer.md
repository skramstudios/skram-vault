# The ticket graph and viewer

`skram-vault graph` prints which open tickets wait on which, and `skram-vault tui` lets you walk the same graph in a terminal. Both read the tickets' `blocked_by` lists and write nothing. Like every read, they pull the vault's remote first when your copy is stale.

## The graph

`graph` reports a scope's open tickets with three things the plain list leaves out:

- **State**: `blocked` (an open blocker remains), `in_progress` (claimed), `ready` (status `ready-for-agent`) or `needs_you` (any other open status, such as `needs-triage` or `ready-for-human`). The first rule that matches wins, so a claimed ticket with an open blocker reads `blocked`. `ready` and `needs_you` together are the [frontier](vault-shape.md#tickets).
- **Depth**: the longest chain of open blockers before the ticket. A ticket at depth 0 can start now, and one at depth 2 waits on two rounds of work.
- **Unblocks**: the tickets that list it in `blocked_by`. The JSON adds how many other open blockers each of those still waits on.

```console
$ skram-vault graph api S-1
ID   STATE    DEPTH  TITLE                            UNBLOCKS
T-3  ready    0      Totals column in the cart table  T-4
T-4  blocked  1      Cart totals endpoint             T-5, T-6
T-5  blocked  2      Show server totals
T-6  blocked  2      Checkout copy for discounts
```

The scope is the argument:

```bash
skram-vault graph                  # the namespace covering the current directory
skram-vault graph api              # every open ticket in a namespace
skram-vault graph api S-1          # one spec's tickets
skram-vault graph api T-5          # one ticket, every open blocker behind it, and what waits on it
skram-vault graph --all            # every namespace; ids read <namespace>/T-n
skram-vault graph api --closed     # closed tickets too, with no depth
skram-vault graph api S-1 --json   # the same report for an agent
```

A blocker outside the scope, in another spec or namespace, appears as a stub: its id and title, marked `[stub]`. The chain never ends at a ticket you cannot see, and depth is counted across every namespace.

A cycle of `blocked_by` links is marked `[cycle]`, and no ticket in it can start. Break it by removing one link with `skram-vault ticket set <namespace> T-n --blocked-by <ids>`, which replaces the whole list. The same command fixes any blocker the graph shows wrong.

## The viewer

`tui` takes the same scope as `graph` and needs a terminal:

| Command | Opens |
| --- | --- |
| `skram-vault tui api T-5` | Focus on one ticket |
| `skram-vault tui api S-1` | the Map of a spec |
| `skram-vault tui api`, or `tui` inside a covered checkout | the Map of a namespace, one band per spec |
| `skram-vault tui --all` | the Map of every namespace |
| `skram-vault tui` anywhere else | the namespace picker |

**Focus** shows one ticket with its status, spec, assignee and depth, between its open blockers and the tickets it unblocks. Each ticket it unblocks is marked "free once this closes" or "waits on N more". Those marks show which close frees the most work.

**The Map** lays a scope's open tickets out in columns by depth, one line each. Only the ticket under the cursor draws lines: to what it waits on (`◂`) and to what waits on it (`▸`). A busy spec stays readable that way. A namespace's Map groups its tickets into bands: one per spec, and one for tickets that serve no spec. Each band has its own columns and counts. Fold the bands you are not working on to see the rest.

### Keys

| Key | What it does |
| --- | --- |
| `j` `k` `h` `l`, arrows | move |
| `Enter` | open Focus on the ticket under the cursor; in Focus, re-centre on a neighbour, in another namespace too |
| `Esc` | go back one move; in a picker, close it first |
| `m` | from Focus, the Map of the ticket's spec |
| `u` | from a spec's Map, up to its namespace |
| `a` | every namespace, and back to the namespace under the cursor |
| `Space` | fold or unfold the band under the cursor to one line with its counts |
| `f` | cycle a state filter: all, `ready`, `needs_you`, `in_progress` |
| `c` | show or hide closed tickets, dimmed, in their own column |
| `/` | a picker: find a namespace, open spec or ticket by id or title |
| `n`, `s` | pick a namespace, or an open spec of the current one |
| `p` | read the ticket in `$PAGER`, or `less` when it is unset |
| `y` | copy the ticket's id to the clipboard (`pbcopy`, `wl-copy`, `xclip` or `xsel`) |
| `q` | quit |

While a picker is open every printable key types into it, `q` and `n` included. The filter hides tickets but leaves the header's counts as those of the whole scope.

### Staying current

The viewer checks the ticket files every 2 seconds and redraws when one changes, with the cursor kept on the same ticket. It pulls the vault's remote in the background whenever the last pull is older than `vault.sync.read_window` (default 60 seconds, set in [the `vault:` block](vault-shape.md#the-vault-block)). If a pull fails, one line at the foot of the screen says how old your copy is. `--no-sync` keeps it off the remote, and it still sees local changes.

The glyphs come from `vault.icons`, in the same block. Set `nerd` if your terminal has a [Nerd Font](https://www.nerdfonts.com). The default, `unicode`, needs none.
