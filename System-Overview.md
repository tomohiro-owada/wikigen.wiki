# System Overview

wikigen is a single Go binary command-line tool that generates GitHub Wiki-compatible documentation directly from source code repositories using Claude Code. Unlike traditional documentation generators that rely on RAG (Retrieval-Augmented Generation) and embedding pipelines, wikigen leverages Claude Code's native code analysis tools to read repository contents directly, determining optimal documentation structure and generating comprehensive wiki pages with zero additional infrastructure.

The project solves a critical challenge in modern software development: maintaining up-to-date technical documentation that reflects actual implementation. By automating documentation generation directly from source code analysis rather than embedding-based retrieval, wikigen ensures documentation accuracy while eliminating Docker, Ollama, embedding servers, and other infrastructure dependencies.

## Philosophy: Code-First Documentation

wikigen uses a principled approach to documentation generation that categorizes content into two tiers based on verifiability:

**A. Factual Documentation (directly from code)**
- System overview, architecture, and API specifications
- Database schema, migrations, and ORM models
- Configuration, environment variables, and feature flags
- Build, deployment, and testing infrastructure
- Authentication flows and authorization models
- Error handling and external integrations

**B. High-Confidence Inferences (from code patterns)**
- Processing flows derived from function call chains
- Security measures found in middleware and validation
- Performance optimization patterns in codebase

The system explicitly rejects pure speculation—pages are only created when substantial code evidence exists. This ensures documentation reliability and prevents the proliferation of inaccurate or outdated information.

