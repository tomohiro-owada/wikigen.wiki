# GitHub Wiki Integration and Deployment

wikigen generates GitHub Wiki-compatible Markdown output that can be directly pushed to a repository's wiki or automatically deployed via GitHub Actions workflows. This page explains the output format, authentication methods, and complete setup instructions for both manual and automated wiki deployment. Includes detailed GitHub Actions workflow examples, token configuration, and troubleshooting guidance for continuous wiki generation on code changes.

## Output Format and GitHub Wiki Compatibility

wikigen generates output in the GitHub Wiki format, which uses a special git repository (`{repo}.wiki.git`) containing Markdown files. The generated wiki structure is immediately compatible with GitHub's wiki system without any post-processing or conversion.

### Directory Structure

The output directory structure follows GitHub Wiki conventions:

```
wiki-output/{project}/
  Home.md              # Landing page with table of contents
  _Sidebar.md          # Navigation sidebar (GitHub-specific)
  Page-Title.md        # Individual wiki pages
  Another-Page.md
  _errors.log          # Error log (created only if generation failures occur)
```

**Source:** [main.go:518-522](). The output directory is created as `wiki-output/{projectName}`, and individual pages are written as `.md` files within this directory.

### File Naming Convention

Page filenames are derived from page titles by converting spaces and special characters to hyphens:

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

**Source:** [main.go:451-458](). Titles like "System Overview" become `System-Overview.md`, and "API Specification" becomes `API-Specification.md`. This convention ensures GitHub Wiki-compatible filenames.

### Home.md and _Sidebar.md

Two special files are automatically generated:

- **Home.md**: Landing page containing the project description and a table of contents with links to all generated pages
- **_Sidebar.md**: Navigation sidebar used by GitHub Wiki for site-wide navigation

```go
func writeHomeAndSidebar(wikiDir, projectName, structureContent string, allPages []WikiPage, repos []string) {
	var home strings.Builder
	home.WriteString(fmt.Sprintf("# %s\n\n", projectName))
	desc := extractTag(structureContent, "description")
	if desc != "" {
		home.WriteString(fmt.Sprintf("%s\n\n", desc))
	}
	if len(repos) > 1 {
		home.WriteString("## Repositories\n\n")
		for _, r := range repos {
			home.WriteString(fmt.Sprintf("- %s\n", r))
		}
		home.WriteString("\n")
	}
	home.WriteString(fmt.Sprintf("Generated: %s\n\n", time.Now().Format("2006-01-02 15:04:05")))
	home.WriteString("## Pages\n\n")
	for _, page := range allPages {
		home.WriteString(fmt.Sprintf("- [%s](%s) — %s\n", page.Title, page.Filename, page.Description))
	}
	os.WriteFile(filepath.Join(wikiDir, "Home.md"), []byte(home.String()), 0644)

	var sidebar strings.Builder
	sidebar.WriteString("**[Home](Home)**\n\n---\n\n")
	for _, page := range allPages {
		sidebar.WriteString(fmt.Sprintf("- [%s](%s)\n", page.Title, page.Filename))
	}
	os.WriteFile(filepath.Join(wikiDir, "_Sidebar.md"), []byte(sidebar.String()), 0644)
}
```

**Source:** [main.go:638-665](). Both files are written after the wiki structure is determined but before individual page generation begins.

### Cross-Page Linking

wikigen uses standard GitHub Wiki markdown link syntax for cross-page navigation:

```markdown
[Page Title](Page-Filename)
```

This format works directly in GitHub Wiki without any configuration or custom syntax.

**Source:** [main.go:282-283]() and [main.go:654-655](). Page links are generated using the title and filename of each page.

### Error Logging

If any page generation fails, a timestamped error log is created at `_errors.log` within the wiki output directory:

```
[15:04:05] Page 5/20: API-Specification — failed after 3 attempts
[15:04:12] Page 12/20: Data-Model — connection timeout
```

**Source:** [main.go:462-470](). The `appendError` function writes timestamped error messages to the error log file.

## Pushing Wiki to GitHub Repositories

### Manual Push Process

To manually push generated wiki to a GitHub repository:

```bash
# Clone the wiki repository
git clone https://github.com/owner/repo.wiki.git wiki-repo

# Copy generated files
cp -r wiki-output/repo/* wiki-repo/

# Commit and push
cd wiki-repo
git config user.name "Documentation Bot"
git config user.email "docs@example.com"
git add -A
git commit -m "Update wiki"
git push
```

