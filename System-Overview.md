# System Overview

wikigen is a command-line utility that generates comprehensive GitHub Wiki documentation directly from source code repositories. The tool leverages Claude Code's native tool capabilities (Read, Grep, Glob, and Bash) to analyze repositories and automatically produce structured, factual documentation without requiring embedding infrastructure, Docker containers, or language models infrastructure beyond the Claude CLI.

## Project Purpose

wikigen addresses the challenge of maintaining up-to-date technical documentation in rapidly evolving codebases. It automates the generation of Wikipedia-style documentation from the actual source code, ensuring documentation accuracy and reducing the manual effort required to keep specifications synchronized with implementation. The tool generates GitHub Wiki-compatible output that can be directly pushed to repository wiki repositories, enabling seamless documentation integration into the development workflow.

This page covers the overall design philosophy, technical architecture, core capabilities, and positioning relative to alternative approaches. For implementation details, see [Architecture & Design](Architecture-Design) and [Code Structure & Components](Code-Structure-Components).

## Core Capabilities

wikigen provides the following capabilities:

- **Single-Repository Generation**: Analyzes individual repositories and generates focused documentation
- **Multi-Repository Projects**: Combines documentation from multiple repositories into unified wikis with cross-repository architecture pages
- **Parallel Processing**: Generates multiple wikis concurrently with repository-level and page-level parallelism (see [Parallel Processing & Concurrency](Parallel-Processing-Concurrency))
- **Dry-Run Preview**: Determines wiki structure without generating page content for validation
- **Automatic Retry**: Implements up to 3 automatic retries for failed page generation with selective retry-only mode
- **Structured Output**: Produces JSON output for programmatic integration with CI/CD pipelines
- **Multi-Language Support**: Generates documentation in 10 languages including English, Japanese, Spanish, Korean, and others
- **GitHub Actions Integration**: Automatically regenerates documentation on source code pushes via workflow integration

Sources: main.go:474-638, main.go:743-877, main.go:881-1069

## Technology Stack

### Core Technologies

wikigen is built as a single Go binary with minimal external dependencies:

- **Go 1.22+**: Provides cross-platform compilation, goroutine-based concurrency, and standard library utilities for file operations and process management
- **Claude Code CLI**: Delivers AI-powered code analysis through the `claude -p` command interface, providing native tool access (Read, Grep, Glob, Bash)
- **Git**: Handles repository cloning and authentication via SSH keys or Personal Access Tokens (PATs)
- **GitHub Wiki Format**: Generates Markdown files compatible with GitHub's wiki rendering system

### Architectural Components

The system operates within a two-phase architecture:

1. **Structure Determination Phase**: Claude analyzes the repository and generates XML describing the wiki structure (page list, descriptions, relationships)
2. **Parallel Page Generation Phase**: Individual pages are generated concurrently with automatic retry on failure

Sources: main.go:116-143, main.go:183-273, main.go:474-638

## Design Philosophy

wikigen replaces traditional Retrieval-Augmented Generation (RAG) approaches with direct code access through Claude Code's tool capabilities. This design eliminates infrastructure complexity while maintaining documentation quality through comprehensive code exploration.

```
Traditional RAG Approach:
  Repository → [Clone] → [Embedding] → [Vector DB]
                                           ↓
                                      [Search] → [LLM] → Documentation

wikigen Approach:
  Repository → [Clone] → [Claude -p with Tools] → Documentation
                           ├── Read (direct file reading)
                           ├── Grep (pattern matching)
                           ├── Glob (file discovery)
                           └── Bash (command execution)
```

The direct approach eliminates the need for:
- Docker containers
- Ollama or embedding services
- Vector database infrastructure
- Embedding model resource requirements

Source: README.md:27, README.md:282

## Comparison with Alternative Approaches

### DeepWiki (Proprietary Service)