Sources: [main.go:187-243](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

## Architecture Approach: Three-Phase Processing

wikigen operates through a three-phase pipeline that separates concerns and enables parallelism at multiple levels.

```mermaid
graph TD
    A["Input: Repository List"] --> B["Phase 1: Structure Determination"]
    B --> C["Claude Code analyzes codebase"]
    C --> D["Generate wiki_structure XML"]
    D --> E["Parse pages & metadata"]
    E --> F["Phase 2: Parallel Page Generation"]
    F --> G["Claude Code generates each page"]
    G --> H["Write .md files with retry"]
    H --> I["Phase 3: Output Assembly"]
    I --> J["Generate Home.md & _Sidebar.md"]
    J --> K["Create _errors.log if needed"]
    K --> L["GitHub Wiki compatible output"]
```

### Phase 1: Structure Determination

The first phase sends the repository contents to Claude Code with a structured prompt that analyzes what documentation pages are needed. Claude Code uses its native tools—Read, Grep, Glob, and Bash—to explore the codebase directly without any RAG or embedding preprocessing.

```go
func structurePrompt(projectName string, repos []string, language string) string {
    // Returns prompt requesting XML wiki structure output
    // Includes detailed rules about what pages to create
    return fmt.Sprintf(`You are an expert software architect...`)
}
```

The Claude Code session receives instructions to:
1. Read actual source files using the Read tool
2. Search for patterns using Grep
3. Discover files using Glob
4. Execute git commands via Bash to analyze history
5. Return only XML—no explanations or commentary

The response is a well-formed `<wiki_structure>` XML document containing page titles, filenames, descriptions, and relationships.

Sources: [main.go:175-273](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

### Phase 2: Parallel Page Generation

Once the structure is determined, the system generates each page in parallel using Go's concurrency primitives. A semaphore-based approach controls the degree of parallelism.

```go
var pageDone int32
pageSem := make(chan struct{}, pageParallel)
var pageWg sync.WaitGroup

for i := range allPages {
    pageWg.Add(1)
    pageSem <- struct{}{}
    go func(idx int) {
        // Generate single page with up to 3 retries
        // Validate minimum size (100+ characters)
        // Report success/failure to progress tracking
    }(i)
}
pageWg.Wait()
```

Each page generation invocation sends:
- The specific page title and description
- All other pages (for cross-linking context)
- The full repository code (via `--add-dir`)
- Instructions to use the Write tool directly

This approach ensures each Claude Code session has full context for generating accurate, well-linked documentation.

Sources: [main.go:563-615](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

### Phase 3: Output Assembly

The final phase generates the Home.md table of contents and _Sidebar.md navigation sidebar, then writes an _errors.log if any pages failed to generate.

```go
func writeHomeAndSidebar(wikiDir, projectName, structureContent string,
                        allPages []WikiPage, repos []string) {
    // Generate Home.md with project description and page listing
    // Generate _Sidebar.md for GitHub Wiki navigation
    // Both are immediately written to disk
}
```

The output directory structure is GitHub Wiki-compatible and ready to push directly to a `{repo}.wiki.git` repository.

Sources: [main.go:638-665](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

## Key Differentiators from Similar Tools

### 1. No RAG or Embedding Infrastructure

**Traditional approach (RAG-based):**
- Clone repository → Chunk files → Compute embeddings → Store vectors → Retrieve similar chunks → Pass to LLM

**wikigen approach (Direct Code Analysis):**
- Clone repository → Pass entire directory to Claude Code → Read/Grep/Glob directly → Write documentation

This eliminates the need for:
- Docker containers
- Ollama or other embedding servers
- Vector databases (Chroma, Pinecone, etc.)
- Complex dependency chains
- Configuration of embedding models

Sources: [README.md:282-283](https://github.com/tomohiro-owada/wikigen/blob/main/README.md)

### 2. Single Binary, Zero Installation Overhead

wikigen is distributed as a single compiled Go binary with no runtime dependencies beyond `git` and the `claude` CLI. This contrasts sharply with RAG-based systems that require:

- Multiple Python or Node.js environments
- Package manager setup (pip, npm, etc.)
- Version compatibility management
- Container runtime (Docker)
- Persistent storage for embeddings

A compiled Go binary can be:
- Downloaded directly to any Linux, macOS, or Windows machine
- Executed immediately without setup
- Versioned simply (one file per release)
- Embedded in CI/CD pipelines with minimal overhead

Sources: [main.go:1-17](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

### 3. Multi-Repository Documentation

wikigen supports grouping multiple repositories into a single wiki with cross-repository documentation pages. A `repos.txt` file specifies which repositories belong together:

```
# Standalone wikis
owner/frontend
owner/backend

# Multi-repo wiki: "myproject" groups 3 repos
myproject:owner/frontend
myproject:owner/backend
myproject:owner/shared
```

The structure determination phase receives all repositories simultaneously, allowing Claude Code to generate pages that explain how services interact across repository boundaries. This is particularly valuable for microservices architectures where documentation must span multiple codebases.

Sources: [main.go:672-688](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

### 4. Built-In Retry Logic with Per-Page Granularity

Each page generation includes automatic retry logic (up to 3 attempts by default). If the generated content is invalid or too small, the system retries without regenerating the entire wiki. Additionally, a `-retry` flag allows scanning existing output for failed pages and regenerating only those, enabling incremental recovery.

Sources: [main.go:580-610](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

## Core Data Structures

wikigen uses several key Go structs to organize its operation:

### Progress Tracking

```go
type Progress struct {
    mu         sync.Mutex
    totalItems int
    doneItems  int32
    current    map[string]string  // Active tasks and their status
}
```

Uses atomic operations to track completion count without lock contention, enabling real-time progress display without stuttering.

### Wiki Page Representation

```go
type WikiPage struct {
    ID          string  // Unique page identifier
    Title       string  // Display title
    Filename    string  // GitHub Wiki filename (title with hyphens)
    Description string  // One-line summary
    Content     string  // Full markdown content
}
```

### Repository Entry

```go
type RepoEntry struct {
    Project string  // Group name (empty = standalone)
    Repo    string  // owner/repo format
}
```

Supports both standalone and grouped repository specifications via the `repos.txt` parser.

### JSON Output Structures

```go
type WikiResult struct {
    Project    string           // Project/wiki name
    Repos      []string         // List of repositories
    OutputDir  string           // Output directory path
    Pages      []WikiPageResult // Per-page results
    TotalPages int              // Total pages planned
    Failed     int              // Count of failed pages
    Duration   string           // Elapsed time
    Status     string           // "running", "completed", "error"
}

type WikiPageResult struct {
    Title    string  // Page title
    Filename string  // Output filename
    Size     int     // Final file size in bytes
    Status   string  // "pending", "ok", "failed"
}
```

Enables programmatic consumption of generation results via the `-json` flag.

Sources: [main.go:19-112](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

## Claude Code Integration Strategy

wikigen operates by invoking Claude Code (`claude -p`) as a subprocess, passing repositories via `--add-dir` and receiving responses in specific formats (XML for structure, markdown for pages).

### Subprocess Communication

The system uses Go's `os/exec` package to invoke Claude Code with carefully constructed arguments:

```go
func claudeCall(claudePath, model string, repoDirs []string,
               systemPrompt, prompt, workDir string) (string, error) {
    args := []string{"-p", "--output-format", "text",
                    "--dangerously-skip-permissions"}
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
    // ... execute and capture output
}
```

### XML Response Handling

The structure determination phase returns XML wrapped in an `<wiki_structure>` root element. wikigen includes logic to clean responses that may include markdown code fences or extraneous text:

```go
func cleanXMLResponse(content string) string {
    // Remove markdown code fences if present
    // Trim to last </wiki_structure> tag
    // Remove thinking annotations if present
    return content
}
```

The cleaned XML is then parsed using string operations to extract page metadata.

Sources: [main.go:116-143](https://github.com/tomohiro-owada/wikigen/blob/main/main.go), [main.go:380-433](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

## Input Validation and Security

wikigen validates all repository inputs to prevent injection attacks and path traversal:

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

All repository specifications must:
1. Match the `owner/repo` format
2. Not contain path traversal sequences (`..`)
3. Not contain shell metacharacters (`;`, `&`, `|`, `` ` ``, `$`, etc.)

Sources: [main.go:77-92](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

## Concurrency Model

wikigen employs a two-level concurrency strategy:

**Repository-Level Parallelism:** Multiple repositories are processed concurrently using a buffered channel semaphore (controlled by `-p` flag, default 1).

**Page-Level Parallelism:** Within each repository, pages are generated concurrently using a buffered channel semaphore (controlled by `-pp` flag, default 3).

Progress tracking uses `sync.Mutex` for safety when updating the display map, and `sync/atomic` for the atomic counter to avoid contention on the done item count.

Sources: [main.go:21-58](https://github.com/tomohiro-owada/wikigen/blob/main/main.go), [main.go:1017-1048](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

## Configuration System

Configuration follows a standard precedence hierarchy:

1. **Hardcoded defaults** (lowest precedence)
2. **.env file** (`.env` or `.env.local`)
3. **Environment variables**
4. **CLI flags** (highest precedence)

The `.env.example` documents all available configuration options:

```bash
GITHUB_TOKEN=              # GitHub PAT (optional, SSH if empty)
CLAUDE_MODEL=              # Claude model (haiku, sonnet, opus)
WIKI_LANGUAGE=ja           # Output language (default: ja)
WIKI_PARALLEL=1            # Parallel repos (default: 1)
WIKI_PAGE_PARALLEL=3       # Parallel pages per repo (default: 3)
WIKI_OUTPUT_DIR=./wiki-output
WIKI_CLONE_DIR=./.repos
```

Sources: [.env.example:1-20](https://github.com/tomohiro-owada/wikigen/blob/main/.env.example), [main.go:692-737](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

## Supported Languages

The system supports multiple output languages via the `-lang` flag or `WIKI_LANGUAGE` environment variable. The language name is passed to Claude Code in both the structure determination and page generation prompts, ensuring all generated content uses the requested language:

- `ja` — Japanese (日本語) — default
- `en` — English
- `zh` — Mandarin Chinese (中文)
- `zh-tw` — Traditional Chinese (繁體中文)
- `es` — Spanish (Español)
- `kr` — Korean (한국어)
- `vi` — Vietnamese (Tiếng Việt)
- `pt-br` — Brazilian Portuguese (Português Brasileiro)
- `fr` — French (Français)
- `ru` — Russian (Русский)

Sources: [main.go:364-376](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

## Comparison with Existing Approaches

### DeepWiki (Service)
- **Pros:** User-friendly web interface, no setup required, hosted service
- **Cons:** UI-driven (not scriptable), SaaS dependencies, per-request billing, limited batch operations

### DeepWiki-Open (Self-hosted RAG)
- **Pros:** Open source, can be self-hosted, generates comprehensive documentation
- **Cons:** Requires Docker, Ollama, LLM backend, embedding infrastructure, higher operational complexity

### wikigen
- **Pros:** Single binary, zero infrastructure, scriptable, CI/CD friendly, multi-repository support, open source
- **Cons:** Requires Claude Code installation (not free), cannot run without internet access for Claude API

wikigen trades the breadth of capabilities offered by RAG systems for simplicity, reliability, and operational overhead. By having Claude Code directly read the codebase rather than relying on embedding-based retrieval, wikigen eliminates the risk of missing important code sections and reduces infrastructure requirements to a single CLI tool.

Sources: [article.md:27-57](https://github.com/tomohiro-owada/wikigen/blob/main/article.md), [README.md:280-287](https://github.com/tomohiro-owada/wikigen/blob/main/README.md)

## Deployment and GitHub Actions Integration

wikigen is designed for automation. A typical GitHub Actions workflow builds the binary, installs the Claude Code CLI with OAuth token authentication, and regenerates the wiki on each push to the main branch. The generated documentation is then committed and pushed to the repository's wiki.

The tool's exit codes and JSON output mode enable robust automation:
- Successful execution returns status `completed`
- Failed pages are tracked in the JSON result and `_errors.log`
- Failed pages can be retried independently using the `-retry` flag

This design enables wiki documentation to remain current with source code without manual intervention.

Sources: [README.md:208-279](https://github.com/tomohiro-owada/wikigen/blob/main/README.md)

## Related Pages

- [Architecture & Design](Architecture-and-Design) — Detailed system architecture including three-phase processing model
- [Claude Code Integration](Claude-Code-Integration) — How wikigen leverages Claude Code for automated analysis
- [Wiki Generation Pipeline](Wiki-Generation-Pipeline) — Complete generation process and output organization
- [Multi-Repository Wikis](Multi-Repository-Wikis) — Support for grouping multiple repositories
- [Configuration & Environment](Configuration-and-Environment) — Configuration system and environment variables
- [Input Validation & Security](Input-Validation-and-Security) — Security measures for repository validation
- [Parallel Processing](Parallel-Processing) — Concurrency model using Go channels
- [CLI Interface & Flags](CLI-Interface-and-Flags) — Command-line interface specification
- [Build & Deployment](Build-and-Deployment) — Build system and release process
