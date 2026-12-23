# lazygithub

A patch for [lazygit](https://github.com/jesseduffield/lazygit) that adds a "PR(gh)" tab with the pull requests and workflows of the repository to the branches panel, for GitHub remotes.

Each tag of this repo matches the lazygit tag its patch applies to. Tag `v0.66.3` pins the `lazygit` submodule to lazygit `v0.66.3`.

## Screenshots

The pull requests of the repository, with its workflows below them:

![The PR(gh) tab with pull requests in the upper half and workflows in the lower half](docs/list.png)

A selected pull request, with its checks and description:

![The checks and description of a pull request](docs/pull-request.png)

The commits of that pull request, after `<enter>`, with the workflows still below them:

![The commits of a pull request and the diff of the selected one](docs/pull-request-commits.png)

A run of a workflow, with its jobs, steps and logs, after `<enter>` on the workflow and `=` to unfold the steps:

![The jobs, steps and logs of a workflow run](docs/workflow-run.png)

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
| `git.pullRequests.enabled` | `true`, `false`. `false` stops all requests for pull requests and workflows, and leaves the tab empty | `true` |
| `git.pullRequests.filter` | A GitHub web search filter, for example `is:open review-requested:@me` | `is:open` |
| `git.pullRequests.style` | The leaf theme for pull request details: `arctic`, `forest`, `ocean`, `solarized-dark`, or a path to a TOML theme file. Empty uses leaf's own config | `""` |
| `git.pullRequests.progressStyle` | The progress bar of running checks and jobs: `blocks` (`████░░░░░░`), `slanted` (`▰▰▰▰▱▱▱▱▱▱`), `braille` (`⣿⣿⣿⣿⡇⣀⣀⣀⣀⣀`) or `ascii` (`[####------]`) | `blocks` |

A `gui.sidePanels` setting of your own replaces the default panels. Add `pullRequests` to one of its panels to show the tab, for example `[branches, pullRequests, remotes, tags]`.

## Keybindings

The keys are lazygit's defaults. Rebinding the lazygit key in the second column moves the action with it.

Pull requests, the upper half of the tab:

| Key | lazygit key | Action |
| --- | --- | --- |
| `<tab>` | `universal.togglePanel` | Switch to the workflows |
| `<space>` | `universal.select` | Check out the pull request branch |
| `<enter>` | `universal.goInto` | View the commits the pull request adds to its base branch, in place of the pull requests. `<tab>` still switches to the workflows and back, and `<esc>` goes back |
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

Workflows, the lower half of the tab. The main view shows the latest run of the selected workflow, with the log of each step below its jobs:

| Key | lazygit key | Action |
| --- | --- | --- |
| `<tab>` | `universal.togglePanel` | Switch to the upper half, with the pull requests, or the commits or files opened from one |
| `<enter>` | `universal.goInto` | View the last 50 runs of the workflow, in place of the workflows |
| `n` | `universal.new` | Start the workflow on a branch. Its inputs open in the editor first, and a confirmation shows them before anything starts |
| `d` | `universal.remove` | Cancel the latest run, after a confirmation |
| `r` | `files.refreshFiles` | Refresh the run in the main view |
| `=` | `files.expandAll` | Fold or unfold the steps of the jobs and their logs. A folded log shows the last 10 lines of a step, or 50 of a failed one, and an unfolded log the last 2,000 |
| `f` | `branches.fastForward` | Refresh the list of workflows |
| `o` | `branches.createPullRequest` | Open in the browser, after a confirmation |

Runs of a workflow. The main view shows the selected run, with its logs:

| Key | lazygit key | Action |
| --- | --- | --- |
| `<tab>` | `universal.togglePanel` | Switch to the upper half, and back to the runs |
| `<esc>` | `universal.return` | Back to the workflows |
| `n` | `universal.new` | Rerun the failed jobs or all jobs, after a confirmation |
| `d` | `universal.remove` | Cancel the run, after a confirmation |
| `r`, `=`, `o` | | As for the workflows |
| `f` | `branches.fastForward` | Refresh the list of runs |

`▶` marks the workflows that can be started by hand. Disabled workflows and skipped runs and jobs are gray.

While the tab has the focus, the workflows and runs refresh every 10 seconds. The run in the main view also updates every 2 seconds for the first minute, and then every 10 seconds until it ends. The logs start with failed jobs, and otherwise with the newest jobs and steps. The lines within a step keep their order. GitHub provides the log of a job only after the job ends, and does not name the steps in it, so a line within the first second of a step may show under the step before. When the panel is too low for both halves, it shows the one used last. Only workflows with a `workflow_dispatch` trigger on the chosen branch can be started.

Custom commands bind to the pull requests with `context: 'pullRequests'`. `{{.SelectedPullRequest}}` has the fields `Number`, `Title`, `Url`, `State`, `Author`, `HeadRefName` and `HeadOwner`:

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
