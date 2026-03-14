# Documentation Generation Policy

wikigen implements a two-tier classification system to generate documentation that is strictly grounded in source code without speculation. This policy ensures all generated wiki pages are factual, traceable, and maintainable.

## Two-Tier Classification System

wikigen classifies documentation into two categories based on the evidence available in the codebase. This classification determines what pages are generated and how they are written.

### Tier A: Factual Documentation (From Code)

Tier A documentation is generated directly from code artifacts and includes only content that can be verified by examining source files. These categories are always documented when substantial evidence exists in the codebase.

Tier A categories include:

- **System Overview**: Project purpose, technology stack, directory structure, and project goals
- **Architecture & Design**: Overall system design, component relationships, design patterns, and architectural decisions
- **API Specification**: REST/GraphQL endpoints, request/response schemas, authentication methods, and rate limiting
- **Data Models**: Database schema, entity relationships, migrations, ORM models, and ER diagrams
- **Routing & Navigation**: URL structure, page routing, middleware chain, and request flow
- **State Management**: Store design, state flow, reducer patterns, and data flow architecture
- **Component Catalog**: UI components, atomic design structure, component props, events, and usage patterns
- **Configuration & Environment**: Configuration files, environment variables, feature flags, and default values
- **Build & Deployment**: Dockerfile configuration, CI/CD pipelines, build scripts, and infrastructure setup
- **Testing Strategy**: Test structure, test utilities, test coverage approach, and testing patterns
- **Authentication & Authorization**: Authentication flow, session management, RBAC patterns, and permission models
- **Error Handling**: Error types, error boundaries, logging strategy, and error recovery patterns
- **External Integrations**: Third-party APIs, SDK integration points, webhook handlers, and service dependencies

### Tier B: High-Confidence Inference (From Code Patterns)

Tier B documentation is generated from patterns observed in the code that indicate design decisions and behaviors. These categories are included when sufficient code evidence demonstrates the pattern across the codebase.

Tier B categories include:

- **Processing Flows**: Business logic flows derived from function call chains, control flow, and data transformation pipelines
- **Security Design**: Security measures found in middleware, input validation, sanitization, and access control implementation
- **Performance Considerations**: Caching strategies, lazy loading patterns, optimization techniques, and resource usage patterns found in code

## Documentation Rules

The following rules govern what documentation is created and how it is written. These rules enforce the non-speculative approach and ensure quality across all generated pages.

### Page Creation Rules

**Rule 1: Code Evidence Required**
- Create pages ONLY for categories where substantial code evidence exists
- Each page MUST map to actual files and functionality in the repositories
- If a category has no corresponding code, do NOT create a page — omit it entirely

**Rule 2: Scope and Granularity**
- Prefer MORE pages with focused scope over FEWER pages with broad scope
- Page count should be proportional to overall repository complexity
- A small CLI tool requires 3–5 pages; a large multi-repository project may need 30+ pages
- If a domain has many sub-components, create separate focused pages for each

**Rule 3: Content Standards**
- Facts derived directly from code: ALWAYS include with source citations
- High-confidence inferences from code patterns: INCLUDE
- Pure speculation with no code evidence: NEVER include — omit entirely without mentioning the absence

### Citation and Sourcing Rules

**Rule 4: Mandatory Source Citations**
- For EVERY significant claim, cite the source file and line numbers
- Citation format: `Sources: [repo/filename.ext:lines]()`
- Minimum of 5 different source files must be cited per page
- Citations establish traceability and allow readers to verify claims

**Rule 5: Code Snippets**
- Include short, relevant code snippets directly from source files
- Code snippets must be verbatim from the repository
- Snippets should illustrate the claim being made

### Writing Quality Rules

**Rule 6: No Speculation**
- Read the code FIRST before writing about it
- Do NOT guess or assume behavior
- Do NOT infer features or capabilities that are not explicitly present in code
- If uncertain, examine the code more thoroughly or omit the claim

**Rule 7: Formal Technical Language**
- Use formal, neutral technical language
- Write in standard professional English without dialects or slang
- Avoid casual expressions, colloquialisms, or personality quirks
- The documentation should read like an official technical manual

**Rule 8: Comprehensive Diagrams**
- Use Mermaid diagrams extensively
- Every significant architectural concept should have a diagram
- For multi-repository projects: show inter-service communication
- Use flowchart TD (top-down), sequenceDiagram, classDiagram, and erDiagram formats as appropriate
- Keep node labels to 3–4 words maximum for clarity

