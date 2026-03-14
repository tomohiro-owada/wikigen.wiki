# JSON Output & Structured Results

wikigen supports structured JSON output for programmatic integration and automated processing. The `-json` flag enables machine-readable generation results, including detailed page status tracking, file sizes, duration metrics, and project-level statistics. This page documents the JSON output format, data structures, usage patterns, and integration strategies for scripting and CI/CD pipelines.

## Overview

The `-json` flag produces a complete snapshot of wiki generation results in JSON format, written to stdout while progress information remains on stderr. This enables wikigen to integrate seamlessly with automation tools, build pipelines, and monitoring systems without interfering with real-time progress feedback.

**Key capabilities**:
- Structured results for all projects and pages generated
- Page-level status tracking (pending, ok, failed)
- File size metrics in bytes
- Execution duration tracking
- Exit code reporting for script integration
- Batch processing results across multiple repositories

**Related pages**: [Architecture & Design](Architecture-and-Design) · [CLI Interface & Flags](CLI-Interface-and-Flags) · [Wiki Generation Pipeline](Wiki-Generation-Pipeline) · [Error Handling & Retry Strategy](Error-Handling-and-Retry-Strategy)

---

## JSON Output Data Structures

### WikiResult — Project-Level Results

The `WikiResult` structure encapsulates the complete generation outcome for a single project or repository.

**Definition** ([main.go:96-105]()):
```go
type WikiResult struct {
	Project    string           `json:"project"`     // Project or repository name
	Repos      []string         `json:"repos"`       // Array of included repositories
	OutputDir  string           `json:"output_dir"`  // Absolute path to output directory
	Pages      []WikiPageResult `json:"pages"`       // Array of page results
	TotalPages int              `json:"total_pages"` // Total number of pages
	Failed     int              `json:"failed"`      // Count of failed pages
	Duration   string           `json:"duration"`    // Execution time (e.g., "45.123s")
	Status     string           `json:"status"`      // Overall status
}
```

**Field descriptions**:

| Field | Type | Description |
|-------|------|-------------|
| `project` | string | Project name or repository slug. For standalone repos, typically the repository name (e.g., "cli-tool"). For grouped projects, the project name from repos.txt (e.g., "my-platform"). |
| `repos` | array | Array of repository identifiers included in this project. Single-element array for standalone; multiple elements for multi-repo wikis. |
| `output_dir` | string | Absolute filesystem path to the generated wiki directory (e.g., `/home/user/wiki-output/my-project/`). Always ends with a trailing slash. |
| `pages` | array | Array of `WikiPageResult` objects, one per generated page, in the order they appear in the wiki structure. |
| `total_pages` | integer | Total number of pages determined in Phase 1 (structure determination), before generation begins. Includes both successfully generated and failed pages. |
| `failed` | integer | Count of pages that failed generation after 3 automatic retry attempts. Value is 0 if all pages succeeded. |
| `duration` | string | Total execution time for this project as a Go duration string (e.g., "1m23.456s", "45.123s"). Formatted with `time.Round(time.Second)`. |
| `status` | string | Overall project status: `"completed"`, `"error"`, `"dry-run"`. See Status Values section below. |

### WikiPageResult — Page-Level Results

The `WikiPageResult` structure represents the generation outcome of a single wiki page.

**Definition** ([main.go:107-112]()):
```go
type WikiPageResult struct {
	Title    string `json:"title"`    // Display title from wiki structure
	Filename string `json:"filename"` // GitHub Wiki filename without .md extension
	Size     int    `json:"size"`     // File size in bytes (0 if failed)
	Status   string `json:"status"`   // Page-level status
}
```

**Field descriptions**:

| Field | Type | Description |
|-------|------|-------------|
| `title` | string | Display title as defined in the wiki structure (e.g., "API Specification"). Used in navigation and cross-references. |
| `filename` | string | GitHub Wiki filename without the `.md` extension. Derived from title by replacing spaces and special characters with hyphens (e.g., "API-Specification"). |
| `size` | integer | File size in bytes of the generated `.md` file. Zero if generation failed; minimum successful size is 200 bytes. Includes all page content, headings, tables, diagrams, and citations. |
| `status` | string | Page-level status: `"ok"` (≥200 bytes), `"failed"` (<200 bytes or file not written). See Status Values section below. |

### Nested Structure Example

