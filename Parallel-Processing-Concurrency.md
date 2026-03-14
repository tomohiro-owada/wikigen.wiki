# Parallel Processing & Concurrency

wikigen implements concurrent architecture using Go's goroutines and synchronization primitives to enable efficient parallel processing at two distinct levels: repository-level parallelism and page-level parallelism. This page explains the concurrent design patterns, real-time progress tracking mechanisms, and how synchronization primitives coordinate work across multiple concurrent tasks. The system achieves high throughput by balancing resource usage with fine-grained concurrency control.

## Concurrency Architecture Overview

wikigen uses a two-level parallelism model that allows both multiple repositories and multiple pages within a repository to be processed concurrently. The concurrent architecture is controlled by two command-line flags:

| Flag | Environment Variable | Default | Purpose |
|------|----------------------|---------|---------|
| `-p` | `WIKI_PARALLEL` | 1 | Repository-level parallelism (concurrent projects/repos) |
| `-pp` | `WIKI_PAGE_PARALLEL` | 3 | Page-level parallelism (concurrent pages per project) |

This dual-level approach allows users to optimize for their specific workload: batch processing many small repositories with high repository parallelism, or processing a single large repository with high page parallelism.

## Repository-Level Parallelism

Repository-level parallelism processes multiple repositories or projects concurrently using the `-p` flag. Each repository/project is a separate task in a work queue that is processed by a pool of goroutines.

### Implementation Pattern

The repository-level concurrency uses a classic semaphore pattern implemented with a buffered channel:

```go
// main.go:914,1020-1049
parallel := flag.IntVar(&parallel, "p", envOrDefaultInt("WIKI_PARALLEL", 1), "parallel projects/repos")

// Create semaphore with capacity = parallel count
sem := make(chan struct{}, parallel)
var wg sync.WaitGroup
var mu sync.Mutex
var results []*WikiResult

for _, t := range tasks {
    wg.Add(1)
    sem <- struct{}{}           // Acquire semaphore slot
    go func(t task) {
        defer wg.Done()
        defer func() { <-sem }()  // Release semaphore slot

        result, err := generateWiki(...)
        mu.Lock()
        if err != nil {
            failed = append(failed, t.name)
        }
        if result != nil {
            results = append(results, result)
        }
        mu.Unlock()
    }(t)
}
wg.Wait()
```

**Source:** main.go:914, 1020-1049

### Semaphore Pattern

The semaphore is implemented using a buffered channel with capacity equal to the parallelism level:

```mermaid
flowchart TD
    A["All Tasks<br/>in Queue"] --> B["Semaphore<br/>Capacity: -p"]
    B --> C["Task 1<br/>Acquire Slot"]
    B --> D["Task 2<br/>Acquire Slot"]
    B --> E["Task N<br/>Waiting"]
    C --> F["Generate Wiki<br/>Project 1"]
    D --> G["Generate Wiki<br/>Project 2"]
    F --> H["Release Slot"]
    G --> I["Release Slot"]
    H --> E
    I --> E
    E --> J["Next Task<br/>Acquire Slot"]
    J --> K["Generate Wiki<br/>Project N"]
    K --> L["Complete"]
```

- **Sending** (`sem <- struct{}{}`): A goroutine waits until a slot becomes available
- **Receiving** (`<-sem`): A goroutine releases a slot when it completes
- **Bounded Concurrency**: At most `parallel` goroutines run simultaneously

### Error Handling in Repository Parallelism

Errors and results are collected using a protected map with `sync.Mutex`:

**Source:** main.go:1035-1047

```go
mu.Lock()
if err != nil {
    log.Printf("[%s] ❌ %v", t.name, err)
    progress.done(t.name)
    failed = append(failed, t.name)
    if result != nil {
        result.Status = "error"
    }
}
if result != nil {
    results = append(results, result)
}
mu.Unlock()
```

## Page-Level Parallelism

Within each repository/project, wiki pages are generated in parallel using the `-pp` flag. This allows multiple page generations to happen simultaneously, maximizing throughput for projects with many pages.

### Implementation Pattern

Page-level parallelism uses an identical semaphore pattern to repository-level parallelism:

**Source:** main.go:565-617

