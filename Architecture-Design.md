# Architecture & Design

wikigen follows a two-phase architecture for generating GitHub Wiki documentation from source code. The system is built as a single Go binary that orchestrates repository cloning, wiki structure determination via Claude Code, and parallel page generation. This page explains the high-level design, workflow, component relationships, and the rationale behind key architectural decisions.

## System Overview

The wikigen architecture consists of three main layers:

1. **Repository Access Layer** — Fetches and manages source code via `git clone` with support for both SSH and HTTPS (PAT) authentication
2. **Structure Determination Layer** — Uses Claude Code to analyze repositories and determine the optimal wiki structure
3. **Concurrent Generation Layer** — Generates individual wiki pages in parallel using goroutines with configurable concurrency limits

wikigen is deployed as a single executable binary with no external dependencies beyond git and the Claude CLI. See [Installation & Setup](Installation-Setup) for build and deployment information, and [System Overview](System-Overview) for the project's purpose and technology stack.

## Two-Phase Workflow

The generation process follows a fixed two-phase sequence: first determine the structure, then generate all pages in parallel.

```mermaid
flowchart TD
    A["Start"] --> B["Load Repositories"]
    B --> C["Validate Repo Format"]
    C --> D["Git Clone/Pull"]
    D --> E["Phase 1: Structure<br/>Determination"]
    E --> F["Claude Code:<br/>Analyze Codebase"]
    F --> G["Parse XML Response<br/>to Page List"]
    G --> H["Write Home.md<br/>& _Sidebar.md"]
    H --> I{"Dry-Run<br/>Mode?"}
    I -->|Yes| J["Exit"]
    I -->|No| K["Phase 2: Parallel<br/>Generation"]
    K --> L["Spawn Goroutines<br/>with Semaphore"]
    L --> M["Generate Pages<br/>in Parallel"]
    M --> N["Auto-Retry<br/>Failed Pages"]
    N --> O["Write JSON Results"]
    O --> P["Done"]
```

### Phase 1: Structure Determination

In Phase 1, wikigen sends the cloned repositories to Claude Code with a system prompt enforcing XML output format. Claude Code analyzes the codebase and returns an XML structure defining all pages the wiki should contain.

```mermaid
sequenceDiagram
    participant wikigen
    participant Claude as Claude Code<br/>Agent
    participant Tools as Claude Tools
    participant Repo as Source Code

    wikigen->>Claude: structure prompt<br/>+ repo dirs
    Claude->>Tools: Read, Grep, Glob<br/>to analyze code
    Tools->>Repo: scan codebase
    Repo-->>Tools: code content
    Tools-->>Claude: analysis results
    Claude-->>wikigen: XML wiki_structure
    wikigen->>wikigen: parsePages()<br/>XML → WikiPage[]
```

The XML response contains the complete page structure:

```xml
<wiki_structure>
  <title>Project Title</title>
  <description>Project description</description>
  <pages>
    <page id="page-1">
      <title>System Overview</title>
      <filename>System-Overview</filename>
      <description>What this page covers</description>
      <importance>high</importance>
      <relevant_files>
        <file_path>main.go</file_path>
      </relevant_files>
    </page>
  </pages>
</wiki_structure>
```

This structure is parsed into an in-memory `WikiPage` slice (source: main.go:399-434) which drives all subsequent page generation.

### Phase 2: Parallel Page Generation

After structure determination, wikigen generates each page in parallel using goroutines controlled by a semaphore. Each page generation:

1. Invokes Claude Code with the `pagePrompt` and page-specific context
2. Waits for Claude to write the .md file directly
3. Retries up to 3 times on failure
4. Logs errors to `_errors.log` with timestamps

The parallel architecture uses two concurrency levels:

- **Repository-level parallelism** (`-p` flag): Multiple repositories/projects processed simultaneously
- **Page-level parallelism** (`-pp` flag): Pages within a single project generated in parallel

```mermaid
flowchart TD
    A["All Pages<br/>in Queue"] --> B["Semaphore<br/>Init"]
    B --> C["WaitGroup<br/>Add"]
    C --> D["Acquire<br/>Semaphore Slot"]
    D --> E["Goroutine:<br/>Generate Page"]
    E --> F["claudeCall"]
    F --> G{"File<br/>Written?"}
    G -->|Yes| H["Success"]
    G -->|No| I{"Retry<br/>< 3?"}
    I -->|Yes| F
    I -->|No| J["Log Error"]
    H --> K["Release<br/>Semaphore"]
    J --> K
    K --> L["Signal<br/>WaitGroup"]
    L --> M{"All Pages<br/>Done?"}
    M -->|No| D
    M -->|Yes| N["Results"]
```

## Core Data Structures

The data flow relies on four key types defined in main.go:

