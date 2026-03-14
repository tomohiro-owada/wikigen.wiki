# Installation and Setup

This page provides a complete guide to installing and configuring wikigen, including prerequisite software, environment setup, authentication configuration, and build instructions. wikigen is designed to be simple to set up — it requires only Go, git, and the Claude CLI with no additional infrastructure like Docker, databases, or embedding services.

## Prerequisites

wikigen requires the following prerequisites before installation:

### Go Runtime

Go 1.22 or later is required. Download from the [official Go website](https://go.dev/dl/).

To verify your Go installation:

```bash
go version
```

**Source:** [main.go:25-26](). The go.mod file specifies `go 1.25.7` as the minimum required version.

### Git

Git is required to clone repositories and push wiki updates to GitHub. Configure your git identity:

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

**Source:** [main.go:147-171](). The `gitClone` function uses git for repository cloning via SSH or HTTPS.

### Claude CLI

The Claude CLI must be installed and authenticated. Install via npm:

```bash
npm install -g @anthropic-ai/claude-code
```

Verify installation:

```bash
claude -p "hello"
```

This command should execute successfully, confirming Claude CLI is authenticated with valid credentials.

**Source:** [main.go:116-143](). The `claudeCall` function invokes the Claude CLI with the `-p` flag for prompt execution.

## System Requirements

### Supported Platforms

wikigen runs on any platform with Go 1.22+ support:

- **Linux**: Recommended for automated deployments
- **macOS**: Intel and Apple Silicon architectures
- **Windows**: Requires WSL2 for SSH key support

### Storage Requirements

Disk space depends on repository size:

- **Small repositories** (< 10 MB): ~50 MB output + clone
- **Large repositories** (100+ MB): 2-3x the repository size for clone + output
- **Multiple repositories**: Cumulative of individual sizes

The `.repos/` directory stores cloned repositories. The `wiki-output/` directory contains generated markdown files.

### Network Requirements

wikigen requires:

- Access to GitHub (HTTPS and SSH)
- Access to Anthropic's Claude API via the Claude CLI
- Stable internet connection for all clone and generation operations

**Source:** [main.go:494-515](). Repository cloning is performed via `gitClone`, which supports both HTTPS and SSH URLs depending on authentication method.

## Installation

### Step 1: Clone wikigen Repository

```bash
git clone https://github.com/tomohiro-owada/wikigen.git
cd wikigen
```

### Step 2: Copy Environment Configuration

```bash
cp .env.example .env
```

This creates a `.env` file with all available configuration options commented out. Edit this file as needed for your setup.

**Source:** [main.go:717-737](). The `loadEnvFile` function loads configuration from `.env` and `.env.local` files using standard key=value format.

### Step 3: Build the Binary

Build wikigen using Go:

```bash
go build -o wikigen .
```

This creates the `wikigen` executable in the current directory.

For cross-platform builds:

```bash
# Build for Linux (from macOS/Windows)
GOOS=linux GOARCH=amd64 go build -o wikigen .

# Build for macOS (from Linux/Windows)
GOOS=darwin GOARCH=amd64 go build -o wikigen .

# Build for Windows (from Linux/macOS)
GOOS=windows GOARCH=amd64 go build -o wikigen.exe .
```

**Source:** [.github/workflows/wiki.yml:26-27](). The workflow uses `go build -o wikigen .` to compile the binary.

### Step 4: Verify Installation

Test the binary:

```bash
./wikigen -help
```

Run a dry-run to verify all prerequisites are met:

```bash
./wikigen -dry-run owner/repo
```

## GitHub Authentication Configuration

wikigen supports two authentication methods for accessing GitHub repositories: SSH and GitHub Personal Access Tokens (PAT). Choose the method that best fits your environment.

### Method 1: SSH Authentication (Default)

SSH authentication is the default method and requires no additional configuration beyond standard git SSH key setup.

#### Prerequisites

1. **Generate SSH Key** (if not already present):

```bash
ssh-keygen -t ed25519 -C "your.email@example.com"
# Generates: ~/.ssh/id_ed25519 and ~/.ssh/id_ed25519.pub
```

RSA keys (4096-bit) are also supported:

```bash
ssh-keygen -t rsa -b 4096 -C "your.email@example.com"
```

2. **Add SSH Key to GitHub**:

- Log in to [GitHub.com](https://github.com/settings/keys)
- Click "New SSH key"
- Paste the contents of `~/.ssh/id_ed25519.pub` (or `id_rsa.pub`)
- Set title (e.g., "My Development Machine")
- Click "Add SSH key"

3. **Test SSH Connection**:

```bash
ssh -T git@github.com
# Expected output: Hi username! You've successfully authenticated...
```

#### Configuration

No `.env` configuration is needed. When `GITHUB_TOKEN` is unset or empty, wikigen automatically uses SSH:

```bash
# In .env or leave unset
# GITHUB_TOKEN=
```

Or simply leave the `GITHUB_TOKEN` line commented out:

```bash
# GitHub Personal Access Token (optional — if empty, SSH is used)
# GITHUB_TOKEN=ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

**Source:** [main.go:147-171](). The `gitClone` function automatically selects SSH when token is empty, converting HTTPS URLs to SSH format with `git@github.com:` prefix.

### Method 2: Personal Access Token (PAT) via HTTPS

For environments without SSH setup (CI/CD, restricted networks), use GitHub Personal Access Tokens.

#### Generate Personal Access Token

1. Log in to GitHub and navigate to [Settings → Developer settings → Personal access tokens](https://github.com/settings/tokens)
2. Click "Generate new token (classic)"
3. Set the following scopes:
   - `repo` (full control of private repositories)
   - `read:org` (if accessing organizational repositories)
4. Set expiration (recommended: 90 days)
5. Click "Generate token"
6. **Copy the token immediately** — GitHub will not show it again

#### Configure in .env

```bash
# Add to .env
GITHUB_TOKEN=ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

Or set via command-line flag:

```bash
./wikigen -token "ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx" owner/repo
```

#### Token Validation

The token format `ghp_` indicates a classic personal access token. Verify token validity:

```bash
curl -H "Authorization: token ghp_xxxx" https://api.github.com/user
```

**Source:** [main.go:156-165](). The `gitClone` function constructs HTTPS URLs with token authentication when a PAT is provided, inserting it directly into the clone URL.

### Comparison: SSH vs PAT

| Aspect | SSH | PAT |
|--------|-----|-----|
| Setup complexity | Moderate (key generation) | Simple (one-time token) |
| Expiration | No expiration | Configurable (default: no expiration) |
| Local development | Recommended | Optional |
| CI/CD environments | Supported | Recommended |
| Private repositories | ✓ | ✓ (with `repo` scope) |
| Organizational repos | ✓ (with SSH access) | ✓ (with `read:org` scope) |

## Environment Configuration

All wikigen options can be configured via environment variables in the `.env` file or command-line flags. Command-line flags take precedence over environment variables.

### Configuration File Format

The `.env` file uses standard key=value format:

```bash
# Comments start with #
GITHUB_TOKEN=ghp_xxxx
CLAUDE_MODEL=haiku
WIKI_LANGUAGE=en
WIKI_PARALLEL=2
WIKI_PAGE_PARALLEL=3
```

Lines with `#` are treated as comments and ignored. Inline comments are not supported.

**Source:** [main.go:717-737](). The `loadEnvFile` function parses `.env` files, skipping empty lines and comments, and sets environment variables for options not already defined.

### Available Configuration Options

| Environment Variable | CLI Flag | Default | Description |
|---|---|---|---|
| `GITHUB_TOKEN` | `-token` | (empty) | GitHub Personal Access Token. Leave empty to use SSH |
| `CLAUDE_MODEL` | `-model` | (default) | Claude model to use: `haiku`, `sonnet`, `opus` |
| `WIKI_LANGUAGE` | `-lang` | `ja` | Output language: `en`, `ja`, `zh`, `es`, `kr`, `vi`, `pt-br`, `fr`, `ru` |
| `WIKI_OUTPUT_DIR` | `-o` | `./wiki-output` | Directory for generated wiki files |
| `WIKI_CLONE_DIR` | `-clone-dir` | `./.repos` | Directory for cloned repositories |
| `WIKI_PARALLEL` | `-p` | `1` | Number of repositories to process in parallel |
| `WIKI_PAGE_PARALLEL` | `-pp` | `3` | Number of wiki pages to generate in parallel per repository |
| — | `-f` | — | File containing list of repositories (one per line) |
| — | `-r` | — | Comma-separated list of repositories |
| — | `-log` | stderr | Log file path for operation logs |
| — | `-retry` | false | Retry only failed pages from previous run |
| — | `-dry-run` | false | Determine wiki structure without generating pages |
| — | `-json` | false | Output results as JSON to stdout |
| — | `-local` | (empty) | Use local directory instead of cloning (skip git clone) |

**Source:** [main.go:900-915](). All flags and their corresponding environment variables are defined in the main function's flag setup.

### Configuration Precedence

Settings are applied in the following order (later overrides earlier):

1. `.env.example` (defaults)
2. `.env` file (local overrides)
3. `.env.local` file (personal machine overrides)
4. Environment variables (shell overrides)
5. Command-line flags (highest priority)

**Source:** [main.go:717-737](). Both `.env` and `.env.local` are loaded in sequence, with environment variables taking precedence over file-based settings.

### Configuration Examples

#### Example 1: English Language, Single Repository Processing

```bash
CLAUDE_MODEL=haiku
WIKI_LANGUAGE=en
WIKI_PARALLEL=1
WIKI_PAGE_PARALLEL=3
```

#### Example 2: Batch Processing with Parallelism

```bash
GITHUB_TOKEN=ghp_xxxx
CLAUDE_MODEL=sonnet
WIKI_LANGUAGE=en
WIKI_PARALLEL=2
WIKI_PAGE_PARALLEL=5
WIKI_OUTPUT_DIR=./wikis
WIKI_CLONE_DIR=./repos-cache
```

#### Example 3: CI/CD Pipeline with Logging

```bash
GITHUB_TOKEN=${{ secrets.GITHUB_TOKEN }}
CLAUDE_MODEL=haiku
WIKI_LANGUAGE=en
WIKI_PARALLEL=2
WIKI_PAGE_PARALLEL=3
WIKI_OUTPUT_DIR=/tmp/wiki-output
WIKI_CLONE_DIR=/tmp/repos
```

## Repository Input Validation

wikigen validates all repository inputs for security and correctness. Repository names must follow the `owner/repo` format and must pass validation checks.

### Validation Rules

Repositories must:

1. **Match `owner/repo` format**: Both owner and repo names can contain alphanumeric characters, dots, underscores, and hyphens
2. **Reject path traversal**: Strings containing `..` are rejected to prevent directory traversal attacks
3. **Reject shell injection characters**: Strings containing `;`, `&`, `|`, `` ` ``, `$`, `(`, `)`, `{`, `}`, `[`, `]`, `!`, `~` are rejected

**Source:** [main.go:79-92](). The `validateRepo` function enforces these validation rules:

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

### Valid Examples

- `torvalds/linux` ✓
- `microsoft/vscode` ✓
- `lodash/lodash` ✓
- `golang/go` ✓

### Invalid Examples

- `torvalds` ✗ (missing `/repo`)
- `torvalds/../escape` ✗ (path traversal)
- `torvalds/repo; rm -rf /` ✗ (shell injection)
- `torvalds/repo|cat` ✗ (pipe character)

## Building for Continuous Integration

For GitHub Actions and other CI/CD pipelines, the build process is automated. Example workflow:

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: actions/setup-go@v5
    with:
      go-version: '1.22'
  - name: Build wikigen
    run: go build -o wikigen .
  - name: Generate wiki
    env:
      CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
    run: ./wikigen -lang en owner/repo
```

**Source:** [.github/workflows/wiki.yml:20-40](). The workflow uses actions/setup-go to install Go 1.22 and then builds the binary with standard go build commands.

## Troubleshooting Installation

### Error: "claude CLI not found"

**Cause**: Claude CLI is not installed or not in PATH.

**Solution**:

```bash
npm install -g @anthropic-ai/claude-code
which claude  # Verify installation
```

**Source:** [main.go:930-933](). The main function checks for Claude CLI availability using `exec.LookPath`.

### Error: "invalid repo format"

**Cause**: Repository name does not match `owner/repo` format.

**Solution**: Verify format with `validateRepo` validation rules above.

### Error: "SSH key permission denied"

**Cause**: SSH key not configured or permissions incorrect.

**Solution**:

```bash
# Check SSH key permissions (should be 600)
ls -la ~/.ssh/id_ed25519
chmod 600 ~/.ssh/id_ed25519

# Test SSH connection
ssh -T git@github.com
```

### Error: "PAT authentication failed"

**Cause**: Invalid or expired GitHub PAT.

**Solution**:

```bash
# Verify token validity
curl -H "Authorization: token YOUR_TOKEN" https://api.github.com/user

# If failed, regenerate token from https://github.com/settings/tokens
```

## Next Steps

After installation:

1. **Review** [System Overview](System-Overview) to understand wikigen's architecture
2. **Read** [CLI Reference and Usage](CLI-Reference-and-Usage) for command-line options
3. **Explore** [Configuration and Environment Variables](Configuration-Guide) for advanced settings
4. **Learn about** [GitHub Wiki Integration and Deployment](GitHub-Wiki-Integration) for automated wiki updates

## Related Pages

- [System Overview](System-Overview) — High-level introduction to wikigen project purpose and architecture
- [CLI Reference and Usage](CLI-Reference-and-Usage) — Complete reference for command-line flags and usage patterns
- [Configuration and Environment Variables](Configuration-Guide) — Complete reference for all configuration options
- [GitHub Wiki Integration and Deployment](GitHub-Wiki-Integration) — Guide to GitHub Wiki integration and automated workflows
- [Authentication and Security](Authentication-and-Security) — Security considerations and validation details
- [Error Handling and Recovery](Error-Handling-and-Recovery) — Error recovery and troubleshooting strategies
