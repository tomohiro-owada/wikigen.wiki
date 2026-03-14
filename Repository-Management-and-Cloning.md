# Repository Management & Cloning

Repository management in wikigen handles the complete lifecycle of repository operations: input validation for security, Git cloning with multiple authentication methods, directory organization for concurrent operations, and multi-repository support for cross-cutting documentation. This page explains how wikigen acquires, validates, and organizes repository code before passing it to Claude Code for analysis.

## Input Validation

All user-supplied repository inputs are validated before any operations occur. Validation prevents path traversal attacks, shell injection vulnerabilities, and malformed repository specifications.

### Validation Rules

Repository validation enforces three security checks:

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

Sources: [main.go:79-92](main.go:79-92)

#### Format Enforcement

The repository must match the pattern `owner/repo` where both owner and repo consist only of alphanumeric characters, dots, underscores, and hyphens. This pattern ensures compatibility with GitHub's repository naming constraints and prevents misinterpretation of malformed input.

#### Path Traversal Prevention

Input containing `..` is rejected to prevent directory traversal attacks. This check blocks attempts to reference parent directories through the repository name, which could lead to unintended file access.

#### Shell Injection Detection

The validator rejects any input containing shell metacharacters: `;`, `&`, `|`, `` ` ``, `$`, `()`, `{}`, `[]`, `!`, `~`. These characters could be interpreted by the shell when constructing Git clone commands, potentially executing arbitrary code.

### Validation Flow

```mermaid
flowchart TD
    A["User Input<br/>owner/repo"] --> B{"Format Match<br/>owner/repo?"}
    B -->|No| C["❌ Invalid Format Error"]
    B -->|Yes| D{"Contains '..'?"}
    D -->|Yes| E["❌ Path Traversal Error"]
    D -->|No| F{"Contains Shell<br/>Metacharacters?"}
    F -->|Yes| G["❌ Injection Error"]
    F -->|No| H["✅ Valid Repository"]
```

## Git Cloning & Authentication

wikigen supports two authentication methods for Git cloning: SSH (default) and HTTPS with Personal Access Tokens (PAT).

### Authentication Methods

#### SSH Authentication

When no GitHub token is provided, wikigen uses SSH for cloning. This is the default behavior and requires SSH keys configured with GitHub.

**URL Transformation:**
```
Input:  https://github.com/owner/repo
Output: git@github.com:owner/repo.git
```

#### PAT Authentication

When a GitHub token is provided via the `-token` flag or `GITHUB_TOKEN` environment variable, wikigen uses HTTPS with embedded credentials.

**URL Transformation:**
```
Input:  https://github.com/owner/repo
Output: https://<TOKEN>@github.com/owner/repo
```

Sources: [main.go:147-171](main.go:147-171)

### Clone Implementation

The `gitClone` function handles repository acquisition:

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

Sources: [main.go:147-171](main.go:147-171)

### Clone Strategy

The clone operation implements a fast, efficient strategy:

1. **Shallow Cloning**: Uses `--depth=1` to download only the latest commit, reducing bandwidth and storage requirements
2. **Single Branch**: Passes `--single-branch` to avoid fetching all branches
3. **Incremental Updates**: If the repository already exists locally, runs `git pull --ff-only` to update it with a fast-forward merge
4. **Isolation**: Clones into a project-specific directory to support concurrent multi-repository processing

### Authentication Selection Flow

```mermaid
flowchart TD
    A["Start Clone"] --> B{"GitHub Token<br/>Provided?"}
    B -->|Yes| C["Transform URL to HTTPS<br/>with embedded credentials"]
    B -->|No| D["Transform URL to SSH<br/>git@github.com format"]
    C --> E["Clone with --depth=1<br/>--single-branch"]
    D --> E
    E --> F{"Repository<br/>Exists?"}
    F -->|Yes| G["Run git pull<br/>--ff-only"]
    F -->|No| H["Fresh Clone"]
    G --> I["✅ Complete"]
    H --> I
