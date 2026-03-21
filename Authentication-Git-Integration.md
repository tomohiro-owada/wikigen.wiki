# Authentication & Git Integration

wikigen supports two authentication methods for cloning GitHub repositories: SSH (default) and GitHub Personal Access Tokens (PAT). This page details how authentication is configured, how repositories are cloned with performance optimizations, and how git operations are handled throughout the wiki generation process.

## Overview

The authentication and git integration layer sits between user configuration and the Claude Code invocation. It determines whether to use SSH or HTTPS, transforms repository URLs accordingly, clones repositories with shallow copy optimization, and handles subsequent updates. This layer is critical to wikigen's security model and performance characteristics.

### Related System Pages
- [Configuration & Environment](Configuration-Environment) — Configuration via .env files and environment variables
- [Input Validation & Security](Input-Validation-Security) — Repository format validation and security measures
- [CLI Usage & Commands](CLI-Usage-Commands) — Complete CLI flag reference

## Authentication Methods

wikigen supports two distinct authentication strategies, each optimized for different deployment environments.

### SSH Authentication (Default)

When no token is provided, wikigen uses SSH for repository cloning. This is the default behavior and requires:
- An SSH key registered with GitHub on the local system
- Git configured to use the SSH key (typically in `~/.ssh/id_rsa`)
- SSH agent running (automatic on most systems)

**Usage:**
```bash
# No token — SSH is used automatically
./wikigen owner/repo

# Or explicitly with empty GITHUB_TOKEN
export GITHUB_TOKEN=""
./wikigen owner/repo
```

Sources: [main.go:943](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L943), [main.go:180-182](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L180-L182)

### PAT Authentication (HTTPS)

When a GitHub Personal Access Token (PAT) is provided, wikigen uses HTTPS with embedded token authentication. This method is preferred for:
- CI/CD environments (GitHub Actions)
- Environments without SSH key setup
- Programmatic access where SSH agent is unavailable

**Token Configuration Priority:**
1. CLI flag: `-token value`
2. Environment variable: `GITHUB_TOKEN`
3. If both absent: SSH is used

**Usage:**
```bash
# Via CLI flag
./wikigen -token "ghp_xxxxxxxxxxxxxxxx" owner/repo

# Via environment variable (takes precedence if .env is loaded)
export GITHUB_TOKEN="ghp_xxxxxxxxxxxxxxxx"
./wikigen owner/repo

# Via .env file
cat > .env << EOF
GITHUB_TOKEN=ghp_xxxxxxxxxxxxxxxx
EOF
./wikigen owner/repo
```

Sources: [main.go:943](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L943), [main.go:754-770](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L754-L770)

## Token Configuration

### Environment Variables

wikigen loads configuration from `.env` and `.env.local` files in the current directory before processing CLI flags. This allows secure token storage without exposing credentials in shell history or command-line arguments.

| Variable | Purpose | CLI Override | Default |
|---|---|---|---|
| `GITHUB_TOKEN` | GitHub PAT for HTTPS authentication | `-token` | Empty (uses SSH) |
| `CLAUDE_MODEL` | Claude model selection | `-model` | Empty |
| `WIKI_LANGUAGE` | Output documentation language | `-lang` | `ja` |
| `WIKI_OUTPUT_DIR` | Output directory for generated wiki | `-o` | `./wiki-output` |
| `WIKI_CLONE_DIR` | Directory to clone repositories | `-clone-dir` | `./.repos` |
| `WIKI_PARALLEL` | Repository-level parallelism | `-p` | `1` |
| `WIKI_PAGE_PARALLEL` | Page-level parallelism per repo | `-pp` | `3` |

### Loading .env Files

wikigen automatically loads environment variables from `.env` and `.env.local` files in this order:

```go
func loadEnvFile() {
	for _, path := range []string{".env", ".env.local"} {
		data, err := os.ReadFile(path)
		if err != nil {
			continue
		}
		for _, line := range strings.Split(string(data), "\n") {
			// Parse and set environment variables
		}
	}
}
```

Sources: [main.go:754-770](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L754-L770)

### Template .env.example

The `.env.example` file provides a template for configuration:

```
# GitHub Personal Access Token (optional — if empty, SSH is used)
# GITHUB_TOKEN=ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

# Claude model (optional: haiku, sonnet, opus)
# CLAUDE_MODEL=haiku

# Output language (default: ja)
# WIKI_LANGUAGE=ja

# Parallel repos (default: 1)
# WIKI_PARALLEL=2

# Parallel pages per repo (default: 3)
# WIKI_PAGE_PARALLEL=3

# Output directory (default: ./wiki-output)
# WIKI_OUTPUT_DIR=./wiki-output

# Clone directory (default: ./.repos)
# WIKI_CLONE_DIR=./.repos
```

