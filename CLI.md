# CLI Reference

The `maestro` binary accepts the following command-line switches:

## Basic Options

| Flag | Default | Description |
|------|---------|-------------|
| `-projectdir <path>` | `.` (current directory) | Project directory where Maestro will operate. The `.maestro` folder containing config and database will be created here. |
| `-version` | - | Show version information (version, commit hash, build date) and exit. |

## Session Management

| Flag | Default | Description |
|------|---------|-------------|
| `-continue` | `false` | Resume from the most recent shutdown session. Maestro will look for sessions with 'shutdown' status and restore agent state. |

## Git Integration

| Flag | Default | Description |
|------|---------|-------------|
| `-git-repo <url>` | - | Git repository URL (HTTPS format). Overrides the `git.repo_url` setting in config.json. |
| `-spec-file <path>` | - | Path to a specification file to use for the session. |

## Web UI

| Flag | Default | Description |
|------|---------|-------------|
| `-nowebui` | `false` | Disable the web UI even if enabled in config. Useful for headless or CI environments. |

## Logging

| Flag | Default | Description |
|------|---------|-------------|
| `-tee` | `false` | Output logs to both console and file. By default, logs are written to file only (in `.maestro/logs/`). |

## Airplane Mode (Offline Operation)

| Flag | Default | Description |
|------|---------|-------------|
| `-airplane` | `false` | Run in airplane mode (offline). Uses local Gitea for git operations and Ollama for LLM inference instead of cloud services. |
| `-sync` | `false` | Sync offline changes from local Gitea to GitHub and exit. Only works after running in airplane mode. |
| `-sync-dry-run` | `false` | Preview sync without making changes. Use with `-sync` to see what would be pushed. |

## Usage Examples

### Basic Usage

Start Maestro in the current directory:
```bash
maestro
```

Start Maestro in a specific project directory:
```bash
maestro -projectdir /path/to/project
```

### Session Management

Resume a previous session:
```bash
maestro -continue
```

### Offline Development

Run in airplane mode (no internet required):
```bash
maestro -airplane
```

Sync changes back to GitHub after working offline:
```bash
maestro -sync
```

Preview what would be synced:
```bash
maestro -sync -sync-dry-run
```

### Development and Debugging

Run with console logging enabled:
```bash
maestro -tee
```

Run without web UI:
```bash
maestro -nowebui
```

Check version:
```bash
maestro -version
```

## Exit Codes

| Code | Meaning |
|------|---------|
| `0` | Success |
| `1` | Error (check stderr for details) |

## Environment Variables

Maestro reads the following environment variables for API credentials:

| Variable | Description |
|----------|-------------|
| `ANTHROPIC_API_KEY` | API key for Anthropic (Claude) models |
| `OPENAI_API_KEY` | API key for OpenAI (GPT) models |
| `GOOGLE_GENAI_API_KEY` | API key for Google (Gemini) models |
| `GITHUB_TOKEN` | GitHub personal access token for git operations |
| `OLLAMA_HOST` | Ollama server URL (default: `http://localhost:11434`) |
| `MAESTRO_PASSWORD` | Password for WebUI authentication |

These can also be stored in an encrypted secrets file (`.maestro/secrets.enc`) for better security.
