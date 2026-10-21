# Building from source

You need Go 1.26.7 or later, plus the GitHub CLI and Claude Code to run it.

```sh
git clone https://github.com/drlholloway/fast-lane.git
cd fast-lane
go build -o fast-lane .
./fast-lane
```

A build from a checkout reports its version as the commit and date, such as `dev (ea0a369, 2026-10-21)`, with `modified` if the checkout had uncommitted changes. A build of a tagged commit reports the tag. To set it explicitly:

```sh
go build -ldflags "-X github.com/drlholloway/fast-lane/internal/version.Version=v0.2.0" -o fast-lane .
```

## Tests

```sh
go test -race ./...
```

The tests need `git` on your `PATH`; they create throwaway repositories to test worktrees. They never touch GitHub, your config, or your code folders. Claude Code is played by a stand-in.

## Layout

| Package | Role |
| --- | --- |
| `main.go` | Flags, wiring, start-up |
| `internal/tui` | The terminal interface, built with [Bubble Tea](https://github.com/charmbracelet/bubbletea): tabs, dialogs, the rules editor and settings |
| `internal/claude` | Session manager: runs `claude -p` in stream-json mode, answers its permission requests through the TUI, worktrees |
| `internal/github` | REST and GraphQL client built on [go-gh](https://github.com/cli/go-gh) (so it uses `gh`'s login), change detection, the notifications inbox |
| `internal/auto` | Matches items and triggers to auto rules and decides what auto-runs |
| `internal/config` | Settings, rules, actions, validation |
| `internal/prompt` | Built-in prompts and Claude's system prompt |
| `internal/state` | What Fast Lane has seen, fired and run, saved between runs |
| `internal/local` | Finds local checkouts in the code folders |
| `internal/doctor` | Prerequisite checks for the Settings tab |
| `internal/version` | Works out the version from the build |

## Releasing

Tag the commit and push the tag; `go install …@latest` and the About section pick it up.

```sh
git tag -a v0.2.0 -m "Fast Lane v0.2.0"
git push origin v0.2.0
```
