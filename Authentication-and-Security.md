# Authentication and Security

wikigen implements comprehensive security measures to protect against common attack vectors while providing flexible authentication options for repository access. This page covers input validation to prevent path traversal and shell injection attacks, SSH versus HTTPS authentication methods, GitHub Personal Access Token (PAT) handling, OAuth token management for GitHub Actions integration, and repository URL validation rules.

## Input Validation and Threat Prevention

All user input is validated before use to prevent injection attacks and unauthorized file access. wikigen implements a multi-layer validation approach that checks repository format, detects path traversal attempts, and filters dangerous shell metacharacters.

### Repository Format Validation

wikigen enforces a strict repository identifier format using regular expression matching. Only repositories matching the pattern `owner/repo` with alphanumeric, dot, underscore, and hyphen characters are accepted.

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

Sources: [main.go:79-92](main.go)

### Path Traversal Detection

The validator explicitly checks for the path traversal sequence `..` and rejects any repository identifiers containing it. This prevents attackers from escaping the intended directory structure through relative path manipulation.

### Shell Injection Prevention

wikigen filters the following dangerous shell metacharacters from repository identifiers:

| Character | Purpose | Risk |
|-----------|---------|------|
| `;` | Command separator | Execute arbitrary commands in sequence |
| `&` | Background execution operator | Execute commands concurrently |
| `\|` | Pipe operator | Chain command output |
| `` ` `` | Command substitution | Execute arbitrary commands |
| `$` | Variable expansion | Access/modify variables |
| `()` | Command grouping | Execute grouped commands |
| `{}` | Brace expansion | Generate multiple arguments |
| `[]` | Glob expansion | Match multiple files |
| `!` | History expansion | Execute previous commands (bash) |
| `~` | Home directory expansion | Access user home directory |

These characters are rejected at the validation stage before any command execution, ensuring that user input cannot influence the arguments passed to `exec.Command()` or shell operations.

Sources: [main.go:81-92](main.go), [README.md:161-166](README.md)

## Authentication Methods

wikigen supports two authentication mechanisms for repository access: SSH (default) and HTTPS with Personal Access Token (PAT). The choice is determined by whether a GitHub token is provided.

```mermaid
graph TD
    A["Authentication Configuration"] --> B{"Token Provided?"}
    B -->|No Token| C["Use SSH"]
    B -->|Token Set| D["Use HTTPS + PAT"]
    C -->|Replace URL Scheme| E["git@github.com:owner/repo.git"]
    D -->|Embed Token| F["https://token@github.com/owner/repo"]
    E -->|git clone| G["Repository Cloned"]
    F -->|git clone| G
    H["Environment: GITHUB_TOKEN"] -->|No| C
    H -->|Yes| D
```

### SSH Authentication (Default)

SSH is the default authentication method when no GitHub token is configured. This approach:

- Uses pre-configured SSH keys on the system
- Requires SSH key setup with GitHub (`ssh -T git@github.com` should succeed)
- Converts HTTPS URLs to SSH format: `https://github.com/owner/repo` → `git@github.com:owner/repo.git`
- Provides secure key-based authentication without storing credentials in environment variables

### HTTPS with Personal Access Token (PAT)

When a GitHub token is provided via the `GITHUB_TOKEN` environment variable or `-token` CLI flag, wikigen uses HTTPS authentication with embedded credentials:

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

Sources: [main.go:147-171](main.go)

#### Token Handling Security Considerations

- **Token Embedding**: The token is embedded directly in the clone URL: `https://TOKEN@github.com/owner/repo`
- **git Credential Storage**: Git may cache credentials in its credential helper, reducing repeated authentication requests
- **Environment Variable Precedence**: `GITHUB_TOKEN` can be set in:
  - Environment (highest priority)
  - `.env` file
  - `.env.local` file
  - CLI `-token` flag (highest priority overall)
- **Token in Logs**: Care should be taken to prevent token leakage in build logs; wikigen does not explicitly log token values

#### PAT Scope Requirements

For wikigen to function correctly, the GitHub Personal Access Token should have:

- `repo` scope (for reading repository contents)
- Read-only access is sufficient; wikigen does not perform write operations to cloned repositories

## GitHub Personal Access Token (PAT) Configuration

