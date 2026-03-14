# Claude Code Integration

wikigen integrates with Claude Code through the Claude CLI to dynamically analyze repositories and generate comprehensive wiki documentation. The integration leverages Claude's ability to read and examine source code directly, enabling intelligent structure determination and context-aware content generation. This page explains how wikigen invokes Claude, manages system prompts, processes XML responses, and handles tool access constraints.

## Overview

wikigen uses a two-phase approach powered by Claude Code:

1. **Phase 1 (Structure Determination)**: Claude analyzes the codebase and returns an XML structure defining all required wiki pages.
2. **Phase 2 (Content Generation)**: Claude generates the markdown content for each individual page, referencing the codebase directly.

Both phases invoke the Claude CLI with specific configurations and system prompts to ensure consistent output and proper handling of XML responses.

## Claude CLI Invocation

### The `claudeCall` Function

The `claudeCall` function (main.go:116-143) is the core mechanism for invoking the Claude CLI. It constructs command-line arguments and manages the invocation process.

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

### Key Command-Line Arguments

| Argument | Purpose | Source |
|----------|---------|--------|
| `-p` | Interactive mode with streaming output | main.go:117 |
| `--output-format text` | Request text output format | main.go:117 |
| `--dangerously-skip-permissions` | Allow Claude to access directories without permission prompts | main.go:117 |
| `--model <name>` | Specify Claude model (e.g., haiku, sonnet, opus) | main.go:118-120 |
| `--add-dir <path>` | Add repository directory for Claude to analyze | main.go:121-123 |
| `--system-prompt <prompt>` | Enforce XML response formatting requirements | main.go:124-126 |

The `-p` flag is essential for the interactive mode that enables streaming and proper handling of both standard output and system prompt enforcement.

### Input and Output Handling

The prompt text is passed via stdin (main.go:129), and the output is captured from stdout. This design allows wikigen to:
- Feed large prompts without command-line length limitations
- Capture complete responses asynchronously
- Process output through cleaning and parsing functions

## XML System Prompt Enforcement

### Critical XML Formatting Requirements

wikigen uses a critical system prompt to ensure Claude returns well-formed XML without markdown formatting:

```
CRITICAL INSTRUCTIONS FOR XML RESPONSES:
When the user requests XML output (e.g., wiki_structure, or any XML format):
1. Return ONLY the raw XML - no markdown code fences, no backticks, no explanation
2. Do NOT wrap XML in triple backticks or markdown code blocks
3. Do NOT add any text before or after the XML
4. Start directly with the opening XML tag and end with the closing XML tag
5. Ensure the XML is well-formed and valid
```

This system prompt (main.go:175-181) is conditionally passed during the structure determination phase to prevent Claude from wrapping XML in markdown code blocks, which would break the parsing logic.

### When System Prompt is Applied

- **Structure Phase**: System prompt is applied (main.go:529)
- **Page Generation Phase**: System prompt is NOT applied (main.go:594) because individual page generation returns markdown content, not XML

## Two-Prompt Architecture

### Phase 1: Structure Determination

The `structurePrompt` function (main.go:183-272) instructs Claude to analyze the codebase and design a comprehensive wiki structure. It:

1. Requests analysis of repositories using Claude tools (Read, Grep, Glob, Bash)
2. Defines documentation categories (Core: factual from code; Inferred: high-confidence patterns)
3. Specifies multi-repository rules and page creation guidelines
4. Requests XML output with specific structure

**Key excerpt from structurePrompt:**

```
You have full access to ALL repository source code via the tools available to you.
USE the Read, Grep, Glob, and Bash tools to thoroughly examine the codebase before designing the structure.

Your task is to determine what documentation pages are needed based on WHAT ACTUALLY EXISTS in the codebase.
Do NOT create pages for things that don't exist in the repositories.
```

**XML Output Structure:**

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

This XML is parsed by the `parsePages` function to extract page metadata.

### Phase 2: Page Generation

The `pagePrompt` function (main.go:275-361) instructs Claude to generate markdown content for a specific wiki page. It:

1. Provides the page title and description
2. Lists all other pages for cross-linking
3. Specifies content requirements (sections, diagrams, code snippets, citations)
4. Enforces writing style and quality rules
5. Instructs Claude to use the Write tool to create the markdown file

**Key excerpt from pagePrompt:**

```
## Output Instructions (CRITICAL)
- Use the Write tool to write the wiki page content to the file: [Filename].md
- The file content MUST start with: # [Page Title]
- Then a blank line, then the intro paragraph, then the rest of the content
- Use ## for major sections, ### for subsections
- End with a "Related Pages" section
- Do NOT output the wiki content to stdout — ONLY write it to the file
- Do NOT include any commentary, summary, or explanation in the file
```

Unlike the structure phase, page generation does not include a system prompt, allowing Claude to embed code formatting naturally in markdown.

## Claude Tool Access

