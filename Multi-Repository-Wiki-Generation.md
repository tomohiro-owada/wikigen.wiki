# Multi-Repository Wiki Generation

Multi-repository wiki generation is the ability to combine multiple GitHub repositories into a single, unified wiki that documents the entire project ecosystem. wikigen supports two operational modes: standalone mode (individual wiki per repository) and grouped mode (multiple repositories merged into one wiki with cross-repository documentation). This enables project teams to maintain comprehensive documentation spanning frontend, backend, shared libraries, and service layers within a single cohesive wiki.

The grouping mechanism uses a simple prefix format in the repository list (`project:owner/repo`) to organize related repositories under a project name. When multiple repositories are grouped together, wikigen generates cross-repository architecture pages, inter-service communication flows, and unified API documentation that shows how components interact across the entire system.

## Repository Entry Format

wikigen supports flexible repository input through the `RepoEntry` data structure, which stores both the project group name (optional) and the repository identifier.

### Data Structure

```go
type RepoEntry struct {
	Project string // group name (empty = standalone)
	Repo    string // owner/repo
}
```

Sources: [tomohiro-owada_wikigen/main.go:72-75](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L72-L75)

### Parsing Logic

The `parseRepoList` function reads lines from `repos.txt` or command-line input and produces two separate collections: standalone repositories and project-grouped repositories. The parsing logic uses the presence of a colon (`:`) without a forward slash in the prefix to distinguish the two formats.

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

Sources: [tomohiro-owada_wikigen/main.go:674-690](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L674-L690)

## Standalone vs Grouped Wiki Modes

wikigen operates in two distinct modes determined by the repository input format:

| Aspect | Standalone Mode | Grouped Mode |
|--------|-----------------|--------------|
| **Input Format** | `owner/repo` | `project:owner/repo` |
| **Wiki Count** | One wiki per repository | One wiki for all grouped repos |
| **Output Directory** | `wiki-output/{repo-name}/` | `wiki-output/{project}/` |
| **Documentation Scope** | Single repository only | Cross-repository, entire project |
| **Use Case** | Individual projects, libraries | Microservices, monorepos, multi-service systems |
| **Architecture Pages** | Repository-specific | System-wide interactions |

### Standalone Mode Example

```
owner/frontend-repo
owner/backend-repo
owner/shared-utils
```

Each repository generates its own independent wiki in separate directories:
- `wiki-output/frontend-repo/`
- `wiki-output/backend-repo/`
- `wiki-output/shared-utils/`

### Grouped Mode Example

```
myproject:owner/frontend-repo
myproject:owner/backend-repo
myproject:owner/shared-utils
```

All three repositories generate a single, unified wiki:
- `wiki-output/myproject/`

The grouping mechanism is handled during task building in the main function. The code separates standalone and grouped entries, then creates individual tasks for each.

```go
standalone, groups := parseRepoList(lines)
for _, entry := range standalone {
	parts := strings.Split(entry.Repo, "/")
	name := entry.Repo
	if len(parts) >= 2 {
		name = parts[len(parts)-1]
	}
	tasks = append(tasks, task{name: name, repos: []string{entry.Repo}})
}
for project, repoList := range groups {
	tasks = append(tasks, task{name: project, repos: repoList})
}
```

Sources: [tomohiro-owada_wikigen/main.go:977-988](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L977-L988)

## Multi-Repository Wiki Structure

When multiple repositories are grouped into a single project, wikigen generates a unified wiki with the following characteristics:

### Home Page Organization

The Home.md page includes a dedicated "Repositories" section listing all repositories in the project when multiple repos are present. This provides readers with quick reference to the source repositories.

```go
if len(repos) > 1 {
	home.WriteString("## Repositories\n\n")
	for _, r := range repos {
		home.WriteString(fmt.Sprintf("- %s\n", r))
	}
	home.WriteString("\n")
}
```

Sources: [tomohiro-owada_wikigen/main.go:647-652](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L647-L652)

### Cross-Repository Documentation

The structure determination phase receives the complete list of repositories and generates documentation according to multi-repository rules. The `structurePrompt` function embeds explicit guidance for handling multiple repositories:

```
## Rules for Multi-Repository Projects
- When multiple repositories form one project, create CROSS-REPOSITORY documentation
- Show how repositories interact with each other (e.g., frontend calls backend API)
- Create architecture pages that span all repositories
- Individual repository details should still get their own focused pages
- Clearly indicate which repository each page primarily covers
```

Sources: [tomohiro-owada_wikigen/main.go:225-230](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L225-L230)

