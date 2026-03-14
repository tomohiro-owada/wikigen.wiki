# Claude Code Integration

wikigen leverages Claude Code as its core analysis engine, using Claude Code's native tools (Read, Grep, Glob, Bash) to directly access and analyze repository source code. Rather than using embedding pipelines or RAG (Retrieval-Augmented Generation) systems, wikigen invokes Claude Code as a subprocess, passes repository directories via tool directives, and receives structured responses (XML for structure determination, markdown for page generation). This architecture enables accurate, code-based documentation generation without additional infrastructure dependencies.

The integration operates through two distinct prompt phases: an initial structure determination phase that analyzes the codebase and proposes optimal wiki pages, followed by per-page generation phases that create individual documentation pages. Both phases rely on critical system prompts that enforce response format requirements and control tool use permissions.

## Two-Prompt System Overview

wikigen uses two types of prompts sent to Claude Code, each with distinct purposes, inputs, and outputs:

```mermaid
graph TD
    A["Repository Code"] --> B["Phase 1: Structure Determination"]
    B --> C["structurePrompt()"]
    C --> D["Claude Code analyzes codebase"]
    D --> E["Returns XML structure"]
    E --> F["Parse wiki_structure XML"]
    F --> G["Extract page metadata"]
    G --> H["Phase 2: Per-Page Generation"]
    H --> I["pagePrompt() for each page"]
    I --> J["Claude Code generates markdown"]
    J --> K["Write .md files directly"]
    K --> L["GitHub Wiki output"]
```

### Structure Determination Prompt

The structure determination prompt (`structurePrompt` function) is executed once per wiki project. Its purpose is to analyze the repository codebase and determine which documentation pages are needed based on actual code evidence.

**Prompt Content:**

The structure prompt instructs Claude Code to:

1. Act as an expert software architect and technical writer
2. Use Read, Grep, Glob, and Bash tools to examine the codebase thoroughly
3. Analyze the repositories and create pages ONLY for categories where substantial code evidence exists
4. Return results in well-formed XML format (no markdown wrapping)

Key sections of the prompt include:

```go
func structurePrompt(projectName string, repos []string, language string) string {
    langName := languageName(language)
    repoList := strings.Join(repos, ", ")

    return fmt.Sprintf(`You are an expert software architect and technical writer.
Analyze the following repositories and design a comprehensive wiki structure.

Project: %s
Repositories: %s

You have full access to ALL repository source code via the tools available to you.
USE the Read, Grep, Glob, and Bash tools to thoroughly examine the codebase before designing the structure.

Your task is to determine what documentation pages are needed based on WHAT ACTUALLY EXISTS in the codebase.
Do NOT create pages for things that don't exist in the repositories.

IMPORTANT: All content will be written in %s.
...
`, projectName, repoList, langName)
}
```

**Predefined Categories:**

The prompt includes a structured list of documentation categories that Claude should consider:

- **Core Documentation (from code — factual)**: System Overview, Architecture, API Specification, Data Model, Routing & Navigation, State Management, Component Catalog, Configuration & Environment, Build & Deployment, Testing Strategy, Authentication & Authorization, Error Handling, External Integrations

- **Inferred Documentation (from code patterns)**: Processing Flows, Security Design, Performance Considerations

**Output Format:**

The structure prompt explicitly requests XML output in this format:

```xml
<wiki_structure>
  <title>[Overall wiki title]</title>
  <description>[Project description]</description>
  <pages>
    <page id="page-1">
      <title>[Page title]</title>
      <filename>[Page-Filename]</filename>
      <description>[What this page covers]</description>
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

Sources: [main.go:183-273](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

### Per-Page Generation Prompt

The per-page generation prompt (`pagePrompt` function) is executed once for each page determined by the structure phase. Its purpose is to generate a complete, production-ready markdown page for a single topic.

**Prompt Content:**

The page prompt includes:

1. The specific page to generate (title, filename, description from the structure XML)
2. A complete list of all other pages in the wiki (for cross-linking context)
3. The project name and repository list
4. Detailed instructions for generating GitHub Wiki-compatible Markdown
5. Content requirements including:
   - Introduction (1-2 paragraphs)
   - Detailed sections with ## and ### headings
   - Mermaid diagrams for architecture concepts
   - Tables for structured information
   - Code snippets from actual source files
   - Source citations (CRITICAL requirement: cite source files and line numbers)
   - Cross-page links using GitHub Wiki format

**Code Structure:**

```go
func pagePrompt(page WikiPage, allPages []WikiPage, projectName string,
                repos []string, language string) string {
    langName := languageName(language)
    repoList := strings.Join(repos, ", ")

    var pageList strings.Builder
    for _, p := range allPages {
        if p.ID != page.ID {
            pageList.WriteString(fmt.Sprintf("- [%s](%s) — %s\n",
                p.Title, p.Filename, p.Description))
        }
    }

    return fmt.Sprintf(`You are an expert technical writer creating a wiki page.

Project: %s
Repositories: %s

You have full access to ALL repository source code via the tools available to you.
USE the Read, Grep, Glob, and Bash tools to read actual source files before writing.
Do NOT guess or speculate — read the code first, then document what you find.

## Your Task
Write the wiki page: **%s**
Page description: %s
...
`, projectName, repoList, page.Title, page.Description)
}
```

**Key Writing Requirements:**

The prompt includes explicit quality rules:

- **Facts from code**: Always include with source citations
- **High-confidence inferences**: Include with evidence
- **Pure speculation**: NEVER include — omit entirely without mentioning the absence
- **Minimum source citations**: MUST cite AT LEAST 5 different source files per page
- **Output format**: Must start with `# {Page Title}`, then blank line, then content
- **Output method**: Use Write tool to create `.md` file in the output directory