## Enforcement Mechanisms

wikigen enforces the two-tier classification and documentation policy through embedded system prompts that guide Claude during wiki generation.

### Structure Determination Phase

When determining the wiki structure, Claude is given explicit instructions via the `structurePrompt`:

```
Analyze the repositories and create pages from the following categories AS APPLICABLE:

[Tier A and Tier B categories listed]

Create pages ONLY for categories where substantial code evidence exists.
Each page MUST map to actual files in the repositories.
If a category has no corresponding code, do NOT create a page — simply omit it.
```

This phase uses the XML system prompt to ensure clean XML output without markdown wrapping. Sources: [tomohiro-owada_wikigen/main.go:175-181](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L175-L181)

### Page Generation Phase

When generating individual pages, Claude is guided by the `pagePrompt` which includes:

- Instructions to "read actual source files before writing"
- Explicit directive: "Do NOT guess or speculate — read the code first, then document what you find"
- Requirement for source citations with file names and line numbers
- Minimum of 5 different source files must be cited
- Mermaid diagram usage guidelines
- Quality assurance rules about what to include and exclude

Sources: [tomohiro-owada_wikigen/main.go:286-361](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L286-L361)

### Input Validation

All repository inputs are validated to prevent misuse and ensure only legitimate repositories are processed. Invalid characters and path traversal attempts are rejected:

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

Sources: [tomohiro-owada_wikigen/main.go:79-92](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L79-L92)

## Quality Assurance & Validation

The documentation generation process includes multiple quality checks to ensure adherence to the policy.

### Page Generation with Retries

Each page is generated with automatic retry logic. If a page generation fails or produces insufficient content, it is retried up to 3 times before being marked as failed:

```go
maxRetries := 3
var success bool

for attempt := 1; attempt <= maxRetries; attempt++ {
    _, err := claudeCall(claudePath, model, repoDirs, "",
                        pagePrompt(*page, allPages, projectName, repos, language), wikiDir)
    if err != nil {
        continue
    }

    written, readErr := os.ReadFile(filename)
    if readErr == nil && len(written) > 100 {
        page.Content = string(written)
        success = true
        break
    }
}
```

Minimum file size of 100 bytes is required for successful page generation. Sources: [tomohiro-owada_wikigen/main.go:582-607](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L582-L607)

### Error Logging

Failed pages are logged to `_errors.log` with timestamps and context:

```go
func appendError(dir, msg string) {
    errFile := filepath.Join(dir, "_errors.log")
    f, err := os.OpenFile(errFile, os.O_CREATE|os.O_WRONLY|os.O_APPEND, 0644)
    if err != nil {
        return
    }
    defer f.Close()
    fmt.Fprintf(f, "[%s] %s\n", time.Now().Format("15:04:05"), msg)
}
```

This allows users to review which pages failed and why. Sources: [tomohiro-owada_wikigen/main.go:462-470](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L462-L470)

### Dry-Run Mode

Before committing to full page generation, users can run in dry-run mode (`-dry-run` flag) to preview the wiki structure:

```go
if dryRun {
    result.Status = "dry-run"
    fmt.Fprintf(os.Stderr, "\n[%s] Dry run: %d pages planned in %s/\n",
                projectName, len(allPages), wikiDir)
    progress.done(projectName)
    return result, nil
}
```

This allows users to verify that the correct documentation categories are identified before generating page content. Sources: [tomohiro-owada_wikigen/main.go:558-563](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L558-L563)

## Multi-Repository Documentation

When multiple repositories form a single project, wikigen applies special rules for cross-repository documentation.

### Multi-Repository Rules

**Rule 9: Cross-Repository Pages**
- When multiple repositories form one project, create cross-repository documentation
- Show how repositories interact with each other (e.g., frontend calls backend API)
- Create architecture pages that span all repositories
- Individual repository details should still get their own focused pages
- Clearly indicate which repository each page primarily covers

The structurePrompt explicitly addresses this:

```
## Rules for Multi-Repository Projects
- When multiple repositories form one project, create CROSS-REPOSITORY documentation
- Show how repositories interact with each other
- Create architecture pages that span all repositories
- Individual repository details should still get their own focused pages
- Clearly indicate which repository each page primarily covers
```

