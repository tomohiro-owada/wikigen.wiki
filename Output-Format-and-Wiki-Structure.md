# Output Format & Wiki Structure

wikigen generates GitHub Wiki-compatible Markdown output organized in a standardized directory structure. The output includes a table of contents page (Home.md), navigation sidebar (_Sidebar.md), individual documentation pages, and an optional error log (_errors.log) for tracking generation failures. All filenames are derived from page titles using a consistent conversion scheme that ensures GitHub Wiki compatibility.

## Directory Structure and Output Organization

The wiki output is organized hierarchically, with each wiki project in its own directory under the specified output location. The default output directory is `./wiki-output`, and within it, each project gets its own subdirectory named after the project name.

```mermaid
graph TD
    A["wiki-output (root)"] --> B["Project-1 (directory)"]
    A --> C["Project-2 (directory)"]
    B --> D["Home.md"]
    B --> E["_Sidebar.md"]
    B --> F["Page-1.md"]
    B --> G["Page-2.md"]
    B --> H["Page-N.md"]
    B --> I["_errors.log (optional)"]
    C --> J["Home.md"]
    C --> K["_Sidebar.md"]
    C --> L["Page-1.md"]
```

The project directory name is determined from the repository or project name specified during wiki generation. For single-repository wikis, the project name defaults to the repository name (e.g., `owner/repo` becomes `repo`). For multi-repository wikis, the project name is explicitly specified via the `project:repo` syntax in repos.txt.