```

## Repository Directory Organization

wikigen maintains a structured directory layout to support parallel processing and multi-repository operations without conflicts.

### Directory Structure

```
.repos/                          # Clone directory (configurable via -clone-dir)
├── owner1_repo1/               # Cloned source code
│   ├── .git/
│   ├── src/
│   └── ...
├── owner2_repo2/
│   ├── .git/
│   ├── src/
│   └── ...
└── owner3_repo3/

wiki-output/                     # Output directory (configurable via -o)
├── project1/
│   ├── Home.md
│   ├── _Sidebar.md
│   ├── System-Overview.md
│   ├── Architecture-and-Design.md
│   └── ...
├── project2/
│   ├── Home.md
│   ├── _Sidebar.md
│   └── ...
└── project3/
```

Sources: [main.go:474-522](main.go:474-522), [README.md:115-123](README.md:115-123)

### Naming Conventions

#### Clone Directory Naming

Repositories are cloned into directories named with the pattern `{owner}_{repoName}`. This convention prevents collisions when the same repository name exists under different owners, and provides readable directory names for manual inspection.

Example:
```
octocat_Hello-World → github.com/octocat/Hello-World
tomohiro-owada_wikigen → github.com/tomohiro-owada/wikigen
```

#### Output Directory Naming

The output directory is organized by project name. For single-repository wikis, the project name defaults to the repository name. For multi-repository wikis, the project name is explicitly specified in `repos.txt`.

Sources: [main.go:509, 518](main.go:509,518)

### Path Resolution

All directory paths are converted to absolute paths to ensure consistency across different working directory contexts and to support relative flag values.

```go
absLocal, _ := filepath.Abs(localDir)
repoDir, _ := filepath.Abs(filepath.Join(cloneDir, fmt.Sprintf("%s_%s", owner, repoName)))
wikiDir, _ := filepath.Abs(filepath.Join(outputDir, projectName))
```

Sources: [main.go:492, 509, 518](main.go:492,509,518)

## Multi-Repository Support

wikigen supports grouping multiple repositories into a single wiki project, enabling cross-repository documentation that shows how services and components interact.

### Repository List Format

The `repos.txt` file supports two formats:

#### Standalone Repositories

```
owner/repo1
owner/repo2
owner/repo3
```

Each repository generates its own independent wiki.

#### Grouped Repositories

```
myproject:owner/frontend-repo
myproject:owner/backend-repo
myproject:owner/shared-repo
```

All repositories under the same project name are merged into a single wiki with shared Home.md and _Sidebar.md files.

Sources: [README.md:95-106](README.md:95-106)

### Repository List Parsing

The `parseRepoList` function handles both formats:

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

Sources: [main.go:672-688](main.go:672-688)

The parser distinguishes standalone and grouped formats by checking for a colon separator. If a colon exists and the part before it contains no slashes, it is treated as a project name with a grouped repository. Otherwise, it is treated as a standalone repository.

### RepoEntry Data Structure

The `RepoEntry` type represents a single repository entry:

```go
type RepoEntry struct {
	Project string // group name (empty = standalone)
	Repo    string // owner/repo
}
```

Sources: [main.go:71-75](main.go:71-75)

For standalone repositories, the `Project` field is empty. For grouped repositories, `Project` contains the project name used to organize them.

### Multi-Repository Wiki Generation

When multiple repositories are processed as a single project:

1. All repositories are cloned to separate directories in `.repos/`
2. All cloned directories are passed to Claude Code via `--add-dir` flags
3. Claude Code can Read, Grep, and Glob across all repositories simultaneously
4. A single Home.md and _Sidebar.md are generated listing all repositories
5. The structure determination and page generation processes can generate cross-repository pages explaining how services interact

Sources: [main.go:495-514, 527](main.go:495-514,527)

### Multi-Repository Organization Flow

```mermaid
flowchart TD
    A["repos.txt"] --> B["Parse Repository List"]
    B --> C{Grouped<br/>or Standalone?}
    C -->|Standalone| D["Create Task<br/>per Repository"]
    C -->|Grouped| E["Create Single Task<br/>for Project"]
    D --> F["Clone Each<br/>Repository"]
    E --> G["Clone Multiple<br/>Repositories"]
    F --> H["Pass repoDirs<br/>to Claude Code"]
    G --> H
    H --> I["Generate<br/>Unified Wiki"]