Sources: [tomohiro-owada_wikigen/main.go:225-230](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L225-L230)

### Repository Grouping

The `repos.txt` file supports a project grouping syntax to indicate which repositories belong together:

```
# Standalone wiki (one wiki per repo)
owner/repo1
owner/repo2

# Multi-repo wiki (multiple repos merged into one wiki)
myproject:owner/frontend-repo
myproject:owner/backend-repo
myproject:owner/shared-repo
```

Repositories sharing a project prefix are grouped into a single wiki with cross-repository documentation. Sources: [tomohiro-owada_wikigen/main.go:674-689](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L674-L689)

## Documentation Generation Workflow

The wiki generation process follows a structured two-phase workflow to implement the documentation policy.

### Phase 1: Structure Determination

1. Repository code is cloned (or provided via `-local` flag)
2. Claude analyzes the codebase using Read, Grep, Glob, and Bash tools
3. Claude determines which documentation categories apply based on code evidence
4. An XML structure describing all planned pages is generated
5. Pages are validated and cross-linking relationships are established

Sources: [tomohiro-owada_wikigen/main.go:474-548](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L474-L548)

### Phase 2: Content Generation

1. For each determined page, Claude is given:
   - The page title and description
   - A list of all other pages for cross-linking
   - Access to the repository code via tools
2. Claude writes the page content directly to the output file
3. Each page is validated for minimum quality (100+ bytes)
4. Failed pages are retried up to 3 times
5. All results are logged and tracked

Sources: [tomohiro-owada_wikigen/main.go:565-617](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L565-L617)

## Policy Compliance Checklist

When reviewing generated documentation, verify compliance with the policy:

**Tier A Content**
- [ ] All Tier A pages are based on actual code artifacts
- [ ] Page scope matches available code evidence
- [ ] No inferred or speculated features are included

**Citations**
- [ ] At least 5 different source files are cited
- [ ] Each significant claim has a source citation
- [ ] Source file paths and line numbers are accurate

**Code Snippets**
- [ ] Code snippets are verbatim from source files
- [ ] Snippets are short and relevant to claims
- [ ] Snippets support the documented behavior

**Writing Quality**
- [ ] Language is formal and professional
- [ ] No casual expressions or personality quirks are present
- [ ] Documentation reads like a technical manual

**Diagrams**
- [ ] Significant concepts have Mermaid diagrams
- [ ] Diagrams use appropriate formats (TD, sequenceDiagram, etc.)
- [ ] Node labels are concise (3–4 words maximum)

**Multi-Repository Aspects**
- [ ] Cross-repository pages show inter-service communication
- [ ] Individual repository pages focus appropriately
- [ ] Repository affiliation is clearly indicated

## Language Support

The documentation generation policy is language-agnostic. wikigen supports generating documentation in multiple languages via the `-lang` flag. The policy rules apply equally regardless of output language:

- English (en)
- Japanese (ja)
- Mandarin Chinese (zh)
- Traditional Chinese (zh-tw)
- Spanish (es)
- Korean (kr)
- Vietnamese (vi)
- Brazilian Portuguese (pt-br)
- French (fr)
- Russian (ru)

The language choice does not affect the documentation policy or citation requirements — only the output language changes. Sources: [tomohiro-owada_wikigen/main.go:364-376](https://github.com/tomohiro-owada/wikigen/blob/main/main.go#L364-L376)

## Related Pages

- [System Overview](System-Overview) — Project purpose, technology stack, and comparison with RAG-based alternatives
- [Architecture & Design](Architecture-Design) — High-level architecture, two-phase workflow, and design decisions
- [Claude Code Integration](Claude-Code-Integration) — How wikigen invokes Claude CLI with system prompts and tool access
- [Code Structure & Components](Code-Structure-Components) — Main data types, key functions, and module organization
- [Input Validation & Security](Input-Validation-Security) — Repository validation, path traversal prevention, and threat model
- [Dry-Run Mode & Structure Preview](Dry-Run-Mode-Structure-Preview) — Structure preview without content generation
- [Error Handling & Retry Mechanism](Error-Handling-Retry) — Auto-retry strategy, error logging, and recovery
- [Multi-Repository Wiki Generation](Multi-Repository-Wiki-Generation) — Cross-repository documentation and grouping