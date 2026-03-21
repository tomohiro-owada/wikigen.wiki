# Wiki Generation Processing Flow

This page describes the two-phase wiki generation pipeline that wikigen uses to create comprehensive documentation from source code. The process first determines wiki structure through architectural analysis, then generates individual pages in parallel. This page covers prompt engineering, XML parsing, and page content generation mechanisms. See [System Overview](System-Overview) for project context and [Architecture & Design](Architecture-Design) for system-level design.

## Overview: Two-Phase Generation Process

Wikigen uses a sequential two-phase approach: Phase 1 determines the complete wiki structure (pages, titles, descriptions) by having Claude analyze the codebase and design a documentation taxonomy. Phase 2 generates each individual page's content in parallel. This separation enables efficient processing—the structure is determined once, then pages are generated concurrently with full knowledge of the complete documentation map.

```mermaid
flowchart TD
    Start([Start])
    Input["Input: Repository List"]
    CloneRepos["Clone/Validate Repositories"]
    CreateOut["Create Output Directory"]
    Phase1["Phase 1: Structure Determination"]
    ParseXML["Parse XML Structure"]
    WriteHome["Write Home.md & Sidebar.md"]
    CheckDry{Dry-Run?}
    DryEnd["Stop (Dry-Run)"]
    Phase2["Phase 2: Generate Pages in Parallel"]
    RetryFailed["Retry Failed Pages"]
    WriteLog["Write _errors.log"]
    Done([Completion])

    Start --> Input
    Input --> CloneRepos
    CloneRepos --> CreateOut
    CreateOut --> Phase1
    Phase1 --> ParseXML
    ParseXML --> WriteHome
    WriteHome --> CheckDry
    CheckDry -->|Yes| DryEnd
    CheckDry -->|No| Phase2
    Phase2 --> RetryFailed
    RetryFailed --> WriteLog
    WriteLog --> Done
```

**Sources: [main.go:495-667]()**

## Phase 1: Wiki Structure Determination

### Purpose and Design

Phase 1 invokes Claude Code as an expert software architect to analyze the provided repositories and design a comprehensive wiki structure. Claude examines the codebase to determine what documentation pages are needed based on actual code evidence—not speculation. This single analysis pass determines the complete documentation taxonomy before individual pages are written.

### Structure Prompt Engineering

The structure determination is driven by a carefully engineered prompt that guides Claude through analysis of multiple documentation categories:

| Category | Type | Examples |
|----------|------|----------|
| Core Documentation | Factual from code | System Overview, Architecture, API Specification, Data Model |
| Inferred Documentation | High-confidence patterns | Processing Flows, Security Design, Performance Considerations |
| Multi-Repo Documentation | Cross-repository | Architecture spanning multiple repos, inter-service interaction |

The prompt explicitly instructs Claude to:
- Use Read, Grep, Glob, and Bash tools to examine codebase
- Create pages ONLY where substantial code evidence exists
- Omit speculative categories with no corresponding code
- Prefer focused, specific page titles over broad categories
- Indicate repository coverage for each page
- Include facts derived directly from code (always include)
- Include high-confidence inferences from patterns (include)
- Exclude pure speculation without code evidence (never include)

**Sources: [main.go:204-294]()**

### XML Response Format

Claude returns its structure analysis as XML containing the complete wiki blueprint. The response includes:

```xml
<wiki_structure>
  <title>[Overall wiki title]</title>
  <description>[Project description]</description>
  <pages>
    <page id="page-1">
      <title>[Page title]</title>
      <filename>[Page-Filename]</filename>
      <description>[What this page covers and WHY it's needed]</description>
      <importance>high|medium|low</importance>
      <relevant_files>
        <file_path>[Actual file path in the repo]</file_path>
      </relevant_files>
      <related_pages>
        <related>page-2</related>
      </related_pages>
    </page>
  </pages>
</wiki_structure>
```

Each page element specifies its title, filename (for GitHub Wiki), description, importance level, relevant source files, and related pages. This structured format enables reliable parsing and prevents Claude from generating arbitrary page structures.

**Sources: [main.go:271-290]()**

### Claude Code Integration

Claude Code is invoked via the `claude` binary with the `-p` (prompt mode) flag. The structure determination call:

1. Adds all repository directories via `--add-dir` flag for file access
2. Passes the `xmlSystemPrompt` as a system prompt to enforce XML formatting
3. Passes the `structurePrompt` as the user message
4. Receives raw XML output with no markdown formatting

```go
claudeCall(claudePath, model, repoDirs, xmlSystemPrompt, structurePrompt(...), wikiDir)
```

The `xmlSystemPrompt` enforces strict XML output:
- No markdown code fences or backticks
- No text before or after XML tags
- Direct opening and closing tags only
- Well-formed, valid XML

**Sources: [main.go:137-164, 196-202]()**

## Phase 2: Parallel Page Generation

### Page Generation Pipeline

After structure determination, wikigen generates each page's content in parallel. The process:

1. Reads the complete page list from Phase 1
2. For each page, invokes Claude Code with a specialized page generation prompt
3. Claude writes the page content directly to a `.md` file
4. Wikigen verifies file creation and size
5. Retries failed pages up to 3 times

```mermaid
flowchart TD
    Pages["Page List from Phase 1"]
    Sem["Semaphore: pageParallel"]
    WaitSem["Wait for Slot"]
    InvokeC["Invoke Claude Code"]
    PagePrompt["Page Prompt<br/>+ Full Wiki Context"]
    ClaudeWrites["Claude Writes<br/>PageName.md"]
    Verify{File exists<br/>& size > 100?}
    Success["Success"]
    Failed["Failed"]
    Retry{Retry < 3?}
    Collect["Collect Results"]

    Pages --> Sem
    Sem --> WaitSem
    WaitSem --> InvokeC
    InvokeC --> PagePrompt
    PagePrompt --> ClaudeWrites
    ClaudeWrites --> Verify
    Verify -->|Yes| Success
    Verify -->|No| Retry
    Retry -->|Yes| InvokeC
    Retry -->|No| Failed
    Success --> Collect
    Failed --> Collect
```

**Sources: [main.go:594-646]()**

### Parallelism Control

Parallel page generation is controlled via a semaphore pattern with the `-pp` (page parallel) flag. The default is 3 concurrent pages per project.

```go
pageSem := make(chan struct{}, pageParallel)
for i := range allPages {
    pageWg.Add(1)
    pageSem <- struct{}{}  // Acquire slot
    go func(idx int) {
        defer func() { <-pageSem }()  // Release slot
        // Generate page
    }(i)
}
pageWg.Wait()
```

This semaphore-based pattern prevents resource exhaustion while maximizing throughput. Each page generation holds one slot from the semaphore; when complete, it releases the slot for the next page.

**Sources: [main.go:595-605, 644]()**

### Page Generation Prompt

Each page receives a specialized prompt that includes:

1. **Page specification**: Title, description, what to cover
2. **Full wiki context**: List of all other pages with descriptions
3. **Output language**: Language specified via `-lang` flag
4. **Writing instructions**: Structure (intro, sections, diagrams, tables, code), citation requirements, style guidelines
5. **Repository access**: Same directories passed to Claude Code
6. **Source file access**: All repositories available via Grep, Read, Glob, Bash tools

The page prompt explicitly instructs:
- Read actual source files before writing (no speculation)
- Include citations with file paths and line numbers
- Use Mermaid diagrams extensively (flowchart TD, sequence, class, ER diagrams)
- Cite at least 5 different source files
- Use formal technical language in the specified output language
- Write pages as official technical manuals

**Sources: [main.go:296-382]()**

### Content Verification and Output

After Claude writes a page, wikigen verifies:
- File exists at the expected path
- File size exceeds 100 bytes (minimum content threshold)

If verification fails, the page is retried up to 3 times. Failed attempts are logged to `_errors.log` with timestamps.

```go
filename := filepath.Join(wikiDir, page.Filename+".md")
written, readErr := os.ReadFile(filename)
if readErr == nil && len(written) > 100 {
    page.Content = string(written)
    success = true
    break
}
```

On final failure, wikigen creates a stub page with a failure message and logs the error.

**Sources: [main.go:610-641, 483-491]()**

## Post-Generation Structure Files

### Home Page and Sidebar Navigation