This prompt guidance directs Claude to generate:
- **System Architecture** pages showing overall project structure
- **API Specification** pages documenting inter-service communication
- **Data Flow** pages illustrating how data moves between repositories
- **Service Integration** pages explaining dependencies and interactions
- **Component Interaction** diagrams and descriptions

## Multi-Repository Generation Workflow

The generation workflow for grouped repositories follows the same two-phase process as standalone repositories, but with expanded scope during the structure determination phase.

```mermaid
flowchart TD
    A["Read repos.txt or CLI input"] --> B["Parse repository entries"]
    B --> C{Repository format?}
    C -->|owner/repo| D["Create standalone task"]
    C -->|project:owner/repo| E["Group under project name"]
    D --> F["Build task list"]
    E --> F
    F --> G["Acquire semaphore<br/>for parallelism"]
    G --> H["Clone all repositories<br/>for this task"]
    H --> I["Invoke Claude<br/>with structurePrompt"]
    I --> J["Parse XML structure<br/>determine page list"]
    J --> K["Write Home.md<br/>and Sidebar.md"]
    K --> L["Generate pages<br/>in parallel"]
    L --> M["Apply auto-retry<br/>on failures"]
    M --> N["Write output to<br/>wiki-output/{project}/"]
    N --> O["Release semaphore"]
    O --> P["Continue next task"]
```

### Phase 1: Structure Determination

For multi-repository projects, the structure prompt includes all repositories:

```go
structureContent, err := claudeCall(claudePath, model, repoDirs,
	xmlSystemPrompt, structurePrompt(projectName, repos, language), wikiDir)
```

The `repoDirs` parameter is a list of all cloned repository directories. Claude Code receives access to the entire codebase and generates a unified structure considering all repositories together.

Sources: [tomohiro-owada_wikigen/main.go:529](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L529)

### Phase 2: Parallel Page Generation

Pages are generated in parallel using goroutines and a semaphore. Each page generation includes the complete list of all pages and all repositories for proper cross-linking:

```go
_, err := claudeCall(claudePath, model, repoDirs, "",
	pagePrompt(*page, allPages, projectName, repos, language), wikiDir)
```

Sources: [tomohiro-owada_wikigen/main.go:594](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L594)

The `pagePrompt` includes all repositories in context, allowing Claude to reference how each page relates to the multi-repository system.

## Output Directory Layout

The output directory structure differs based on the wiki mode:

### Standalone Mode Output

```
wiki-output/
├── frontend-repo/
│   ├── Home.md
│   ├── _Sidebar.md
│   ├── System-Overview.md
│   ├── API-Specification.md
│   └── ...
├── backend-repo/
│   ├── Home.md
│   ├── _Sidebar.md
│   └── ...
└── shared-utils/
    ├── Home.md
    └── ...
```

### Grouped Mode Output

```
wiki-output/
└── myproject/
    ├── Home.md                          # Single entry point
    ├── _Sidebar.md                      # Unified navigation
    ├── System-Architecture.md           # Cross-repository
    ├── API-Specification.md             # Shows inter-service calls
    ├── Frontend-Component-Catalog.md    # References backend APIs
    ├── Backend-Data-Model.md            # References shared utils
    └── _errors.log                      # Errors across all repos
```

## Task-Based Parallelism

wikigen builds a task list where each task represents one wiki to generate. Tasks are executed in parallel using goroutines and a semaphore controlled by the `-p` (parallel projects/repos) flag.

```go
type task struct {
	name  string      // project name or repo name
	repos []string    // list of repositories for this task
}
var tasks []task
```

Sources: [tomohiro-owada_wikigen/main.go:963-966](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L963-L966)

For a repos.txt with mixed formats:

```
# Standalone repos
frontend-only/app
backend-only/service

# Grouped project
platform:owner/frontend
platform:owner/backend
platform:owner/shared
```

wikigen creates three tasks:
1. Task: `app` (standalone) → generates `wiki-output/app/`
2. Task: `service` (standalone) → generates `wiki-output/service/`
3. Task: `platform` (grouped) → generates `wiki-output/platform/` using all three repos

## Repository Cloning for Multi-Repo Tasks

When a task includes multiple repositories, all repositories are cloned before the structure determination phase. The clone operation creates separate directories for each repository within the clone directory:

