# Configuration & Environment Variables

Configuration in wikigen is managed through a three-tier system: default values, environment variables loaded from `.env` files, and command-line flags. This page documents all configuration options, how they work, their default values, and the precedence rules that determine which value takes effect.

## Overview

wikigen provides flexible configuration through three mechanisms:

1. **Default Values** — Hard-coded fallbacks for all options
2. **Environment Variables** — Loaded from `.env` and `.env.local` files
3. **CLI Flags** — Command-line arguments that override all other sources

The precedence order is: **CLI flags > environment variables > defaults**.

This design allows configuration through environment variables in CI/CD environments (such as GitHub Actions), while still permitting command-line overrides for manual execution.

## Configuration Files

### .env File Format

wikigen automatically loads configuration from two files (in order):
- `.env` — Primary configuration file
- `.env.local` — Local overrides (optional, useful for personal settings)

Both files use the standard format: `KEY=value`, with support for comments starting with `#`.

```ini
# GitHub Personal Access Token (optional — if empty, SSH is used)
GITHUB_TOKEN=ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

# Claude model (optional: haiku, sonnet, opus)
CLAUDE_MODEL=haiku

# Output language (default: ja)
WIKI_LANGUAGE=en

# Parallel repos (default: 1)
WIKI_PARALLEL=2

# Parallel pages per repo (default: 3)
WIKI_PAGE_PARALLEL=5

# Output directory (default: ./wiki-output)
WIKI_OUTPUT_DIR=./wiki-output

# Clone directory (default: ./.repos)
WIKI_CLONE_DIR=./.repos
```

Sources: [main.go:719-739](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L719-L739)

### File Loading Logic

The `loadEnvFile()` function handles loading both `.env` and `.env.local`:

```go
func loadEnvFile() {
	for _, path := range []string{".env", ".env.local"} {
		data, err := os.ReadFile(path)
		if err != nil {
			continue
		}
		for _, line := range strings.Split(string(data), "\n") {
			line = strings.TrimSpace(line)
			if line == "" || strings.HasPrefix(line, "#") {
				continue
			}
			if k, v, ok := strings.Cut(line, "="); ok {
				k = strings.TrimSpace(k)
				v = strings.TrimSpace(v)
				if os.Getenv(k) == "" {
					os.Setenv(k, v)
				}
			}
		}
	}
}
```

**Important**: If an environment variable is already set in the shell environment (e.g., `export GITHUB_TOKEN=...`), the value in `.env` files is ignored. This allows environment variables set by the shell to take priority over file-based configuration.

Sources: [main.go:719-739](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L719-L739)

## Environment Variables Reference

The following environment variables control wikigen's behavior:

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `GITHUB_TOKEN` | string | (empty = SSH) | GitHub Personal Access Token for HTTPS clone authentication. If empty, SSH is used |
| `CLAUDE_MODEL` | string | (none) | Claude model to use: `haiku`, `sonnet`, or `opus`. If not specified, default API model is used |
| `WIKI_LANGUAGE` | string | `ja` | Output language for generated wiki. Supported: `ja`, `en`, `zh`, `zh-tw`, `es`, `kr`, `vi`, `pt-br`, `fr`, `ru` |
| `WIKI_PARALLEL` | integer | `1` | Number of repositories to process in parallel. Higher values process multiple repos concurrently |
| `WIKI_PAGE_PARALLEL` | integer | `3` | Number of wiki pages to generate in parallel per repository. Higher values speed up page generation |
| `WIKI_OUTPUT_DIR` | string | `./wiki-output` | Directory where generated wiki files are written |
| `WIKI_CLONE_DIR` | string | `./.repos` | Directory where repositories are cloned for analysis |

