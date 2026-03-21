# Build & Deployment

This page covers building wikigen from source code, cross-platform compilation, continuous integration and deployment via GitHub Actions, automatic wiki generation workflows, and release automation with binary distribution.

## Building from Source

### Prerequisites

Building wikigen requires the following:

- **Go 1.25.7 or later** — The project is written in Go. The minimum version is defined in `go.mod`. Sources: [github.com/tomohiro-owada/wikigen/go.mod:3]()
- **git** — Required for cloning repositories. SSH key configuration is recommended, or a GitHub Personal Access Token (PAT) for HTTPS authentication. Sources: [README.md:34-35]()
- **claude CLI** — The wikigen tool invokes the Claude Code CLI (`claude -p`) to generate wiki content. Ensure it is installed and authenticated. Sources: [README.md:35](), [main.go:137-164]()

### Build Steps

Clone the repository and build the binary:

```bash
git clone https://github.com/tomohiro-owada/wikigen.git
cd wikigen
go build -o wikigen .
```

This produces a single executable binary `wikigen` in the current directory. No additional dependencies, Docker, or external infrastructure is required. Sources: [README.md:40-44]()

### Build Output

The `go build` command produces a platform-specific binary:
- Linux: `wikigen`
- macOS: `wikigen`
- Windows: `wikigen.exe`

## Cross-Platform Builds

wikigen supports cross-platform compilation to Linux, macOS, and Windows architectures.

### Supported Platforms

The project builds for the following platform-architecture combinations:

| Platform | Architecture | Binary Suffix | Notes |
|----------|--------------|---------------|-------|
| Linux | amd64 | linux-amd64 | x86-64 architecture |
| Linux | arm64 | linux-arm64 | ARM 64-bit (e.g., Graviton, Raspberry Pi 4+) |
| macOS | amd64 | darwin-amd64 | Intel-based Macs |
| macOS | arm64 | darwin-arm64 | Apple Silicon (M1, M2, M3) |
| Windows | amd64 | windows-amd64.exe | x86-64 architecture |

Sources: [.github/workflows/release.yml:16-31]()

### Cross-Compilation via go build

Go's cross-compilation is enabled by setting `GOOS` and `GOARCH` environment variables:

```bash
# Build for Linux arm64
GOOS=linux GOARCH=arm64 go build -o wikigen-linux-arm64 .

# Build for macOS (Apple Silicon)
GOOS=darwin GOARCH=arm64 go build -o wikigen-darwin-arm64 .

# Build for Windows
GOOS=windows GOARCH=amd64 go build -o wikigen-windows-amd64.exe .
```

The release workflow uses this technique to build binaries for all supported platforms. Sources: [.github/workflows/release.yml:40-45]()

### Binary Size Optimization

Release binaries are stripped and optimized using Go's `-ldflags` option:

```bash
go build -ldflags="-s -w" -o wikigen .
```

The flags `-s` and `-w` strip symbol tables and debug information, reducing binary size. Sources: [.github/workflows/release.yml:45]()

## GitHub Actions — CI/CD Workflows

wikigen uses three GitHub Actions workflows to automate building, testing, wiki generation, and releases.

### Workflow Architecture

```mermaid
flowchart TD
    A[Push to Repository] --> B{Event Type}
    B -->|Tag Push v*| C[Release Workflow]
    B -->|Push to main with code changes| D[Wiki Generation Workflow]
    B -->|PR Opened/Updated| E[Code Review Workflow]

    C --> C1[Build Matrix]
    C1 --> C2[Compile for 5 Platforms]
    C2 --> C3[Upload Artifacts]
    C3 --> C4[Create GitHub Release]
    C4 --> C5[Attach Binaries to Release]

    D --> D1[Build wikigen]
    D1 --> D2[Install Claude CLI]
    D2 --> D3[Generate Wiki]
    D3 --> D4[Retry Failed Pages]
    D4 --> D5[Push to Wiki Repository]

    E --> E1[Run Claude Code Review]
    E1 --> E2[Post Review Comment]
```

### Release Workflow

**Trigger**: When a version tag (e.g., `v1.0.0`) is pushed to the repository. Sources: [.github/workflows/release.yml:4-6]()

**Jobs**:

1. **Build Job** — Compiles wikigen for all five platform-architecture combinations:
   - Creates a build matrix iterating over `goos`, `goarch`, and `suffix` combinations
   - Sets `GOOS` and `GOARCH` environment variables for cross-compilation
   - Runs `go build` with symbol stripping (`-ldflags="-s -w"`)
   - Uploads each compiled binary as a GitHub Actions artifact