### Using GitHub Token for Push

For push operations in CI/CD environments without SSH access, use a GitHub Personal Access Token:

```bash
git clone https://x-access-token:${GITHUB_TOKEN}@github.com/owner/repo.wiki.git wiki-repo
```

**Source:** [.github/workflows/wiki.yml:52]()

The `x-access-token` scheme is GitHub's HTTPS authentication mechanism that accepts PAT tokens as the password field.

### Automated Push with GitHub Actions

GitHub Actions workflows can push to the wiki repository directly using the built-in `GITHUB_TOKEN` secret, which has write access to the repository and its wiki:

```bash
git clone https://x-access-token:${GITHUB_TOKEN}@github.com/owner/repo.wiki.git wiki-repo
cp -r wiki-output/repo/* wiki-repo/
cd wiki-repo
git config user.name "github-actions[bot]"
git config user.email "github-actions[bot]@users.noreply.github.com"
git add -A
git commit -m "Update wiki" && git push
```

**Source:** [.github/workflows/wiki.yml:52-67](). The workflow uses GitHub's HTTPS authentication method with the GITHUB_TOKEN secret for automatic authentication.

## GitHub Actions Workflow Setup

### Prerequisites for Automated Deployment

Before setting up GitHub Actions for automated wiki generation, complete these setup steps:

1. **Enable Wiki in Repository Settings**
   - Go to Settings → Features
   - Enable "Wikis"

2. **Create Initial Wiki Page**
   - Navigate to the Wiki tab
   - Create one initial page (this initializes the `.wiki.git` repository)
   - Without this step, the `.wiki.git` repository will not exist

3. **Generate OAuth Token**
   ```bash
   claude setup-token
   ```
   This creates a Claude Code OAuth token for authentication with Claude API.

4. **Add Token to Repository Secrets**
   - Go to Settings → Secrets and variables → Actions
   - Create new repository secret: `CLAUDE_CODE_OAUTH_TOKEN`
   - Paste the token from `claude setup-token`

### Workflow Triggers

The workflow can be triggered in two ways:

| Trigger | Behavior |
|---------|----------|
| **Manual dispatch** | Run from Actions tab → Workflows → Generate Wiki → Run workflow |
| **Push to main** | Automatically runs when code matching specified paths is pushed to main branch |

**Source:** [.github/workflows/wiki.yml:3-10](). Workflows are triggered on `workflow_dispatch` (manual) and push to `main` when files matching the `paths` filter are changed.

### Workflow Architecture Diagram

```mermaid
graph TD
    A["Code Push or<br/>Manual Trigger"] --> B["Checkout Repository"]
    B --> C["Setup Go 1.22"]
    C --> D["Build wikigen Binary"]
    D --> E["Setup Node.js"]
    E --> F["Install Claude CLI"]
    F --> G["Generate Wiki"]
    G -->|CLAUDE_CODE_OAUTH_TOKEN| H["Claude Code<br/>Analyzes Repository"]
    H --> I["Retry Failed Pages"]
    I -->|if failures| J["Re-generate Failed"]
    J --> K["Clone wiki Repository"]
    K --> L["Push to GitHub Wiki"]
    L --> M["Wiki Updated"]
```

### Complete Workflow YAML Examples

#### Basic Workflow

This workflow generates a wiki on every push to main that changes Go source files:

```yaml
name: Generate Wiki

on:
  workflow_dispatch:
  push:
    branches: [main]
    paths:
      - '*.go'
      - 'go.mod'
      - 'go.sum'

permissions:
  contents: write

jobs:
  wiki:
    runs-on: ubuntu-latest
    timeout-minutes: 60
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-go@v5
        with:
          go-version: '1.22'

      - name: Build wikigen
        run: go build -o wikigen .

      - uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Install Claude CLI
        run: npm install -g @anthropic-ai/claude-code

      - name: Generate wiki
        env:
          CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
        run: ./wikigen -lang en -pp 3 -model haiku -token "${{ secrets.GITHUB_TOKEN }}" owner/repo

      - name: Retry failed pages
        if: always()
        env:
          CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
        run: ./wikigen -retry

      - name: Push to wiki
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          git clone https://x-access-token:${GITHUB_TOKEN}@github.com/owner/repo.wiki.git wiki-repo 2>/dev/null || {
            echo "::warning::Wiki not initialized. Enable Wiki in repo settings and create an initial page."
            exit 0
          }
          cp -r wiki-output/repo/* wiki-repo/
          cd wiki-repo
          git config user.name "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"
          git add -A
          if git diff --staged --quiet; then
            echo "No wiki changes"
          else
            git commit -m "Update wiki ($(date -u +%Y-%m-%d))"
            git push
            echo "Wiki updated successfully"
          fi
```