```

## Concurrent Repository Operations

wikigen supports processing multiple repositories in parallel to reduce overall generation time.

### Parallelism Levels

Two independent parallelism flags control concurrency:

- **`-p` flag**: Parallel repository/project processing (default: 1)
- **`-pp` flag**: Parallel page generation per project (default: 3)

Example: `wikigen -f repos.txt -p 2 -pp 5` processes 2 repositories in parallel, with each repository generating up to 5 pages concurrently.

Sources: [main.go:912-913](main.go:912-913), [README.md:147, 148](README.md:147,148)

### Semaphore-Based Concurrency

Repository-level parallelism is implemented using a buffered channel as a semaphore:

```go
sem := make(chan struct{}, parallel)
var wg sync.WaitGroup

for _, t := range tasks {
	wg.Add(1)
	sem <- struct{}{}           // Acquire semaphore
	go func(t task) {
		defer wg.Done()
		defer func() { <-sem }() // Release semaphore
		// Process repository...
	}(t)
}
wg.Wait()
```

Sources: [main.go:1018-1047](main.go:1018-1047)

This pattern ensures that no more than `parallel` goroutines access clone and generation logic simultaneously, preventing resource exhaustion and filesystem contention.

## Error Handling & Validation

Repository operations include comprehensive error handling and validation to ensure reliability.

### Pre-Processing Validation

All repositories are validated immediately after parsing, before any cloning occurs:

```go
for _, repo := range repos {
	if err := validateRepo(repo); err != nil {
		return result, err
	}
}
```

Sources: [main.go:481-486](main.go:481-486)

This early validation catches errors before significant operations begin, providing immediate feedback to the user.

### Clone Failures

If a clone operation fails, the entire wiki generation for that repository fails with a descriptive error:

```
❌ clone owner/repo: git clone: exit status 128: fatal: repository not found
```

The error is logged and processing continues with other repositories (if multiple are being processed).

### Local Directory Mode

For local development and testing, wikigen supports the `-local` flag to use an existing directory instead of cloning:

```bash
./wikigen -local ./my-repo-dir -o ./wiki-output
```

This bypasses all Git operations and uses the local directory directly, identified by its base directory name or an explicit project name from positional arguments.

Sources: [main.go:903, 918-919, 967-973](main.go:903,918-919,967-973)

## Security Considerations

Repository management implements multiple security layers:

### Input Validation

All user input is validated against whitelist patterns and blocklists before use, preventing injection attacks and malformed operations.

### Safe URL Construction

Repository URLs are constructed using string replacement operations on validated input only, never by concatenating user input directly into shell commands.

### Shallow Cloning

Using `--depth=1` and `--single-branch` limits downloaded data and reduces attack surface by avoiding retrieval of all repository history and branches.

### Token Handling

GitHub PAT tokens are embedded in URLs only at the time of Git clone execution and are never logged or stored. Tokens are passed via environment variables or command-line flags, using the same secure mechanisms as other credential handling systems.

Sources: [main.go:81-92, 147-171](main.go:81-92,147-171)

## Related Pages

- [System Overview](System-Overview) — Introduction to wikigen, its purpose, and architecture
- [Architecture & Design](Architecture-and-Design) — Overall system architecture and core data structures
- [CLI Interface & Flags](CLI-Interface-and-Flags) — Command-line interface including repository input specifications
- [Configuration & Environment](Configuration-and-Environment) — Configuration system and environment variables
- [Multi-Repository Wikis](Multi-Repository-Wikis) — Detailed guide to multi-repository wiki features
- [Parallel Processing](Parallel-Processing) — Concurrency model and parallelism controls
- [Error Handling & Retry Strategy](Error-Handling-and-Retry-Strategy) — Error handling mechanisms during wiki generation
- [Input Validation & Security](Input-Validation-and-Security) — Comprehensive security measures in wikigen
