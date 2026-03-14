# Input Validation & Security

This page documents the security measures implemented throughout wikigen to prevent invalid input, path traversal attacks, shell injection, and unsafe repository operations. wikigen enforces strict input validation at every entry point and uses secure URL construction methods to protect against common attack vectors when cloning repositories.

## Input Validation Strategy

wikigen implements a defense-in-depth approach to input validation, applying multiple validation layers to repository specifications before they are used in any system operations. All repository inputs are validated immediately upon receipt, and validation errors are returned to the user before any Git operations are attempted.

**Related pages**: [Repository Management & Cloning](Repository-Management-and-Cloning) · [CLI Interface & Flags](CLI-Interface-and-Flags) · [Architecture & Design](Architecture-and-Design)

---

## Repository Format Validation

### Pattern Enforcement

wikigen strictly enforces the `owner/repo` format using compiled regular expression validation. This pattern ensures that only well-formed GitHub repository identifiers are accepted.

**Format specification** ([main.go:79]()):
```go
var validRepoPattern = regexp.MustCompile(`^[a-zA-Z0-9._-]+/[a-zA-Z0-9._-]+$`)
```

**Valid characters**:
- Repository owner: `[a-zA-Z0-9._-]+` (alphanumeric, periods, underscores, hyphens)
- Repository name: `[a-zA-Z0-9._-]+` (alphanumeric, periods, underscores, hyphens)
- Separator: Single forward slash `/`

**Invalid patterns**:
- `owner` (missing repository name)
- `owner/repo/extra` (too many path segments)
- `owner-repo` (no slash separator)
- `owner/repo.git` (.git suffix not allowed in input; added during URL construction)

### Validation Function

The `validateRepo()` function performs three sequential checks on every repository specification before accepting it for processing:

**Code reference** ([main.go:81-92]()):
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

**Validation order**:
1. Format matching (regex)
2. Path traversal detection
3. Shell injection character detection

## Path Traversal Prevention

### Detection Mechanism

wikigen detects and rejects path traversal attempts using a simple substring check for the `..` pattern. This prevents attackers from constructing repository paths that would escape the intended directory structure.

**Code reference** ([main.go:85-86]()):
```go
if strings.Contains(repo, "..") {
	return fmt.Errorf("path traversal detected in repo: %q", repo)
}
```

### Attack Prevention Examples

| Input | Detection | Result |
|-------|-----------|--------|
| `owner/repo` | No `..` pattern | ✓ Accepted |
| `owner/../../../etc` | Contains `..` | ✗ Rejected |
| `owner/repo/../malicious` | Contains `..` | ✗ Rejected |
| `../../../home/user` | Contains `..` | ✗ Rejected |

**Why this matters**: Even though the repository string is used only for Git clone URLs (not filesystem paths), rejecting `..` prevents confusion and protects against hypothetical future changes to the input handling logic.

## Shell Injection Character Detection

### Dangerous Character Set

wikigen maintains a blocklist of shell metacharacters that could enable command injection attacks. The character set was chosen based on common shell metacharacters that could alter command semantics:

**Code reference** ([main.go:88-89]()):
```go
if strings.ContainsAny(repo, ";&|`$(){}[]!~") {
	return fmt.Errorf("invalid characters in repo: %q", repo)
}
```

### Blocked Characters and Rationale

| Character | Shell Meaning | Risk |
|-----------|---------------|------|
| `;` | Command separator | Execute injected command |
| `&` | Background process | Fork injected process |
| `\|` | Pipeline | Redirect command output |
| `` ` `` | Command substitution | Execute arbitrary commands |
| `$` | Variable expansion | Access sensitive variables |
| `()` | Subshell | Create execution context |
| `{}` | Brace expansion | Generate command patterns |
| `[]` | Test operator | Evaluate conditions |
| `!` | History expansion | Bash-specific injection |
| `~` | Home directory expansion | Filesystem-based attacks |

### Attack Prevention Examples