Sources: [.env.example:1-20](https://github.com/tomohiro-owada/wikigen/blob/main/.env.example), [main.go:908-915](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L908-L915)

### Example Configuration

A typical `.env` file for CI/CD environments:

```bash
# Use the GitHub token from CI secrets
GITHUB_TOKEN=${{ secrets.GITHUB_TOKEN }}

# Use haiku for faster generation in CI
CLAUDE_MODEL=haiku

# Generate in English
WIKI_LANGUAGE=en

# Increase parallelism for CI resources
WIKI_PARALLEL=4
WIKI_PAGE_PARALLEL=5

# Output to a standard location
WIKI_OUTPUT_DIR=./wiki-output
```

## CLI Flags Reference

All command-line flags and their corresponding environment variables:

| Flag | Env Variable | Default | Description |
|------|--------------|---------|-------------|
| `-f FILE` | — | — | Read repository list from file (one per line) |
| `-r REPOS` | — | — | Comma-separated list of repositories (e.g., `owner/repo1,owner/repo2`) |
| `-token TOKEN` | `GITHUB_TOKEN` | (empty = SSH) | GitHub PAT. If empty, SSH authentication is used |
| `-model MODEL` | `CLAUDE_MODEL` | — | Claude model (haiku, sonnet, opus) |
| `-lang LANGUAGE` | `WIKI_LANGUAGE` | `ja` | Output language (ja, en, zh, zh-tw, es, kr, vi, pt-br, fr, ru) |
| `-o DIRECTORY` | `WIKI_OUTPUT_DIR` | `./wiki-output` | Output directory for generated wiki |
| `-clone-dir DIRECTORY` | `WIKI_CLONE_DIR` | `./.repos` | Directory for cloned repositories |
| `-p COUNT` | `WIKI_PARALLEL` | `1` | Number of parallel repositories |
| `-pp COUNT` | `WIKI_PAGE_PARALLEL` | `3` | Number of parallel pages per repository |
| `-claude PATH` | — | `claude` | Path to claude CLI binary |
| `-log FILE` | — | (stderr) | Log file path. If empty, logs go to stderr |
| `-retry` | — | false | Retry only failed pages in existing output (no full regeneration) |
| `-dry-run` | — | false | Determine wiki structure only; do not generate page content |
| `-json` | — | false | Output results as JSON to stdout instead of human-readable format |
| `-local DIRECTORY` | — | — | Use local directory instead of cloning from GitHub |

Sources: [main.go:884-917](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L884-L917)

## Configuration Precedence

```mermaid
graph TD
A["1. CLI Flags"] -->|Highest Priority| D["Effective Configuration"]
B["2. Environment Variables<br/>from .env or shell"] -->|Medium Priority| D
C["3. Default Values<br/>compiled into binary"] -->|Lowest Priority| D
```

The precedence rules work as follows:

1. **CLI flags take precedence** — If you specify `-model haiku` on the command line, it always wins
2. **Environment variables are second** — If no CLI flag is given but `CLAUDE_MODEL=sonnet` is in `.env`, that is used
3. **Defaults are last** — If both CLI and environment variable are absent, the hard-coded default is used

Example scenarios:

**Scenario 1: CLI overrides everything**
```bash
export WIKI_PARALLEL=1          # Environment variable
./wikigen -p 4 owner/repo       # CLI flag takes precedence
# Result: parallel = 4
```

**Scenario 2: Environment variable is used when no CLI flag given**
```bash
export WIKI_PARALLEL=4
./wikigen owner/repo            # No -p flag
# Result: parallel = 4
```

**Scenario 3: Default is used when both are absent**
```bash
unset WIKI_PARALLEL
./wikigen owner/repo            # No -p flag, no env var
# Result: parallel = 1 (default)
```

Sources: [main.go:694-710](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L694-L710)

## Helper Functions for Configuration

wikigen uses three helper functions to retrieve configuration values with fallback logic:

### envOrDefault (String)

```go
func envOrDefault(key, fallback string) string {
	if v := os.Getenv(key); v != "" {
		return v
	}
	return fallback
}
```

Used for string configuration. Returns the environment variable if set and non-empty, otherwise returns the fallback value.

### envOrDefaultInt (Integer)

```go
func envOrDefaultInt(key string, fallback int) int {
	if v := os.Getenv(key); v != "" {
		var i int
		fmt.Sscan(v, &i)
		if i > 0 {
			return i
		}
	}
	return fallback
}
```

Used for integer configuration. Parses the environment variable as an integer, validates that it is positive, and returns the fallback if invalid or not set.

### envOrDefaultBool (Boolean)

```go
func envOrDefaultBool(key string, fallback bool) bool {
	if v := os.Getenv(key); v != "" {
		return v == "true" || v == "1" || v == "yes"
	}
	return fallback
}
```

Used for boolean configuration. Accepts `"true"`, `"1"`, or `"yes"` (case-sensitive) as true values.

Sources: [main.go:694-717](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L694-L717)

## Detailed Configuration Options

### Authentication Configuration

#### GITHUB_TOKEN / -token

Specifies GitHub authentication method:

- **Value**: GitHub Personal Access Token (PAT) string
- **Default**: Empty (SSH authentication)
- **When to use PAT**:
  - Running in CI/CD environments without SSH key setup
  - Using GitHub API with authentication requirements
  - Environments behind restrictive firewalls that block SSH

- **When to use SSH** (default):
  - Local development
  - Environments with SSH keys already configured
  - No need to manage additional secrets

**Example with PAT:**
```bash
export GITHUB_TOKEN=ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
./wikigen owner/repo
```

**Example with SSH:**
```bash
# SSH key must be configured for github.com
./wikigen owner/repo  # No -token flag, uses SSH
```

Sources: [main.go:155-165](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L155-L165), [README.md:154-159](https://github.com/tomohiro-owada/wikigen/blob/main/README.md#L154-L159)

### Claude Model Selection

#### CLAUDE_MODEL / -model

Selects which Claude model to use for generation:

| Model | Speed | Capability | Cost | Use Case |
|-------|-------|-----------|------|----------|
| `haiku` | Fast | Good | Low | CI/CD, large projects |
| `sonnet` | Medium | Excellent | Medium | Balanced, recommended |
| `opus` | Slow | Best | High | Complex analyses |

**Example:**
```bash
./wikigen -model haiku owner/repo          # Fast generation
./wikigen -model sonnet owner/repo         # Balanced
./wikigen -model opus owner/repo           # Most capable
```

If not specified, the Claude API uses the authenticated account's default model.

Sources: [main.go:909, 118-119](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L909)

### Language Configuration

#### WIKI_LANGUAGE / -lang

Controls the output language for generated wiki pages:

Supported languages:
- `ja` — Japanese (日本語) — **DEFAULT**
- `en` — English
- `zh` — Mandarin Chinese (中文)
- `zh-tw` — Traditional Chinese (繁體中文)
- `es` — Spanish (Español)
- `kr` — Korean (한국어)
- `vi` — Vietnamese (Tiếng Việt)
- `pt-br` — Brazilian Portuguese (Português Brasileiro)
- `fr` — French (Français)
- `ru` — Russian (Русский)

**Example:**
```bash
./wikigen -lang en owner/repo           # English
./wikigen -lang ja owner/repo           # Japanese
export WIKI_LANGUAGE=en && ./wikigen owner/repo
```

Sources: [main.go:364-376](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L364-L376), [main.go:910](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L910)

### Parallelism Configuration

#### WIKI_PARALLEL / -p

Controls how many repositories are processed concurrently:

- **Default**: `1` (sequential processing)
- **Recommended**: Equal to number of CPU cores or less
- **Impact**: Higher values speed up multi-repo processing but consume more resources

```bash
./wikigen -p 4 -f repos.txt     # Process 4 repos in parallel
```

Sources: [main.go:914, 1020](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L914)

#### WIKI_PAGE_PARALLEL / -pp

Controls how many wiki pages are generated in parallel **per repository**:

- **Default**: `3` (generate 3 pages at once per repo)
- **Recommended**: `3-5` for good throughput
- **Impact**: Higher values speed up page generation but require more memory and Claude API parallelism

```bash
./wikigen -p 2 -pp 5 -f repos.txt    # 2 repos in parallel, 5 pages per repo
```

Combined effect: With `-p 4 -pp 5`, up to 20 pages can be generated simultaneously (4 repos × 5 pages).

Sources: [main.go:915, 567](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L915)

### Directory Configuration

#### WIKI_OUTPUT_DIR / -o

Directory where generated wiki files are written:

- **Default**: `./wiki-output`
- **Structure**: Creates subdirectory per project: `wiki-output/{project-name}/`
- **Contents**: `.md` files, `Home.md`, `_Sidebar.md`, `_errors.log`

```bash
./wikigen -o /data/wikis owner/repo     # Output to /data/wikis/owner/
```

#### WIKI_CLONE_DIR / -clone-dir

Directory where repositories are cloned for analysis:

- **Default**: `./.repos`
- **Structure**: Creates subdirectory per repo: `.repos/{owner}_{repo}/`
- **Note**: Can be deleted after generation; clones are only needed during processing

```bash
./wikigen -clone-dir /tmp/repo-clones owner/repo
```

Sources: [main.go:911-912, 520-524](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L911-L912)

## Operational Flags

### -dry-run

Previews wiki structure without generating content:

- Determines how many pages will be created
- Validates repository access
- Exits after structure planning phase
- Useful for testing configuration before full generation

```bash
./wikigen -dry-run owner/repo    # Plan structure, no content generation
```

Sources: [main.go:903, 558-563](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L903)

### -retry

Regenerates only failed pages in existing output:

- Scans `wiki-output/` for pages marked as failed
- Regenerates only those pages (not the entire wiki)
- Useful for recovering from transient Claude API failures
- Does not re-clone repositories (uses existing clones)

```bash
./wikigen -retry                 # Retry all failed pages across all projects
```

Sources: [main.go:902, 743-877](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L902)

### -json

Outputs structured JSON results instead of human-readable text:

Useful for scripting and integration with CI/CD systems.

**Example output:**
```json
[
  {
    "project": "owner/repo",
    "repos": ["owner/repo"],
    "output_dir": "/path/to/wiki-output/repo",
    "pages": [
      {
        "title": "System Overview",
        "filename": "System-Overview",
        "size": 5120,
        "status": "ok"
      }
    ],
    "total_pages": 15,
    "failed": 0,
    "duration": "2m30s",
    "status": "completed"
  }
]
```

```bash
./wikigen -json owner/repo | jq '.[] | .total_pages'   # Extract page count
```

Sources: [main.go:904, 1058-1061](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L904)

### -local

Uses local directory instead of cloning from GitHub:

- Skips git clone step
- Analyzes existing local repository
- Useful for offline analysis or testing

```bash
./wikigen -local ./my-repo      # Analyze /path/to/my-repo
```

Sources: [main.go:905, 492-495](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L905)

### -log

Writes logs to a file instead of stderr:

- **Default**: stderr (terminal output)
- **Format**: Timestamped log entries
- Useful for capturing logs in batch/CI environments

```bash
./wikigen -log wikigen.log owner/repo
```

Sources: [main.go:916, 927-934](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L916)

## Configuration Examples

### Example 1: Development Mode (Single Repo, SSH)

For local development with SSH authentication:

```bash
# .env
WIKI_LANGUAGE=en
WIKI_PAGE_PARALLEL=5
WIKI_OUTPUT_DIR=./wiki-output

# Command line
./wikigen owner/repo
```

### Example 2: CI/CD Pipeline (PAT, Fast Model, High Parallelism)

For GitHub Actions or similar CI/CD systems:

```bash
# .env or GitHub Actions secrets
GITHUB_TOKEN=${{ secrets.GITHUB_TOKEN }}
CLAUDE_MODEL=haiku
WIKI_LANGUAGE=en
WIKI_PARALLEL=4
WIKI_PAGE_PARALLEL=5

# Command line
./wikigen -f repos.txt
```

### Example 3: Production Batch Processing (Multiple Projects)

For processing many repositories with optimal settings:

```bash
# .env
GITHUB_TOKEN=ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
CLAUDE_MODEL=sonnet
WIKI_LANGUAGE=en
WIKI_PARALLEL=8
WIKI_PAGE_PARALLEL=5
WIKI_OUTPUT_DIR=/data/wikis
WIKI_CLONE_DIR=/tmp/clones

# Command line
./wikigen -f all-repos.txt -log batch.log

# Later, retry failures
./wikigen -retry -log retry.log
```

### Example 4: Testing with Dry-Run

To preview wiki structure before committing to full generation:

```bash
./wikigen -dry-run -lang en owner/repo
# Output: "Dry run: 18 pages planned in ./wiki-output/repo/"
```

## Configuration Validation

wikigen validates configuration at startup:

1. **Claude CLI Check**: Verifies `claude` binary is in PATH (or specified with `-claude`)
2. **Repository Format**: Validates `owner/repo` format
3. **Path Validation**: Prevents path traversal attacks (`..`)
4. **Shell Injection Prevention**: Rejects dangerous characters (`;`, `&`, `|`, etc.)

```go
var validRepoPattern = regexp.MustCompile(`^[a-zA-Z0-9._-]+/[a-zA-Z0-9._-]+$`)

func validateRepo(repo string) error {
	if !validRepoPattern.MatchString(repo) {
		return fmt.Errorf("invalid repo format: %q (expected owner/repo)", repo)
	}
	if strings.Contains(repo, "..") {
		return fmt.Errorf("path traversal detected in repo: %q", repo)
	}
	if strings.ContainsAny(repo, ";&|`$(){}[]!~") {
		return fmt.Errorf("invalid characters in repo: %q", repo)
	}
	return nil
}
```

Sources: [main.go:78-92](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L78-L92), [main.go:936-939](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L936-L939)

## Environment Variable Resolution Flow

The following diagram shows how configuration values are resolved:

```mermaid
graph TD
    A["Application Start"] --> B["loadEnvFile()"]
    B -->|Reads .env, .env.local| C["Environment Variables Loaded"]
    C --> D["Parse CLI Flags"]
    D --> E{"CLI Flag Provided?"}
    E -->|Yes| F["Use CLI Flag Value"]
    E -->|No| G{"Environment Variable Set?"}
    G -->|Yes| H["Use Environment Variable"]
    G -->|No| I["Use Default Value"]
    F --> J["Effective Configuration"]
    H --> J
    I --> J
    J --> K["Generate Wiki"]
