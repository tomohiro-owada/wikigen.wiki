# Configuration & Environment

wikigen uses a flexible configuration system supporting both environment variables and command-line flags, with clear precedence rules. The system allows customization of GitHub authentication, Claude model selection, output directories, parallelism levels, and output language without modifying code.

This page covers the complete configuration mechanism: `.env` file parsing, environment variable loading, flag precedence, and all configurable parameters with their defaults and use cases. See [CLI Interface & Flags](CLI-Interface-and-Flags) for detailed flag documentation, and [Repository Management & Cloning](Repository-Management-and-Cloning) for authentication methods.

## Configuration Sources and Precedence

Configuration values flow through multiple sources with a clear precedence hierarchy:

```mermaid
flowchart TD
    A["1. Command-line flags<br/>highest priority"] -->|override| B["2. Environment variables<br/>from shell or .env"]
    B -->|default to| C["3. Built-in defaults<br/>lowest priority"]
    A -->|bypass| C
```

The precedence order ensures:
1. **Command-line flags** always override environment variables
2. **Environment variables** override built-in defaults
3. **Built-in defaults** apply only when no other source provides a value

Sources: [tomohiro-owada/wikigen/main.go:879-915](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

## Environment File Loading

wikigen automatically loads configuration from `.env` files in the current working directory. Two file locations are checked in order:

### File Discovery Order

```mermaid
sequenceDiagram
    participant WG as wikigen start
    participant FS as Filesystem
    participant ENV as Environment
    WG ->> FS: Check .env.local
    alt .env.local exists
        FS -->> WG: Load .env.local
        WG ->> ENV: Set env vars (if not set)
    else .env.local missing
        WG ->> FS: Check .env
        FS -->> WG: Load .env
        WG ->> ENV: Set env vars (if not set)
    end
```

The `.env.local` file takes precedence over `.env`, allowing environment-specific overrides without modifying the version-controlled `.env` file.

### File Format

The `.env` file uses key=value format with the following rules:

```
# Comments start with # and are ignored
GITHUB_TOKEN=ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

# Values are trimmed of whitespace
CLAUDE_MODEL = haiku

# Empty lines are ignored
WIKI_LANGUAGE=en

# Keys and values are case-sensitive
wiki_output_dir=./wiki-output
```

### Parsing Implementation

The file is parsed line-by-line:

1. Lines are trimmed of leading/trailing whitespace
2. Empty lines and lines starting with `#` are skipped
3. Lines are split on the first `=` character
4. Key and value are both trimmed
5. The value is only set if the key is not already in the environment (preserving existing shell variables)

Sources: [tomohiro-owada/wikigen/main.go:717-737](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

## Environment Variable Helpers

wikigen provides three helper functions for environment variable access with type conversion and defaults:

### Available Helpers

| Helper | Purpose | Example |
|--------|---------|---------|
| `envOrDefault(key, fallback)` | String with default | `envOrDefault("GITHUB_TOKEN", "")` |
| `envOrDefaultInt(key, fallback)` | Integer with default | `envOrDefaultInt("WIKI_PARALLEL", 1)` |
| `envOrDefaultBool(key, fallback)` | Boolean with default | `envOrDefaultBool("FLAG", false)` |

### Boolean Parsing Rules

The `envOrDefaultBool` function recognizes these values as `true`:
- Exact string `"true"`
- Exact string `"1"`
- Exact string `"yes"`

Any other value (including `"false"`, `"0"`, `"no"`) evaluates to `false`.

Sources: [tomohiro-owada/wikigen/main.go:692-715](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

## Configurable Parameters

### Authentication

#### GitHub Token

| Parameter | Flag | Env Variable | Default | Description |
|-----------|------|--------------|---------|-------------|
| GitHub PAT | `-token` | `GITHUB_TOKEN` | (empty) | Personal Access Token for HTTPS cloning. Empty = SSH fallback |

**Behavior**:
- If set: Uses HTTPS with token authentication for git clone
- If empty: Falls back to SSH with local SSH keys

**Example `.env`**:
```
GITHUB_TOKEN=ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

Sources: [tomohiro-owada/wikigen/main.go:906](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

### Claude Model Selection

| Parameter | Flag | Env Variable | Default | Description |
|-----------|------|--------------|---------|-------------|
| Model | `-model` | `CLAUDE_MODEL` | (empty) | Claude model variant: `haiku`, `sonnet`, `opus` |

**Behavior**:
- If empty: Claude CLI uses its default model
- If specified: Passed to Claude with `--model` flag

**Example `.env`**:
```
CLAUDE_MODEL=haiku
```

**Typical choices**:
- `haiku`: Fastest, lowest cost, best for simple codebases
- `sonnet`: Balanced speed and quality, recommended for most projects
- `opus`: Highest quality, slower, best for complex analysis

Sources: [tomohiro-owada/wikigen/main.go:907](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

### Output Location

#### Output Directory

| Parameter | Flag | Env Variable | Default | Description |
|-----------|------|--------------|---------|-------------|
| Output dir | `-o` | `WIKI_OUTPUT_DIR` | `./wiki-output` | Root directory for wiki output |

**Behavior**:
- Creates project subdirectories: `{output_dir}/{project_name}/`
- Each project's wiki is isolated in its own directory

**Example `.env`**:
```
WIKI_OUTPUT_DIR=./wiki-output
```

**Typical usage**:
- Development: `./wiki-output` (local testing)
- CI/CD: `/tmp/wiki-output` or absolute path
- Git: Add `wiki-output/` to `.gitignore` if not version-controlling output

Sources: [tomohiro-owada/wikigen/main.go:909](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

#### Clone Directory

| Parameter | Flag | Env Variable | Default | Description |
|-----------|------|--------------|---------|-------------|
| Clone dir | `-clone-dir` | `WIKI_CLONE_DIR` | `./.repos` | Directory for cloned repositories |

**Behavior**:
- Repositories are cloned to: `{clone_dir}/{owner}_{repo_name}/`
- Existing clones are updated with `git pull --ff-only` instead of re-cloning
- Each repository's clone is preserved for reuse

**Example `.env`**:
```
WIKI_CLONE_DIR=./.repos
```

**Special case**:
- With `-local` flag: Clone directory is bypassed; only the specified local directory is used

Sources: [tomohiro-owada/wikigen/main.go:910](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

### Parallelism Control

#### Repository-Level Parallelism

| Parameter | Flag | Env Variable | Default | Description |
|-----------|------|--------------|---------|-------------|
| Parallel repos | `-p` | `WIKI_PARALLEL` | `1` | Number of projects to process simultaneously |

**Behavior**:
- Repositories are processed in parallel up to this limit
- Each repository project uses a semaphore channel for concurrency control
- Higher values increase throughput but consume more resources

**Example `.env`**:
```
WIKI_PARALLEL=2
```

**Recommendations**:
- Single repo: `1` (no parallelism needed)
- 2-5 repos: `2-3` (typical CI/CD environment)
- 10+ repos: `4-6` (depends on API rate limits)

Sources: [tomohiro-owada/wikigen/main.go:912](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

#### Page-Level Parallelism

| Parameter | Flag | Env Variable | Default | Description |
|-----------|------|--------------|---------|-------------|
| Parallel pages | `-pp` | `WIKI_PAGE_PARALLEL` | `3` | Number of pages to generate simultaneously per project |

**Behavior**:
- Pages within a project are generated in parallel up to this limit
- Controlled by semaphore channel for fair resource distribution
- Progress updates show current page count and percentage

**Example `.env`**:
```
WIKI_PAGE_PARALLEL=5
```

**Recommendations**:
- Fast API responses: `3-5` (default safe value)
- Slow or rate-limited: `1-2` (to avoid timeouts)
- Powerful CI/CD: `6-10` (with monitoring)

Sources: [tomohiro-owada/wikigen/main.go:913](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

### Language Configuration

| Parameter | Flag | Env Variable | Default | Description |
|-----------|------|--------------|---------|-------------|
| Language | `-lang` | `WIKI_LANGUAGE` | `ja` | Output language code |

**Supported languages**:

| Code | Language |
|------|----------|
| `en` | English |
| `ja` | Japanese (日本語) |
| `zh` | Mandarin Chinese (中文) |
| `zh-tw` | Traditional Chinese (繁體中文) |
| `es` | Spanish (Español) |
| `kr` | Korean (한국어) |
| `vi` | Vietnamese (Tiếng Việt) |
| `pt-br` | Brazilian Portuguese (Português Brasileiro) |
| `fr` | French (Français) |
| `ru` | Russian (Русский) |

**Example `.env`**:
```
WIKI_LANGUAGE=en
```

**Behavior**:
- Language code is passed to Claude prompts
- Affects system prompt instructions and documentation content
- Unsupported codes default to English

Sources: [tomohiro-owada/wikigen/main.go:908](https://github.com/tomohiro-owada/wikigen/blob/main/main.go), [tomohiro-owada/wikigen/main.go:364-376](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

## Example Configuration Files

### Minimal .env

```
# Minimal setup — uses defaults for everything else
GITHUB_TOKEN=ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

This configuration:
- Authenticates to GitHub via PAT
- Uses Claude's default model
- Outputs to `./wiki-output`
- Processes 1 repository at a time
- Generates 3 pages in parallel per repository
- Outputs in Japanese (default)

### Development .env

```
# Development: local testing, fast iteration
CLAUDE_MODEL=haiku
WIKI_LANGUAGE=en
WIKI_OUTPUT_DIR=./wiki-output
WIKI_CLONE_DIR=./.repos
WIKI_PARALLEL=1
WIKI_PAGE_PARALLEL=3
```

This configuration:
- Uses Haiku for speed (cheaper)
- Outputs in English for easier reading
- No parallel processing (simpler debugging)
- Files cloned to `.repos` for inspection

### Production GitHub Actions .env

```
# Production: CI/CD with multiple repos, optimized parallelism
CLAUDE_MODEL=sonnet
WIKI_LANGUAGE=en
WIKI_OUTPUT_DIR=/tmp/wiki-output
WIKI_CLONE_DIR=/tmp/.repos
WIKI_PARALLEL=3
WIKI_PAGE_PARALLEL=5
```

This configuration:
- Uses Sonnet for quality
- Processes 3 repository projects in parallel
- Generates 5 pages per project simultaneously
- Uses temporary directories (cleaned up after)
- GitHub token from secrets (not in `.env`)

## Flag Precedence in Detail

When the same parameter is specified in multiple places, the order of priority is:

```mermaid
flowchart TD
    A["Command-line flag<br/>-model haiku"] -->|wins| B["Env variable<br/>CLAUDE_MODEL=sonnet"]
    B -->|wins| C["Builtin default<br/>empty/none"]
    A -->|always highest| C
```

**Example scenario**: Running with `-model opus` when `CLAUDE_MODEL=haiku` is set in `.env`:
- CLI flag `-model opus` is used (highest priority)
- The environment variable `CLAUDE_MODEL=haiku` is ignored
- Result: Opus model is selected

Sources: [tomohiro-owada/wikigen/main.go:879-915](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

## Environment Variable Loading Workflow

The complete initialization sequence:

```mermaid
sequenceDiagram
    participant M as main()
    participant LF as loadEnvFile()
    participant FS as .env/.env.local
    participant E as os.Getenv()
    participant F as flag.Parse()

    M ->> LF: Call loadEnvFile()
    LF ->> FS: Check .env.local
    alt File exists
        FS -->> LF: Read file
        LF ->> E: os.Setenv() for each line
        Note over E: Only if env var not set
    end
    LF ->> FS: Check .env
    FS -->> LF: Read file
    LF ->> E: os.Setenv() for each line
    LF -->> M: Complete
    M ->> F: flag.Parse()
    Note over F: CLI flags override<br/>environment variables
    F -->> M: Flags ready
```

1. **loadEnvFile()** is called first (line 880)
2. `.env.local` is checked; if it exists, parsed and applied
3. `.env` is checked; if it exists, parsed and applied
4. **flag.Parse()** is called to process CLI arguments
5. **envOrDefault** helpers are called for each parameter
6. CLI flags override everything; `os.Getenv()` returns env vars; defaults are used if empty

Sources: [tomohiro-owada/wikigen/main.go:880-915](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

## Configuration Validation

wikigen validates configuration early in execution:

### Claude CLI Validation

Before processing any repositories, wikigen checks that the Claude CLI is available and executable:

```go
if _, err := exec.LookPath(claudePath); err != nil {
    fmt.Fprintf(os.Stderr, "Error: claude CLI not found. Install from https://claude.ai/claude-code\n")
    os.Exit(1)
}
```

This ensures all prerequisites are met before time-consuming operations begin.

Sources: [tomohiro-owada/wikigen/main.go:934-937](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

### Repository Input Validation

Repository specifications are validated before cloning. See [Input Validation & Security](Input-Validation-and-Security) for complete details on format, path traversal, and injection detection.

## Special Configuration Modes

### Local Directory Mode

The `-local` flag enables using a local directory instead of cloning:

```bash
./wikigen -local /path/to/repo
```

**Behavior**:
- Skips Git cloning entirely
- Uses the specified directory directly
- Positional arguments become project names (not repositories)
- Useful for local development or already-cloned repos

Sources: [tomohiro-owada/wikigen/main.go:903](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

### Dry-Run Mode

The `-dry-run` flag determines structure without generating pages:

```bash
./wikigen -dry-run -f repos.txt
```

**Behavior**:
- Clones repositories normally
- Runs structure determination via Claude
- Skips page generation (saves time and resources)
- Returns planned page count without creating files

Sources: [tomohiro-owada/wikigen/main.go:901](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

## GitHub Actions Environment Configuration

In GitHub Actions CI/CD, configuration is split between:

1. **Secrets** (for sensitive values):
   - `GITHUB_TOKEN` — GitHub authentication
   - `CLAUDE_CODE_OAUTH_TOKEN` — Claude authentication

2. **Environment variables** (in workflow):
   - `-lang en` — output language
   - `-model haiku` — model selection
   - `-p 3` — parallelism flags

Example workflow:

```yaml
- name: Generate wiki
  env:
    CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
  run: |
    ./wikigen \
      -lang en \
      -pp 3 \
      -model haiku \
      -token "${{ secrets.GITHUB_TOKEN }}" \
      owner/repo
```

See [GitHub Actions Integration](GitHub-Actions-Integration) for complete workflow examples.

Sources: [tomohiro-owada/wikigen/README.md:220-276](https://github.com/tomohiro-owada/wikigen/blob/main/README.md)

## Configuration Reference Summary

Quick lookup table for all environment variables and defaults:

| Parameter | CLI Flag | Env Variable | Type | Default |
|-----------|----------|--------------|------|---------|
| Repos file | `-f` | - | string | - |
| Repos list | `-r` | - | string | - |
| GitHub token | `-token` | `GITHUB_TOKEN` | string | (empty/SSH) |
| Claude model | `-model` | `CLAUDE_MODEL` | string | (default) |
| Language | `-lang` | `WIKI_LANGUAGE` | string | `ja` |
| Output dir | `-o` | `WIKI_OUTPUT_DIR` | string | `./wiki-output` |
| Clone dir | `-clone-dir` | `WIKI_CLONE_DIR` | string | `./.repos` |
| Repo parallelism | `-p` | `WIKI_PARALLEL` | int | `1` |
| Page parallelism | `-pp` | `WIKI_PAGE_PARALLEL` | int | `3` |
| Dry run | `-dry-run` | - | bool | `false` |
| Retry failed | `-retry` | - | bool | `false` |
| JSON output | `-json` | - | bool | `false` |
| Local directory | `-local` | - | string | - |

## Best Practices

1. **Version control `.env` but not `.env.local`**: Commit `.env` with defaults; use `.env.local` for secrets
2. **Use environment variables in CI/CD**: Pass sensitive values via secrets, not hardcoded in config
3. **Start with defaults**: Only override what's necessary for your use case
4. **Test parallelism gradually**: Start with `-p 1 -pp 3`, increase gradually while monitoring
5. **Monitor API rate limits**: If using rate-limited APIs, reduce parallelism settings
6. **Use `-dry-run` first**: Preview structure before generating all pages

## Related Pages

- [CLI Interface & Flags](CLI-Interface-and-Flags) — Complete command-line flag reference
- [Repository Management & Cloning](Repository-Management-and-Cloning) — Git authentication and cloning strategy
- [GitHub Actions Integration](GitHub-Actions-Integration) — Automated wiki generation via CI/CD
- [Input Validation & Security](Input-Validation-and-Security) — Configuration validation and security measures