```go
for _, repo := range repos {
	repoURL := repo
	if !strings.HasPrefix(repo, "http") {
		repoURL = fmt.Sprintf("https://github.com/%s", repo)
	}

	parts := strings.Split(strings.TrimPrefix(strings.TrimPrefix(repoURL,
		"https://github.com/"), "https://gitlab.com/"), "/")
	owner := parts[0]
	repoName := strings.TrimSuffix(parts[1], ".git")

	repoDir, _ := filepath.Abs(filepath.Join(cloneDir,
		fmt.Sprintf("%s_%s", owner, repoName)))
	if err := gitClone(repoURL, token, repoDir); err != nil {
		return result, fmt.Errorf("clone %s: %w", repo, err)
	}
	repoDirs = append(repoDirs, repoDir)
}
```

Sources: [tomohiro-owada_wikigen/main.go:497-516](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L497-L516)

The clone directory naming scheme `{owner}_{repoName}` ensures unique paths even when repositories have the same name but different owners.

## Multi-Repo JSON Output

When using the `-json` flag, the output includes complete information about multi-repository generation:

```json
[
  {
    "project": "myproject",
    "repos": [
      "owner/frontend-repo",
      "owner/backend-repo",
      "owner/shared-utils"
    ],
    "output_dir": "/path/to/wiki-output/myproject",
    "pages": [
      {
        "title": "System Architecture",
        "filename": "System-Architecture",
        "size": 5432,
        "status": "ok"
      },
      ...
    ],
    "total_pages": 15,
    "failed": 0,
    "duration": "2m15s",
    "status": "completed"
  }
]
```

The `repos` array shows all repositories included in this wiki, and the `project` field contains the grouping name.

## Command-Line Usage Examples

### Generate standalone wikis

```bash
./wikigen owner/frontend owner/backend owner/shared
# Creates three separate wikis in wiki-output/{repo-names}/
```

### Generate grouped wiki

```bash
./wikigen -r "myproject:owner/frontend,myproject:owner/backend,myproject:owner/shared"
# Creates one wiki in wiki-output/myproject/
```

### Mixed mode from repos.txt

```bash
./wikigen -f repos.txt -p 2 -pp 3
# Processes both standalone and grouped wikis
# -p 2: up to 2 concurrent wiki generations
# -pp 3: up to 3 pages generated in parallel per wiki
```

### Dry-run for multi-repo project

```bash
./wikigen -dry-run -f repos.txt
# Shows planned structure without generating content
# Useful for validating the project grouping configuration
```

## Local Development Mode

wikigen includes a `-local` flag that bypasses repository cloning and works with a local directory. For multi-repository development, you can organize repositories locally and specify the working directory:

```bash
./wikigen -local /path/to/project/monorepo myproject
# myproject: the wiki project name (used in output path)
# /path/to/project/monorepo: the local directory containing all code
```

In local mode, all code discovery and analysis happens within the specified directory, making it suitable for development and testing without requiring GitHub access.

Sources: [tomohiro-owada_wikigen/main.go:492-495](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L492-L495)

## Architectural Advantages of Grouped Mode

Grouped wiki generation provides several advantages for project documentation:

1. **Unified Navigation**: Single sidebar and table of contents for entire project
2. **Consistent Terminology**: Claude analyzes all repositories together, maintaining consistent naming and explanation
3. **Cross-Repository Links**: Pages can naturally reference components across repositories
4. **Holistic Architecture**: Architecture pages can explain system-wide data flows and service interactions
5. **Reduced Documentation Duplication**: Shared concerns (authentication, logging, configuration) documented once with project-wide context

## Error Handling in Multi-Repo Generation

Errors in multi-repository generation are tracked per project (per wiki) in `_errors.log`. Each failed page is logged with timestamp and retry attempt information. The `-retry` flag can regenerate failed pages across the entire wiki-output directory, including multi-repo projects.

Sources: [tomohiro-owada_wikigen/main.go:462-470](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L462-L470)

## Related Pages

- [System Overview](System-Overview) — Project purpose and high-level capabilities
- [CLI Usage & Commands](CLI-Usage-Commands) — Complete command reference and usage patterns
- [Architecture & Design](Architecture-Design) — Two-phase generation workflow and design decisions
- [Code Structure & Components](Code-Structure-Components) — Data types including RepoEntry and WikiResult
- [Output Format & Wiki Structure](Output-Format-Wiki-Structure) — GitHub Wiki file format and directory structure
- [Parallel Processing & Concurrency](Parallel-Processing-Concurrency) — Multi-level parallelism and goroutine coordination
- [Claude Code Integration](Claude-Code-Integration) — How Claude receives repository context
- [Configuration & Environment Variables](Configuration-Environment) — Configuration options for wiki generation