```

Sources: [main.go:719-739, 882-917](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L719-L739)

## Integration with CI/CD

### GitHub Actions

wikigen integrates with GitHub Actions through environment variables:

```yaml
jobs:
  wiki:
    runs-on: ubuntu-latest
    env:
      CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
    steps:
      - uses: actions/checkout@v4
      - name: Generate Wiki
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          WIKI_LANGUAGE: en
          WIKI_PARALLEL: 4
          WIKI_PAGE_PARALLEL: 5
        run: ./wikigen -model haiku owner/repo
```

All environment variables prefixed with `WIKI_` or referenced in `.env` can be set via GitHub Actions `env` keyword.

Sources: [README.md:208-278](https://github.com/tomohiro-owada/wikigen/blob/main/README.md#L208-L278)

## Troubleshooting Configuration

**Problem**: "claude: command not found"
- **Cause**: Claude CLI not installed or not in PATH
- **Solution**: Install Claude CLI (`npm install -g @anthropic-ai/claude-code`) or use `-claude /path/to/claude`

**Problem**: Clone fails with authentication error
- **Cause**: Neither PAT nor SSH configured correctly
- **Solution**: Either set `GITHUB_TOKEN` or ensure SSH key is registered with GitHub

**Problem**: Pages fail to generate
- **Cause**: Model not available in Claude API account, or API limits exceeded
- **Solution**: Check model name (haiku/sonnet/opus), or reduce parallelism (`-pp 1`)

**Problem**: Configuration from .env not taking effect
- **Cause**: Environment variable already set in shell (takes precedence), or syntax error in .env
- **Solution**: Check with `env | grep WIKI_`, verify `.env` format (no quotes needed)

## Related Pages

- [Installation & Setup](Installation-Setup) — Initial configuration and environment setup
- [CLI Usage & Commands](CLI-Usage-Commands) — All CLI flags and options
- [Repository Access & Authentication](Repository-Access-Authentication) — SSH and PAT authentication details
- [Parallel Processing & Concurrency](Parallel-Processing-Concurrency) — How parallelism options affect performance
- [GitHub Actions Integration](GitHub-Actions-Integration) — CI/CD configuration