2. **Release Job** — Creates a GitHub release and attaches binaries:
   - Downloads all artifacts from the build job
   - Uses `softprops/action-gh-release` to create a GitHub Release
   - Automatically generates release notes from commits
   - Attaches all compiled binaries to the release for distribution

Sources: [.github/workflows/release.yml:12-65]()

### Wiki Generation Workflow

**Trigger**: Manual trigger via `workflow_dispatch`, or automatically when commits are pushed to the `main` branch and modify Go source files or dependency files. Sources: [.github/workflows/wiki.yml:4-10]()

**Job Steps**:

1. Checks out the repository
2. Sets up Go 1.22 environment
3. Builds the wikigen binary: `go build -o wikigen .`
4. Sets up Node.js 20
5. Installs Claude CLI globally: `npm install -g @anthropic-ai/claude-code`
6. Runs wiki generation with parallelism:
   ```bash
   ./wikigen -lang en -pp 3 -model haiku -token "${{ secrets.GITHUB_TOKEN }}" tomohiro-owada/wikigen
   ```
   - `-lang en` — Generates wiki in English
   - `-pp 3` — Uses 3 page-level parallel workers
   - `-model haiku` — Uses Haiku model for cost efficiency
   - `-token` — Provides GitHub token for repository cloning
7. Retries failed pages: `./wikigen -retry`
8. Pushes generated wiki to the `.wiki.git` repository using git credentials

Sources: [.github/workflows/wiki.yml:19-67]()

### Code Review Workflow

**Trigger**: On pull request events (opened, synchronize, ready_for_review, reopened). Sources: [.github/workflows/claude-code-review.yml:4-5]()

**Purpose**: Uses Claude Code to automatically review pull request code changes via the official `anthropics/claude-code-action`.

Sources: [.github/workflows/claude-code-review.yml:34-40]()

## Automatic Wiki Generation on Push

The wiki generation workflow enables automatic documentation updates whenever source code changes.

### Workflow Trigger

The workflow runs automatically when:
- Commits are pushed to the `main` branch **AND**
- The commit modifies source files matching the `paths` patterns

```yaml
push:
  branches: [main]
  paths:
    - '*.go'
    - 'go.mod'
    - 'go.sum'
```

Changes to other files (documentation, comments in non-source files, etc.) do not trigger the workflow. Sources: [.github/workflows/wiki.yml:5-10]()

### Process Flow

```mermaid
sequenceDiagram
    actor Dev as Developer
    participant Repo as GitHub Repository
    participant Actions as GitHub Actions
    participant Claude as Claude Code
    participant WikiRepo as Wiki Repository

    Dev->>Repo: Push commits to main
    Repo->>Actions: Trigger wiki.yml workflow
    Actions->>Actions: Build wikigen binary
    Actions->>Actions: Install Claude CLI
    Actions->>Claude: Run: ./wikigen <repo>
    Claude->>Repo: Read source files
    Claude->>Claude: Generate wiki pages
    Actions->>WikiRepo: Clone .wiki.git
    Actions->>WikiRepo: Copy generated pages
    Actions->>WikiRepo: Commit and push
    WikiRepo-->>Dev: Wiki updated
```

### Configuration Setup

To enable automatic wiki generation:

1. **Enable Wiki in Repository Settings**
   - Navigate to Settings → Features → Wiki
   - Check "Wikis" to enable

2. **Create Initial Wiki Page**
   - Visit the Wiki tab and create an initial page
   - This initializes the `.wiki.git` repository

3. **Generate Claude Code OAuth Token**
   - Run `claude setup-token` locally
   - This generates an OAuth token for Claude Code

4. **Add Token to Secrets**
   - Go to Settings → Secrets and variables → Actions
   - Create a new secret `CLAUDE_CODE_OAUTH_TOKEN`
   - Paste the token generated in step 3

5. **Add the Workflow File**
   - Create `.github/workflows/wiki.yml` in the repository
   - Use the workflow configuration from the README or project template

Sources: [README.md:214-277]()

### Token Expiration and Renewal

The OAuth token expires after approximately one year. When the workflow fails due to token expiration:

```bash
# Regenerate the token
claude setup-token

# Update the secret in GitHub Settings
```

Alternatively, use `ANTHROPIC_API_KEY` for long-term stable operation (API billing applies). Sources: [README.md:280-281]()

## Release Automation

The release workflow automates building binaries for all supported platforms and publishing them to GitHub Releases.

### Release Trigger

Releases are created by pushing a version tag:

```bash
git tag v1.0.0
git push origin v1.0.0
```

Any tag matching the pattern `v*` (e.g., `v0.1.0`, `v1.2.3`) triggers the release workflow. Sources: [.github/workflows/release.yml:4-6]()

### Build Strategy Matrix

The release workflow uses GitHub Actions' build matrix to compile for multiple platforms in parallel:

```yaml
strategy:
  matrix:
    include:
      - goos: linux
        goarch: amd64
        suffix: linux-amd64
      - goos: linux
        goarch: arm64
        suffix: linux-arm64
      - goos: darwin
        goarch: amd64
        suffix: darwin-amd64
      - goos: darwin
        goarch: arm64
        suffix: darwin-arm64
      - goos: windows
        goarch: amd64
        suffix: windows-amd64.exe
```

Each matrix entry produces a separate build job, allowing all platform builds to run in parallel. Sources: [.github/workflows/release.yml:14-31]()

### Release Creation Steps

1. **Artifact Download** — Download all compiled binaries from the build job artifacts
2. **Release Creation** — Create a GitHub Release with:
   - Automatic release notes generated from commits
   - All compiled binaries attached as release assets
3. **Distribution** — Users can download binaries directly from the GitHub Releases page

Sources: [.github/workflows/release.yml:52-65]()

## Binary Distribution

Compiled binaries are distributed through GitHub Releases, making wikigen easily installable without requiring a Go development environment.

### Release Assets

Each release includes five binary files:
- `wikigen-linux-amd64` — Linux x86-64
- `wikigen-linux-arm64` — Linux ARM 64-bit
- `wikigen-darwin-amd64` — macOS Intel
- `wikigen-darwin-arm64` — macOS Apple Silicon
- `wikigen-windows-amd64.exe` — Windows x86-64

### Installation from Release

Users can download and install wikigen from the latest release:

```bash
# Download the binary for your platform (example: Linux amd64)
wget https://github.com/tomohiro-owada/wikigen/releases/download/v1.0.0/wikigen-linux-amd64

# Make it executable
chmod +x wikigen-linux-amd64

# Optional: Add to PATH
sudo mv wikigen-linux-amd64 /usr/local/bin/wikigen

# Verify installation
./wikigen --version  # or wikigen --version if added to PATH
```

### Alternative: Build from Source

Users without a pre-compiled binary can build from source:

```bash
git clone https://github.com/tomohiro-owada/wikigen.git
cd wikigen
go build -o wikigen .
```

Sources: [README.md:40-44]()

## Development Build Configuration

The project includes configuration files to support local development and testing.

### Environment Variables

Development builds can be configured via the `.env` file (example provided in `.env.example`):

```bash
# GitHub Personal Access Token (optional — if empty, SSH is used)
# GITHUB_TOKEN=ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

# Claude model (optional: haiku, sonnet, opus)
# CLAUDE_MODEL=haiku

# Output language (default: ja)
# WIKI_LANGUAGE=ja

# Parallel repos (default: 1)
# WIKI_PARALLEL=2

# Parallel pages per repo (default: 3)
# WIKI_PAGE_PARALLEL=3

# Output directory (default: ./wiki-output)
# WIKI_OUTPUT_DIR=./wiki-output

# Clone directory (default: ./.repos)
# WIKI_CLONE_DIR=./.repos
```

Sources: [.env.example:1-20]()

All environment variables can also be overridden via CLI flags, which take precedence. Sources: [README.md:137-138]()

## Deployment Best Practices

### Local Testing Before Release

Before creating a release tag:

1. **Build and test locally**:
   ```bash
   go build -o wikigen .
   ./wikigen -dry-run owner/repo
   ./wikigen owner/repo
   ```

2. **Verify generated output** in `wiki-output/` directory

3. **Test cross-platform compilation**:
   ```bash
   GOOS=linux GOARCH=amd64 go build -o test-linux .
   GOOS=darwin GOARCH=arm64 go build -o test-darwin .
   ```

### Release Naming Convention

Use semantic versioning for release tags:
- `v1.0.0` — Major release
- `v1.2.3` — Minor and patch releases
- Do not include `v` prefix in release notes; the GitHub Release title is generated from commit messages

### Monitoring Wiki Generation

Monitor the wiki generation workflow from the Actions tab:
- Check logs for errors or Claude API timeouts
- Review the `_errors.log` in `wiki-output/` for page-level failures
- Use the `-retry` flag to regenerate failed pages

Sources: [README.md:170-176]()

## Related Pages

- [System Overview](System-Overview) — Project purpose, architecture, and core concepts
- [Architecture & Design](Architecture-Design) — System design and processing pipeline
- [CLI Usage & Commands](CLI-Usage-Commands) — Command-line interface reference
- [Configuration & Environment](Configuration-Environment) — Configuration options and defaults
- [Claude Code Integration](Claude-Code-Integration) — How wikigen invokes Claude Code
- [Wiki Generation Processing Flow](Wiki-Generation-Processing-Flow) — Phase 1 and Phase 2 generation process