### Setting Up PAT in .env File

```bash
# .env
GITHUB_TOKEN=ghp_your_actual_token_here
```

### Setting PAT via CLI

```bash
./wikigen -token "ghp_your_actual_token_here" owner/repo
```

### Setting PAT via Environment Variable

```bash
export GITHUB_TOKEN="ghp_your_actual_token_here"
./wikigen owner/repo
```

### Environment File Loading

wikigen loads environment variables from `.env` and `.env.local` files in the following order:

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

Sources: [main.go:717-737](main.go)

**Loading Priority** (highest to lowest):
1. CLI flags (e.g., `-token`)
2. Environment variables already set
3. `.env.local` file
4. `.env` file

Only unset environment variables are loaded from files; existing environment variables are not overwritten.

## OAuth Token Management for GitHub Actions

When wikigen is integrated with GitHub Actions for automated wiki generation, OAuth tokens are used for Claude Code authentication (separate from GitHub repository authentication).

### GitHub Actions Integration

```yaml
name: Generate Wiki

on:
  push:
    branches: [main]
    paths:
      - '*.go'
      - 'go.mod'

permissions:
  contents: write

jobs:
  wiki:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install Claude CLI
        run: npm install -g @anthropic-ai/claude-code

      - name: Generate wiki
        env:
          CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: ./wikigen -token "${{ secrets.GITHUB_TOKEN }}" owner/repo
```

Sources: [README.md:222-274](README.md)

### Token Roles

| Token | Purpose | Provider | Scope |
|-------|---------|----------|-------|
| `GITHUB_TOKEN` | Clone and push to repositories | GitHub | `repo` |
| `CLAUDE_CODE_OAUTH_TOKEN` | Authenticate Claude Code CLI | Anthropic | Claude Code access |

### OAuth Token Lifecycle in GitHub Actions

1. **Generation**: `claude setup-token` generates an OAuth token valid for approximately 1 year
2. **Storage**: Token is stored as a GitHub Actions secret (`CLAUDE_CODE_OAUTH_TOKEN`)
3. **Usage**: GitHub Actions passes the token to the `claude` CLI via environment variable
4. **Expiration**: Token expires after ~1 year and must be regenerated with `claude setup-token`
5. **Alternative**: Use `ANTHROPIC_API_KEY` instead for stable long-term usage (API billing applies)

### Security Best Practices for GitHub Actions

1. **Never Log Tokens**: Ensure workflow files do not echo token values
2. **Use Secrets**: Always store tokens as GitHub Actions secrets, not in YAML files
3. **Minimal Scope**: Grant only necessary permissions in PATs
4. **Regular Rotation**: Regenerate tokens periodically even if not expired
5. **Audit Access**: Monitor GitHub Actions logs for unexpected token usage

Sources: [README.md:208-278](README.md)

## Repository URL Validation

wikigen validates repository URLs at multiple stages to ensure safe cloning and prevent URL-based injection attacks.

```mermaid
graph TD
    A["Input: owner/repo"] --> B["Validate Format"]
    B -->|Pass| C["Construct Full URL"]
    B -->|Fail| D["Reject Input"]
    C --> E{"URL Construction"}
    E -->|PAT Provided| F["https://github.com/owner/repo"]
    E -->|No PAT| G["git@github.com:owner/repo.git"]
    F --> H["Embed Token"]
    H --> I["https://TOKEN@github.com/owner/repo"]
    G --> J["git clone"]
    I --> J
    D --> K["Exit with Error"]
```

### URL Construction Safety

wikigen constructs repository URLs safely by:

1. **Never accepting full URLs as input**: Only accepts `owner/repo` format
2. **Constructing URLs programmatically**: URLs are built by string concatenation of validated components
3. **Using `git clone` argument passing**: Repository URLs are passed as command arguments, not as part of shell commands
4. **Using exec.Command()**: No shell interpretation of arguments

```go
// Safe: exec.Command passes arguments directly without shell interpretation
cmd := exec.Command("git", "clone", "--depth=1", "--single-branch", cloneURL, destDir)

// The cloneURL is a single argument; it cannot break out of its position
```

Sources: [main.go:128-129](main.go), [main.go:167](main.go)

### URL Handling in Multi-Repository Mode