Both prompts explicitly grant Claude access to repository analysis tools:

```
You have full access to ALL repository source code via the tools available to you.
USE the Read, Grep, Glob, and Bash tools to thoroughly examine the codebase before designing the structure.
Do NOT guess or speculate — read the code first, then document what you find.
```

Claude can invoke:
- **Read**: Read file contents directly
- **Grep**: Search for keywords and patterns in files
- **Glob**: Find files matching patterns
- **Bash**: Execute shell commands for analysis (e.g., git log, git diff)

These tools are passed via the `--add-dir` argument, which gives Claude full filesystem access to the cloned repositories.

## Response Processing Pipeline

### XML Response Cleaning

The `cleanXMLResponse` function (main.go:380-397) normalizes Claude's response before parsing:

```go
func cleanXMLResponse(content string) string {
	content = strings.TrimSpace(content)
	if strings.HasPrefix(content, "```") {
		if idx := strings.Index(content, "\n"); idx != -1 {
			content = content[idx+1:]
		}
		if idx := strings.LastIndex(content, "```"); idx != -1 {
			content = content[:idx]
		}
		content = strings.TrimSpace(content)
	}
	if idx := strings.LastIndex(content, "</wiki_structure>"); idx != -1 {
		content = content[:idx+len("</wiki_structure>")]
	}
	content = strings.ReplaceAll(content, "/no_think", "")
	content = strings.ReplaceAll(content, "/think", "")
	return content
}
```

This function:
1. Trims leading/trailing whitespace
2. Removes markdown code fences (triple backticks) if present
3. Strips content after closing XML tag
4. Removes thinking block markers (`/think`, `/no_think`)

### XML Parsing

The `parsePages` function (main.go:399-434) extracts structured page metadata from the XML response using string manipulation:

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

		idStart := strings.Index(remaining, "\"") + 1
		idEnd := strings.Index(remaining[idStart:], "\"") + idStart
		id := remaining[idStart:idEnd]

		title := extractTag(remaining, "title")
		filename := extractTag(remaining, "filename")
		desc := extractTag(remaining, "description")

		if filename == "" && title != "" {
			filename = titleToFilename(title)
		}

		if title != "" {
			pages = append(pages, WikiPage{
				ID: id, Title: title, Filename: filename, Description: desc,
			})
		}

		pageEnd := strings.Index(remaining, "</page>")
		if pageEnd == -1 {
			break
		}
		remaining = remaining[pageEnd+7:]
	}
	return pages
}
```

The `extractTag` helper (main.go:436-449) extracts content between opening and closing XML tags:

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

### Filename Transformation

The `titleToFilename` function (main.go:451-458) converts page titles to valid GitHub Wiki filenames:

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

Spaces and special characters are converted to hyphens, and characters invalid in filenames are removed.

## Processing Flow Diagram

```mermaid
flowchart TD
    A["Start Structure Phase"] --> B["Prepare repoDirs<br/>via git clone"]
    B --> C["Invoke Claude with<br/>structurePrompt<br/>+ xmlSystemPrompt"]
    C --> D["Claude analyzes<br/>codebase via<br/>Read/Grep/Glob/Bash"]
    D --> E["Return XML<br/>wiki_structure"]
    E --> F["cleanXMLResponse<br/>strips markdown"]
    F --> G["parsePages<br/>extracts page metadata"]
    G --> H["Create Home.md<br/>and _Sidebar.md"]
    H --> I["Start Page Phase<br/>Loop over pages"]
    I --> J["Invoke Claude with<br/>pagePrompt<br/>no system prompt"]
    J --> K["Claude reads code<br/>and generates markdown"]
    K --> L["Claude uses Write<br/>tool to create .md file"]
    L --> M["Verify file exists<br/>and size > 100 bytes"]
    M --> N{Success?}
    N -->|Yes| O["Move to next page"]
    N -->|No, retries < 3| P["Retry up to 3 times"]
    P --> J
    N -->|No, max retries| Q["Log error to _errors.log"]
    Q --> O
    O --> R["All pages done?"]
    R -->|No| I
    R -->|Yes| S["Complete"]
```

## Integration with Parallel Processing

The Claude integration works within wikigen's parallel architecture:

- **Repository-level parallelism** (`-p` flag): Multiple projects can invoke Claude simultaneously via goroutines and semaphores (main.go:1020)
- **Page-level parallelism** (`-pp` flag): Multiple pages within a project invoke Claude concurrently (main.go:567-617)

Each Claude invocation is independent and includes all necessary context in its prompt, eliminating the need for inter-invocation state sharing.

## Error Handling and Retries

When a page generation fails:

1. The error is logged to `_errors.log` with timestamp (main.go:462-470)
2. The page file is deleted before retry (main.go:592)
3. Up to 3 attempts are made per page (main.go:582)
4. Success is confirmed by checking file existence and size (main.go:601-606)
5. If all retries fail, a placeholder page is written (main.go:611)