Sources: [main.go:518](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

## File Naming Conventions (Title-to-Filename Conversion)

All page markdown files are named according to a deterministic conversion algorithm that transforms page titles into valid GitHub Wiki filenames. This conversion ensures that special characters and spaces are handled safely, allowing page titles to be human-readable while maintaining filesystem and URL compatibility.

### Title-to-Filename Algorithm

The `titleToFilename` function implements a character replacement strategy that converts spaces and special characters into hyphens while removing problematic characters entirely.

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

**Character Conversion Rules:**

| Character | Replacement | Purpose |
|-----------|-------------|---------|
| Space | `-` | Separate words in filename |
| `/` | `-` | Prevent path traversal |
| `\` | `-` | Prevent path traversal |
| `:` | `-` | Remove Windows reserved character |
| `*`, `?`, `"`, `<`, `>`, `|` | (removed) | Prevent filesystem errors |
| `（`, `）` | `-` | Handle full-width parentheses |
| `・` | `-` | Handle full-width middle dot |
| `　` | `-` | Handle full-width spaces |

**Examples:**

- `System Overview` → `System-Overview.md`
- `CLI Interface & Flags` → `CLI-Interface-&-Flags.md`
- `Error Handling & Retry Strategy` → `Error-Handling-&-Retry-Strategy.md`
- `Multi-Repository Wikis` → `Multi-Repository-Wikis.md`
- `JSON Output & Structured Results` → `JSON-Output-&-Structured-Results.md`

If a page's XML structure specifies no filename, the system automatically generates one from the page title using this algorithm. If a filename is explicitly provided in the XML structure, that filename is used instead.

Sources: [main.go:451-458](https://github.com/tomohiro-owada/wikigen/blob/main/main.go), [main.go:414-424](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

## Home.md: Table of Contents

The `Home.md` file serves as the main entry point and index for the generated wiki. It contains the project title, description, repository list (for multi-repository projects), generation timestamp, and a complete list of all documentation pages with their descriptions.

### Home.md Structure

```markdown
# Project Title

Project description extracted from the wiki_structure XML analysis.

Generated: 2026-03-14 23:19:42

## Repositories

- owner/repo1
- owner/repo2

## Pages

- [Page Title 1](Page-Filename-1) — Description of page 1
- [Page Title 2](Page-Filename-2) — Description of page 2
- [Page Title N](Page-Filename-N) — Description of page N
```

The Home.md file is generated immediately after the wiki structure is determined, during phase 1 of the wiki generation pipeline. This allows users to see the planned documentation structure even in dry-run mode.

**Key Properties:**

- **Title**: The project name specified during generation
- **Description**: Automatically extracted from the `<description>` tag in the wiki_structure XML response
- **Repositories Section**: Only included for multi-repository projects
- **Generated Timestamp**: Recorded in ISO 8601 format
- **Pages List**: Complete index of all documentation pages with descriptions in the format `- [Title](Filename) — Description`

Each page reference uses the GitHub Wiki link format `[Title](Filename)` without the `.md` extension, as GitHub Wiki automatically resolves these links.

Sources: [main.go:638-665](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

## _Sidebar.md: Navigation Sidebar

The `_Sidebar.md` file provides a collapsible navigation menu that GitHub Wiki displays in the sidebar. It offers quick navigation to all documentation pages from any page in the wiki.

### _Sidebar.md Structure

```markdown
**[Home](Home)**

---

- [Page Title 1](Page-Filename-1)
- [Page Title 2](Page-Filename-2)
- [Page Title 3](Page-Filename-3)
- [Page Title N](Page-Filename-N)
```

**Properties:**

- **Home Link**: Always appears first as a clickable link to Home.md
- **Separator**: A horizontal rule (`---`) visually separates the Home link from the page list
- **Page Links**: All documentation pages listed in order of generation, using GitHub Wiki link format
- **No Descriptions**: Unlike Home.md, _Sidebar.md includes only page titles and filenames, not descriptions, to keep the sidebar compact

GitHub Wiki renders _Sidebar.md as a fixed navigation menu on the left side of every page in the wiki, allowing users to jump to any page without returning to Home.md.

Sources: [main.go:659-664](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

## Individual Page Markdown Files

Each documentation page is generated as a separate `.md` file in the project wiki directory. Pages are created through phase 2 of the generation pipeline, where Claude Code generates content for each page independently, with configurable parallelism.

### Page File Naming

Each page file follows the pattern: `{Filename}.md`

Where `{Filename}` is either:
1. Explicitly specified in the XML `<filename>` tag from the structure determination phase, or
2. Automatically generated from the page `<title>` using the titleToFilename conversion algorithm

### Page Generation and Retry Logic

Page generation follows a retry strategy to improve reliability:

```mermaid
graph TD
    A["Generate Page Content"] --> B{"Content Valid?"}
    B -->|Pass: 200+ bytes| C["✓ Page Complete"]
    B -->|Fail| D["Remove Partial File"]
    D --> E{"Retry Attempts<br/>Remaining?"}
    E -->|Yes: < 3| F["Retry Page"]
    F --> B
    E -->|No: Failed 3x| G["Log Error to<br/>_errors.log"]
    G --> H["Write Failure Stub"]
    H --> I["✗ Page Failed"]
```

**Retry Configuration:**

- **Maximum Attempts**: 3 attempts per page
- **Success Criteria**: File exists and contains at least 100-200 bytes of content
- **Retry Trigger**: If file is not created or is too small after generation
- **Previous File Handling**: Any partial or failed file is removed before retry to ensure fresh generation

When page generation fails after all retry attempts, wikigen:
1. Logs the failure to `_errors.log` with timestamp and page number
2. Creates a placeholder markdown file with a failure message
3. Marks the page as "failed" in JSON output if `-json` mode is enabled

Sources: [main.go:568-615](https://github.com/tomohiro-owada/wikigen/blob/main/main.go), [main.go:600-610](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

### Page Content Requirements

All generated pages must meet these requirements to be considered valid:

| Requirement | Details |
|-------------|---------|
| **Minimum Size** | 100-200 bytes of content |
| **Format** | Valid Markdown conforming to GitHub Wiki format |
| **Heading** | Should start with `# Page Title` (though not strictly required) |
| **Links** | Internal wiki links use format: `[Title](Page-Filename)` without `.md` |
| **Code Blocks** | May include Mermaid diagrams, markdown code blocks, and tables |

If a page falls below the size threshold or contains a failure indicator string, it is considered failed and eligible for retry or regeneration via the `-retry` flag.

Sources: [main.go:600-604](https://github.com/tomohiro-owada/wikigen/blob/main/main.go), [main.go:769-772](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

## _errors.log: Error Tracking and Diagnostics

The `_errors.log` file is created and appended to only when page generation failures occur. It provides a timestamped record of all errors encountered during wiki generation, enabling debugging and tracking of problematic pages.

### Error Log Creation Policy

The error log is created on-demand when the first page generation error occurs. It is never created if all pages generate successfully.

**When errors are logged:**

1. A page fails to generate after 3 retry attempts
2. The error message includes the page number, total page count, page title, and retry count

**Log Entry Format:**

```
[HH:MM:SS] Page 5/12: Configuration Options — failed after 3 attempts
[HH:MM:SS] Page 8/12: API Specification — failed after 3 attempts
```

Each entry is prefixed with the timestamp in `HH:MM:SS` format (24-hour), making it easy to correlate with other logs or identify when errors occurred during generation.

### Error Log Location

The `_errors.log` file is always created in the project directory alongside Home.md and page files:

```
wiki-output/
  project-name/
    Home.md
    _Sidebar.md
    Page-1.md
    Page-2.md
    _errors.log (if errors occurred)
```

### Accessing Error Information

Error logs can be read to diagnose generation issues:

```bash
# View all errors for a project
cat wiki-output/project-name/_errors.log

# Count total errors
wc -l wiki-output/project-name/_errors.log

# Filter errors by page
grep "Page 5/" wiki-output/project-name/_errors.log
```

The `-retry` flag can be used to regenerate only pages that appear in the error log, without regenerating successful pages.

Sources: [main.go:462-470](https://github.com/tomohiro-owada/wikigen/blob/main/main.go), [main.go:608](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

## Output Format Variations

### Single Repository Wiki

For a single repository, the output structure is straightforward:

```
wiki-output/
  repository-name/
    Home.md
    _Sidebar.md
    System-Overview.md
    Architecture.md
    API-Specification.md
    ... (other pages)
```

The project directory is named after the repository name (e.g., `owner/repo` → `repo`).

### Multi-Repository Wiki

For multiple repositories grouped into a single project wiki:

```
wiki-output/
  project-name/
    Home.md
    _Sidebar.md
    System-Overview.md           (cross-repo architecture)
    Backend-API-Reference.md     (from repo1)
    Frontend-Components.md       (from repo2)
    Database-Schema.md           (from repo3)
    ... (other pages)
```

The project directory uses the explicit project name from the repos.txt syntax (e.g., `project:owner/repo1`), and all pages are generated with access to code from all repositories in the group.

Sources: [main.go:974-986](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

## GitHub Wiki Link Format

All page links within the wiki use GitHub Wiki's native link format, which does not include the `.md` extension:

```markdown
# Internal wiki link format (correct for GitHub Wiki)
[Page Title](Page-Filename)

# NOT used
[Page Title](Page-Filename.md)     # Wrong: includes .md
[Page Title](./Page-Filename.md)   # Wrong: uses relative path
```

This format ensures that links work correctly both in the GitHub Wiki interface and when viewing markdown files directly in the repository. GitHub Wiki automatically resolves `[Title](Page-Filename)` to the corresponding `.md` file.

Sources: [main.go:248](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

## Output Cleanup and Regeneration

### Dry-Run Mode

When the `-dry-run` flag is used, Home.md and _Sidebar.md are still generated, but individual page files are not created. This allows inspection of the planned documentation structure before committing to full generation:

```
wiki-output/
  project-name/
    Home.md         (generated)
    _Sidebar.md     (generated)
    (no page files)
```

### Retry Mode

The `-retry` flag scans existing wiki-output directories for failed pages (identified by size < 200 bytes or failure message content) and regenerates only those pages, leaving successful pages untouched:

```bash
wikigen -retry
```

This is useful for:
- Regenerating pages after temporary Claude API failures
- Improving content after model updates
- Skipping re-generation of already-successful pages

Sources: [main.go:556-560](https://github.com/tomohiro-owada/wikigen/blob/main/main.go), [main.go:741-875](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

## Summary

The output format provides a complete, self-contained GitHub Wiki that is ready to push to a wiki repository immediately after generation. The structure emphasizes:

- **Discoverability**: Home.md table of contents and _Sidebar.md navigation
- **Reliability**: Automatic retry logic and error tracking via _errors.log
- **Compatibility**: GitHub Wiki-standard link format and markdown conventions
- **Debuggability**: Timestamped error logging for diagnosing generation issues
- **Consistency**: Deterministic filename conversion ensuring reproducible output across runs

---

## Related Pages

- [Architecture & Design](Architecture-and-Design) — Overall system architecture and three-phase processing model
- [Wiki Generation Pipeline](Wiki-Generation-Pipeline) — Detailed wiki generation process including output assembly
- [Error Handling & Retry Strategy](Error-Handling-and-Retry-Strategy) — Per-page retry logic and error handling mechanisms
- [Multi-Repository Wikis](Multi-Repository-Wikis) — Multi-repository support and cross-repository documentation
- [JSON Output & Structured Results](JSON-Output-and-Structured-Results) — Structured output mode for scripting and integration