For grouped repositories (e.g., `project:owner/repo1` and `project:owner/repo2`), each repository is validated individually before URL construction:

```go
func parseRepoList(lines []string) (standalone []RepoEntry, groups map[string][]string) {
    groups = make(map[string][]string)
    for _, line := range lines {
        line = strings.TrimSpace(line)
        if line == "" || strings.HasPrefix(line, "#") {
            continue
        }
        if before, after, ok := strings.Cut(line, ":"); ok && !strings.Contains(before, "/") {
            // project:owner/repo format
            groups[before] = append(groups[before], after)
        } else {
            // standalone owner/repo format
            standalone = append(standalone, RepoEntry{Repo: line})
        }
    }
    return
}
```

Sources: [main.go:672-688](main.go)

## Safe Command Execution

wikigen uses Go's `os/exec` package safely by avoiding shell interpretation and passing arguments directly as a slice.

```mermaid
sequenceDiagram
    participant User
    participant wikigen
    participant Git
    participant OS

    User ->> wikigen: owner/repo input
    wikigen ->> wikigen: validateRepo()
    wikigen ->> wikigen: Construct URL string
    wikigen ->> OS: exec.Command("git", "clone", URL, DIR)
    OS ->> Git: Spawn git process<br/>with arguments
    Git ->> OS: Clone repository
```

### Why exec.Command() is Safe

- **No shell invoked**: Arguments are passed directly to the program, not interpreted by `/bin/sh`
- **Argument boundaries preserved**: Even if an argument contains spaces or special characters, it remains a single argument
- **No environment variable expansion**: Unlike shell commands, `$VAR` in arguments is not expanded
- **No glob expansion**: Patterns like `*.txt` are not expanded by the OS

### Example Attack Prevention

```go
// Unsafe (hypothetical shell execution):
cmd := exec.Command("sh", "-c", fmt.Sprintf("git clone %s %s", repo, dir))
// If repo = "a; rm -rf /", this executes two commands

// Safe (actual implementation):
cmd := exec.Command("git", "clone", repo, dir)
// If repo = "a; rm -rf /", it's treated as a literal repository name
```

Sources: [main.go:116-143](main.go)

## Validation Flow Diagram

```mermaid
graph TD
    A["Start"] --> B["Input: repos from CLI, file, or env"]
    B --> C["For each repo"]
    C --> D["Validate format<br/>owner/repo"]
    D -->|Invalid format| E["Return error<br/>Exit"]
    D -->|Valid format| F["Check for '..'<br/>path traversal"]
    F -->|Contains '..'| E
    F -->|No '..'| G["Check for shell<br/>metacharacters"]
    G -->|Found| E
    G -->|None found| H["Validation passed"]
    H --> I["Construct URL<br/>based on auth method"]
    I --> J["Proceed to clone"]
    J --> K["git clone<br/>SSH or HTTPS+PAT"]
```

## Security Best Practices

1. **Use SSH by default**: SSH key-based authentication is more secure than storing tokens in environment variables
2. **Limit PAT scope**: If using a GitHub PAT, grant only `repo` scope (read-only access is sufficient)
3. **Protect .env files**: Never commit `.env` files containing tokens to version control; use `.gitignore`
4. **Rotate tokens regularly**: Periodically regenerate tokens even if not expired
5. **Audit environment variables**: Review all environment variables before running wikigen in CI/CD
6. **Use GitHub Actions secrets**: Store sensitive tokens as GitHub Actions secrets, not in workflow YAML files
7. **Validate input early**: All repository inputs are validated before any file system or network operations
8. **Minimal binary dependencies**: wikigen uses only Go standard library and git, reducing supply chain risk

## Related Pages

- [Installation and Setup](Installation-and-Setup) — Setting up SSH keys and GitHub tokens
- [CLI Reference and Usage](CLI-Reference-and-Usage) — Command-line flags including `-token` and configuration options
- [Configuration and Environment Variables](Configuration-Guide) — Complete environment variable reference
- [GitHub Wiki Integration and Deployment](GitHub-Wiki-Integration) — GitHub Actions integration and wiki deployment
- [Error Handling and Recovery](Error-Handling-and-Recovery) — Error logging and recovery mechanisms
- [System Overview](System-Overview) — High-level architecture and data flow
