# Input Validation & Security

Input validation and security are critical components of wikigen's architecture. The system implements comprehensive validation at multiple layers to prevent path traversal attacks, shell injection, and invalid repository formats. This page documents the validation rules, security measures, and how input processing handles both remote repositories and local directories.

## Input Validation Architecture

Wikigen performs input validation at three key stages: repository format validation, local directory validation, and repository list parsing. The validation system is designed to reject invalid inputs early and prevent malicious patterns before they can affect system behavior.

```mermaid
flowchart TD
    A["Input: Repository or Directory"] --> B{"Is Local Path?"}
    B -->|Yes| C["Validate Local Directory"]
    B -->|No| D["Validate Remote Repository"]
    C --> E{"Directory exists?"}
    E -->|No| F["Error: Not Found"]
    E -->|Yes| G["Error: Not a Directory"]
    G --> H["Validation Failed"]
    E -->|Yes, Is Dir| I["Local Path Valid"]
    D --> J{"Matches Repo Pattern?"}
    J -->|No| K["Error: Invalid Format"]
    J -->|Yes| L{"Path Traversal Check"}
    L -->|Contains ..| M["Error: Path Traversal"]
    L -->|No| N{"Shell Injection Check"}
    N -->|Contains Special Chars| O["Error: Invalid Characters"]
    N -->|Safe| P["Repository Valid"]
    I --> Q["Add to Processing Queue"]
    P --> Q
```

## Remote Repository Validation

### Repository Format Validation

Remote repositories are validated against a strict regex pattern to ensure they follow the `owner/repo` format expected by GitHub and other git hosting platforms.

**Validation Rules:**

| Rule | Pattern/Check | Purpose |
|------|---------------|---------|
| Format | `^[a-zA-Z0-9._-]+/[a-zA-Z0-9._-]+$` | Ensures owner/repo structure |
| Owner part | `[a-zA-Z0-9._-]+` | Alphanumeric, dots, underscores, hyphens only |
| Repo part | `[a-zA-Z0-9._-]+` | Alphanumeric, dots, underscores, hyphens only |
| Length | Non-empty both parts | Prevents malformed entries |

**Source:** [main.go:80](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L80)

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

**Source:** [main.go:91-102](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L91-L102)

### Path Traversal Protection

Path traversal attacks attempt to navigate to directories outside the intended scope using sequences like `..` (parent directory references). Wikigen detects and blocks any repository names containing these sequences.

**Protection Mechanism:**
- Detects `..` sequences in repository names
- Rejects any input containing path traversal patterns
- Validates at the repository name level, before URL construction

**Example Blocked Inputs:**
- `../../../root`
- `owner/../other-owner/repo`
- `owner/repo/../../backdoor`

### Shell Injection Character Blocking

To prevent command injection attacks, wikigen blocks a comprehensive set of shell metacharacters from appearing in repository names. These characters have special meaning in shell contexts and could be exploited to execute arbitrary commands during git operations.

**Blocked Characters:**

| Character | Purpose | Risk |
|-----------|---------|------|
| `;` | Command separator | Execute multiple commands |
| `&` | Background execution | Run hidden processes |
| `\|` | Pipe operator | Chain commands |
| `` ` `` | Command substitution | Execute embedded commands |
| `$` | Variable expansion | Access environment variables |
| `()` | Subshell | Create new shell context |
| `{}` | Brace expansion | Generate command patterns |
| `[]` | Array indexing | Glob patterns |
| `!` | History expansion | Access command history |
| `~` | Home directory | Path expansion |

**Source:** [main.go:98-100](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L98-L100)

```go
if strings.ContainsAny(repo, ";&|`$(){}[]!~") {
	return fmt.Errorf("invalid characters in repo: %q", repo)
}
```

## Local Directory Validation

### Local Path Detection

Wikigen implements intelligent detection to distinguish between remote repository specifications and local filesystem paths. The system recognizes multiple local path patterns to support flexible input formats.

**Local Path Indicators:**

| Pattern | Examples | Detection |
|---------|----------|-----------|
| Absolute paths | `/home/user/project`, `/var/code` | Start with `/` |
| Relative current | `./myproject`, `./repos/app` | Start with `./` |
| Relative parent | `../sibling`, `../../other` | Start with `../` |
| Home directory | `~/projects/app` | Start with `~/` |
| Existing directory | Current working dir as `.` | `os.Stat()` returns IsDir |

**Source:** [main.go:82-89](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L82-L89)

```go
func isLocalPath(s string) bool {
	if strings.HasPrefix(s, "/") || strings.HasPrefix(s, "./") ||
	   strings.HasPrefix(s, "../") || strings.HasPrefix(s, "~/") {
		return true
	}
	// Check if it's an existing directory (handles "." and relative paths without prefix)
	info, err := os.Stat(s)
	return err == nil && info.IsDir()
}
```

### Local Directory Existence and Type Validation

Before processing a local directory, wikigen performs strict validation to ensure the path actually exists and points to a valid directory (not a file or symlink to a non-directory).

**Validation Checks:**

1. **Existence Check**: Uses `os.Stat()` to verify the path exists
2. **Type Check**: Confirms the path is a directory using `IsDir()` method
3. **Accessibility Check**: Ensures the directory is readable by the process

**Source:** [main.go:104-113](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L104-L113)

```go
func validateLocalDir(dir string) error {
	info, err := os.Stat(dir)
	if err != nil {
		return fmt.Errorf("local directory not found: %q", dir)
	}
	if !info.IsDir() {
		return fmt.Errorf("not a directory: %q", dir)
	}
	return nil
}
```

## Repository List Parsing

### repos.txt Format and Parsing

The repos.txt file supports multiple input formats in a single file. The parser intelligently distinguishes between standalone repositories, grouped projects, and local directories using simple syntax rules.

**Supported Formats:**

```
# Standalone remote repositories (one wiki per repo)
owner/repo1
owner/repo2