```go
// pageParallel comes from -pp flag
pageSem := make(chan struct{}, pageParallel)
var pageWg sync.WaitGroup

for i := range allPages {
    pageWg.Add(1)
    pageSem <- struct{}{}           // Acquire semaphore slot
    go func(idx int) {
        defer pageWg.Done()
        defer func() { <-pageSem }()  // Release semaphore slot

        page := &allPages[idx]
        progress.set(projectName, fmt.Sprintf("📝 %d/%d (%d%%) %s",
            atomic.LoadInt32(&pageDone)+1, len(allPages), pagePct, page.Title))

        // Generate page with retry logic
        filename := filepath.Join(wikiDir, page.Filename+".md")
        maxRetries := 3
        var success bool

        for attempt := 1; attempt <= maxRetries; attempt++ {
            // Claude API call to generate page
            _, err := claudeCall(claudePath, model, repoDirs, "",
                pagePrompt(*page, allPages, projectName, repos, language), wikiDir)

            written, readErr := os.ReadFile(filename)
            if readErr == nil && len(written) > 100 {
                page.Content = string(written)
                success = true
                break
            }
        }

        if !success {
            appendError(wikiDir, fmt.Sprintf("Page %d/%d: %s — failed after %d attempts",
                idx+1, len(allPages), page.Title, maxRetries))
        }

        atomic.AddInt32(&pageDone, 1)
    }(i)
}
pageWg.Wait()
```

### Parallel Page Generation Flow

```mermaid
flowchart TD
    A["All Pages"] --> B["Initialize<br/>Semaphore"]
    B --> C["Initialize<br/>WaitGroup"]
    C --> D["For Each Page"]
    D --> E["WaitGroup.Add"]
    E --> F["Acquire<br/>Semaphore"]
    F --> G["Launch<br/>Goroutine"]
    G --> H{"Slot<br/>Available?"}
    H -->|No| F
    H -->|Yes| I["Enter Goroutine"]
    I --> J["Update Progress"]
    J --> K["Call Claude<br/>for Page"]
    K --> L{"File<br/>Written?"}
    L -->|Yes| M["Success"]
    L -->|No| N{"Retry<br/>Count<br/>< 3?"}
    N -->|Yes| K
    N -->|No| O["Log Error<br/>& Fallback"]
    M --> P["Update<br/>Atomic Counter"]
    O --> P
    P --> Q["Release<br/>Semaphore"]
    Q --> R["Signal<br/>WaitGroup.Done"]
    R --> S{"All<br/>Pages<br/>Done?"}
    S -->|No| D
    S -->|Yes| T["Return Results"]
```

## Synchronization Primitives

wikigen uses four key Go synchronization primitives to coordinate concurrent work:

### 1. sync.WaitGroup

Used to wait for all goroutines to complete. Every spawned goroutine calls `Add()` at the start and `Done()` at the end.

**Source:** main.go:568, 1021

```go
var pageWg sync.WaitGroup

for i := range allPages {
    pageWg.Add(1)              // Increment counter
    pageSem <- struct{}{}
    go func(idx int) {
        defer pageWg.Done()     // Decrement counter when complete
        defer func() { <-pageSem }()

        // Do work
    }(i)
}
pageWg.Wait()  // Block until all goroutines complete
```

The WaitGroup counter is thread-safe; multiple goroutines can call `Add()` and `Done()` concurrently.

### 2. Buffered Channels as Semaphores

Channels implement the classic semaphore pattern: a sending operation blocks until a receiving operation makes space, and vice versa. With capacity `N`, a buffered channel can have at most `N` unconsumed values.

**Source:** main.go:567, 1020

```go
// Create semaphore with N slots
sem := make(chan struct{}, pageParallel)

// Acquire: blocks if no slots available
sem <- struct{}{}

// Release: unblocks one waiting sender
<-sem
```

The key properties:
- **Non-blocking on acquire (when slot available)**: `sem <- struct{}{}` succeeds immediately
- **Blocking on acquire (when full)**: `sem <- struct{}{}` waits for a release
- **Bounded concurrency**: Exactly `pageParallel` goroutines can be in the critical section

### 3. sync.atomic Operations

The Progress struct uses `atomic.AddInt32` and `atomic.LoadInt32` for thread-safe counter updates without mutex contention.

**Source:** main.go:24, 40, 48, 614

```go
type Progress struct {
    mu         sync.Mutex
    totalItems int
    doneItems  int32          // Atomic counter
    current    map[string]string
}

func (p *Progress) done(name string) {
    atomic.AddInt32(&p.doneItems, 1)  // Thread-safe increment
    p.mu.Lock()
    defer p.mu.Unlock()
    delete(p.current, name)
    p.print()
}

func (p *Progress) print() {
    done := int(atomic.LoadInt32(&p.doneItems))  // Thread-safe read
    // Display progress...
}
```

