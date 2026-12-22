# lazygithub

A patch for [lazygit](https://github.com/jesseduffield/lazygit) that adds a "Pull requests" tab to the branches panel for GitHub remotes.

Each tag of this repo matches the lazygit tag its patch applies to. Tag `v0.66.3` pins the `lazygit` submodule to lazygit `v0.66.3`.

## Requirements

- `gh`, authenticated, to list pull requests
- [`leaf`](https://leaf.rivolink.mg/), to render pull request descriptions

## Build from source

```sh
git clone --branch v0.66.3 https://github.com/<owner>/lazygithub
cd lazygithub
make setup patch
cd lazygit && go build
```

## Nix

The overlay patches `lazygit` from your nixpkgs. That nixpkgs must ship the lazygit version of the tag you use.

```nix
inputs.lazygithub.url = "github:<owner>/lazygithub/v0.66.3";
inputs.lazygithub.inputs.nixpkgs.follows = "nixpkgs";

nixpkgs.overlays = [ inputs.lazygithub.overlays.default ];
```

`nix run github:<owner>/lazygithub/v0.66.3` runs it with the nixpkgs locked in this repo.

## Configuration

```yaml
git:
  pullRequests:
    enabled: true
    filter: "is:open review-requested:@me"
    style: "forest"
    progressStyle: "braille"
```

| Key | Values | Default |
| --- | --- | --- |
| `git.pullRequests.enabled` | `true`, `false`. `false` stops all pull request requests and leaves the tab empty | `true` |
| `git.pullRequests.filter` | A GitHub web search filter, for example `is:open review-requested:@me` | `is:open` |
| `git.pullRequests.style` | The leaf theme for pull request details: `arctic`, `forest`, `ocean`, `solarized-dark`, or a path to a TOML theme file. Empty uses leaf's own config | `""` |
| `git.pullRequests.progressStyle` | The progress bar of running checks: `blocks` (`████░░░░░░`), `slanted` (`▰▰▰▰▱▱▱▱▱▱`), `braille` (`⣿⣿⣿⣿⡇⣀⣀⣀⣀⣀`) or `ascii` (`[####------]`) | `blocks` |

A `gui.sidePanels` setting of your own replaces the default panels. Add `pullRequests` to one of its panels to show the tab, for example `[branches, pullRequests, remotes, tags]`.

## Keybindings

The keys are lazygit's defaults. Rebinding the lazygit key in the second column moves the action with it.

Pull requests tab:

| Key | lazygit key | Action |
| --- | --- | --- |
| `<space>` | `universal.select` | Check out the pull request branch |
| `<enter>` | `universal.goInto` | View the commits the pull request adds to its base branch |
| `e` | `universal.edit` | Open the description and comments in the editor |
| `p` | `universal.pull` | Refresh the pull request details |
| `r` | `files.refreshFiles` | Refresh only the checks |
| `=` | `files.expandAll` | Fold or unfold the checks, hidden comments and collapsed sections |
| `f` | `branches.fastForward` | Refresh the pull request list |
| `c` | `files.commitChanges` | Add a comment |
| `C` | `files.commitChangesWithEditor` | Add a comment in the editor |
| `a` | `files.toggleStagedAll` | Review: approve or request changes |
| `m` | `universal.createRebaseOptionsMenu` | Merge, with the methods the repository allows |
| `u` | `branches.setUpstream` | Update the branch with its base, by merge or rebase. The details show when the branch is behind |
| `o` | `branches.createPullRequest` | Open in the browser, after a confirmation |
| `G` | `branches.openPullRequestInBrowser` | Open in the browser |
| `<c-y>` | `branches.copyPullRequestURL` | Copy the pull request URL |

The checks are folded into one row per workflow, with a progress bar of its finished jobs, and `=` shows them all. For one minute after the details load or `r` refreshes the checks, they update every 2 seconds without reloading the rest of the details. Selecting another pull request or panel stops the updates. `⏳` marks running checks and `🕒` those that have not started. Unfolded GitHub Actions jobs show a progress bar of their finished steps. Failed checks come first, then running and waiting ones, and 🔒 marks the checks required to merge.

Custom commands bind to the tab with `context: 'pullRequests'`. `{{.SelectedPullRequest}}` has the fields `Number`, `Title`, `Url`, `State`, `Author`, `HeadRefName` and `HeadOwner`:

```yaml
customCommands:
  - key: "<c-o>"
    context: "pullRequests"
    command: "gh pr checks {{.SelectedPullRequest.Number}} --watch"
    output: terminal
```

Focused diff of a pull request commit, or of a file in it (`0` from the commits or files panel):

| Key | lazygit key | Action |
| --- | --- | --- |
| `c` | `files.commitChanges` | Comment on the selected lines |
| `C` | `files.commitChangesWithEditor` | Comment on the selected lines in the editor |

## Porting to a new lazygit tag

```sh
git -C lazygit fetch --tags origin
git -C lazygit checkout vX.Y.Z
make patch            # resolve conflict markers by hand
make diff
make unpatch
git add lazygit pr-tab.patch && git commit && git tag vX.Y.Z
```

Bump `nixpkgs` in `flake.nix` to a revision that ships lazygit `vX.Y.Z`.