Sources: [.env.example](https://github.com/tomohiro-owada/wikigen/blob/main/.env.example)

## Repository Cloning and Git Depth

### Clone Strategy

wikigen uses shallow cloning with `--depth=1` and `--single-branch` flags to minimize bandwidth and storage:

```go
func gitClone(repoURL, token, destDir string) error {
	if _, err := os.Stat(filepath.Join(destDir, ".git")); err == nil {
		cmd := exec.Command("git", "-C", destDir, "pull", "--ff-only")
		cmd.Stdout = os.Stderr
		cmd.Stderr = os.Stderr
		return cmd.Run()
	}

	cloneURL := repoURL
	if token != "" {
		// PAT specified — use HTTPS with token
		cloneURL = strings.Replace(repoURL, "https://", fmt.Sprintf("https://%s@", token), 1)
	} else {
		// No PAT — use SSH
		cloneURL = strings.Replace(repoURL, "https://github.com/", "git@github.com:", 1)
		if !strings.HasSuffix(cloneURL, ".git") {
			cloneURL += ".git"
		}
	}

	cmd := exec.Command("git", "clone", "--depth=1", "--single-branch", cloneURL, destDir)
	cmd.Stdout = os.Stderr
	cmd.Stderr = os.Stderr
	return cmd.Run()
}
```

Sources: [main.go:168-192](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L168-L192)

### Git Flags Explained

| Flag | Purpose | Behavior |
|---|---|---|
| `--depth=1` | Shallow clone | Fetches only the latest commit of the branch, significantly reducing bandwidth and storage |
| `--single-branch` | Single branch clone | Clones only the default branch (usually `main` or `master`), not all branches |

These flags are critical for performance in large repositories and CI/CD environments with bandwidth constraints.

### Clone vs. Pull

wikigen implements intelligent caching: if a repository already exists in the clone directory (detected by checking for `.git`), it performs a fast-forward pull instead of re-cloning:

```go
if _, err := os.Stat(filepath.Join(destDir, ".git")); err == nil {
	cmd := exec.Command("git", "-C", destDir, "pull", "--ff-only")
	cmd.Stdout = os.Stderr
	cmd.Stderr = os.Stderr
	return cmd.Run()
}
```

The `--ff-only` flag ensures that updates only proceed if they can be fast-forwarded, preventing accidental merge conflicts or branch divergence.

Sources: [main.go:169-173](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L169-L173)

## URL Transformation for Authentication

### Repository URL Parsing

wikigen accepts repository specifications in two formats:

1. **Shorthand format**: `owner/repo` (converted to HTTPS URL)
2. **Full URL format**: `https://github.com/owner/repo` (used as-is)

### SSH URL Construction

When token is empty, wikigen transforms HTTPS URLs to SSH:

```
Input:  https://github.com/owner/repo
SSH Output: git@github.com:owner/repo.git

Process:
1. Replace "https://github.com/" with "git@github.com:"
2. Append ".git" if not already present
```

Example:
```bash
# Input
./wikigen owner/repo

# Internal transformation (SSH)
https://github.com/owner/repo → git@github.com:owner/repo.git
```

Sources: [main.go:528-530](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L528-L530), [main.go:182-185](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L182-L185)

### HTTPS URL with PAT

When a token is provided, wikigen embeds it into the HTTPS URL:

```go
cloneURL = strings.Replace(repoURL, "https://", fmt.Sprintf("https://%s@", token), 1)
```

Example:
```
Input token: ghp_xxxxxxxxxxxxxxxx
Input URL: https://github.com/owner/repo

Output: https://ghp_xxxxxxxxxxxxxxxx@github.com/owner/repo
```

This technique allows authentication without interactive prompts, essential for headless/CI environments.

Sources: [main.go:179](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L179)

## Authentication Flow Diagram

```mermaid
flowchart TD
    A["User Input: owner/repo or full URL"] --> B{Token Provided?}
    B -->|No Token: Use SSH| C["Transform to SSH URL"]
    B -->|Token Present: Use HTTPS| D["Embed token in HTTPS URL"]

    C --> E["git@github.com:owner/repo.git"]
    D --> F["https://TOKEN@github.com/owner/repo"]

    E --> G{Repository Exists?}
    F --> G

    G -->|Yes| H["git pull --ff-only"]
    G -->|No| I["git clone --depth=1 --single-branch"]

    H --> J["Clone Directory Updated"]
    I --> J

    J --> K["Repository Ready for Claude Code Analysis"]

    style A fill:#e1f5ff
    style B fill:#fff9c4
    style C fill:#f3e5f5
    style D fill:#f3e5f5
    style E fill:#e8f5e9
    style F fill:#e8f5e9
    style G fill:#fff9c4
    style H fill:#ffe0b2
    style I fill:#ffe0b2
    style J fill:#c8e6c9
    style K fill:#a5d6a7
```

## Input Validation and Security

Before any authentication or cloning occurs, wikigen validates repository specifications to prevent security vulnerabilities.

### Validation Rules

```go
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

| Validation | Purpose | Blocks |
|---|---|---|
| Format matching | Ensure valid GitHub format | Invalid patterns like `owner` (missing repo name) |
| Path traversal | Prevent directory escape | Sequences like `..` |
| Shell injection | Block command injection | Characters: `;`, `&`, `|`, `` ` ``, `$`, `()`, `{}`, `[]`, `!`, `~` |

Example validations:
```
✅ Valid: owner/repo
✅ Valid: owner/repo-name
✅ Valid: owner/repo_name
❌ Invalid: owner (missing repo)
❌ Invalid: owner/repo/../other (path traversal)
❌ Invalid: owner/repo; rm -rf / (shell injection)
```

Sources: [main.go:91-101](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L91-L101)

## Multi-Repository Processing

When processing multiple repositories, wikigen passes the token to each `gitClone()` call, maintaining consistent authentication across all repositories.

### Repository Directory Naming

Cloned repositories are stored in the clone directory with naming scheme: `owner_reponame`

```
.repos/
├── tomohiro-owada_wikigen/
├── anthropics_sdk/
└── facebook_react/
```

This prevents name collisions when repositories from different owners share the same name.

Sources: [main.go:540](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L540)

## CI/CD Integration Example

GitHub Actions provides a common use case for PAT authentication. The token is securely passed through GitHub Secrets:

```yaml
- name: Generate wiki
  env:
    CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
  run: ./wikigen -lang en -token "${{ secrets.GITHUB_TOKEN }}" owner/repo
```

The `-token` flag accepts the PAT from GitHub's built-in `GITHUB_TOKEN` secret, which is automatically created and rotated by GitHub Actions.

Sources: [README.md:263](https://github.com/tomohiro-owada/wikigen/blob/main/README.md#L263)

## Token Security Best Practices

### For Local Development

1. Create a `.env` file with your personal PAT (never commit to version control)
2. Add `.env` and `.env.local` to `.gitignore`
3. Use SSH if available — it's more secure and doesn't require storing tokens

### For CI/CD

1. Store PAT in GitHub Secrets (Settings → Secrets → Actions)
2. Inject via environment variables: `${{ secrets.GITHUB_TOKEN }}`
3. Prefer read-only tokens when possible (GitHub Actions provides this automatically)
4. Rotate tokens regularly (GitHub Actions tokens are short-lived by default)

### Token Permissions

For maximum security, create a PAT with minimal required permissions:

- **Repository access**: Public repositories only (if working only with public projects)
- **Scopes**: `public_repo` (read-only access to public repositories)

Do not use admin tokens or repository-write tokens for wiki generation.

## Branch Handling

wikigen operates exclusively on the default branch (usually `main` or `master`) of each repository:

- `--single-branch` flag ensures only the default branch is cloned
- Subsequent updates via `git pull --ff-only` maintain the default branch
- No tag checking or release branch selection is performed

This design ensures consistent documentation generation against the latest production code.

Sources: [main.go:188](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L188)

## Error Handling

Authentication and cloning errors are captured and logged with the repository identifier:

```go
if err := gitClone(repoURL, token, repoDir); err != nil {
	return result, fmt.Errorf("clone %s: %w", repo, err)
}
```

These errors are propagated to the error handler and logged to `_errors.log` if the generation process continues.

Sources: [main.go:541-543](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L541-L543)

## Local Directory Support

As an alternative to git cloning, wikigen can analyze local directories without any authentication or cloning:

```bash
./wikigen -local /path/to/project myproject
```

This mode bypasses all git operations and reads source files directly from the local filesystem. No authentication is required for local mode.

Sources: [main.go:940](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L940)

---

## Related Pages

- [Configuration & Environment](Configuration-Environment) — Detailed environment variable reference and configuration priority
- [Input Validation & Security](Input-Validation-Security) — Repository format validation, path traversal protection, and security measures
- [CLI Usage & Commands](CLI-Usage-Commands) — Complete reference for all CLI flags including `-token`, `-local`, and clone configuration
- [Build & Deployment](Build-Deployment) — GitHub Actions CI/CD setup with token management
- [Architecture & Design](Architecture-Design) — Overall system design and component relationships