Sources: [main.go:275-362](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

## XML System Prompt with Critical Instructions

The XML system prompt is a fixed system message that ensures Claude Code returns raw XML without markdown wrapping or explanatory text. This is essential for reliable parsing of the structure determination response.

**System Prompt Content:**

```go
const xmlSystemPrompt = `CRITICAL INSTRUCTIONS FOR XML RESPONSES:
When the user requests XML output (e.g., wiki_structure, or any XML format):
1. Return ONLY the raw XML - no markdown code fences, no backticks, no explanation
2. Do NOT wrap XML in triple backticks or markdown code blocks
3. Do NOT add any text before or after the XML
4. Start directly with the opening XML tag and end with the closing XML tag
5. Ensure the XML is well-formed and valid`
```

**When Used:**

The XML system prompt is applied only during the structure determination phase (Phase 1). It is NOT used during per-page generation (Phase 2), allowing Claude Code to generate markdown pages with comments and explanations as needed.

**Rationale:**

Without this strict instruction, Claude Code may wrap XML in markdown code fences (`` ``` ``), add introductory or closing text, or include thinking annotations. The system prompt prevents these issues by explicitly forbidding markdown wrapping and requiring raw XML output. This enables the `cleanXMLResponse()` function to reliably extract and parse the XML.

Sources: [main.go:175-181](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

## Claude CLI Invocation and Tool Use Directives

All Claude Code calls are made through the `claudeCall()` function, which constructs the command-line invocation with appropriate flags and tool directives.

### Function Signature and Arguments

```go
func claudeCall(claudePath, model string, repoDirs []string,
                systemPrompt, prompt, workDir string) (string, error) {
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
    if workDir != "" {
        cmd.Dir = workDir
    }

    var stdout, stderr bytes.Buffer
    cmd.Stdout = &stdout
    cmd.Stderr = &stderr

    if err := cmd.Run(); err != nil {
        return "", fmt.Errorf("claude: %v\nstderr: %s", err, stderr.String())
    }

    return strings.TrimSpace(stdout.String()), nil
}
```

### CLI Flags and Meaning

| Flag | Value | Purpose |
|------|-------|---------|
| `-p` | (none) | Persistent mode - enables Claude Code tools (Read, Grep, Glob, Bash, Write) |
| `--output-format` | `text` | Plain text output format (not JSON) |
| `--dangerously-skip-permissions` | (none) | Allow tool execution without interactive prompts (required for batch/automation) |
| `--model` | `haiku`/`sonnet`/`opus` | Optional model override (if not specified, uses default) |
| `--add-dir` | `/path/to/repo` | Expose directory to Claude Code tools for Read/Grep/Glob/Bash access |
| `--system-prompt` | XML system prompt | Applied only for structure determination phase |

### Tool Use Directives

The `--add-dir` flags control which tools Claude Code can access:

- **Read**: Can read any file within added directories
- **Grep**: Can search file contents within added directories
- **Glob**: Can discover files matching patterns within added directories
- **Bash**: Can execute git and other commands (context set to output directory via `cmd.Dir`)
- **Write**: Can create/write files in the working directory (set via `cmd.Dir`)

For structure determination, all repository directories are added via `--add-dir`. For per-page generation, all repository directories are again added, allowing Claude Code to reference code examples when writing pages.

**Example Invocation for Structure Determination:**

```bash
claude -p \
  --output-format text \
  --dangerously-skip-permissions \
  --add-dir /path/to/repo1 \
  --add-dir /path/to/repo2 \
  --system-prompt "CRITICAL INSTRUCTIONS FOR XML RESPONSES..." \
  --model haiku \
  < prompt_input.txt
```

Sources: [main.go:116-143](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

## XML Response Handling and Parsing

After Claude Code returns the structure determination response, wikigen applies several processing steps to extract the wiki structure.

### Response Cleaning (`cleanXMLResponse`)

The structure response may include markdown code fences, thinking annotations, or extraneous text despite the strict system prompt. The `cleanXMLResponse()` function normalizes the response:

```go
func cleanXMLResponse(content string) string {
    content = strings.TrimSpace(content)

    // Remove markdown code fences if present
    if strings.HasPrefix(content, "```") {
        if idx := strings.Index(content, "\n"); idx != -1 {
            content = content[idx+1:]
        }
        if idx := strings.LastIndex(content, "```"); idx != -1 {
            content = content[:idx]
        }
        content = strings.TrimSpace(content)
    }

    // Trim to last </wiki_structure> tag
    if idx := strings.LastIndex(content, "</wiki_structure>"); idx != -1 {
        content = content[:idx+len("</wiki_structure>")]
    }

    // Remove thinking annotations if present
    content = strings.ReplaceAll(content, "/no_think", "")
    content = strings.ReplaceAll(content, "/think", "")

    return content
}
```

**Cleaning Steps:**

1. **Trim whitespace**: Remove leading/trailing spaces
2. **Remove markdown code fences**: Strip `` ``` `` and following/preceding text
3. **Truncate to closing tag**: Keep only content through `</wiki_structure>`
4. **Remove thinking tokens**: Strip `/think` and `/no_think` annotations

### XML Parsing (`parsePages`)

Once cleaned, the XML is parsed using string operations (not an XML parser library) to extract individual page elements:

```go
func parsePages(xml string) []WikiPage {
    var pages []WikiPage
    remaining := xml
    for {
        pageStart := strings.Index(remaining, "<page id=\"")
        if pageStart == -1 {
            break
        }
        remaining = remaining[pageStart:]

        // Extract page id from: <page id="page-1">
        idStart := strings.Index(remaining, "\"") + 1
        idEnd := strings.Index(remaining[idStart:], "\"") + idStart
        id := remaining[idStart:idEnd]

        // Extract title, filename, description from nested tags
        title := extractTag(remaining, "title")
        filename := extractTag(remaining, "filename")
        desc := extractTag(remaining, "description")

        // Auto-generate filename if not provided
        if filename == "" && title != "" {
            filename = titleToFilename(title)
        }

        if title != "" {
            pages = append(pages, WikiPage{
                ID: id, Title: title, Filename: filename, Description: desc,
            })
        }

        // Move to next page element
        pageEnd := strings.Index(remaining, "</page>")
        if pageEnd == -1 {
            break
        }
        remaining = remaining[pageEnd+7:]
    }
    return pages
}
```

### Tag Extraction Helper (`extractTag`)

Individual XML tags are extracted by finding opening and closing tags and extracting content between them:

```go
func extractTag(s string, tag string) string {
    open := fmt.Sprintf("<%s>", tag)
    close := fmt.Sprintf("</%s>", tag)
    start := strings.Index(s, open)
    if start == -1 {
        return ""
    }
    start += len(open)
    end := strings.Index(s[start:], close)
    if end == -1 {
        return ""
    }
    return strings.TrimSpace(s[start : start+end])
}
```

Sources: [main.go:380-449](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

## Data Flow: Structure Determination Phase

The structure determination phase flows through multiple stages:

```mermaid
sequenceDiagram
    participant Main as Main Process
    participant Git as Git Clone
    participant Claude as Claude Code
    participant Parser as XML Parser
    participant Output as File System

    Main ->> Git: Clone repositories
    Git -->> Main: Repository directories

    Main ->> Claude: invoke claudeCall()
    Claude ->> Claude: Read, Grep, Glob, Bash
    Claude ->> Claude: Analyze codebase
    Claude -->> Main: XML structure response

    Main ->> Parser: cleanXMLResponse()
    Parser -->> Main: Clean XML
    Main ->> Parser: parsePages()
    Parser -->> Main: []WikiPage

    Main ->> Output: Create output directory
    Main ->> Output: Write Home.md
    Main ->> Output: Write _Sidebar.md

    Main -->> Main: Continue to Phase 2
```

## Data Flow: Per-Page Generation Phase

Each page generation follows a similar pattern but with different prompts and outputs:

```mermaid
sequenceDiagram
    participant Goroutine as Page Goroutine
    participant Claude as Claude Code
    participant Output as File System
    participant Validate as Validation

    Goroutine ->> Goroutine: Acquire semaphore slot

    Goroutine ->> Claude: invoke claudeCall()
    Claude ->> Claude: Read, Grep, Glob
    Claude ->> Claude: Generate markdown
    Claude ->> Output: Write .md file
    Output -->> Claude: File written
    Claude -->> Goroutine: Completion

    Goroutine ->> Validate: Check file exists
    Validate ->> Validate: Check size >= 100 bytes
    Validate -->> Goroutine: Valid / Invalid

    alt Validation Success
        Goroutine ->> Goroutine: Mark success
    else Validation Fails (< 3 attempts)
        Goroutine ->> Claude: Retry page
    else Validation Fails (>= 3 attempts)
        Goroutine ->> Output: Write error placeholder
        Goroutine ->> Output: Log to _errors.log
    end

    Goroutine ->> Goroutine: Release semaphore slot
```

Sources: [main.go:524-615](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

## System Prompt Usage Summary

### Structure Determination Phase (Phase 1)

| Element | Value |
|---------|-------|
| **System Prompt** | `xmlSystemPrompt` (enforces XML format) |
| **User Prompt** | `structurePrompt()` (analyzes codebase) |
| **Tool Access** | All repositories via `--add-dir` |
| **Expected Output** | Well-formed XML with `<wiki_structure>` root |
| **Output Handling** | `cleanXMLResponse()` then `parsePages()` |

### Per-Page Generation Phase (Phase 2)

| Element | Value |
|---------|-------|
| **System Prompt** | (none - uses default) |
| **User Prompt** | `pagePrompt()` (generates markdown for single page) |
| **Tool Access** | All repositories via `--add-dir` |
| **Expected Output** | Markdown file written directly to output directory |
| **Output Handling** | File existence and size validation |

Sources: [main.go:527, 592](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

## Integration with Retry Logic

Claude Code integration is tightly coupled with the retry mechanism. If a page generation fails (file not written or too small), the system automatically retries:

```go
maxRetries := 3
for attempt := 1; attempt <= maxRetries; attempt++ {
    if attempt > 1 {
        progress.set(projectName, fmt.Sprintf("🔄 Retry %d/%d: %s",
            attempt, maxRetries, page.Title))
    }

    // Remove previous failed file
    os.Remove(filename)

    // Re-invoke Claude Code with fresh session
    _, err := claudeCall(claudePath, model, repoDirs, "",
                         pagePrompt(*page, allPages, projectName, repos, language),
                         wikiDir)

    // Validate new file
    written, readErr := os.ReadFile(filename)
    if readErr == nil && len(written) > 100 {
        page.Content = string(written)
        success = true
        break  // Success - exit retry loop
    }
}

if !success {
    // Failed after all retries
    appendError(wikiDir, fmt.Sprintf("Page %d/%d: %s — failed after %d attempts",
        idx+1, len(allPages), page.Title, maxRetries))
}
```

Each retry creates a fresh Claude Code session with identical prompts, allowing transient failures to be overcome without losing progress.

Sources: [main.go:580-610](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

## Language Support

Both prompts support multi-language output through the `language` parameter. The `languageName()` function maps language codes to full language names that are included in both the structure prompt and page prompt:

```go
func languageName(code string) string {
    names := map[string]string{
        "ja": "Japanese (日本語)",
        "en": "English",
        "zh": "Mandarin Chinese (中文)",
        "zh-tw": "Traditional Chinese (繁體中文)",
        "es": "Spanish (Español)",
        "kr": "Korean (한국어)",
        "vi": "Vietnamese (Tiếng Việt)",
        "pt-br": "Brazilian Portuguese (Português Brasileiro)",
        "fr": "Français (French)",
        "ru": "Русский (Russian)",
    }
    if n, ok := names[code]; ok {
        return n
    }
    return "English"
}
```

The language name is then included in both prompts:

```go
IMPORTANT: All content will be written in {language_name}.
```

This ensures that all generated documentation—both page titles and content—are in the requested language.

Sources: [main.go:364-376](https://github.com/tomohiro-owada/wikigen/blob/main/main.go), [main.go:183-273](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

## Key Design Decisions

| Decision | Rationale | Implementation |
|----------|-----------|---|
| **Two-prompt system** | Separation of concerns: structure determination vs. content generation | `structurePrompt()` returns XML; `pagePrompt()` returns markdown |
| **XML system prompt** | Prevent markdown wrapping of structure response | Fixed `xmlSystemPrompt` constant applied only in Phase 1 |
| **Tool use directives** | Control which repositories Claude Code can access | `--add-dir` for each repository directory |
| **String-based XML parsing** | Reliability for well-defined format, no external dependencies | `parsePages()` and `extractTag()` functions |
| **Retry with fresh sessions** | Overcome transient failures | Complete new `claudeCall()` on each retry |
| **Validation by file size** | Detect incomplete or placeholder responses | Minimum 100 bytes for success, final validation at 200 bytes |
| **Language parameter in prompts** | Support multi-language output | Language name injected into both prompts |

## Related Pages

- [System Overview](System-Overview) — Introduction to wikigen and why it uses Claude Code instead of RAG/embedding approaches
- [Architecture & Design](Architecture-and-Design) — Overall system architecture including the three-phase processing model and core data structures
- [Wiki Generation Pipeline](Wiki-Generation-Pipeline) — Complete wiki generation process including structure determination, parallel page generation, and output assembly
- [Configuration & Environment](Configuration-and-Environment) — Configuration system including language selection and model choice
- [Error Handling & Retry Strategy](Error-Handling-and-Retry-Strategy) — Error handling mechanisms and automatic per-page retry logic
- [Parallel Processing](Parallel-Processing) — Concurrency model using Go channels and semaphore-based control
- [Development Setup & Testing](Development-Setup-and-Testing) — Development environment setup including Claude Code integration