After Phase 1 completes, wikigen immediately creates two special files:

**Home.md** includes:
- Project title
- Project description (extracted from XML)
- List of repositories (if multi-repo)
- Generation timestamp
- Index of all pages with descriptions

**_Sidebar.md** provides navigation:
- Link to Home page
- Separator line
- List of all page links for GitHub Wiki navigation

These files are written immediately after structure determination and before page generation, enabling users to navigate the partial wiki during ongoing generation.

```go
writeHomeAndSidebar(wikiDir, projectName, structureContent, allPages, repos)
```

**Sources: [main.go:576-577, 669-696]()**

## Error Handling and Retry Mechanism

### Automatic Retry Strategy

Page generation failures are automatically retried with exponential behavior:

```mermaid
sequenceDiagram
    participant Main as Main Process
    participant Claude as Claude Code
    participant FS as Filesystem

    Main->>Claude: Attempt 1: Generate page
    Claude->>FS: Write Page.md
    Main->>FS: Verify (exists & size > 100?)
    alt Verification Fails
        Main->>FS: Remove failed file
        Main->>Claude: Attempt 2: Regenerate
        Claude->>FS: Write Page.md
        Main->>FS: Verify again
    end
    alt Still Fails
        Main->>FS: Remove failed file
        Main->>Claude: Attempt 3: Final attempt
        Claude->>FS: Write Page.md
        Main->>FS: Verify final
    end
    alt Final Failure
        Main->>FS: Write stub (failed message)
        Main->>Main: Log error to _errors.log
    end
```

Each failed attempt results in:
1. Previous failed file removal via `os.Remove(filename)`
2. Fresh Claude Code invocation
3. Verification of output
4. Progress display update showing retry attempt number

Up to 3 total attempts are made per page (1 initial + 2 retries).

**Sources: [main.go:611-641]()**

### Error Logging

Failed pages are logged to `_errors.log` with timestamps and context:

```go
appendError(wikiDir, fmt.Sprintf(
    "Page %d/%d: %s — failed after %d attempts",
    idx+1, len(allPages), page.Title, maxRetries,
))
```

The log file format:
```
[15:04:05] Page 1/10: System Overview — failed after 3 attempts
[15:04:12] Page 2/10: API Reference — failed after 3 attempts
```

Failed pages receive a stub with the failure message to prevent empty files.

**Sources: [main.go:639-640, 483-491]()**

## Progress Tracking and Display

### Real-Time Progress Display

Wikigen displays real-time progress to stderr using a thread-safe progress tracking system:

```mermaid
classDiagram
    class Progress {
        -mu: sync.Mutex
        -totalItems: int
        -doneItems: int32
        -current: map[string]string
        +set(name, status)
        +done(name)
        +print()
    }
```

The progress display shows:
- Current count and percentage completion: `[done/total %]`
- Current operation names and statuses
- Per-repo and per-page progress

Phase 1 example: `📋 structure...`
Phase 2 example: `📝 2/10 (20%) Page Title`
Retry example: `🔄 2/10 Page Title (retry 2)`

**Sources: [main.go:19-58]()**

### Progress Synchronization

The progress tracker uses atomic operations and mutexes for thread safety:

```go
type Progress struct {
    mu         sync.Mutex
    totalItems int
    doneItems  int32      // atomic
    current    map[string]string
}
```

When a task completes, `progress.done(name)` atomically increments the done count and reprints. Status updates via `progress.set(name, status)` are mutex-protected to prevent concurrent map access.

**Sources: [main.go:21-58]()**

## XML Parsing and Structure Extraction

### Structure Parsing Algorithm

After Claude returns the XML structure, wikigen parses it to extract page definitions:

```go
func parsePages(xml string) []WikiPage {
    var pages []WikiPage
    remaining := xml
    for {
        pageStart := strings.Index(remaining, "<page id=\"")
        if pageStart == -1 { break }
        remaining = remaining[pageStart:]

        // Extract id attribute
        idStart := strings.Index(remaining, "\"") + 1
        idEnd := strings.Index(remaining[idStart:], "\"") + idStart
        id := remaining[idStart:idEnd]

        // Extract tags
        title := extractTag(remaining, "title")
        filename := extractTag(remaining, "filename")
        desc := extractTag(remaining, "description")

        // Generate filename from title if not provided
        if filename == "" && title != "" {
            filename = titleToFilename(title)
        }

        // Create page entry
        if title != "" {
            pages = append(pages, WikiPage{
                ID: id, Title: title, Filename: filename, Description: desc,
            })
        }

        // Move to next page
        pageEnd := strings.Index(remaining, "</page>")
        if pageEnd == -1 { break }
        remaining = remaining[pageEnd+7:]
    }
    return pages
}
```