```json
[
  {
    "project": "my-backend",
    "repos": ["company/api-service", "company/auth-service"],
    "output_dir": "/home/user/wiki-output/my-backend/",
    "total_pages": 15,
    "failed": 1,
    "duration": "2m15.456s",
    "status": "completed",
    "pages": [
      {
        "title": "System Architecture",
        "filename": "System-Architecture",
        "size": 5432,
        "status": "ok"
      },
      {
        "title": "API Specification",
        "filename": "API-Specification",
        "size": 8234,
        "status": "ok"
      },
      {
        "title": "Data Model",
        "filename": "Data-Model",
        "size": 0,
        "status": "failed"
      }
    ]
  }
]
```

---

## Status Values

### Project-Level Status

The `status` field in `WikiResult` represents the overall generation outcome for a project.

| Status | Description | When Set |
|--------|-------------|----------|
| `"completed"` | All generation phases completed successfully. One or more pages may have failed, but the project finished without fatal errors. | After Phase 3, regardless of page failures. Checked at main.go:631. |
| `"dry-run"` | Structure determination completed; page generation was skipped due to `-dry-run` flag. No pages were generated. `total_pages` reflects the planned structure. | When `-dry-run` flag is used (main.go:557). |
| `"error"` | Fatal error during generation prevented completion. Structure was not determined or generation was aborted. | When a fatal error occurs before Phase 3 (main.go:1039). |

### Page-Level Status

The `status` field in `WikiPageResult` represents the generation outcome for an individual page.

| Status | Criteria | When Set |
|--------|----------|----------|
| `"ok"` | File exists on disk AND file size ≥ 200 bytes | After validation at main.go:626. Indicates successful generation with meaningful content. |
| `"failed"` | File does not exist OR file size < 200 bytes | After validation at main.go:622. Indicates failure after 3 automatic retry attempts or that the generated file was below minimum size threshold. |
| `"pending"` | Page queued for generation, result not yet available | Immediately after structure determination (main.go:551). Only appears in JSON if generation did not complete. |

---

## Using the `-json` Flag

### Basic Invocation

Enable JSON output by including the `-json` flag in your wikigen command. JSON is written to stdout; progress information remains on stderr.

```bash
# Single repository
./wikigen -json owner/repo

# Multiple repositories
./wikigen -json owner/repo1 owner/repo2

# Batch from file
./wikigen -json -f repos.txt

# With other options
./wikigen -json -f repos.txt -p 2 -pp 5 -model haiku
```

### Output Format

wikigen outputs a JSON array (even for single projects) to stdout:

```bash
./wikigen -json owner/repo 2>/dev/null
```

**Note**: `2>/dev/null` redirects progress to stderr, leaving only JSON on stdout. Without this redirection, progress messages appear on stderr while JSON appears on stdout.

**Output**:
```json
[
  { "project": "repo", "repos": ["owner/repo"], ... }
]
```

### Capturing JSON to File

```bash
# Save JSON to file, suppress progress
./wikigen -json -f repos.txt > results.json 2>/dev/null

# Save JSON and progress separately
./wikigen -json -f repos.txt > results.json 2> progress.log
```

---

## Practical Examples

### Example 1: Query Generation Results with jq

Extract project names and success rates:

```bash
./wikigen -json -f repos.txt 2>/dev/null | jq '.[] | {project, total_pages, failed, success_rate: ((1 - (.failed / .total_pages)) * 100 | round)}'
```

**Output**:
```json
{
  "project": "api-gateway",
  "total_pages": 12,
  "failed": 0,
  "success_rate": 100
}
{
  "project": "frontend",
  "total_pages": 18,
  "failed": 2,
  "success_rate": 89
}
```

### Example 2: Validate Generation Success in CI/CD

Check if all pages generated successfully:

```bash
#!/bin/bash
result=$(./wikigen -json -f repos.txt 2>/dev/null)
failed_count=$(echo "$result" | jq '[.[] | select(.failed > 0)] | length')

if [ "$failed_count" -gt 0 ]; then
  echo "❌ Some projects had failed pages"
  echo "$result" | jq '.[] | select(.failed > 0)'
  exit 1
else
  echo "✅ All wikis generated successfully"
  exit 0
fi
```

### Example 3: Log Results with Timestamps

Append JSON results to a log file for auditing:

```bash
{
  echo "=== $(date -Iseconds) ==="
  ./wikigen -json -f repos.txt 2>/dev/null
  echo ""
} >> wiki-generation.log
```

### Example 4: Upload Wikis to Remote Storage

For each project, upload the output directory to cloud storage:

```bash
./wikigen -json -f repos.txt 2>/dev/null | jq -r '.[] | "\(.project):\(.output_dir)"' | while IFS=: read project dir; do
  echo "Uploading $project..."
  aws s3 sync "$dir" "s3://my-bucket/wikis/$project/"
done
```

### Example 5: Conditional Retry Based on JSON Results

Retry only if pages failed and not in dry-run mode:

```bash
result=$(./wikigen -json owner/repo 2>/dev/null)
status=$(echo "$result" | jq -r '.[0].status')
failed=$(echo "$result" | jq '.[0].failed')

if [ "$status" = "completed" ] && [ "$failed" -gt 0 ]; then
  echo "Retrying $failed failed pages..."
  ./wikigen -retry
fi
```

---

## Data Flow & Generation

### JSON Output Timeline

The JSON output is generated as follows:

```mermaid
flowchart TD
    A["Start Phase 1<br/>Structure Determination"] -->|"Parse XML"| B["Create WikiResult<br/>Initialize pages to pending"]
    B --> C["Phase 2:<br/>Generate Pages<br/>Update status to ok/failed"]
    C --> D["Phase 3:<br/>Validate Files<br/>Record file sizes"]
    D --> E["JSON Encoding<br/>Serialize to stdout"]
    E --> F["Output: JSON Array"]

    style A fill:#e1f5ff
    style C fill:#e1f5ff
    style E fill:#c8e6c9
```

**Detailed steps** ([main.go:474-1059]()):

1. **Initialize Result** (line 475-479): Create `WikiResult` with project name, repos array, status "running"
2. **Phase 1 - Structure** (line 524-546): Determine pages, initialize `Pages` array with "pending" status
3. **Phase 2 - Generate** (line 563-615): Generate each page, updating status via concurrent goroutines
4. **Phase 3 - Validate** (line 618-630): Check file sizes, update `Size` and `Status` fields
5. **Phase 3 - Duration** (line 1051-1054): Calculate elapsed time, format as Go duration string
6. **JSON Output** (line 1056-1059): Encode to stdout if `-json` flag is set

### Duration Calculation

Duration represents wall-clock time from the first project's start to the last project's completion.

**Code reference** ([main.go:1023-1054]()):
```go
start := time.Now()  // Capture before first project begins

// ... process all projects in parallel ...

wg.Wait()
elapsed := time.Since(start).Round(time.Second)  // Calculate from start to last project completion

for _, r := range results {
    r.Duration = elapsed.String()  // Set same duration for all projects
}
```

**Important**: When using repository-level parallelism (`-p 2`), all concurrent projects share the same `duration` value — the total execution time of the entire batch, not individual project times.

### File Size Tracking

File sizes are captured after generation completes and are accurate regardless of whether Claude Code or the retry logic wrote the file.

**Code reference** ([main.go:618-630]()):
```go
var failedCount int
for i, p := range allPages {
    fileInfo, err := os.Stat(filepath.Join(wikiDir, p.Filename+".md"))
    if err != nil || fileInfo.Size() < 200 {
        result.Pages[i].Status = "failed"
        result.Pages[i].Size = 0
        failedCount++
    } else {
        result.Pages[i].Status = "ok"
        result.Pages[i].Size = int(fileInfo.Size())  // Retrieve actual file size
    }
}
result.Failed = failedCount
```

**Size includes**:
- All markdown content (headers, paragraphs, code blocks, tables)
- Mermaid diagram definitions
- Source code citations
- Cross-page links and navigation

---

## Integration Patterns

### Pattern 1: Monitoring & Alerting

Monitor wiki generation across multiple projects and alert on failures:

```bash
#!/bin/bash

SLACK_WEBHOOK="https://hooks.slack.com/services/YOUR/WEBHOOK/URL"

result=$(./wikigen -json -f repos.txt 2>/dev/null)

# Check for any project with errors
error_count=$(echo "$result" | jq '[.[] | select(.status == "error")] | length')
failed_pages=$(echo "$result" | jq '[.[] | .failed] | add')

if [ "$error_count" -gt 0 ] || [ "$failed_pages" -gt 0 ]; then
  message="Wiki generation had issues: $error_count errors, $failed_pages failed pages"
  curl -X POST -H 'Content-type: application/json' \
    --data "{\"text\":\"$message\"}" \
    $SLACK_WEBHOOK
fi
```

