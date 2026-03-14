# Documentation Generation Policy

wikigen's documentation generation philosophy prioritizes factual documentation grounded in code analysis over speculative content. This page explains the principles, categories, and reasoning behind what wikigen generates and what it deliberately omits.

## Overview and Principles

wikigen generates documentation by analyzing actual source code evidence rather than relying on inference, guessing, or speculation. The underlying principle is that documentation should reflect what the code actually does, not what it might do or what developers intend it to do. This approach ensures that generated wiki pages remain accurate and maintainable as code evolves.

The documentation framework is informed by [JIS X 0160](https://www.jisc.go.jp/) (equivalent to ISO/IEC 12207), which defines a comprehensive system for software documentation. However, wikigen applies a selective interpretation of this standard: only documentation categories with clear, demonstrable evidence in the codebase are generated. If a code artifact cannot be found to justify a page, that page is omitted entirely rather than created with speculative content.

## Documentation Categories

wikigen classifies documentation into two tiers based on confidence in code evidence:

### A. Factual Documentation (Directly from Code)

This category encompasses documentation derived directly from code artifacts and structural analysis:

- **System Overview**: Project purpose, tech stack, primary programming languages, directory structure (discoverable from repo structure)
- **Architecture and Design**: Component relationships, design patterns, module dependencies (read from code structure and imports)
- **API Specification**: REST/GraphQL endpoints, request/response schemas, HTTP methods, status codes (parsed from route definitions and handler code)
- **Data Model**: Database schema, table relationships, column definitions, migrations, ORM models, ER diagrams (extracted from migration files, schema definitions, and ORM code)
- **Routing and Navigation**: URL structure, page routing configuration, middleware chains (from routing code)
- **State Management**: State store design, data flow patterns, reactive systems (from state management code)
- **Component Catalog**: UI components, atomic design structure, props, events, interfaces (from component definitions)
- **Configuration and Environment**: Configuration files, environment variables, feature flags, defaults (from config files and code)
- **Build and Deployment**: Build scripts, Docker configurations, CI/CD pipelines, infrastructure-as-code (from Dockerfile, build files, GitHub Actions workflows)
- **Testing Strategy**: Test structure, test utilities, testing frameworks, coverage approach (from test files and test configuration)
- **Authentication and Authorization**: Authentication mechanisms, session management, RBAC, permission models, token handling (from auth middleware and implementation)
- **Error Handling**: Error types, error boundaries, error recovery patterns, logging strategy (from error handling code)
- **External Integrations**: Third-party API integrations, SDKs, webhook handlers, service dependencies (from integration code)

### B. Inferred Documentation (From Code Patterns)

This category includes documentation derived from analyzing code patterns with high confidence:

- **Processing Flows**: Key business logic flows derived from function call chains and data transformations (determined by tracing code execution paths)
- **Security Design**: Security measures, validation patterns, sanitization approaches found in middleware, validation code, and authentication (identified by analyzing security-related code patterns)
- **Performance Considerations**: Caching strategies, lazy loading, optimization patterns, resource management found in code (identified by analyzing performance-related patterns)

### C. Documentation NOT Generated (Omitted Entirely)

The following categories are never generated, as they cannot be reliably derived from code:

- **Requirements and Business Context**: Product requirements, feature specifications, business justification (not typically present in code)
- **Risk Assessment**: Security risks, compliance risks, operational risks (inherent speculation without requirements documentation)
- **Service Level Agreements (SLA)**: Availability targets, performance targets, uptime commitments (business decision, not in code)
- **Design Rationale**: Why certain architectural choices were made over alternatives (requires human explanation)
- **Future Plans**: Planned features, roadmap items (not in current code)
- **General Speculation**: Any content not directly supported by code evidence (explicitly prohibited)

## Application of Categories Based on Code Evidence

The process of determining which pages to generate follows a strict code-evidence requirement:

### Structure Determination Phase

During the [Wiki Generation Pipeline](Wiki-Generation-Pipeline) structure determination phase, Claude Code analyzes the repository and creates a wiki structure based on:

1. **File presence verification**: Category A pages are only created if the corresponding code artifacts exist (e.g., an API Specification page requires route definitions or endpoint handlers)
2. **Pattern matching**: Category B pages are only created if code patterns clearly indicate the documented behavior (e.g., a Processing Flows page requires function call chains to trace)
3. **Complexity heuristics**: Page creation considers repository complexity to ensure proportionality (a tiny CLI tool might need 3-5 pages; a large multi-repo project might need 30+)

### Inclusion and Exclusion Rules

According to the structure determination prompt in the codebase:

> "Create pages ONLY for categories where substantial code evidence exists. Each page MUST map to actual files in the repositories. If a category has no corresponding code, do NOT create a page — simply omit it."

**Source:** [main.go:233-235](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

This rule prevents page proliferation and ensures the wiki accurately reflects the actual codebase without filler content.

### Multi-Repository Projects

For projects with multiple repositories, documentation extends beyond single-repo categories:

- **Cross-repository documentation**: Pages that show how multiple services interact (e.g., frontend-to-backend API flows)
- **Architecture spanning all repos**: High-level architecture pages that explain the complete system across all repositories
- **Service interaction patterns**: How different repositories depend on each other's APIs or data structures

Individual repository details are still documented in focused, repository-specific pages.

## Quality Rules for Generated Content

All generated pages are subject to strict quality rules:

### Facts from Code

Any factual claim about the codebase must be accompanied by a source citation. The citation format is:

```
Sources: [repo/filename.ext:line-range]()
```

The codebase requires that each significant claim cites at least 5 different source files to ensure documentation is grounded in multiple pieces of evidence rather than a single coincidental code pattern.

**Source:** [main.go:332-335](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

### High-Confidence Inferences

Inferences are allowed when derived from clear code patterns:

- Processing flows traced through function call chains are included (high confidence)
- Security patterns found in middleware and validation code are included (high confidence)
- Performance optimizations visible in code structures are included (high confidence)

All inferences must still be supported by code evidence shown through citations.

### Pure Speculation Prohibition

The prompts explicitly forbid speculative content:

> "Pure speculation with no code evidence: NEVER include — omit entirely without mentioning the absence"

**Source:** [main.go:243](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

This rule means that if documentation cannot be supported by code evidence, the topic is simply not covered in the wiki. No placeholder text, no "this information could not be determined" statements, and no speculation fills the gaps. An omitted topic is far preferable to an inaccurate one.

### Writing Style Requirements

Generated documentation follows strict style guidelines:

- **Formal, neutral technical language**: No dialects, slang, or personality-driven speech patterns
- **Standard professional English** (or specified output language)
- **No casual expressions or colloquialisms**
- **Official technical manual tone**

This ensures documentation remains consistent and professional across all pages.

**Source:** [main.go:356-360](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

## Relationship to JIS X 0160

wikigen's classification relates to JIS X 0160 (ISO/IEC 12207) as follows:

| JIS X 0160 Category | wikigen Approach | Rationale |
|---|---|---|
| Technical requirements | Partial (where code shows implementation) | Code reflects actual implementation, not requirements |
| Design documentation | Full (Category A) | Architecture and design are discoverable from code |
| Implementation documentation | Full (Category A+B) | Source code itself is implementation documentation |
| Verification and validation plans | Omitted | Testing plans are speculative; test code structure is documented |
| Installation procedures | Partial (where code shows setup) | Build/deployment scripts are documented; installation decisions are not |
| Operation procedures | Omitted | Operational decisions are external to code |
| Maintenance procedures | Omitted | Maintenance approach is external to code |

wikigen takes a "code-centric" interpretation of JIS X 0160, acknowledging that comprehensive software documentation extends beyond what code can reveal. However, for the portions that are code-discoverable, wikigen provides thorough, citation-backed documentation.

## Documentation Completeness vs. Accuracy Trade-off

wikigen prioritizes **accuracy** over **completeness**. This is a deliberate design choice:

- **Complete but inaccurate documentation** (common in manually-written docs that drift from code) creates a false sense of understanding
- **Incomplete but accurate documentation** (wikigen's approach) helps readers understand what is documented with confidence and what gaps exist

When a topic cannot be reliably documented from code, omitting it is the correct choice. Readers of wikigen-generated documentation can trust that what is documented is grounded in actual source code.

## Implementation Details

### Structure Determination Prompting

The structure determination phase uses the categorization framework described above. Claude Code is instructed to:

1. Examine the codebase thoroughly using Read, Grep, Glob, and Bash tools
2. Create pages for categories where substantial code evidence exists
3. Skip categories entirely if no code evidence is found
4. Size the wiki appropriately to repository complexity

**Source:** [main.go:183-273](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

### Page Generation Prompting

Each page generation prompt includes:

- The page title and description
- A list of all other pages in the wiki (for cross-referencing)
- Explicit requirements to cite sources from the code
- The prohibition on speculation
- Style requirements

**Source:** [main.go:275-362](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

### No Filler or Placeholders

If a page category has no code evidence, it is not created. The output never includes:

- "This topic could not be determined"
- "No documentation available"
- Placeholder sections reserved for future documentation
- Speculative content offered as a gap-filler

Either the documentation is grounded in code, or the page does not exist.

## Input Validation and Security

While not strictly a documentation policy, wikigen's input validation ensures that only legitimate repositories are processed, preventing documentation generation from potentially malicious sources:

- Repository URLs must match `owner/repo` format
- Path traversal attempts (`..`) are rejected
- Shell injection characters (`;`, `&`, `|`, etc.) are rejected

**Source:** [main.go:79-92](https://github.com/tomohiro-owada/wikigen/blob/main/main.go)

This prevents malicious repository specifications from being documented and ensures the system processes only legitimate code.

## Related Pages

- [System Overview](System-Overview) — Explains wikigen's core purpose and how it replaces traditional RAG/embedding approaches with direct code analysis
- [Wiki Generation Pipeline and Claude Integration](Wiki-Generation-Pipeline) — Details the two-stage prompt system and how the documentation policy is enforced through prompting
- [Repository Analysis Process](Repository-Analysis-Process) — Explains how wikigen analyzes repositories to determine documentation structure
- [Architecture and Design](Architecture-and-Design) — Describes wikigen's internal architecture and component relationships
- [Configuration and Environment Variables](Configuration-Guide) — Details configuration options that influence documentation generation