The algorithm iterates through `<page>` elements, extracting the `id` attribute and `<title>`, `<filename>`, and `<description>` tags. Filenames are auto-generated from titles using a replacer pattern if not explicitly provided.

**Sources: [main.go:420-455, 457-479]()**

### Tag Extraction

The `extractTag` function finds and extracts XML tag contents:

```go
func extractTag(s string, tag string) string {
    open := fmt.Sprintf("<%s>", tag)
    close := fmt.Sprintf("</%s>", tag)
    start := strings.Index(s, open)
    if start == -1 { return "" }
    start += len(open)
    end := strings.Index(s[start:], close)
    if end == -1 { return "" }
    return strings.TrimSpace(s[start : start+end])
}
```

This finds opening and closing tags, extracts the content between them, and trims whitespace. Returns empty string if tag is not found.

**Sources: [main.go:457-470]()**

### Filename Sanitization

The `titleToFilename` function converts page titles to GitHub Wiki-compatible filenames by replacing invalid characters:

```go
func titleToFilename(title string) string {
    replacer := strings.NewReplacer(
        " ", "-", "/", "-", "\\", "-", ":", "-", "*", "", "?", "",
        "\"", "", "<", "", ">", "", "|", "", "（", "-", "）", "",
        "・", "-", "　", "-",
    )
    return replacer.Replace(title)
}
```

Spaces become hyphens, special characters are removed or replaced, supporting both ASCII and international character sets (Chinese punctuation, etc.).

**Sources: [main.go:472-479]()**

### XML Cleanup

Before parsing, Claude's response is cleaned to remove markdown formatting that might have been added:

```go
func cleanXMLResponse(content string) string {
    content = strings.TrimSpace(content)
    // Remove markdown code fences
    if strings.HasPrefix(content, "```") {
        if idx := strings.Index(content, "\n"); idx != -1 {
            content = content[idx+1:]
        }
        if idx := strings.LastIndex(content, "```"); idx != -1 {
            content = content[:idx]
        }
        content = strings.TrimSpace(content)
    }
    // Truncate at closing tag
    if idx := strings.LastIndex(content, "</wiki_structure>"); idx != -1 {
        content = content[:idx+len("</wiki_structure>")]
    }
    // Remove thinking markers
    content = strings.ReplaceAll(content, "/no_think", "")
    content = strings.ReplaceAll(content, "/think", "")
    return content
}
```

This ensures that even if Claude wraps XML in backticks or adds thinking markers, the XML is extracted cleanly.

**Sources: [main.go:401-418]()**

## Integration with Claude Code Tools

### Repository Access Pattern

Pages are generated with full access to repository source code through Claude Code's native tools:

```go
claudeCall(claudePath, model, repoDirs, "", pagePrompt(*page, allPages, projectName, repos, language), wikiDir)
```

The `repoDirs` parameter adds all repositories to Claude's context via `--add-dir` flags, enabling:

- **Read tool**: Access source files directly
- **Grep tool**: Search code for patterns, functions, classes
- **Glob tool**: Find files by pattern matching
- **Bash tool**: Run shell commands for compilation info, git history, etc.

### System Prompt Enforcement

Two system prompts are used:

1. **XML System Prompt** (Phase 1 only): Enforces XML formatting without markdown
2. **No System Prompt** (Phase 2): Page generation uses default behavior

```go
structureContent, err := claudeCall(claudePath, model, repoDirs, xmlSystemPrompt, structurePrompt(...), wikiDir)
// Phase 1: Uses xmlSystemPrompt