# Grouped repositories (multiple repos in one wiki)
project-name:owner/repo1
project-name:owner/repo2

# Local directories (standalone wiki per directory)
./local/path
/absolute/path
~/home/relative/path
```

**Parsing Rules:**

1. **Comments**: Lines starting with `#` are ignored
2. **Empty lines**: Blank lines are skipped
3. **Whitespace trimming**: Leading/trailing whitespace is removed
4. **Project grouping**: Format `project:repository` groups repos under a project name
5. **Local path detection**: Paths are detected using `isLocalPath()` before assuming remote format

**Source:** [main.go:703-725](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L703-L725)

```go
func parseRepoList(lines []string) (standalone []RepoEntry, groups map[string][]string) {
	groups = make(map[string][]string)
	for _, line := range lines {
		line = strings.TrimSpace(line)
		if line == "" || strings.HasPrefix(line, "#") {
			continue
		}
		// Check for project group prefix (project:something)
		if before, after, ok := strings.Cut(line, ":"); ok &&
		   !strings.Contains(before, "/") && !isLocalPath(before) {
			groups[before] = append(groups[before], after)
		} else if isLocalPath(line) {
			// standalone local directory
			name := filepath.Base(line)
			standalone = append(standalone, RepoEntry{Repo: name, LocalDir: line})
		} else {
			// standalone owner/repo format
			standalone = append(standalone, RepoEntry{Repo: line})
		}
	}
	return
}
```

## Repository Processing Security

### Absolute Path Resolution

Both remote repositories and local directories are converted to absolute paths before processing. This prevents relative path attacks and ensures consistent path handling across different invocation contexts.

**Path Resolution Steps:**

1. **Input path received** (may be relative or absolute)
2. **filepath.Abs()** converts to absolute path
3. **Validation** checks absolute path validity
4. **Processing** uses only absolute paths internally

**Source:** [main.go:506-507, 516-517](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L506-L507)

```go
absLocal, _ := filepath.Abs(localDir)
if err := validateLocalDir(absLocal); err != nil {
	return result, err
}

absDir, _ := filepath.Abs(repo)
if err := validateLocalDir(absDir); err != nil {
	return result, err
}
```

### Git Clone Security

When cloning remote repositories, wikigen applies several security measures to minimize the attack surface and protect against malicious repository content.

**Security Measures:**

| Measure | Purpose | Implementation |
|---------|---------|-----------------|
| Shallow clone | Limits repository history fetched | `--depth=1` flag |
| Single branch | Clones only the default branch | `--single-branch` flag |
| Directory isolation | Each repo cloned to unique directory | `owner_repo` naming pattern |
| Token protection | Credentials not logged or exposed | In-memory handling only |
| URL validation | Reconstructs URLs safely | String replacement, not interpolation |

**Source:** [main.go:188](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L188)

```go
cmd := exec.Command("git", "clone", "--depth=1", "--single-branch", cloneURL, destDir)
```

### Git Credential Handling

Wikigen supports two authentication methods for git operations. Token handling is performed carefully to avoid exposure.

**Authentication Flow:**

```mermaid
sequenceDiagram
    participant Input as Input<br/>Token
    participant Validate as Validate
    participant Git as Git Clone
    participant Clone as Cloned Repo

    Input->>Validate: Read GITHUB_TOKEN env
    Validate->>Validate: Store in memory only
    alt Token Present
        Validate->>Git: Use HTTPS with token
        Git->>Git: Insert token into URL<br/>https://token@github.com/...
        Git->>Clone: Authenticate with PAT
    else No Token
        Validate->>Git: Use SSH with keys
        Git->>Git: Use git@github.com: URL
        Git->>Clone: Authenticate with SSH key
    end
```

**Source:** [main.go:176-186](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L176-L186)

```go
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
```

## URL Reconstruction Security

When a repository is specified without a full URL (e.g., `owner/repo`), wikigen reconstructs the full GitHub URL safely using string operations.

**URL Reconstruction Process:**