| Type | Purpose | Key Fields |
|------|---------|-----------|
| **WikiPage** | Single page in wiki | ID, Title, Filename, Description, Content |
| **RepoEntry** | Repository reference | Project (group name), Repo (owner/repo) |
| **Progress** | Real-time progress tracking | totalItems, doneItems (atomic), current (status map) |
| **WikiResult** | JSON output structure | Project, Repos, OutputDir, Pages[], TotalPages, Failed, Duration, Status |

See [Code Structure & Components](Code-Structure-Components) for detailed information about these types and related functions.

## Concurrency & Synchronization

wikigen uses Go's standard synchronization primitives for thread-safe concurrent generation:

- **sync.WaitGroup** — Waits for all goroutines to complete
- **Channel (buffered)** — Implements semaphore to limit concurrent goroutines
- **sync.atomic.AddInt32** — Thread-safe counter updates for progress tracking
- **sync.Mutex** — Protects shared maps in Progress struct

Example semaphore implementation (source: main.go:567-617):

```go
// pageParallel = 3 (from -pp flag)
pageSem := make(chan struct{}, pageParallel)
var pageWg sync.WaitGroup

for i := range allPages {
    pageWg.Add(1)
    pageSem <- struct{}{}    // Acquire semaphore
    go func(idx int) {
        defer pageWg.Done()
        defer func() { <-pageSem }()  // Release semaphore

        // Generate page...
    }(i)
}
pageWg.Wait()  // Wait for all to complete
```

This design ensures that exactly N pages are generated concurrently, preventing resource exhaustion while maximizing parallelism.

## Claude Code Integration

wikigen invokes Claude Code via the CLI using the `-p` flag, which enables the agentic exploration capabilities (Read, Grep, Glob, Bash tools). Two distinct prompts are used:

### 1. Structure Prompt

Sent to Claude Code once per project, with all repository directories added via `--add-dir` flags. The XML system prompt (source: main.go:175-181) enforces raw XML output without markdown wrappers:

```
CRITICAL INSTRUCTIONS FOR XML RESPONSES:
1. Return ONLY the raw XML - no markdown code fences, no backticks, no explanation
2. Do NOT wrap XML in triple backticks or markdown code blocks
3. Do NOT add any text before or after the XML
4. Start directly with the opening XML tag and end with the closing XML tag
5. Ensure the XML is well-formed and valid
```

The structure prompt (source: main.go:183-272) instructs Claude Code to:
- Analyze all repositories thoroughly using Read, Grep, Glob, Bash tools
- Determine pages based on what actually exists in the codebase
- Create only pages with substantial code evidence
- Return results in the specified XML schema

### 2. Page Prompt

Sent once per page, with access to all repository directories and a complete list of all other pages for cross-linking. The page prompt (source: main.go:275-361) requires:
- Reading actual source files, not speculation
- Extensive use of Mermaid diagrams
- Source citations with file paths and line numbers
- Formal technical language
- Structured sections (introduction, detailed sections, tables, code snippets, related pages)

The Claude CLI invocation (source: main.go:116-142):

```go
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
```

## Error Handling & Retry Strategy

wikigen implements automatic retry logic for failed page generations:

- **Max Retries**: 3 attempts per page (source: main.go:582)
- **Failure Detection**: File not written or file size < 200 bytes (source: main.go:601-602)
- **Error Logging**: Errors appended to `_errors.log` with timestamps (source: main.go:462-469)
- **Partial Results**: Generated pages are preserved even if some pages fail

Error log entry example:

```
[14:23:45] Page 5/20: API-Specification — failed after 3 attempts
```

The `-retry` flag enables a dedicated retry mode that processes only failed pages without full regeneration (source: main.go:741-877). This is useful for resuming interrupted generation or fixing transient Claude API issues.

See [Error Handling & Retry Mechanism](Error-Handling-Retry) for complete details.

## Repository Access & Authentication

wikigen supports two authentication mechanisms for git clone:

| Method | When Used | Example |
|--------|-----------|---------|
| **SSH** | No PAT provided | Auto-converts HTTPS URL to `git@github.com:owner/repo.git` |
| **HTTPS + PAT** | PAT provided via `-token` or `GITHUB_TOKEN` env var | Inserts token: `https://token@github.com/owner/repo` |

Git clone uses shallow (`--depth=1 --single-branch`) flags for performance (source: main.go:167). If a repository is already cloned, `git pull --ff-only` updates it instead of re-cloning (source: main.go:148-152).

See [Repository Access & Authentication](Repository-Access-Authentication) for security considerations.

## Input Validation & Security

All repository inputs are validated against security patterns before any git operations:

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

This validation (source: main.go:79-92) prevents path traversal attacks and shell injection attacks. In `-local` mode, validation is skipped (source: main.go:482).

See [Input Validation & Security](Input-Validation-Security) for the complete threat model.

## Output Structure

wikigen generates GitHub Wiki-compatible files in a project-specific directory:

```
wiki-output/
├── project-name/
│   ├── Home.md                 # Table of contents
│   ├── _Sidebar.md            # Left sidebar navigation
│   ├── System-Overview.md
│   ├── Architecture-Design.md
│   ├── API-Specification.md
│   ├── ...other pages...
│   └── _errors.log            # Error log (if any failures)
```