_, err := claudeCall(claudePath, model, repoDirs, "", pagePrompt(*page, allPages, ...), wikiDir)
// Phase 2: Empty system prompt
```

**Sources: [main.go:558, 623]()**

### Tool Output Handling

Claude Code's tool results (file contents, grep outputs, command outputs) are captured and processed by Claude to synthesize documentation. The page generation prompt instructs Claude to:

1. Read actual source files before writing
2. Do not guess or speculate
3. Use Grep for searching code patterns
4. Use Glob for finding files
5. Use Bash for system commands
6. Cite all sources with file paths and line numbers

This ensures documentation is grounded in actual code evidence.

## Language Support

### Multi-Language Generation

The `-lang` flag controls output language. Supported languages:

| Code | Language |
|------|----------|
| en | English |
| ja | Japanese (日本語) |
| zh | Mandarin Chinese (中文) |
| zh-tw | Traditional Chinese (繁體中文) |
| es | Spanish (Español) |
| kr | Korean (한국어) |
| vi | Vietnamese (Tiếng Việt) |
| pt-br | Brazilian Portuguese (Português Brasileiro) |
| fr | Français (French) |
| ru | Русский (Russian) |

The language is passed to both Phase 1 (structure prompt) and Phase 2 (page prompts) via the `languageName` function:

```go
func languageName(code string) string {
    names := map[string]string{
        "ja": "Japanese (日本語)",
        "en": "English",
        // ... other languages
    }
    if n, ok := names[code]; ok {
        return n
    }
    return "English"  // fallback
}
```

**Sources: [main.go:385-397]()**

## Key Data Structures

### WikiPage

Represents a page to be generated:

```go
type WikiPage struct {
    ID          string  // Internal identifier from Phase 1
    Title       string  // Display title
    Filename    string  // GitHub Wiki filename (spaces → hyphens)
    Description string  // Brief description for navigation
    Content     string  // Full page content (set after generation)
}
```

**Sources: [main.go:62-68]()**

### Progress

Thread-safe progress tracking:

```go
type Progress struct {
    mu         sync.Mutex
    totalItems int
    doneItems  int32
    current    map[string]string
}
```

**Sources: [main.go:21-26]()**

### WikiResult

Final generation result for JSON output:

```go
type WikiResult struct {
    Project    string           `json:"project"`
    Repos      []string         `json:"repos"`
    OutputDir  string           `json:"output_dir"`
    Pages      []WikiPageResult `json:"pages"`
    TotalPages int              `json:"total_pages"`
    Failed     int              `json:"failed"`
    Duration   string           `json:"duration"`
    Status     string           `json:"status"`
}

type WikiPageResult struct {
    Title    string `json:"title"`
    Filename string `json:"filename"`
    Size     int    `json:"size"`
    Status   string `json:"status"`  // "pending", "ok", "failed"
}
```

**Sources: [main.go:117-133]()**

## Dry-Run Mode

The `-dry-run` flag allows testing the structure determination without generating pages:

```go
if dryRun {
    result.Status = "dry-run"
    fmt.Fprintf(os.Stderr, "\n[%s] Dry run: %d pages planned in %s/\n",
        projectName, len(allPages), wikiDir)
    progress.done(projectName)
    return result, nil
}
```

Dry-run mode:
1. Completes Phase 1 (structure determination)
2. Writes Home.md and _Sidebar.md
3. Stops before Phase 2 (page generation)
4. Returns result with status "dry-run"

This is useful for previewing the documentation plan before investing time in full generation.

**Sources: [main.go:586-592]()**

## Related Pages

- [System Overview](System-Overview) — Project purpose, technical stack, core components
- [Architecture & Design](Architecture-Design) — System design, orchestration, data structures
- [Claude Code Integration](Claude-Code-Integration) — Claude Code invocation, tool usage patterns
- [Output Format & Wiki Structure](Output-Format-Wiki-Structure) — GitHub Wiki format, file organization
- [Error Handling & Retry Mechanism](Error-Handling-Retry-Mechanism) — Retry strategies, error logging
- [Parallel Processing & Performance](Parallel-Processing-Performance) — Concurrency control, semaphores
- [Progress Tracking & Output Modes](Progress-Tracking-Output-Modes) — Real-time progress, JSON output
- [Configuration & Environment](Configuration-Environment) — Flags, environment variables, defaults
