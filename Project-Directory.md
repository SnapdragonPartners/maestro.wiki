# Project Directory Structure

Everything Maestro needs for a given project is stored in a single **project directory**. This directory contains configuration, mirrors, databases, logs, and all agent workspaces.

## Directory Overview

```
projectDir/
├── .maestro/           # Config, database, and logs (disposable)
├── .mirrors/           # Git repository mirrors (disposable)
├── .tmp/               # Temporary files (disposable)
├── architect-001/      # Architect agent workspace
├── coder-001/          # Coder agent workspace
├── coder-002/          # Coder agent workspace
├── pm-001/             # PM agent workspace
├── hotfix-001/         # Hotfix agent workspace
└── logs/               # Event logs
```

## Hidden Directories (Disposable)

Two hidden directories contain Maestro's operational data. **Both are entirely disposable**—if deleted, Maestro will recreate them automatically on next run.

### `.maestro/` - Configuration and State

Contains Maestro's configuration, database, and logs:

```
.maestro/
├── config.json         # Project configuration
├── maestro.db          # SQLite database (agent state, messages, history)
├── maestro.db-shm      # SQLite shared memory file
├── maestro.db-wal      # SQLite write-ahead log
├── ARCHITECT.md        # Architect system prompt overrides
├── CODER.md            # Coder system prompt overrides
└── logs/
    ├── maestro.log     # Current log file
    ├── maestro.log.1   # Rotated log file
    └── maestro.log.2   # Rotated log file
```

**Safe to delete**: Yes. Maestro will create a fresh config and database. You'll lose conversation history and agent state, but the project will work.

### `.mirrors/` - Git Repository Mirrors

Contains bare git mirrors used as a local cache for fast cloning:

```
.mirrors/
└── project-name.git/   # Bare git mirror
    ├── config
    ├── HEAD
    ├── objects/
    ├── refs/
    └── ...
```

The mirror is cloned from your remote repository once, then used as the source for all agent workspaces. This is 10-100x faster than cloning from the network each time.

**Safe to delete**: Yes. Maestro will re-clone from the remote on next run.

## Agent Work Directories (Preserve These)

Each agent gets its own workspace directory containing a full git clone:

```
coder-001/              # Complete git repository clone
├── .git/               # Full git history and objects
├── .maestro/           # Committed project settings (see below)
├── Dockerfile
├── go.mod
├── main.go
└── ... (project files)
```

**Should you preserve these?** Yes, if you want to resume work after a shutdown without losing progress. Each workspace contains uncommitted changes and in-progress work.

**What happens if deleted?** The agent will get a fresh clone from the mirror. Any uncommitted work is lost.

## The `.maestro/` Directory Inside Repositories

There are **two different** `.maestro/` directories to understand:

| Location | Purpose | Disposable? |
|----------|---------|-------------|
| `projectDir/.maestro/` | Maestro operational data (config, database, logs) | Yes |
| `projectDir/coder-001/.maestro/` | Project settings committed to the repo | **No** |

The `.maestro/` directory **inside each repository clone** contains settings that are meant to be preserved and version-controlled:

```
coder-001/.maestro/
├── MAESTRO.md          # Project documentation for agents
├── knowledge.dot       # Knowledge graph (architectural patterns)
├── Dockerfile          # Custom development container
└── ... (other project-specific configs)
```

This is where you put:
- Documentation that agents should read
- Custom Dockerfiles for the development environment
- Knowledge graph data
- Project-specific agent instructions

These files are **committed to your git repository** and shared across all clones.

## Full Example

Here's a fully populated project directory with 1 architect, 3 coders, 1 PM, and 1 hotfix agent:

```
.
├── .maestro                     # Disposable: config and database
│   ├── ARCHITECT.md
│   ├── CODER.md
│   ├── config.json
│   ├── logs
│   │   ├── maestro.log
│   │   ├── maestro.log.1
│   │   └── maestro.log.2
│   ├── maestro.db
│   ├── maestro.db-shm
│   └── maestro.db-wal
├── .mirrors                     # Disposable: git mirror cache
│   └── maestro-rc1.git
│       ├── config
│       ├── HEAD
│       ├── objects/
│       ├── refs/
│       │   ├── heads/
│       │   │   └── main
│       │   ├── pull/            # PR refs for code review
│       │   │   ├── 1/head
│       │   │   └── .../
│       │   └── tags/
│       └── ...
├── .tmp                         # Disposable: temporary files
├── architect-001                # Architect workspace
│   ├── .git/
│   ├── .maestro/
│   │   └── MAESTRO.md          # Project docs (committed to repo)
│   └── (project files)
├── coder-001                    # Coder workspace (may have uncommitted work)
│   ├── .git/
│   ├── .maestro/
│   │   └── MAESTRO.md
│   └── (project files)
├── coder-002
│   └── ...
├── coder-003
│   └── ...
├── hotfix-001                   # Hotfix coder workspace
│   └── ...
├── logs
└── pm-001                       # PM workspace
    └── ...
```

## Summary

| Directory | Contains | Disposable? | Notes |
|-----------|----------|-------------|-------|
| `.maestro/` | Config, DB, logs | Yes | Recreated automatically |
| `.mirrors/` | Bare git mirror | Yes | Re-cloned from remote |
| `.tmp/` | Temp files | Yes | Safe to delete anytime |
| `coder-NNN/` | Agent workspace | **Preserve** | Contains uncommitted work |
| `architect-NNN/` | Agent workspace | **Preserve** | Contains uncommitted work |
| `pm-NNN/` | Agent workspace | **Preserve** | Contains uncommitted work |
| `hotfix-NNN/` | Agent workspace | **Preserve** | Contains uncommitted work |
| `*/repo/.maestro/` | Project settings | **Version-controlled** | Committed to git |

## Backup and Recovery

**To back up a project**: Copy the entire project directory.

**To reset Maestro state**: Delete `.maestro/` and `.mirrors/`. Agent workspaces remain intact.

**To start completely fresh**: Delete the entire project directory. Your code is safe in the remote git repository.

**To preserve work across shutdown**: Keep the agent workspace directories (`coder-001/`, etc.). They contain full git clones with any uncommitted changes.