The **Home.md** file is generated from the wiki structure with cross-links to all pages (source: main.go:640-659). The **_Sidebar.md** file enables GitHub Wiki's left navigation (source: main.go:661-666).

For multi-repository projects, a single Home.md lists all source repositories at the top (source: main.go:647-652).

See [Output Format & Wiki Structure](Output-Format-Wiki-Structure) for file naming conventions and directory layout.

## JSON Output Format

When the `-json` flag is used, wikigen outputs structured results to stdout suitable for CI/CD integration:

```json
[
  {
    "project": "project-name",
    "repos": ["owner/repo"],
    "output_dir": "/path/to/wiki-output/project-name",
    "pages": [
      {
        "title": "System Overview",
        "filename": "System-Overview",
        "size": 5432,
        "status": "ok"
      }
    ],
    "total_pages": 15,
    "failed": 0,
    "duration": "2m45s",
    "status": "completed"
  }
]
```

The **WikiResult** type (source: main.go:96-112) contains all result metadata. See [JSON Output & Structured Results](JSON-Output-Structured-Results) for integration examples.

## Design Rationale

### Why Claude Code Agent instead of RAG/Embedding?

wikigen deliberately avoids embedding-based retrieval (RAG). Instead, it provides the entire repository directory to Claude Code using the `--add-dir` flag. This design choice:

- **Eliminates embedding dependencies** — No Ollama, no vector database, no embedding model
- **Improves code understanding** — Claude Code agent explores code dynamically using Read, Grep, Glob, Bash
- **Avoids retrieval gaps** — No risk of important files being missed by RAG ranking
- **Simplifies deployment** — Single Go binary + Claude CLI, zero infrastructure

The Claude Code agent's native tools (Read, Grep, Glob) are more effective at code exploration than pre-computed embeddings.

### Why Two Phases?

The structure-first design provides several benefits:

1. **Determinism** — All pages are defined upfront; generation is purely data-driven
2. **Progress Visibility** — User sees page count before generation begins
3. **Parallelization** — All pages can be generated independently in parallel
4. **Resumability** — Failed pages can be retried without re-determining structure
5. **User Control** — Dry-run mode (`-dry-run`) allows preview before generation starts

### Why Parallel Generation?

Two-level parallelism (repositories and pages) balances resource usage:

- **Repository parallelism** (`-p`): Useful for batch processing many small repos
- **Page parallelism** (`-pp`): Useful for projects with many pages

The semaphore pattern (buffered channel) prevents unbounded goroutine creation while allowing fine-grained concurrency control.

### Why Atomic Operations for Progress?

The Progress struct uses `atomic.AddInt32` for the done counter (source: main.go:24, 40) to avoid lock contention during high-frequency updates. With `-pp 10`, pages complete 10 at a time; atomic operations are more efficient than mutex protection for simple counters.

## Language & Localization Support

wikigen can generate documentation in 10+ languages via the `-lang` flag. The `languageName()` function (source: main.go:364-376) maps language codes to full names for inclusion in Claude prompts. Supported languages:

- `ja` — Japanese (日本語) [default]
- `en` — English
- `zh` — Mandarin Chinese (中文)
- `zh-tw` — Traditional Chinese (繁體中文)
- `es` — Spanish (Español)
- `kr` — Korean (한국어)
- `vi` — Vietnamese (Tiếng Việt)
- `pt-br` — Brazilian Portuguese (Português Brasileiro)
- `fr` — French (Français)
- `ru` — Russian (Русский)

See [Language Support & Localization](Language-Support-Localization) for details.

## Configuration & Environment

wikigen configuration comes from three sources in order of precedence:

1. **CLI flags** (highest priority)
2. **Environment variables**
3. **Default values** (lowest priority)

The `.env` and `.env.local` files are loaded automatically (source: main.go:719-739). See [Configuration & Environment Variables](Configuration-Environment) for complete reference.

## Related Pages

- [System Overview](System-Overview) — Project purpose, core capabilities, and comparison with alternatives
- [Installation & Setup](Installation-Setup) — Prerequisites, build instructions, and initial configuration
- [CLI Usage & Commands](CLI-Usage-Commands) — Complete command reference and usage examples
- [Code Structure & Components](Code-Structure-Components) — Data types, key functions, and module organization
- [Claude Code Integration](Claude-Code-Integration) — How wikigen invokes Claude CLI and processes responses
- [Parallel Processing & Concurrency](Parallel-Processing-Concurrency) — Goroutines, semaphores, and synchronization details
- [Error Handling & Retry Mechanism](Error-Handling-Retry) — Retry strategy and failure recovery
- [Repository Access & Authentication](Repository-Access-Authentication) — SSH and PAT authentication methods
- [Output Format & Wiki Structure](Output-Format-Wiki-Structure) — Generated file structure and format
- [Configuration & Environment Variables](Configuration-Environment) — Configuration reference and precedence rules