DeepWiki (https://devin.ai/) is a proprietary service providing GUI-based wiki generation. Advantages include managed infrastructure and UI-driven workflow. Limitations include:
- Requires web interface interaction for each repository
- Cannot be integrated into automated CI/CD pipelines
- Requires service subscription
- Limited batch processing capability
- Limited private repository support

Sources: article.md:27-29

### DeepWiki-Open (Open Source, Infrastructure-Heavy)

DeepWiki-Open (https://github.com/AsyncFuncAI/deepwiki-open) provides self-hosted wiki generation using RAG and embedding. While open source, it requires significant infrastructure:
- Docker container orchestration
- Ollama service for embeddings
- Vector database (Qdrant or equivalent)
- LLM backend configuration
- Additional compute resources for embedding generation

This complexity limits deployment to specialized infrastructure and increases operational burden.

Sources: README.md:37, README.md:282, article.md:37

### wikigen (Infrastructure-Minimal)

wikigen offers a fundamentally different approach:
- **Single Binary**: Compiles to a standalone executable with no runtime dependencies beyond Go standard library and system utilities (git)
- **Direct Code Access**: Uses Claude Code's native tools rather than embedding-based search
- **Reduced Complexity**: Eliminates vector database, embedding infrastructure, and container requirements
- **CI/CD Integration**: Designed for GitHub Actions workflows and automated documentation updates
- **Batch Processing**: Native support for processing multiple repositories with parallelism
- **Local or Remote**: Can work with remote repositories or local directories

Sources: README.md:27-28, article.md:58-72

## Core Architecture Overview

### Execution Flow

```
User Input
    ↓
[Repository Validation] → owner/repo format check, security validation
    ↓
[Repository Retrieval] → git clone (SSH or HTTPS+PAT)
    ↓
[Structure Determination] → claude -p generates XML wiki structure
    ↓
[Home & Sidebar Generation] → Creates landing page and navigation
    ↓
[Parallel Page Generation] → 2-phase concurrent processing
    ├── Per-repository parallelism (-p flag)
    └── Per-page parallelism (-pp flag)
    ↓
[Error Handling & Retry] → Failed pages retry up to 3 times
    ↓
[Output Format] → GitHub Wiki-compatible Markdown files
    ↓
[Results] → Success status, JSON output (optional), error log
```

Sources: main.go:474-638, main.go:1019-1069

### Two-Phase Architecture

wikigen employs a two-phase approach to documentation generation:

**Phase 1: Structure Determination**
- Claude analyzes the complete repository using Read, Grep, Glob, and Bash tools
- Generates XML describing: page titles, filenames, descriptions, relationships
- Validates that all pages map to actual code artifacts
- Creates Home.md (table of contents) and _Sidebar.md (navigation)

**Phase 2: Parallel Page Generation**
- Each page is assigned to a worker goroutine with semaphore-based concurrency limiting
- Pages are generated independently with full repository context
- Immediate file saving preserves partial progress if interrupted
- Automatic retry mechanism (up to 3 attempts) handles transient failures

Sources: main.go:526-548, main.go:565-638

## Documentation Generation Policy

wikigen implements a disciplined approach to documentation scope, categorizing content as either factual (derived directly from code) or high-confidence inference:

### Tier A: Factual Documentation (Code-Direct)
- System overview and project purpose
- Architecture and design patterns
- API specifications and endpoints
- Data models and database schema
- Configuration and environment variables
- Build and deployment procedures
- Testing structure and strategies
- Authentication and authorization flows
- Error handling mechanisms
- External integrations

### Tier B: High-Confidence Inferences (Code-Pattern Based)
- Processing flows derived from function call chains
- Security design inferred from middleware and validation patterns
- Performance considerations from caching and optimization patterns

### Tier C: Non-Generated Content (Avoided)
- Business requirements (not in code)
- Risk assessments or SLAs (speculative)
- User guides or tutorials (beyond code scope)
- Speculation without evidence

The implementation enforces this policy through prompts that explicitly instruct Claude to omit unsupported claims rather than speculating.

Sources: README.md:193-206, main.go:183-273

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

Repository inputs must:
- Match the `owner/repo` format exactly
- Reject path traversal sequences (`..`)
- Reject shell metacharacters (`;`, `&`, `|`, `` ` ``, `$`, `()`, `{}`, `[]`, `!`, `~`)

Sources: main.go:79-92

## Output Format and Structure

wikigen generates GitHub Wiki-compatible directory structures:

```
wiki-output/{project}/
  Home.md                    # Landing page with project description and table of contents
  _Sidebar.md                # Navigation sidebar with page links
  System-Overview.md         # Project purpose, tech stack, architecture overview
  Architecture-Design.md     # System architecture, component relationships
  API-Specification.md       # API endpoints, request/response formats
  Data-Model.md             # Database schema, data relationships
  [Additional pages based on detected repository structure]
  _errors.log               # Error details (created only if generation errors occur)
```

All files are UTF-8 encoded Markdown compatible with GitHub's wiki rendering. Page names use hyphen-separated formatting (space-to-hyphen conversion). The output can be directly pushed to `{repo}.wiki.git` repositories.

Sources: main.go:640-667, README.md:110-123

## Supported Languages

wikigen generates documentation in the following languages via the `-lang` flag:

- Japanese (ja) — Default
- English (en)
- Mandarin Chinese (zh)
- Traditional Chinese (zh-tw)
- Spanish (es)
- Korean (kr)
- Vietnamese (vi)
- Brazilian Portuguese (pt-br)
- French (fr)
- Russian (ru)

Sources: main.go:364-376

## Performance Characteristics

### Parallelism

wikigen supports two levels of parallelism:

- **Repository-Level** (`-p` flag): Process multiple repositories concurrently (default: 1)
- **Page-Level** (`-pp` flag): Generate multiple pages per repository concurrently (default: 3)

This two-tier approach allows efficient resource utilization for batch processing while maintaining responsive page generation for large repositories.

### Processing Model

- **Shallow Clone**: Uses `--depth=1 --single-branch` for faster repository retrieval
- **Semaphore-Based Concurrency**: Goroutine workers with semaphore channels prevent resource exhaustion
- **Atomic Progress Updates**: Real-time progress tracking with no contention locks on counter updates
- **Immediate Page Saving**: Files written immediately upon completion, preserving partial progress

Sources: main.go:167, main.go:567, main.go:578, main.go:601-612

## Related Pages

- [Installation & Setup](Installation-Setup) — Prerequisites, build instructions, environment configuration
- [CLI Usage & Commands](CLI-Usage-Commands) — Complete command reference, flags, input formats
- [Architecture & Design](Architecture-Design) — Detailed system architecture, workflow phases, design decisions
- [Code Structure & Components](Code-Structure-Components) — Main data types, key functions, module organization
- [Configuration & Environment Variables](Configuration-Environment) — Configuration options, environment variable reference
- [Parallel Processing & Concurrency](Parallel-Processing-Concurrency) — Goroutine architecture, semaphore usage, synchronization
- [Claude Code Integration](Claude-Code-Integration) — Claude CLI invocation, tool access, prompt design
- [GitHub Actions Integration](GitHub-Actions-Integration) — Automated wiki generation on push, workflow setup