**Source:** [.github/workflows/wiki.yml]()

#### Multi-Language Workflow

Generate wikis in multiple languages by running multiple wikigen commands:

```yaml
name: Generate Wiki (Multi-Language)

on:
  workflow_dispatch:
  push:
    branches: [main]
    paths:
      - '*.go'
      - 'go.mod'

permissions:
  contents: write

jobs:
  wiki:
    runs-on: ubuntu-latest
    timeout-minutes: 120
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-go@v5
        with:
          go-version: '1.22'

      - name: Build wikigen
        run: go build -o wikigen .

      - uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Install Claude CLI
        run: npm install -g @anthropic-ai/claude-code

      - name: Generate wiki (English)
        env:
          CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
        run: ./wikigen -lang en -pp 3 -model haiku -token "${{ secrets.GITHUB_TOKEN }}" owner/repo

      - name: Generate wiki (Japanese)
        env:
          CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
        run: ./wikigen -lang ja -pp 3 -model haiku -token "${{ secrets.GITHUB_TOKEN }}" owner/repo

      - name: Retry failed pages
        if: always()
        env:
          CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
        run: ./wikigen -retry

      - name: Push to wiki
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          git clone https://x-access-token:${GITHUB_TOKEN}@github.com/owner/repo.wiki.git wiki-repo 2>/dev/null || {
            echo "::warning::Wiki not initialized. Enable Wiki in repo settings and create an initial page."
            exit 0
          }
          cp -r wiki-output/repo/* wiki-repo/
          cd wiki-repo
          git config user.name "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"
          git add -A
          if git diff --staged --quiet; then
            echo "No wiki changes"
          else
            git commit -m "Update wiki ($(date -u +%Y-%m-%d))"
            git push
            echo "Wiki updated successfully"
          fi
```

#### Multi-Repository Workflow

Generate a unified wiki across multiple repositories using the grouped repos format:

```yaml
name: Generate Multi-Repo Wiki

on:
  workflow_dispatch:
  push:
    branches: [main]
    paths:
      - '*.go'
      - 'go.mod'

permissions:
  contents: write

jobs:
  wiki:
    runs-on: ubuntu-latest
    timeout-minutes: 90
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-go@v5
        with:
          go-version: '1.22'

      - name: Build wikigen
        run: go build -o wikigen .

      - uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Install Claude CLI
        run: npm install -g @anthropic-ai/claude-code

      - name: Generate wiki
        env:
          CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
        run: |
          ./wikigen -lang en -pp 3 -model haiku \
            -token "${{ secrets.GITHUB_TOKEN }}" \
            myproject:owner/frontend \
            myproject:owner/backend \
            myproject:owner/shared

      - name: Retry failed pages
        if: always()
        env:
          CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
        run: ./wikigen -retry

      - name: Push to wiki
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          git clone https://x-access-token:${GITHUB_TOKEN}@github.com/owner/repo.wiki.git wiki-repo 2>/dev/null || {
            echo "::warning::Wiki not initialized. Enable Wiki in repo settings and create an initial page."
            exit 0
          }
          cp -r wiki-output/myproject/* wiki-repo/
          cd wiki-repo
          git config user.name "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"
          git add -A
          if git diff --staged --quiet; then
            echo "No wiki changes"
          else
            git commit -m "Update wiki ($(date -u +%Y-%m-%d))"
            git push
            echo "Wiki updated successfully"
          fi
```

### Workflow Configuration Options

Key parameters for the wiki generation step in GitHub Actions:

| Parameter | Description | Example |
|-----------|-------------|---------|
| `-lang` | Output language | `en`, `ja`, `es`, `fr` |
| `-pp` | Parallel pages per repo | `3` to `5` (higher = more parallel) |
| `-model` | Claude model to use | `haiku`, `sonnet`, `opus` |
| `-token` | GitHub PAT for private repos | `${{ secrets.GITHUB_TOKEN }}` |
| `-p` | Parallel repos (for multi-repo) | `1` to `4` |
| `-retry` | Retry failed pages | (flag only, no value) |

