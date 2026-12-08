# Super Copy (Archived)

A CLI tool for deploying files from registered sources to registered destinations, with tracking, re-sync, and ghost support (remove and restore tracked files).

Designed for single-user, local workflows: dotfiles, config files, Claude Code agents, or any asset you distribute across machines and projects.

**NOTE:** this repository is archived. Its main purpose is now covered by [Coding Agent Deployer](https://github.com/gsscoder/coding-agent-deployer). Cloning and forking remain possible, but pull requests are not possible.

![Demo](docs/demo.gif)

## Why?

I maintain a set of [Claude Code agent definitions](https://github.com/gsscoder/claude-coding-agents) and reuse them across many projects — but every agent loaded eats context tokens, even when unused. I needed a way to make agents appear and disappear on demand without losing them. That's **ghost/unghost**: remove a tracked file (cached) when you don't need it, restore it instantly when you do.

## Install

```sh
npm install -g @kzer0x/scopy
```

## Quickstart

```sh
# Register Claude Code agents repo and a project-level destination
scopy source add cc-agents https://github.com/gsscoder/claude-coding-agents/agents
scopy dest add my-project /path/to/your/project/.claude/agents

# Sync all implement agents
scopy sync cc-agents/implement/*.md my-project

# Re-sync after upstream updates
scopy resync my-project
```

## Ghost: make files disappear (and reappear)

Loaded agents you're not using right now still cost context tokens. `ghost` removes a tracked file from its destination (caching it first), `unghost` restores it — same command, toggled.

```sh
# Find a file's index, then ghost by index, filename, or wildcard
scopy log my-project
scopy ghost my-project 6
scopy ghost my-project task-builder.md
scopy ghost my-project task-*

# Or go interactive — all destinations and files in one grouped view
scopy ghost
```

## How it works

Register sources (GitHub repos or local directories) and destinations (local directories), then sync files between them. GitHub sources are fetched directly via the GitHub API — no local Git installation required. Every copy is tracked so you can re-sync, inspect history, or ghost files without losing the originals.

Destinations are always flat: however a file is matched — single path, glob, or `**`, nested or not — it lands at the destination root by basename, never replicating source directory structure. On resync, files no longer found in the source are untracked automatically (warned, not errored); add `--clean` to also delete them from the destination.

## Commands

```sh
# Sources
scopy source add <name> <url|path>   # register a git repo or local directory
scopy source remove <name>           # remove a registered source
scopy source rename <old> <new>      # rename a registered source
scopy source list                    # list registered sources

# Destinations
scopy dest add <name> <path>         # register a local directory
scopy dest remove <name>             # remove a registered destination
scopy dest rename <old> <new>        # rename a registered destination
scopy dest list                      # list registered destinations

# Sync
scopy sync <source>[/<glob>] <dest>  # copy files; existing files → interactive overwrite selector
scopy sync ... --force               # overwrite all without prompting
scopy sync ... --dry-run             # preview files without copying
scopy sync ... --branch <name>       # fetch a git source from a branch instead of the default
scopy resync <dest>                  # re-copy all tracked files from their original sources
scopy resync <dest> --clean          # also delete destination files no longer present in source
scopy resync <dest> --dry-run        # preview without changes
scopy resync <dest> --unghost        # restore ghosted files from cache
scopy resync <dest> --branch <name>  # fetch git sources from a branch instead of the default

# History & state
scopy log [dest]                     # show copy history grouped by destination
scopy ghost [dest] [selector]        # toggle file(s) ghosted/present; no args → interactive grouped view
scopy purge log <dest|*>             # remove log entries (asks confirmation)
scopy purge log <dest|*> --force     # remove log entries without prompting
scopy purge log <dest|*> --dry-run   # show what would be removed

# Config & info
scopy config [key] [value]           # get or set preferences (e.g. sync.allowOverwrite)
scopy info                           # show version, config path, register path
```

## Requirements

- Node.js >= 20

## License

MIT © [koder0x](https://github.com/gsscoder)