The `-retry` flag enables regeneration of failed pages without re-running structure determination (main.go:743-877).

## Data Flow Diagram: Structure to Page Generation

```mermaid
sequenceDiagram
    participant wikigen as wikigen Process
    participant claude as Claude CLI
    participant fs as File System

    wikigen->>claude: claudeCall(structurePrompt, xmlSystemPrompt)
    claude->>fs: Read, Grep, Glob, Bash<br/>analyze codebase
    fs-->>claude: source code analysis
    claude-->>wikigen: wiki_structure XML

    wikigen->>wikigen: cleanXMLResponse()
    wikigen->>wikigen: parsePages(xml)
    wikigen->>fs: write Home.md<br/>write _Sidebar.md

    loop For each page (parallel)
        wikigen->>claude: claudeCall(pagePrompt, no system prompt)
        claude->>fs: Read, Grep, Glob<br/>analyze codebase
        fs-->>claude: source code
        claude->>fs: use Write tool<br/>create Page.md
        fs-->>wikigen: page file created
        wikigen->>wikigen: verify file size
    end

    wikigen->>fs: write _errors.log<br/>with failures
```

## Configuration and Customization

### Model Selection

The `--model` flag (main.go:118-120) allows selection of different Claude models:

```bash
wikigen -r owner/repo --model opus    # Use Claude Opus
wikigen -r owner/repo --model sonnet  # Use Claude Sonnet
wikigen -r owner/repo                 # Use default model
```

The model parameter is passed to Claude CLI and affects token limits, speed, and reasoning capability. Larger projects benefit from more capable models like Opus.

### Claude Binary Location

The `--claude` flag (main.go:913) specifies the path to the Claude CLI binary:

```bash
wikigen -r owner/repo --claude /usr/local/bin/claude
```

wikigen validates that the Claude binary exists and is executable before invocation (main.go:936-939).

## Output Expectations and File Creation

### Explicit File Creation

The `pagePrompt` instructs Claude to use the Write tool to create markdown files. This is critical because:

1. **Wikigen does not parse Claude's stdout**: Page content is not captured as text
2. **Claude must write files directly**: Using the Write tool with an absolute path
3. **File verification is mandatory**: wikigen checks that the file exists after Claude completes

This design (main.go:600-606) ensures atomic file creation and prevents partial or corrupted content.

### File Structure

Generated wiki files follow this structure:

```markdown
# Page Title

[Introduction paragraph]

## Section Heading

[Content with diagrams, tables, code snippets]

### Subsection

[More content with source citations]

## Related Pages

- [Other Page](Other-Page)
```

The filename is derived from the page title using `titleToFilename`, replacing spaces with hyphens.

## Language Support Integration

The `languageName` function (main.go:364-376) maps language codes to display names:

```go
"ja": "Japanese (日本語)",
"en": "English",
"zh": "Mandarin Chinese (中文)",
"zh-tw": "Traditional Chinese (繁體中文)",
"es": "Spanish (Español)",
"kr": "Korean (한국어)",
"vi": "Vietnamese (Tiếng Việt)",
"pt-br": "Brazilian Portuguese (Português Brasileiro)",
"fr": "Français (French)",
"ru": "Русский (Russian)"
```

The selected language is embedded in both prompts (structurePrompt:199, pagePrompt:300), instructing Claude to write all content in that language.

## Summary of Integration Points

| Phase | Function | Claude Tool Access | System Prompt | Output Format |
|-------|----------|-------------------|---|---|
| Structure | structurePrompt | Read, Grep, Glob, Bash | xmlSystemPrompt | XML |
| Content | pagePrompt | Read, Grep, Glob, Bash | None | Markdown files via Write |
| Invocation | claudeCall | N/A | Conditional | stdout text |

The integration ensures that wikigen leverages Claude's code understanding capabilities while maintaining deterministic output parsing and error handling.

## Related Pages

- [System Overview](System-Overview) — Project purpose and technology stack
- [Architecture & Design](Architecture-Design) — Two-phase approach and workflow
- [CLI Usage & Commands](CLI-Usage-Commands) — Command-line interface and options
- [Code Structure & Components](Code-Structure-Components) — Main data types and functions
- [Configuration & Environment Variables](Configuration-Environment) — Environment setup and flags
- [Error Handling & Retry Mechanism](Error-Handling-Retry) — Auto-retry strategy and error logging
- [Parallel Processing & Concurrency](Parallel-Processing-Concurrency) — Goroutine-based parallelism

Sources: [main.go:116-143](https://github.com/tomohiro-owada/wikigen), [main.go:175-181](https://github.com/tomohiro-owada/wikigen), [main.go:183-272](https://github.com/tomohiro-owada/wikigen), [main.go:275-361](https://github.com/tomohiro-owada/wikigen), [main.go:380-449](https://github.com/tomohiro-owada/wikigen)