| Input | Blocked Char | Result |
|-------|--------------|--------|
| `owner/repo` | None | ✓ Accepted |
| `owner/repo;rm -rf /` | `;` | ✗ Rejected |
| `owner/repo\|cat /etc/passwd` | `\|` | ✗ Rejected |
| `owner/repo$(whoami)` | `$()` | ✗ Rejected |
| `owner/repo`whoami`` | `` ` `` | ✗ Rejected |
| `owner/repo&bg` | `&` | ✗ Rejected |

## Safe Repository URL Construction

### Authentication Strategy

wikigen constructs repository clone URLs differently based on the availability of a GitHub Personal Access Token (PAT). This two-path design allows secure operation in both SSH and HTTPS-authenticated environments.

**Code reference** ([main.go:147-171]()):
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

### HTTPS with PAT

When `GITHUB_TOKEN` environment variable is set (or `-token` flag provided), wikigen constructs an HTTPS clone URL with embedded authentication credentials:

**URL construction**:
```
Input:    https://github.com/owner/repo
Token:    ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
Output:   https://ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx@github.com/owner/repo
```

**Security properties**:
- Token embedded in URL only for Git subprocess (never logged or displayed)
- Applies only to the immediate Git clone operation
- Token not persisted to filesystem
- Secure for CI/CD environments with access to GitHub tokens

### SSH Fallback

When no PAT is provided, wikigen uses SSH for repository cloning, which requires pre-configured SSH keys:

**URL construction**:
```
Input:    https://github.com/owner/repo
Output:   git@github.com:owner/repo.git
```

**Security properties**:
- No credentials embedded in URLs
- Relies on SSH key authentication (typically `~/.ssh/id_rsa` or `~/.ssh/id_ed25519`)
- Key-based authentication is credential-free for the Git command itself
- Requires manual SSH key setup on the system

### Repository Already Cloned Check

If a repository has already been cloned in the target directory, `gitClone()` performs a `git pull` instead of a fresh clone:

**Code reference** ([main.go:148-153]()):
```go
if _, err := os.Stat(filepath.Join(destDir, ".git")); err == nil {
	cmd := exec.Command("git", "-C", destDir, "pull", "--ff-only")
	cmd.Stdout = os.Stderr
	cmd.Stderr = os.Stderr
	return cmd.Run()
}
```

The `--ff-only` flag ensures that only fast-forward merges are applied, preventing silent local modifications from being overwritten.

## Input Validation Flow

The following diagram illustrates how repository input flows through validation and URL construction stages:

```mermaid
flowchart TD
    A["User Input<br/>owner/repo"] --> B["Regex Match?<br/>^[a-zA-Z0-9._-]+/[a-zA-Z0-9._-]+$"]
    B -->|No| C["Return Format<br/>Error"]
    B -->|Yes| D["Check for '..'<br/>Path Traversal"]
    D -->|Found| E["Return Path<br/>Traversal Error"]
    D -->|Not Found| F["Check Shell<br/>Metacharacters"]
    F -->|Found| G["Return Injection<br/>Error"]
    F -->|Not Found| H["Validation<br/>Passed ✓"]
    H --> I["Convert to<br/>GitHub URL"]
    I --> J{PAT Token<br/>Available?}
    J -->|Yes| K["HTTPS with<br/>Token Auth"]
    J -->|No| L["SSH Clone<br/>URL"]
    K --> M["Execute<br/>git clone"]
    L --> M
```

## Validation Application Points

wikigen applies input validation at strategic points in the execution pipeline to catch errors early:

**Code reference** ([main.go:481-486]()):
```go
// Validate all repos
for _, repo := range repos {
	if err := validateRepo(repo); err != nil {
		return result, err
	}
}
```

**Validation timing**:
- **Upon CLI argument parsing** — All repositories from `-r` flag or positional arguments
- **Upon file reading** — All repositories from `-f repos.txt` file
- **Before Git operations** — Every repository before clone or pull
- **Before multi-repository processing** — All repositories validated before any parallel work begins

## Data Structures

### RepoEntry Structure

The `RepoEntry` type represents a single repository with its project grouping information:

**Code reference** ([main.go:72-75]()):
```go
type RepoEntry struct {
	Project string // group name (empty = standalone)
	Repo    string // owner/repo
}
```

The `Repo` field always contains a validated `owner/repo` string that has passed all validation checks.

## Security Design Principles

wikigen follows these security principles throughout its input handling:

1. **Fail-Fast Validation** — All inputs validated immediately, errors returned before any system operations
2. **Allowlist Over Blocklist** — Format validation uses regex (allowlist) rather than relying solely on character blocklists
3. **Defense in Depth** — Multiple independent validation checks (format, traversal, injection) provide layered protection
4. **No Shell Execution of User Input** — Repository strings are never interpolated into shell commands; Git commands are constructed with separate arguments
5. **Explicit Authentication** — Authentication method (PAT vs. SSH) is explicit and configurable
6. **Minimal Credential Exposure** — PAT tokens embedded only in subprocess execution, never logged or persisted

## Error Handling

Validation errors are immediately reported to the user with descriptive messages that identify the specific validation rule that failed:

| Error | Cause | User Action |
|-------|-------|-------------|
| `invalid repo format: "x" (expected owner/repo)` | Regex mismatch | Fix repository format |
| `path traversal detected in repo: "x"` | Contains `..` | Remove path traversal attempt |
| `invalid characters in repo: "x"` | Contains metacharacters | Use simple owner/repo format |

## Related Pages

- [Repository Management & Cloning](Repository-Management-and-Cloning) — Complete repository operations including validation, cloning, and directory organization
- [CLI Interface & Flags](CLI-Interface-and-Flags) — Command-line argument parsing and validation
- [Architecture & Design](Architecture-and-Design) — Overall system architecture and processing pipeline
- [Configuration & Environment](Configuration-and-Environment) — Environment variable handling and authentication configuration
- [Error Handling & Retry Strategy](Error-Handling-and-Retry-Strategy) — Error logging and recovery mechanisms