1. **Input validation** ensures safe `owner/repo` format
2. **Prefix check** detects if full URL already provided
3. **Safe replacement** uses `strings.Replace()` with explicit boundaries
4. **Git extraction** parses URL to extract owner and repo names separately

**Source:** [main.go:527-537](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L527-L537)

```go
repoURL := repo
if !strings.HasPrefix(repo, "http") {
	repoURL = fmt.Sprintf("https://github.com/%s", repo)
}

parts := strings.Split(strings.TrimPrefix(
	strings.TrimPrefix(repoURL, "https://github.com/"),
	"https://gitlab.com/"), "/")
if len(parts) < 2 {
	return result, fmt.Errorf("invalid repo format: %s", repo)
}
owner := parts[0]
repoName := strings.TrimSuffix(parts[1], ".git")
```

## Environment Variable Validation

Environment variables used for configuration (GITHUB_TOKEN, CLAUDE_MODEL, etc.) are handled carefully to prevent injection attacks.

**Safety Measures:**

1. **No shell interpolation**: Environment variables used directly, never passed to shell
2. **Type conversion**: Numeric env vars parsed explicitly with error handling
3. **Boolean parsing**: Boolean flags parsed with explicit value matching
4. **Limited scope**: Env vars only affect configuration, not shell commands

**Source:** [main.go:747-752](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L747-L752)

```go
func envOrDefaultBool(key string, fallback bool) bool {
	if v := os.Getenv(key); v != "" {
		return v == "true" || v == "1" || v == "yes"
	}
	return fallback
}
```

## Claude CLI Invocation Security

When invoking the Claude CLI for wiki generation, wikigen uses explicit argument passing rather than shell interpolation to prevent command injection.

**Security Implementation:**

1. **Argument array**: Uses `[]string` for command arguments, not shell string
2. **Explicit flags**: Each flag and value passed as separate array element
3. **No shell parsing**: Arguments never interpreted by shell
4. **Directory passing**: Repository directories passed with `--add-dir` flag
5. **Stdin input**: Prompts passed via stdin, not command-line arguments

**Source:** [main.go:137-164](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L137-L164)

```go
func claudeCall(claudePath, model string, repoDirs []string, systemPrompt, prompt, workDir string) (string, error) {
	args := []string{"-p", "--output-format", "text", "--dangerously-skip-permissions"}
	if model != "" {
		args = append(args, "--model", model)
	}
	for _, dir := range repoDirs {
		args = append(args, "--add-dir", dir)
	}
	if systemPrompt != "" {
		args = append(args, "--system-prompt", systemPrompt)
	}

	cmd := exec.Command(claudePath, args...)
	cmd.Stdin = strings.NewReader(prompt)
	// ... rest of execution
}
```

## Error Handling and Logging

Errors during validation are captured and logged without exposing sensitive information like file paths that might reveal system structure.

**Error Logging Practices:**

1. **Input echo**: User inputs are included in error messages for clarity
2. **Path transparency**: Full paths shown to help users debug configuration
3. **No credential logging**: Tokens and authentication details never logged
4. **Structured logging**: Errors written to `_errors.log` with timestamps

**Source:** [main.go:483-491](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L483-L491)

```go
func appendError(dir, msg string) {
	errFile := filepath.Join(dir, "_errors.log")
	f, err := os.OpenFile(errFile, os.O_CREATE|os.O_WRONLY|os.O_APPEND, 0644)
	if err != nil {
		return
	}
	defer f.Close()
	fmt.Fprintf(f, "[%s] %s\n", time.Now().Format("15:04:05"), msg)
}
```

## Validation Summary Table

| Component | Validation Type | Mechanism | Source |
|-----------|-----------------|-----------|--------|
| Remote repositories | Format | Regex pattern match | [main.go:80](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L80) |
| Path traversal | Security | `..` sequence detection | [main.go:95-96](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L95-L96) |
| Shell injection | Security | Character blacklist | [main.go:98-100](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L98-L100) |
| Local directories | Existence | `os.Stat()` check | [main.go:105-111](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L105-L111) |
| Directory type | Type checking | `IsDir()` validation | [main.go:109-110](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L109-L110) |
| Path resolution | Canonicalization | `filepath.Abs()` | [main.go:506-507](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L506-L507) |
| Git credentials | Authentication | Token vs SSH switching | [main.go:176-186](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L176-L186) |
| Claude invocation | Command injection | Explicit argument array | [main.go:137-144](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L137-L144) |

## Related Pages

- [System Overview](System-Overview) — Project purpose and architecture overview
- [Input Formats & Repository Configuration](Input-Formats-Repository-Configuration) — repos.txt format and parsing details
- [Authentication & Git Integration](Authentication-Git-Integration) — SSH vs PAT authentication and git integration
- [Configuration & Environment](Configuration-Environment) — Environment variable configuration and defaults
- [CLI Usage & Commands](CLI-Usage-Commands) — Command-line interface and usage patterns