### Pattern 2: GitHub Actions Conditional Step

Use JSON output to conditionally run downstream steps:

```yaml
- name: Generate wikis
  id: wikigen
  run: |
    result=$(./wikigen -json -f repos.txt 2>/dev/null)
    echo "result=$result" >> $GITHUB_OUTPUT
    echo "$result" | jq '.' > wiki-results.json

- name: Upload wiki if successful
  if: |
    fromJson(steps.wikigen.outputs.result)[0].failed == 0 &&
    fromJson(steps.wikigen.outputs.result)[0].status == 'completed'
  run: |
    # Upload logic here
```

### Pattern 3: Metrics Aggregation

Aggregate statistics across all projects:

```bash
./wikigen -json -f repos.txt 2>/dev/null | jq '
  {
    total_projects: length,
    total_pages: [.[] | .total_pages] | add,
    total_failed: [.[] | .failed] | add,
    projects_with_failures: [.[] | select(.failed > 0) | .project],
    success_rate: ([.[] | select(.failed == 0)] | length) / length * 100 | round
  }
'
```

**Output example**:
```json
{
  "total_projects": 3,
  "total_pages": 45,
  "total_failed": 2,
  "projects_with_failures": ["data-pipeline"],
  "success_rate": 67
}
```

### Pattern 4: Programmatic Publish to Multiple Wikis

Parse JSON results and push each wiki to its GitHub wiki repository:

```bash
./wikigen -json -f repos.txt 2>/dev/null | jq -c '.[]' | while read project_result; do
  project=$(echo "$project_result" | jq -r '.project')
  output_dir=$(echo "$project_result" | jq -r '.output_dir')
  failed=$(echo "$project_result" | jq -r '.failed')

  if [ "$failed" -eq 0 ]; then
    echo "Publishing $project to GitHub Wiki..."
    git clone "https://github.com/owner/$project.wiki.git" temp-wiki
    cp -r "$output_dir"/* temp-wiki/
    cd temp-wiki
    git add -A
    git commit -m "Update wiki [automated]" 2>/dev/null || true
    git push
    cd ..
    rm -rf temp-wiki
  else
    echo "Skipping $project: $failed pages failed"
  fi
done
```

---

## Comparing JSON Output Modes

### Standard Mode (without `-json`)

Progress displayed to stderr; results visible as file output only:

```bash
$ ./wikigen owner/repo

[1/1 100%] 📝 System-Architecture
[1/1 100%] 📝 API-Specification
[1/1 100%] 📝 Data-Model

✅ [repo] 3 pages in /home/user/wiki-output/repo/
```

**Use case**: Interactive use, manual verification of output directory.

### JSON Mode (`-json`)

Structured output to stdout; progress to stderr:

```bash
$ ./wikigen -json owner/repo 2>/dev/null

[
  {
    "project": "repo",
    "repos": ["owner/repo"],
    "output_dir": "/home/user/wiki-output/repo/",
    "total_pages": 3,
    "failed": 0,
    "duration": "1m23.456s",
    "status": "completed",
    "pages": [...]
  }
]
```

**Use case**: Automated scripts, CI/CD pipelines, monitoring systems, data aggregation.

### Combined Capture

Capture both progress and JSON:

```bash
$ ./wikigen -json owner/repo > results.json 2> progress.log

# results.json contains pure JSON
# progress.log contains progress messages
```

---

## Error Handling in JSON Output

### Project-Level Errors

If a fatal error occurs during generation, the `status` field is set to `"error"`:

```json
[
  {
    "project": "broken-repo",
    "repos": ["owner/broken-repo"],
    "output_dir": "/home/user/wiki-output/broken-repo/",
    "total_pages": 0,
    "failed": 0,
    "duration": "5.234s",
    "status": "error",
    "pages": []
  }
]
```

**Common causes** ([main.go:529-560]()):
- Repository not found or inaccessible
- Git clone failed
- Structure determination failed (no pages found)
- Invalid input format

**Error details**: Check stderr output or the project's `_errors.log` file.

### Page-Level Failures

Pages that fail during generation are included in the JSON with `"status": "failed"` and `"size": 0`:

```json
{
  "pages": [
    { "title": "System Architecture", "filename": "System-Architecture", "size": 5432, "status": "ok" },
    { "title": "Data Model", "filename": "Data-Model", "size": 0, "status": "failed" }
  ],
  "total_pages": 2,
  "failed": 1
}
```

**Why pages fail** ([main.go:600-610]()):
- Claude Code error or timeout (retried up to 3 times)
- Generated file not written to disk
- Generated file smaller than 200-byte minimum

**Recovery**: Run `./wikigen -retry` to regenerate only failed pages.

---

## JSON Schema Reference

### Complete WikiResult Schema

```json
{
  "type": "object",
  "properties": {
    "project": { "type": "string" },
    "repos": { "type": "array", "items": { "type": "string" } },
    "output_dir": { "type": "string" },
    "pages": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "title": { "type": "string" },
          "filename": { "type": "string" },
          "size": { "type": "integer", "minimum": 0 },
          "status": { "type": "string", "enum": ["ok", "failed", "pending"] }
        },
        "required": ["title", "filename", "size", "status"]
      }
    },
    "total_pages": { "type": "integer", "minimum": 0 },
    "failed": { "type": "integer", "minimum": 0 },
    "duration": { "type": "string" },
    "status": { "type": "string", "enum": ["completed", "error", "dry-run"] }
  },
  "required": ["project", "repos", "output_dir", "pages", "total_pages", "failed", "duration", "status"]
}
```

---

## Performance Considerations

### JSON Encoding Overhead

JSON encoding has minimal performance impact. Serialization happens after all generation completes ([main.go:1056-1059]()).

```go
if outputJSON {
    enc := json.NewEncoder(os.Stdout)
    enc.SetIndent("", "  ")  // Pretty-print with 2-space indent
    enc.Encode(results)       // Stream to stdout
}
```

**Characteristics**:
- Uses streaming encoder to avoid loading all results into memory
- Pretty-printed with 2-space indentation for readability
- Negligible CPU overhead compared to generation time

### Large Batch Processing

When processing hundreds of repositories with `-json`, JSON output remains manageable:

```bash
# Process 100 repositories, save to file
./wikigen -json -f 100-repos.txt > batch-results.json 2>/dev/null

# Typical output size: 50-200 KB for 100 projects
# Processing still parallelized via -p and -pp flags
```

---

## Troubleshooting

### No JSON Output

**Symptom**: Running with `-json` flag produces no JSON on stdout

**Causes & solutions**:
1. Error occurred before output generation — check stderr for error messages
2. stderr and stdout are combined — use redirection: `./wikigen -json owner/repo 2>/dev/null`
3. Invalid JSON in output — this should not happen; file an issue if it occurs

### Parse Errors with jq

**Symptom**: `jq` command fails with "parse error"

```bash
# Wrong: stderr included with JSON
$ ./wikigen -json owner/repo | jq '.'
parse error: Invalid numeric literal

# Correct: redirect stderr
$ ./wikigen -json owner/repo 2>/dev/null | jq '.'
```

### Large File Sizes in JSON

File sizes might exceed expected page content due to:
- Mermaid diagram source (can be verbose)
- Deep code citation sections
- Cross-page link tables
- Markdown formatting overhead

This is normal and indicates comprehensive documentation generation.

---

## Related Pages

- [Architecture & Design](Architecture-and-Design) — Core data structures and WikiResult design
- [CLI Interface & Flags](CLI-Interface-and-Flags) — Complete `-json` flag documentation
- [Wiki Generation Pipeline](Wiki-Generation-Pipeline) — Generation phases and result collection
- [Error Handling & Retry Strategy](Error-Handling-and-Retry-Strategy) — Page failure detection and recovery
- [Configuration & Environment](Configuration-and-Environment) — Output directory and configuration precedence
- [Parallel Processing](Parallel-Processing) — Concurrency impact on duration metrics

---

**Sources**: [tomohiro-owada/wikigen/main.go:96-112](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L96-L112), [tomohiro-owada/wikigen/main.go:474-636](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L474-L636), [tomohiro-owada/wikigen/main.go:1023-1067](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L1023-L1067), [tomohiro-owada/wikigen/main.go:618-630](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L618-L630), [tomohiro-owada/wikigen/README.md:185-191](https://github.com/tomohiro-owada/wikigen/blob/main/README.md#L185-L191)