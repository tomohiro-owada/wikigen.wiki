# Build & Deployment

This page documents the complete build system and release process for wikigen, covering Go module configuration, single-binary compilation, multi-platform release workflows, and GitHub Actions automation for both binary releases and wiki generation.

## Go Module Setup

wikigen is configured as a standalone Go module with a minimum version requirement of Go 1.22. The module is defined in `go.mod` with module name `wikigen` and specifies Go version compatibility.

```
module wikigen

go 1.25.7
```

The module has no external dependencies—all functionality is implemented using only Go's standard library. This zero-dependency approach means wikigen can be built and deployed without managing third-party package versions.

### Version Requirements

- **Minimum Go version**: 1.22+
- **Recommended Go version**: 1.22 (used in CI/CD workflows)
- **Compatibility**: Any Go version 1.22 or higher will successfully compile wikigen

Sources: [go.mod:1-3](https://github.com/tomohiro-owada/wikigen/blob/main/go.mod)

## Local Build Process

### Development Build

The simplest build process for local development produces an unoptimized, debuggable binary:

```bash
go build -o wikigen .
```

This command compiles all Go source files in the current directory into an executable named `wikigen`. The resulting binary includes debug symbols and is suitable for development and testing.

### Release Build

Release binaries are built with optimizations to minimize binary size and remove debugging information:

```bash
go build -ldflags="-s -w" -o wikigen-<suffix> .
```

The `-ldflags` flag passes linker options:
- `-s`: Strip all symbol table and debugging information
- `-w`: Omit DWARF debugging information

These optimizations reduce binary size without affecting runtime functionality, making releases more suitable for distribution.

Sources: [.github/workflows/release.yml:45](https://github.com/tomohiro-owada/wikigen/blob/main/.github/workflows/release.yml)

## Multi-Platform Release Strategy

wikigen is distributed as separate single-binary executables for each supported platform. The release workflow uses Go's cross-compilation capability via environment variables to build for multiple platforms in parallel.

### Supported Platforms

| Platform | GOOS | GOARCH | Binary Name | Use Case |
|----------|------|--------|-------------|----------|
| Linux x86-64 | linux | amd64 | wikigen-linux-amd64 | Standard Linux servers, CI/CD |
| Linux ARM64 | linux | arm64 | wikigen-linux-arm64 | ARM servers, Raspberry Pi |
| macOS Intel | darwin | amd64 | wikigen-darwin-amd64 | Intel Mac machines |
| macOS Apple Silicon | darwin | arm64 | wikigen-darwin-arm64 | M1/M2/M3 Mac machines |
| Windows x86-64 | windows | amd64 | wikigen-windows-amd64.exe | Windows systems |

Sources: [.github/workflows/release.yml:14-31](https://github.com/tomohiro-owada/wikigen/blob/main/.github/workflows/release.yml)

### Build Matrix Strategy

The release workflow uses GitHub Actions' matrix strategy to build all platform variants in parallel:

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
      # ... (darwin and windows variants)

steps:
  - name: Build
    env:
      GOOS: ${{ matrix.goos }}
      GOARCH: ${{ matrix.goarch }}
    run: go build -ldflags="-s -w" -o wikigen-${{ matrix.suffix }} .
```

Each matrix job checks out code, sets up Go 1.22, and compiles a single platform variant. The environment variables `GOOS` and `GOARCH` override the default build target, enabling cross-compilation from a single Linux runner.

Sources: [.github/workflows/release.yml:14-45](https://github.com/tomohiro-owada/wikigen/blob/main/.github/workflows/release.yml)

## GitHub Actions Release Workflow

wikigen releases are fully automated via the Release GitHub Actions workflow, which is triggered whenever a new version tag is pushed.

```mermaid
flowchart TD
    A["Push tag: v1.2.3"] -->|Triggers| B["Release Workflow"]
    B --> C["Build Job"]
    C --> D["Matrix: 5 platforms"]
    D --> E["linux-amd64"]
    D --> F["linux-arm64"]
    D --> G["darwin-amd64"]
    D --> H["darwin-arm64"]
    D --> I["windows-amd64"]
    E --> J["Upload Artifact"]
    F --> J
    G --> J
    H --> J
    I --> J
    J --> K["Release Job"]
    K --> L["Download Artifacts"]
    L --> M["Create GitHub Release"]
    M --> N["Auto-generated Release Notes"]
    N --> O["Binaries Attached"]
```

### Release Trigger

The workflow is configured to activate on version tags:

```yaml
on:
  push:
    tags:
      - 'v*'
```

Any tag matching the pattern `v*` (e.g., `v1.0.0`, `v0.1.2`) triggers the release process automatically.

### Build Job

The `build` job matrix creates 5 parallel jobs—one for each supported platform. Each job:

1. Checks out the repository at the tag
2. Sets up Go 1.22
3. Compiles with platform-specific `GOOS` and `GOARCH` values
4. Uploads the compiled binary as a workflow artifact

Sources: [.github/workflows/release.yml:1-50](https://github.com/tomohiro-owada/wikigen/blob/main/.github/workflows/release.yml)

### Release Job

The `release` job depends on the `build` job completing successfully:

1. **Download Artifacts**: Retrieves all compiled binaries from the build job
2. **Create Release**: Uses `softprops/action-gh-release@v2` action to create a GitHub Release
3. **Attach Binaries**: All 5 platform-specific binaries are attached as release assets
4. **Generate Notes**: Automatically generates release notes from commit history and pull requests

The release creation enables automated downloads and references in distribution channels.

Sources: [.github/workflows/release.yml:52-66](https://github.com/tomohiro-owada/wikigen/blob/main/.github/workflows/release.yml)

## GitHub Actions Wiki Generation Workflow

wikigen wikis are automatically generated and deployed on every source code change via the Generate Wiki workflow. This workflow demonstrates wikigen's complete deployment process in production.

### Workflow Trigger

The wiki generation workflow is triggered on:

1. **Scheduled triggers**: Manual dispatch via workflow_dispatch for on-demand regeneration
2. **Push triggers**: Pushes to the main branch affecting Go source files or dependency files

```yaml
on:
  workflow_dispatch:
  push:
    branches: [main]
    paths:
      - '*.go'
      - 'go.mod'
      - 'go.sum'
```

This ensures the wiki stays synchronized with code changes while avoiding unnecessary regenerations for non-code changes.

Sources: [.github/workflows/wiki.yml:3-10](https://github.com/tomohiro-owada/wikigen/blob/main/.github/workflows/wiki.yml)

### Wiki Generation Pipeline

```mermaid
sequenceDiagram
    actor Dev as Developer
    participant Git as GitHub
    participant Actions as GitHub Actions
    participant Build as Build Step
    participant Claude as Claude CLI
    participant Wiki as Wiki Repo

    Dev->>Git: Push to main
    Git->>Actions: Trigger workflow
    Actions->>Build: Checkout code
    Build->>Build: Setup Go 1.22
    Build->>Build: go build -o wikigen
    Build->>Claude: npm install -g @anthropic-ai/claude-code
    Build->>Build: Execute wikigen binary
    Build->>Claude: Run structure analysis
    Build->>Claude: Generate wiki pages
    Build->>Build: Retry failed pages
    Build->>Wiki: Clone wiki repository
    Build->>Wiki: Copy generated files
    Build->>Git: Push to wiki repo
    Git-->>Dev: Wiki updated
```

### Step-by-Step Process

**Step 1: Setup Environment**

```yaml
- uses: actions/checkout@v4
- uses: actions/setup-go@v5
  with:
    go-version: '1.22'
- uses: actions/setup-node@v4
  with:
    node-version: '20'
```

The workflow sets up Go 1.22 and Node.js 20 (required for Claude CLI installation).

**Step 2: Build wikigen Binary**

```yaml
- name: Build wikigen
  run: go build -o wikigen .
```

The development build creates the `wikigen` executable for immediate use without size optimization.

**Step 3: Install Claude CLI**

```yaml
- name: Install Claude CLI
  run: npm install -g @anthropic-ai/claude-code
```

The Claude CLI is installed globally via npm. This tool provides the `claude` command that wikigen invokes for code analysis and wiki generation.

**Step 4: Generate Wiki**

```yaml
- name: Generate wiki
  env:
    CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
  run: ./wikigen -lang en -pp 3 -model haiku -token "${{ secrets.GITHUB_TOKEN }}" tomohiro-owada/wikigen
```

wikigen is executed with production parameters:
- `-lang en`: Generate documentation in English
- `-pp 3`: Use 3 parallel page generation processes
- `-model haiku`: Use Claude Haiku for cost-efficient generation
- `-token`: GitHub token for API access and repository cloning
- `tomohiro-owada/wikigen`: Target repository

Sources: [.github/workflows/wiki.yml:25-40](https://github.com/tomohiro-owada/wikigen/blob/main/.github/workflows/wiki.yml)

**Step 5: Retry Failed Pages**

```yaml
- name: Retry failed pages
  if: always()
  env:
    CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
  run: ./wikigen -retry
```

If any pages failed during generation, the `-retry` flag regenerates only those pages. The `if: always()` condition ensures this step runs even if wiki generation had errors.

**Step 6: Push to Wiki Repository**

```yaml
- name: Push to wiki
  env:
    GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
  run: |
    git clone https://x-access-token:${GITHUB_TOKEN}@github.com/tomohiro-owada/wikigen.wiki.git wiki-repo
    cp -r wiki-output/wikigen/* wiki-repo/
    cd wiki-repo
    git config user.name "github-actions[bot]"
    git config user.email "github-actions[bot]@users.noreply.github.com"
    git add -A
    if git diff --staged --quiet; then
      echo "No wiki changes"
    else
      git commit -m "Update wiki ($(date -u +%Y-%m-%d))"
      git push
    fi
```

The generated wiki files are pushed to the GitHub Wiki repository with the following process:

1. Clone the wiki repository using the GitHub token for authentication
2. Copy generated markdown files from `wiki-output/wikigen/` to the cloned wiki
3. Configure git author as `github-actions[bot]` to indicate automated commit
4. Stage all changes with `git add -A`
5. Only commit and push if there are actual changes (checked via `git diff --staged --quiet`)
6. Commit message includes the date for tracking when the wiki was last updated

This approach ensures the wiki is automatically kept in sync with the source code while avoiding redundant commits when nothing changes.

Sources: [.github/workflows/wiki.yml:48-67](https://github.com/tomohiro-owada/wikigen/blob/main/.github/workflows/wiki.yml)

## Artifact Management

### Built Artifacts

The release workflow generates artifacts at two levels:

1. **Job Artifacts**: Intermediate binary files uploaded during the build job and merged in the release job
2. **Release Assets**: Final downloadable files attached to GitHub Releases

Each platform-specific binary is uploaded with a distinct name identifying the target platform:
- `wikigen-linux-amd64`
- `wikigen-linux-arm64`
- `wikigen-darwin-amd64`
- `wikigen-darwin-arm64`
- `wikigen-windows-amd64.exe`

### Generated Wiki Files

The wiki workflow produces structured markdown output in the `wiki-output/` directory:

```
wiki-output/
└── wikigen/
    ├── Home.md
    ├── _Sidebar.md
    ├── [Page-1].md
    ├── [Page-2].md
    └── _errors.log (if errors occurred)
```

These files are copied directly to the GitHub Wiki repository during the push step.

Sources: [.gitignore:1-4](https://github.com/tomohiro-owada/wikigen/blob/main/.gitignore)

## Build Verification

### Compilation Checks

Both workflows verify successful builds:

- **Release workflow**: Build failure in any platform job prevents the release job from running
- **Wiki workflow**: Build failure prevents wiki generation step from executing

### Wiki Generation Validation

The wiki workflow includes automatic retry logic to handle transient failures:

```yaml
- name: Retry failed pages
  if: always()
```

This ensures that temporary API failures or timeouts don't prevent wiki publication. Failed pages are logged to `_errors.log` for review.

Sources: [.github/workflows/wiki.yml:42-46](https://github.com/tomohiro-owada/wikigen/blob/main/.github/workflows/wiki.yml)

## Environment Secrets

Both workflows rely on GitHub Actions secrets for authentication and access:

| Secret | Usage | Required |
|--------|-------|----------|
| `CLAUDE_CODE_OAUTH_TOKEN` | Claude CLI authentication for code analysis | Yes (wiki workflow) |
| `GITHUB_TOKEN` | Repository access and API calls | Yes (both) |

The `GITHUB_TOKEN` is automatically available in GitHub Actions; `CLAUDE_CODE_OAUTH_TOKEN` must be manually configured in repository settings.

## Local Development and Testing

### Prerequisites for Local Builds

- Go 1.22 or higher
- Git (for cloning repositories)
- Claude CLI installed and authenticated (for wiki generation testing)

### Building Locally for All Platforms

To simulate the release build process locally:

```bash
# Linux amd64
GOOS=linux GOARCH=amd64 go build -ldflags="-s -w" -o wikigen-linux-amd64 .

# macOS Intel
GOOS=darwin GOARCH=amd64 go build -ldflags="-s -w" -o wikigen-darwin-amd64 .

# macOS Apple Silicon
GOOS=darwin GOARCH=arm64 go build -ldflags="-s -w" -o wikigen-darwin-arm64 .

# Windows
GOOS=windows GOARCH=amd64 go build -ldflags="-s -w" -o wikigen-windows-amd64.exe .
```

Each command produces a platform-specific executable in the current directory.

### Testing Wiki Generation Locally

```bash
# Build development binary
go build -o wikigen .

# Install Claude CLI
npm install -g @anthropic-ai/claude-code

# Generate wiki with local configuration
CLAUDE_CODE_OAUTH_TOKEN=<token> ./wikigen -lang en -p 1 owner/repo
```

## Size Optimization

Release binaries are significantly smaller than development builds due to the linker flags:

- **Development build** (`go build -o wikigen .`): Includes debug symbols and DWARF information
- **Release build** (`go build -ldflags="-s -w"`): Stripped symbols and debug information

Typical release binary sizes:
- Linux amd64: ~2-3 MB
- macOS amd64: ~2-3 MB
- Windows amd64: ~2-3 MB

The strip operations do not affect runtime functionality—they only remove metadata used by debuggers and profilers.

## Related Pages

- [System Overview](System-Overview) — Introduction to wikigen and its architecture approach
- [CLI Interface & Flags](CLI-Interface-and-Flags) — Command-line flags used during wiki generation workflows
- [GitHub Actions Integration](GitHub-Actions-Integration) — Detailed workflow documentation and usage patterns
- [Development Setup & Testing](Development-Setup-and-Testing) — Local development environment and build instructions