**Source:** [main.go:900-915](). Command-line flags and their environment variable equivalents.

## Authentication and Token Setup

### OAuth Token Setup

The Claude Code OAuth token is required for GitHub Actions to authenticate with the Claude API:

#### Generate Token

```bash
claude setup-token
```

This command launches an authentication flow in your browser and generates a token that is stored locally.

#### Add to Repository Secrets

1. Go to your repository on GitHub
2. Settings → Secrets and variables → Actions
3. Click "New repository secret"
4. Name: `CLAUDE_CODE_OAUTH_TOKEN`
5. Value: Paste the token generated by `claude setup-token`

**Source:** [README.md:216-220](). The OAuth token setup process is documented in the README.

### GitHub Personal Access Token (PAT)

The GitHub PAT (`GITHUB_TOKEN`) is used for two purposes:

1. **Repository Cloning**: If accessing private repositories during wiki generation
2. **Wiki Push**: Writing generated files to the `.wiki.git` repository

#### Built-in Token

GitHub Actions provides an automatic `GITHUB_TOKEN` secret that has write access to the repository and its wiki. In most cases, you can use this built-in token:

```yaml
run: ./wikigen -token "${{ secrets.GITHUB_TOKEN }}" owner/repo
```

#### Custom PAT (if needed)

For additional scope or granular permissions:

1. Go to GitHub Settings → Developer settings → Personal access tokens → Tokens (classic)
2. Generate new token with scopes:
   - `repo` (full control of repositories)
   - `gist` (optional, for gist access)
3. Add as repository secret `GITHUB_PAT`
4. Use in workflow: `-token "${{ secrets.GITHUB_PAT }}"`

### Authentication Methods in wikigen

wikigen supports two authentication methods for repository cloning:

#### SSH Authentication

Used by default when no PAT is provided. Requires SSH key configured with GitHub:

```go
cloneURL = strings.Replace(repoURL, "https://github.com/", "git@github.com:", 1)
if !strings.HasSuffix(cloneURL, ".git") {
	cloneURL += ".git"
}
```

**Source:** [main.go:160-164](). If no token is provided, wikigen converts HTTPS URLs to SSH format.

#### HTTPS with PAT

Used when `GITHUB_TOKEN` environment variable is set:

```go
if token != "" {
	// PAT specified — use HTTPS with token
	cloneURL = strings.Replace(repoURL, "https://", fmt.Sprintf("https://%s@", token), 1)
}
```

**Source:** [main.go:156-158](). The token is embedded in the HTTPS URL for authentication.

## Workflow Monitoring and Troubleshooting

### Checking Workflow Status

Monitor workflow execution in the GitHub Actions tab:

1. Go to your repository
2. Click "Actions" tab
3. Click the "Generate Wiki" workflow
4. View real-time status and logs

### Common Issues and Solutions

#### Wiki Not Initialized

**Problem**: Error message "Wiki not initialized"

**Solution**: The `.wiki.git` repository must be initialized before the workflow can push to it.

1. Go to your repository
2. Click "Wiki" tab
3. Create one initial page (any content)
4. Re-run the workflow

**Source:** [.github/workflows/wiki.yml:53-54](). The workflow checks for this and provides a warning message.

#### OAuth Token Expired

**Problem**: Authentication failures after ~1 year

**Solution**: Regenerate the token using `claude setup-token` and update the repository secret.

```bash
claude setup-token
# Update CLAUDE_CODE_OAUTH_TOKEN secret with new token
```

**Source:** [README.md:278](). OAuth tokens expire after approximately one year.

#### Generation Timeout

**Problem**: Workflow times out during wiki generation

**Solution**: Increase the workflow timeout-minutes or reduce page parallelism:

```yaml
timeout-minutes: 120  # Increase from 60
run: ./wikigen -pp 2  # Reduce from 3
```

#### Failed Pages

**Problem**: Some pages fail to generate

**Solution**: The workflow includes an automatic retry step. Check the error log:

```bash
# After workflow completes, check wiki-output/project/_errors.log
cat wiki-output/project/_errors.log
```

**Source:** [main.go:607-609](). Failed pages are logged with timestamps and retry counts.