Atomic operations are preferred for simple counters because:
- **Lower contention**: No mutex lock needed
- **Better performance**: Lock-free algorithm
- **Suitable for high-frequency updates**: With `-pp 10`, done counter updates 10 times per second

### 4. sync.Mutex

Protects the Progress struct's `current` map, which tracks what each goroutine is currently doing:

**Source:** main.go:22, 32-44

```go
type Progress struct {
    mu      sync.Mutex                // Protects 'current' map
    current map[string]string          // Maps task name to status
}

func (p *Progress) set(name, status string) {
    p.mu.Lock()
    defer p.mu.Unlock()
    p.current[name] = status   // Update map
    p.print()
}

func (p *Progress) done(name string) {
    // Use atomic for counter, mutex for map
    atomic.AddInt32(&p.doneItems, 1)
    p.mu.Lock()
    defer p.mu.Unlock()
    delete(p.current, name)
    p.print()
}
```

The mutex protects map access because Go maps are not safe for concurrent reads and writes.

## Real-Time Progress Tracking

wikigen provides real-time progress display showing what each task is doing and overall completion percentage. This is implemented through the Progress struct that combines atomic operations and mutex protection.

### Progress Display Example

```
[wikigen] Processing 3 wikis (parallel: 2, pages: 3, model: haiku)

[1/3 33%] project-1 📝 5/20 (25%) API-Specification | project-2 📝 12/15 (80%) Error-Handling

✅ [project-1] 20 pages in wiki-output/project-1/
```

### Progress Struct Design

**Source:** main.go:19-58

```go
type Progress struct {
    mu         sync.Mutex
    totalItems int
    doneItems  int32                   // Atomic for high-frequency updates
    current    map[string]string        // Protected by mutex
}

func newProgress(total int) *Progress {
    return &Progress{totalItems: total, current: make(map[string]string)}
}

func (p *Progress) set(name, status string) {
    p.mu.Lock()
    defer p.mu.Unlock()
    p.current[name] = status
    p.print()
}

func (p *Progress) done(name string) {
    atomic.AddInt32(&p.doneItems, 1)
    p.mu.Lock()
    defer p.mu.Unlock()
    delete(p.current, name)
    p.print()
}

func (p *Progress) print() {
    done := int(atomic.LoadInt32(&p.doneItems))
    pct := 0
    if p.totalItems > 0 {
        pct = done * 100 / p.totalItems
    }
    var parts []string
    for name, status := range p.current {
        parts = append(parts, fmt.Sprintf("%s %s", name, status))
    }
    fmt.Fprintf(os.Stderr, "\r\033[K[%d/%d %d%%] %s", done, p.totalItems, pct,
        strings.Join(parts, " | "))
}
```

### Key Design Decisions

1. **Atomic counter for `doneItems`**: Incremented thousands of times per run; atomic operations avoid mutex contention
2. **Mutex for `current` map**: Protected map of status strings; requires exclusive access
3. **Carriage return (`\r`) for display**: Overwrites previous progress line on stderr without creating new lines
4. **ANSI escape code (`\033[K`)**: Clears line before printing, preventing garbage when text length varies

## Concurrency Patterns Comparison

```mermaid
classDiagram
    class SemaphoreWithChannel {
        capacity: int
        send() blocks until slot available
        receive() releases slot
        bounded concurrency guaranteed
        fair scheduling across goroutines
    }

    class WaitGroup {
        counter: atomic int
        Add() increments counter
        Done() decrements counter
        Wait() blocks until counter = 0
        allows flexible synchronization
    }

    class AtomicInt32 {
        value: int32
        AddInt32() thread-safe increment
        LoadInt32() thread-safe read
        no mutex needed
        high performance counters
    }

    class Mutex {
        locked: bool
        Lock() acquires exclusive access
        Unlock() releases access
        protects shared data structures
        prevents race conditions
    }
```

## Two-Level Parallelism Execution

The concurrent execution model with both repository-level and page-level parallelism creates a matrix of goroutines. For example, with `-p 2 -pp 3`:

```mermaid
flowchart TD
    A["2 Repository Slots"] --> B["Repo A"]
    A --> C["Repo B"]
    A --> D["Repo C<br/>Waiting"]
    B --> E["Page 1"]
    B --> F["Page 2"]
    B --> G["Page 3"]
    B --> H["Page 4<br/>Waiting"]
    C --> I["Page X"]
    C --> J["Page Y"]
    C --> K["Page Z"]
    C --> L["Page W<br/>Waiting"]
    E --> M["Goroutine:<br/>Claude Call"]
    F --> N["Goroutine:<br/>Claude Call"]
    G --> O["Goroutine:<br/>Claude Call"]
    I --> P["Goroutine:<br/>Claude Call"]
    J --> Q["Goroutine:<br/>Claude Call"]
    K --> R["Goroutine:<br/>Claude Call"]
    M --> S["File Write"]
    N --> T["File Write"]
    O --> U["File Write"]
    P --> V["File Write"]
    Q --> W["File Write"]
    R --> X["File Write"]
```

With these settings, wikigen can run up to 6 concurrent Claude API calls simultaneously (2 repos × 3 pages each).

## Race Condition Prevention

wikigen avoids several common concurrency pitfalls:

### 1. Data Race on Page Slice

Pages slice is split at the beginning (source: main.go:543-545):

```go
var allPages []WikiPage
for _, p := range pages {
    allPages = append(allPages, p)
}
```

Each goroutine accesses a different index, avoiding concurrent writes:

```go
for i := range allPages {
    go func(idx int) {
        page := &allPages[idx]  // Each goroutine gets unique index
    }(i)
}
```

### 2. Data Race on WikiResult Slice

Results are protected with mutex (source: main.go:1035-1047):

```go
mu.Lock()
if result != nil {
    results = append(results, result)
}
mu.Unlock()
```

### 3. Goroutine Leaks

WaitGroup ensures all goroutines complete before proceeding:

```go
pageWg.Wait()  // Block until all page goroutines complete
wg.Wait()      // Block until all repo goroutines complete
```

Without these, the program could exit while goroutines still run.

### 4. Resource Exhaustion

Semaphores limit concurrent goroutines, preventing:
- Memory exhaustion from unbounded goroutine creation
- File descriptor exhaustion from unbounded API calls
- CPU cache thrashing from too many context switches

## Retry Mechanism with Concurrency

Page-level retry logic respects concurrency limits. Each page is retried up to 3 times (source: main.go:582-607):

```go
maxRetries := 3
var success bool

for attempt := 1; attempt <= maxRetries; attempt++ {
    if attempt > 1 {
        progress.set(projectName, fmt.Sprintf("🔄 %d/%d %s (retry %d)",
            idx+1, len(allPages), page.Title, attempt))
    }

    os.Remove(filename)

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

Retries happen **within** the semaphore slot, ensuring that:
- Retrying pages don't bypass the concurrency limit
- No goroutine holds resources longer than needed
- The semaphore enforces fair queuing for all pages

## Performance Tuning Recommendations

### Choosing Repository Parallelism (`-p`)

| Setting | Use Case | Notes |
|---------|----------|-------|
| `-p 1` | Single repo or serial processing | Default; minimal resource usage |
| `-p 2-4` | 2-4 small repos | Good for CI/CD pipelines |
| `-p 8+` | 10+ small repos | Batch processing many repos |

Repository parallelism scales linearly with memory and API concurrency.

### Choosing Page Parallelism (`-pp`)

| Setting | Use Case | Notes |
|---------|----------|-------|
| `-pp 1` | Serial page generation | Slowest but simplest |
| `-pp 3` | Default; 3 concurrent pages | Balanced concurrency and resource usage |
| `-pp 5-10` | Large projects with 50+ pages | Higher throughput; more API load |

Page parallelism is bounded by:
- **API rate limits**: Claude Code API may throttle high concurrency
- **Memory**: Each concurrent page generation consumes memory
- **System resources**: File handles, network connections

### Monitoring Concurrency

Progress display shows active tasks:

```
[2/10 20%] project-1 📝 3/20 (15%) API-Specification | project-2 📝 8/12 (67%) Error-Handling
```

If goroutines accumulate (progress slows), consider reducing `-p` or `-pp`.

## Related Pages

- [Architecture & Design](Architecture-Design) — High-level system design and two-phase workflow
- [CLI Usage & Commands](CLI-Usage-Commands) — Complete command reference including -p and -pp flags
- [Code Structure & Components](Code-Structure-Components) — Progress struct and key data types
- [Error Handling & Retry Mechanism](Error-Handling-Retry) — Retry strategy and error recovery
- [Configuration & Environment Variables](Configuration-Environment) — Environment variable mappings for parallelism settings
- [Claude Code Integration](Claude-Code-Integration) — How concurrent Claude API calls are invoked
