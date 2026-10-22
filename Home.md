# Fast Lane

Fast Lane is a terminal app that watches your GitHub repositories and hands the routine work to [Claude Code](https://claude.com/claude-code): reviewing pull requests, fixing CI, bumping dependencies, answering review requests and mentions. It runs Claude in its own git worktrees, never in your checkouts, and asks you through a dialog whenever a decision is yours.

![The Events tab: open PRs, issues and alerts, what changed, and what Claude is doing about each](images/events.png)

You choose what happens on its own. Auto rules pick which PRs, issues and alerts start a session, which changes (CI failing, changes requested, a merge conflict…) resume one, and what Claude may do without asking.

## Start here

1. [Installation](Installation): what you need and how to install
2. [First steps](First-Steps): watch a repo, run Claude by hand, turn on automation
3. [The screen](The-Screen): the five tabs and every key
4. [Triggers](Triggers): the changes Fast Lane reacts to
5. [Auto rules](Auto-Rules): what runs on its own, with which prompt, model and permissions
6. [Inbox](Inbox): review requests, mentions and assignments on any repo
7. [Full auto](Full-Auto): let Claude approve, merge and fix on its own judgment
8. [Local checkouts and worktrees](Local-Checkouts-and-Worktrees): how sessions get a working copy
9. [Prompts](Prompts): the instructions Claude gets, and how to change them
10. [Recipes](Recipes): ready-made rules for common workflows
11. [Safety](Safety): what Claude can and can't do without you
12. [Configuration](Configuration): every setting in `config.json`
13. [Troubleshooting](Troubleshooting)
14. [Building from source](Building-from-Source)

## Downloads

Releases are on the [Releases page](https://github.com/drlholloway/fast-lane/releases). Current release: **0.1.1** (2026‑10‑21).

- **0.1.1** fixes a crash when the terminal is resized with the rule form or a settings editor open.
- **0.1.0** is the first release: watching repos, triggers, the inbox, auto rules with prompts, models, effort and pre-approved actions, worktrees from local checkouts, and the Rules and Settings tabs.