### Workflow Logs

Access detailed workflow logs for debugging:

1. In the Actions tab, click the failed workflow run
2. Click the "wiki" job
3. Expand each step to see detailed output
4. Check "Generate wiki" and "Push to wiki" steps for errors

## Workflow Optimization

### Performance Tuning

#### Parallel Page Generation

Increase `-pp` (page parallelism) for faster generation on multi-core runners:

```yaml
run: ./wikigen -lang en -pp 5 -model haiku owner/repo
```

**Source:** [main.go:565-573](). Pages are generated in parallel using a semaphore with configurable concurrency.

- `pp 1`: Sequential generation (slowest, minimal resource use)
- `pp 3`: Good balance (default)
- `pp 5`: Fast generation (higher CPU/memory use)

#### Model Selection

Different Claude models have different trade-offs:

| Model | Speed | Cost | Quality | Use Case |
|-------|-------|------|---------|----------|
| `haiku` | Fast | Low | Good | Quick iterations, CI/CD |
| `sonnet` | Medium | Medium | Very good | Balanced production use |
| `opus` | Slow | High | Excellent | Complex codebases |

**Source:** [main.go:999-1002](). The model is selectable via the `-model` flag or `CLAUDE_MODEL` environment variable.

### Minimizing Wiki Push Time

Only commit changes if the wiki content actually changed:

```yaml
- name: Push to wiki
  run: |
    git add -A
    if git diff --staged --quiet; then
      echo "No changes"
    else
      git commit -m "Update wiki"
      git push
    fi
```

**Source:** [.github/workflows/wiki.yml:61-62](). The workflow checks for staged changes before committing.

## Integration with CI/CD Pipeline

### Coordinating with Other Workflows

Run wiki generation after code validation or testing:

```yaml
name: Complete CI/CD

on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: go test ./...
      - run: go build .

  wiki:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      # ... wiki generation steps
```

The `needs: test` ensures the wiki workflow runs only after tests pass.

### Collecting Generation Metrics

Use JSON output to collect and log metrics:

```yaml
- name: Generate wiki and collect metrics
  env:
    CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
  run: |
    ./wikigen -json owner/repo 2>/dev/null | \
    jq '.[] | {project: .project, pages: .total_pages, failed: .failed, status: .status, duration: .duration}' | tee wiki-metrics.json
```

**Source:** [main.go:96-112](). JSON output includes structured metrics about generation success and page counts.

## File Output Structure in GitHub Wiki

Once pushed to GitHub Wiki, the generated files appear as follows:

### URL Structure

GitHub Wiki URLs follow this pattern:

```
https://github.com/owner/repo/wiki/Page-Filename
```

For example:
- `https://github.com/owner/repo/wiki/Home` (Home.md)
- `https://github.com/owner/repo/wiki/System-Overview` (System-Overview.md)
- `https://github.com/owner/repo/wiki/API-Specification` (API-Specification.md)

### Sidebar Navigation

The `_Sidebar.md` file appears as a persistent sidebar on every wiki page, providing site-wide navigation.

### Cross-Repository References

For multi-repository wikis, pages reference multiple repositories in a unified namespace:

```markdown
## Implementation Details

This system spans multiple repositories:

- **Frontend**: [Repository](https://github.com/owner/frontend)
- **Backend**: [Repository](https://github.com/owner/backend)
- **Shared**: [Repository](https://github.com/owner/shared)
```

**Source:** [main.go:645-650](). Multi-repository information is included in Home.md for context.

## Related Pages

- [System Overview](System-Overview) — High-level introduction to wikigen: project purpose, core functionality, tech stack, directory structure
- [Installation and Setup](Installation-and-Setup) — Complete guide to installing and configuring wikigen: prerequisites, build instructions, environment setup
- [CLI Reference and Usage](CLI-Reference-and-Usage) — Complete reference for all command-line flags, options, and usage patterns
- [Output Format and File Structure](Output-Format-and-Structure) — Reference for wikigen's output format: file structure, naming conventions, cross-page linking
- [Configuration and Environment Variables](Configuration-Guide) — Complete reference for all configuration options and environment variables
- [Architecture and Design](Architecture-and-Design) — Detailed explanation of wikigen's system architecture and design patterns
- [Error Handling and Recovery](Error-Handling-and-Recovery) — Detailed explanation of wikigen's error handling strategy and retry mechanism
