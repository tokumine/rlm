# Agent 4: RLM + Claude Code Integration Plan
## User Experience and Practical Workflows

**Agent Focus**: User Experience, Interaction Design, Progress Visualization, Error Handling, Accessibility

---

## Executive Summary

This document provides a detailed plan for integrating RLM (Recursive Language Models) into Claude Code as a skill, with emphasis on creating an intuitive, accessible, and powerful user experience. RLM enables Claude Code to handle near-infinite context by programmatically decomposing tasks and recursively calling itself through a REPL environment.

---

## 1. Use Case Analysis

### 1.1 High-Value Use Cases for RLM in Claude Code

| Use Case | Context Size | RLM Benefit | User Pain Point Solved |
|----------|-------------|-------------|----------------------|
| **Codebase-Wide Analysis** | 100K-10M chars | Recursive chunking and summarization | "Claude can't understand my whole codebase" |
| **Multi-File Refactoring** | 50K-500K chars | Systematic file-by-file processing | "Refactoring breaks across files" |
| **Long Document Processing** | 100K-1M chars | Semantic chunking with context preservation | "Claude loses context in long docs" |
| **Dependency Graph Analysis** | Variable | Recursive traversal and aggregation | "Can't trace dependencies across modules" |
| **Large Test Suite Analysis** | 50K-200K chars | Parallel test file processing | "Too many test files to analyze at once" |
| **Migration Projects** | 100K-1M chars | Systematic file transformation | "Migration requires consistent changes everywhere" |
| **Code Review (Large PRs)** | 50K-500K chars | File-by-file review with aggregated findings | "PR too large for comprehensive review" |
| **Documentation Generation** | 100K-500K chars | Module-by-module doc generation | "Need docs for entire codebase" |

### 1.2 Automatic RLM Detection Heuristics

Claude Code should automatically suggest RLM when detecting:

```
Trigger Conditions:
1. Context > 200K characters AND user task involves analysis/transformation
2. Request mentions "entire codebase", "all files", "every module"
3. Task requires cross-file understanding (imports, dependencies)
4. User explicitly mentions document/context is "too large"
5. Previous attempt failed with context length issues
6. Glob patterns return > 20 files for processing
```

### 1.3 Use Case Prioritization Matrix

```
                    High Complexity
                          |
     Migration Projects   |   Codebase Analysis
     Multi-File Refactor  |   Dependency Mapping
                          |
   ---------------------- + ----------------------
                          |
     Test Analysis        |   Code Review
     Doc Generation       |   Long Doc Processing
                          |
                    Low Complexity

   Infrequent <-----------|-----------> Frequent
```

---

## 2. Interaction Design

### 2.1 Invocation Patterns

#### Pattern A: Explicit Skill Invocation
```
User: /rlm analyze the authentication flow across all files
User: /rlm-analyze "What error handling patterns are used?"
User: /rlm-refactor rename UserService to AuthService everywhere
```

#### Pattern B: Natural Language Detection
```
User: Analyze my entire codebase for security vulnerabilities
Claude Code: [Detects large context requirement]
> This task involves analyzing many files. Would you like me to use
> RLM (Recursive Language Model) for comprehensive analysis?
>
> [Yes, use RLM] [No, analyze what I can] [Tell me more]
```

#### Pattern C: Automatic Activation (Configurable)
```yaml
# .claude/settings.yaml
rlm:
  auto_activate: true
  threshold_chars: 200000
  threshold_files: 20
```

### 2.2 Slash Command Design

| Command | Purpose | Example |
|---------|---------|---------|
| `/rlm` | General RLM invocation | `/rlm summarize this repository` |
| `/rlm-analyze` | Deep analysis mode | `/rlm-analyze "find all API endpoints"` |
| `/rlm-refactor` | Systematic refactoring | `/rlm-refactor modernize error handling` |
| `/rlm-review` | Code review mode | `/rlm-review this PR for security issues` |
| `/rlm-docs` | Documentation generation | `/rlm-docs generate API documentation` |
| `/rlm-status` | Check running RLM status | `/rlm-status` |
| `/rlm-cancel` | Cancel running RLM | `/rlm-cancel` |
| `/rlm-config` | Configure RLM settings | `/rlm-config --max-iterations 50` |

### 2.3 Skill File Structure

```markdown
<!-- .claude/skills/rlm.md -->
# RLM (Recursive Language Model) Skill

When this skill is invoked, use RLM for handling large-context tasks.

## Activation
- Explicit: User invokes /rlm or requests "deep analysis"
- Automatic: Context exceeds 200K chars or involves 20+ files

## Capabilities
- Codebase-wide analysis with recursive decomposition
- Multi-file refactoring with consistency verification
- Long document processing with semantic chunking
- Parallel sub-query execution for speed

## Configuration
- max_iterations: {user_config.rlm.max_iterations | default: 30}
- environment: {user_config.rlm.environment | default: "local"}
- model: {user_config.rlm.model | default: "claude-sonnet-4-20250514"}
```

### 2.4 Interactive Confirmation Flow

```
User: Review all Python files for type hints

Claude Code: I'll analyze 47 Python files (estimated 180K characters).
             This will use RLM for comprehensive analysis.

             Estimated time: 2-5 minutes
             Estimated cost: ~$0.15 (API tokens)

             [Start Analysis] [Preview Files First] [Adjust Scope]
```

---

## 3. Progress Visualization

### 3.1 Real-Time Progress Display

```
RLM Analysis in Progress
========================

Phase: Analyzing files (Iteration 3/30)
[=========>                    ] 32%

Current: src/auth/handlers.py
         Examining authentication patterns...

Sub-queries: 5 completed, 2 in progress
Tokens used: 12,450 input / 3,200 output
Elapsed: 45s

Recent Activity:
  [OK] src/auth/login.py - Found 3 patterns
  [OK] src/auth/oauth.py - Found 2 patterns
  [..] src/auth/handlers.py - Processing...
  [ ] src/auth/middleware.py - Pending

[Pause] [Cancel] [Show Details]
```

### 3.2 Iteration-Level Feedback

```
Iteration 4 of 30
-----------------
LLM Response (2.3s):
  "I've identified the authentication module structure.
   Now analyzing each handler for security patterns..."

Code Executed:
  for handler in auth_handlers[:5]:
      result = llm_query(f"Analyze security: {handler}")
      findings.append(result)

Output:
  Handler 1: Found SQL injection risk
  Handler 2: Password hashing OK
  Handler 3: Session management issue
  [2 more...]

Sub-calls made: 5
```

### 3.3 Streaming Updates Architecture

```
User Interface
     |
     v
+--------------------+
|  Progress Stream   |  <-- Real-time updates
|  - Iteration count |
|  - Current file    |
|  - Sub-query status|
|  - Token usage     |
+--------------------+
     |
     v
+--------------------+
|   RLM Engine       |
|   - VerbosePrinter |  --> Structured output
|   - RLMLogger      |  --> Persistent logs
+--------------------+
     |
     v
+--------------------+
|   REPL Environment |
|   - Code execution |
|   - llm_query()    |
+--------------------+
```

### 3.4 Compact vs Verbose Mode

**Compact Mode (Default)**:
```
RLM: Analyzing codebase... [=====>    ] 52% (Iteration 8/15)
     Last: Found 3 security patterns in auth/login.py
```

**Verbose Mode** (`/rlm --verbose`):
```
[Full iteration details as shown in 3.2]
```

### 3.5 Progress Indicators by Phase

| Phase | Indicator | Information Shown |
|-------|-----------|-------------------|
| **Initialization** | Spinner | "Setting up RLM environment..." |
| **Context Loading** | Progress bar | "Loading context: 150K/200K chars" |
| **Iteration** | Step counter | "Iteration 5/30 - Processing..." |
| **Sub-queries** | Nested progress | "Sub-query 3/10 completed" |
| **Aggregation** | Spinner | "Combining results..." |
| **Completion** | Checkmark | "Analysis complete!" |

---

## 4. Result Presentation

### 4.1 Structured Result Format

```markdown
## RLM Analysis Complete

### Summary
Analyzed 47 files across 8 modules in 3m 42s.

### Key Findings

#### Security (3 issues found)
1. **SQL Injection Risk** - `src/db/queries.py:45`
   ```python
   cursor.execute(f"SELECT * FROM users WHERE id = {user_id}")
   ```
   Recommendation: Use parameterized queries

2. **Weak Password Hashing** - `src/auth/passwords.py:12`
   ...

#### Performance (2 observations)
...

### Files Analyzed
| File | Status | Findings |
|------|--------|----------|
| src/auth/login.py | OK | 0 issues |
| src/db/queries.py | WARN | 1 issue |
| ... | ... | ... |

### Execution Statistics
- Iterations: 12
- Sub-queries: 45
- Input tokens: 89,234
- Output tokens: 12,456
- Total time: 3m 42s
- Estimated cost: $0.23

[View Full Log] [Export Report] [Re-run with Different Parameters]
```

### 4.2 Hierarchical Result Navigation

```
RLM Results (expandable tree)
|
+-- Summary (always visible)
|   +-- Key findings count
|   +-- Files processed
|   +-- Time/cost
|
+-- Findings by Category
|   +-- Security [3] (click to expand)
|   +-- Performance [2]
|   +-- Code Quality [5]
|
+-- Files Analyzed [47] (click to expand)
|   +-- src/auth/ [8 files]
|   +-- src/db/ [5 files]
|   +-- ...
|
+-- Execution Details (collapsed by default)
    +-- Iteration log
    +-- Token usage breakdown
    +-- Sub-query trace
```

### 4.3 Code Reference Integration

When findings reference specific code:

```markdown
**Issue**: Hardcoded credentials in `src/config/secrets.py:23`

[Click to view in editor] [Show surrounding context]

```python:src/config/secrets.py
21 | # Database configuration
22 | DB_HOST = "localhost"
23 | DB_PASSWORD = "admin123"  # <-- Issue here
24 | DB_PORT = 5432
```

[Apply suggested fix] [Ignore this finding]
```

### 4.4 Export Formats

```
Export Options:
- Markdown report (.md)
- JSON structured data (.json)
- SARIF for security tools (.sarif)
- HTML interactive report (.html)
- Copy to clipboard (summary)
```

---

## 5. Error Messages

### 5.1 Error Taxonomy

| Error Type | User Message | Technical Detail | Recovery Action |
|------------|--------------|------------------|-----------------|
| **Timeout** | "Analysis took too long" | `max_iterations` reached | Suggest smaller scope |
| **API Error** | "Connection issue with AI service" | LM provider error | Retry with backoff |
| **Code Error** | "Error during analysis" | REPL execution error | Show error, continue |
| **Context Error** | "Content too large even for RLM" | Exceeds all limits | Suggest manual chunking |
| **Permission** | "Cannot access some files" | File system error | Show accessible files |
| **Cost Limit** | "Token budget exceeded" | Usage limit hit | Offer to continue |

### 5.2 User-Friendly Error Messages

**Bad (Technical)**:
```
Error: REPLResult(stderr="NameError: name 'undefined_var' is not defined",
       execution_time=0.003)
```

**Good (User-Friendly)**:
```
Analysis Paused - Code Issue

During iteration 5, the analysis encountered an error:
  Variable 'undefined_var' was referenced but not defined.

This happened while processing: src/utils/helpers.py

What would you like to do?
[Skip this file and continue] [Retry this step] [View error details] [Cancel]
```

### 5.3 Error Recovery Flows

```
RLM Error Recovery Flow
=======================

Error Detected
     |
     v
+---------------+
| Classify Error|
+---------------+
     |
     +-- Recoverable? --Yes--> [Auto-retry with backoff]
     |                              |
     No                             |
     |                              v
     v                         Success? --No--> [Notify user, offer options]
[Notify user]                       |
     |                             Yes
     v                              |
[Offer recovery options]            v
     |                         [Continue execution]
     +-- Skip and continue
     +-- Retry step
     +-- Reduce scope
     +-- Cancel with partial results
```

### 5.4 Partial Results Handling

```markdown
## RLM Analysis (Partial)

The analysis was interrupted after processing 32 of 47 files.

### Completed Analysis
[Full results for 32 files...]

### Not Analyzed (15 files)
- src/legacy/*.py - Interrupted before processing
- src/vendor/*.py - Skipped due to errors

### Options
[Resume from where stopped] [Start fresh] [Export partial results]
```

---

## 6. Configuration

### 6.1 User-Configurable Settings

```yaml
# .claude/rlm-config.yaml

# Core settings
rlm:
  # Maximum REPL iterations before forcing completion
  max_iterations: 30

  # Execution environment
  environment: "local"  # "local" | "docker" | "modal"

  # When to automatically suggest RLM
  auto_suggest:
    enabled: true
    min_context_chars: 200000
    min_files: 20

  # Cost controls
  limits:
    max_tokens_per_session: 500000
    max_cost_usd: 1.00
    warn_at_cost_usd: 0.50

  # Model selection
  models:
    root: "claude-sonnet-4-20250514"  # Main orchestrating model
    sub_queries: "claude-sonnet-4-20250514"  # For llm_query() calls

  # Display preferences
  display:
    verbosity: "compact"  # "compact" | "normal" | "verbose"
    show_code_execution: true
    show_sub_queries: false

  # Logging
  logging:
    enabled: true
    directory: ".claude/rlm-logs"
    retain_days: 30
```

### 6.2 Per-Request Overrides

```bash
# Command-line style overrides
/rlm --max-iterations 50 --verbose analyze security patterns

# Natural language overrides
/rlm analyze with extra detail and up to 50 iterations
```

### 6.3 Preset Configurations

```yaml
presets:
  quick:
    max_iterations: 10
    display.verbosity: "compact"

  thorough:
    max_iterations: 50
    display.verbosity: "verbose"

  cost_conscious:
    max_iterations: 15
    limits.max_cost_usd: 0.25
    models.sub_queries: "claude-haiku"

  secure:
    environment: "docker"
    # Fully isolated execution
```

### 6.4 Configuration UI

```
RLM Settings (/rlm-config)
==========================

General
  Max iterations:     [30    ] (recommended: 20-50)
  Environment:        [Local v]
  Auto-suggest RLM:   [X] When context > 200K chars

Cost Controls
  Token budget:       [500,000] per session
  Cost warning at:    $[0.50 ]
  Hard limit at:      $[1.00 ]

Display
  Verbosity:          ( ) Compact  (X) Normal  ( ) Verbose
  Show code blocks:   [X]
  Show sub-queries:   [ ]

[Save] [Reset to Defaults] [Export Config]
```

---

## 7. Example Workflows

### 7.1 Workflow: Codebase Security Audit

```
User: /rlm audit this codebase for security vulnerabilities

Claude Code: Starting RLM security audit...

[Phase 1: Discovery]
> Scanning repository structure...
> Found 156 Python files, 23 JavaScript files
> Estimated context: 2.4M characters

[Phase 2: Analysis Plan]
> Strategy: Analyze by module, aggregate findings
> Modules detected: auth, api, db, utils, frontend
> Estimated iterations: 15-25

[Confirmation]
Proceed with security audit?
- Scope: 179 files across 5 modules
- Estimated time: 5-10 minutes
- Estimated cost: ~$0.45

[Start Audit]

[Phase 3: Execution]
> Iteration 1/25 - Examining project structure...
> Iteration 2/25 - Analyzing auth module (23 files)...
  - login.py: Checking authentication flow
  - passwords.py: Validating hashing methods
  [Sub-query] "Are these password practices secure?"
  [Result] "MD5 detected - CRITICAL vulnerability"
> ...

[Phase 4: Results]

## Security Audit Complete

### Critical Issues (2)
1. **MD5 Password Hashing** - auth/passwords.py:45
   MD5 is cryptographically broken. Use bcrypt or Argon2.

2. **SQL Injection** - db/queries.py:112
   User input directly interpolated into SQL.

### High Issues (5)
...

### Medium Issues (12)
...

### Recommendations
1. Immediately update password hashing
2. Implement parameterized queries
3. Add input validation layer
...

[View Full Report] [Create GitHub Issues] [Export as SARIF]
```

### 7.2 Workflow: Multi-File Refactoring

```
User: /rlm-refactor rename UserService to AuthenticationService everywhere

Claude Code: Analyzing refactoring scope...

[Discovery]
> Searching for "UserService" across codebase...
> Found 47 occurrences in 18 files
> Related identifiers: UserServiceImpl, USER_SERVICE, userService

[Impact Analysis]
Files to modify:
  src/services/user_service.py (rename file)
  src/services/__init__.py (update export)
  src/api/handlers.py (12 references)
  src/tests/test_user_service.py (rename file)
  ... (14 more files)

Related changes:
  - Update import statements
  - Rename test file
  - Update documentation references

[Confirmation]
This will modify 18 files with 47 changes.
[Preview Changes] [Start Refactoring]

[Execution]
> Iteration 1: Analyzing dependency graph...
> Iteration 2: Generating rename plan...
> Iteration 3: Validating no breaking changes...
> Iteration 4: Applying changes to src/services/...
  [Change] user_service.py -> authentication_service.py
  [Change] class UserService -> class AuthenticationService
> Iteration 5: Updating imports in dependent files...
> ...

[Results]

## Refactoring Complete

### Changes Applied
| File | Change Type | Status |
|------|-------------|--------|
| src/services/user_service.py | Renamed to authentication_service.py | OK |
| src/services/__init__.py | Updated export | OK |
| src/api/handlers.py | 12 references updated | OK |
| ... | ... | ... |

### Verification
- All imports resolve correctly
- No circular dependencies introduced
- Test file renamed appropriately

[Run Tests] [View Diff] [Undo All Changes]
```

### 7.3 Workflow: Long Document Q&A

```
User: I've uploaded a 500-page technical specification.
      What are all the API endpoints mentioned and their purposes?

Claude Code: I'll analyze this document using RLM for comprehensive extraction.

[Context Analysis]
> Document size: 1.2M characters
> Structure: 12 major sections, 89 subsections
> Detected: API specification format (OpenAPI-like)

[Strategy]
> Approach: Section-by-section analysis with aggregation
> Estimated iterations: 20
> Sub-queries: ~50 endpoint extractions

[Execution]
> Processing Section 1: Authentication APIs
  [Found] POST /auth/login - User authentication
  [Found] POST /auth/refresh - Token refresh
  [Found] DELETE /auth/logout - Session termination
> Processing Section 2: User Management APIs
  [Found] GET /users - List users
  [Found] POST /users - Create user
  ...

[Results]

## API Endpoints Extracted

### Authentication (4 endpoints)
| Method | Path | Purpose |
|--------|------|---------|
| POST | /auth/login | Authenticate user and issue tokens |
| POST | /auth/refresh | Refresh expired access token |
| DELETE | /auth/logout | Terminate user session |
| POST | /auth/password-reset | Initiate password reset flow |

### User Management (8 endpoints)
...

### Total: 67 endpoints across 12 categories

[Export as OpenAPI] [Generate Client Code] [Ask Follow-up]
```

### 7.4 Workflow: Dependency Analysis

```
User: /rlm-analyze map all the dependencies in this monorepo
      and identify circular dependencies

Claude Code: Starting dependency analysis...

[Discovery]
> Monorepo structure detected
> Packages found: 12
> Total files: 892

[Analysis]
> Iteration 1: Building package graph...
> Iteration 2: Analyzing package: @app/core
  [Import] @app/utils (direct)
  [Import] @app/types (direct)
> Iteration 3: Analyzing package: @app/api
  [Import] @app/core (direct)
  [Import] @app/utils (transitive via core)
> ...
> Iteration 15: Checking for cycles...
  [CYCLE DETECTED] @app/utils -> @app/core -> @app/utils

[Results]

## Dependency Analysis

### Package Graph
```
@app/api
  +-- @app/core
  |     +-- @app/utils
  |     +-- @app/types
  +-- @app/auth
        +-- @app/core (shared)
...
```

### Circular Dependencies (1 found)

**Cycle 1**: @app/utils <-> @app/core
- @app/utils/helpers.ts imports from @app/core/config.ts
- @app/core/bootstrap.ts imports from @app/utils/helpers.ts

**Resolution Suggestions**:
1. Extract shared code to @app/shared
2. Use dependency injection
3. Lazy load the circular import

[View Interactive Graph] [Export as DOT] [Generate Resolution Plan]
```

### 7.5 Workflow: Test Coverage Analysis

```
User: /rlm analyze test coverage gaps - what code paths
      are not being tested?

Claude Code: Analyzing test coverage...

[Phase 1: Test Discovery]
> Found 234 test files
> Test frameworks: pytest, jest
> Coverage data: Loaded from coverage.json

[Phase 2: Code-Test Mapping]
> Mapping source files to test files...
> Analyzing tested vs untested functions...

[Phase 3: Gap Analysis]
> Iteration 5: Analyzing src/auth/...
  [Gap] login_with_sso() - No test coverage
  [Gap] refresh_token() - Partial coverage (happy path only)
> Iteration 6: Analyzing src/api/...
  [Gap] handle_webhook() - No test coverage
  [Gap] rate_limit_check() - No error path testing
> ...

[Results]

## Test Coverage Gap Analysis

### Coverage Summary
- Overall coverage: 73%
- Functions with no coverage: 45
- Functions with partial coverage: 89

### Critical Gaps (Untested Core Functions)

| Function | File | Risk Level |
|----------|------|------------|
| login_with_sso() | auth/sso.py | HIGH |
| process_payment() | billing/payments.py | CRITICAL |
| decrypt_secrets() | security/crypto.py | CRITICAL |

### Missing Test Scenarios

1. **Error Handling** - 67 functions lack error path tests
2. **Edge Cases** - 34 functions lack boundary testing
3. **Integration** - 12 API endpoints lack integration tests

### Generated Test Stubs
[Generate tests for critical gaps] [Export gap report]
```

---

## 8. Implementation: UX-Focused Steps

### 8.1 Phase 1: Core Experience (Week 1-2)

| Task | Description | UX Impact |
|------|-------------|-----------|
| Progress streaming | Real-time updates during RLM execution | Users see activity, not just a spinner |
| Result formatting | Markdown/structured output rendering | Clear, actionable results |
| Basic slash commands | `/rlm`, `/rlm-status`, `/rlm-cancel` | Discoverability and control |
| Error handling | User-friendly error messages with recovery | Reduced frustration |

### 8.2 Phase 2: Enhanced Experience (Week 3-4)

| Task | Description | UX Impact |
|------|-------------|-----------|
| Auto-detection | Suggest RLM for large contexts | Seamless activation |
| Configuration UI | Settings panel for RLM options | User customization |
| Result navigation | Expandable/collapsible result sections | Managing complex output |
| Cost estimation | Show estimated cost before execution | Informed decisions |

### 8.3 Phase 3: Advanced Features (Week 5-6)

| Task | Description | UX Impact |
|------|-------------|-----------|
| Specialized commands | `/rlm-refactor`, `/rlm-review`, etc. | Task-specific optimization |
| Export options | Multiple output formats | Integration with other tools |
| Partial results | Handle interruptions gracefully | Never lose work |
| Preset configurations | Quick access to common settings | Faster workflows |

### 8.4 UI Component Requirements

```typescript
// Required UI Components

interface RLMProgressPanel {
  phase: 'init' | 'loading' | 'iterating' | 'aggregating' | 'complete';
  iteration: { current: number; max: number };
  currentFile?: string;
  currentAction?: string;
  subQueries: { completed: number; inProgress: number; pending: number };
  tokenUsage: { input: number; output: number };
  elapsedTime: number;
  recentActivity: ActivityItem[];
}

interface RLMResultView {
  summary: ResultSummary;
  findings: FindingCategory[];
  filesProcessed: FileResult[];
  executionStats: ExecutionStats;
  expandedSections: Set<string>;
}

interface RLMConfigPanel {
  maxIterations: number;
  environment: 'local' | 'docker' | 'modal';
  verbosity: 'compact' | 'normal' | 'verbose';
  costLimits: CostLimits;
  presets: Preset[];
}
```

---

## 9. Accessibility

### 9.1 Non-Technical User Considerations

**Language Simplification**:
| Technical Term | User-Friendly Alternative |
|---------------|---------------------------|
| RLM | "Deep Analysis" or "Extended Analysis" |
| Iteration | "Step" or "Pass" |
| Sub-query | "Follow-up question" |
| REPL | "Analysis workspace" |
| Context | "Content being analyzed" |
| Token | "Processing units" |

**Simplified Mode**:
```
[Simple Mode Toggle]

Technical: "RLM completed 15 iterations with 45 sub-queries,
           consuming 89K input tokens..."

Simple:    "Deep analysis complete! I examined your code in 15 passes
           and asked 45 follow-up questions to be thorough."
```

### 9.2 Progressive Disclosure

```
Level 1 (Default): Summary only
  "Found 3 security issues in your codebase."

Level 2 (Click to expand): Findings with context
  "SQL Injection in db/queries.py - Click for details"

Level 3 (Click again): Full technical details
  "Line 45: cursor.execute(f'SELECT... - Parameterize this query"

Level 4 (Advanced view): Execution trace
  [Iteration log, token usage, sub-query details]
```

### 9.3 Guided Workflows

```
First-Time User Flow:
======================

"You're about to use Deep Analysis for the first time!"

Deep Analysis helps Claude examine large codebases or documents
by breaking them into smaller pieces and analyzing each one.

What would you like to analyze?
[My entire codebase] [A specific folder] [An uploaded document]

How thorough should the analysis be?
[Quick scan - 2 min] [Standard - 5 min] [Comprehensive - 10+ min]

[Start Analysis] [Learn more about Deep Analysis]
```

### 9.4 Accessibility Standards

- **Screen reader support**: All progress updates announced
- **Keyboard navigation**: Full control without mouse
- **Color blind friendly**: Status indicated by icons, not just color
- **Reduced motion**: Option to disable animations
- **High contrast**: Support for high contrast themes

---

## 10. Documentation

### 10.1 Documentation Structure

```
docs/
+-- rlm/
    +-- getting-started.md      # Quick start guide
    +-- concepts.md             # What is RLM and when to use it
    +-- commands.md             # All slash commands reference
    +-- configuration.md        # Configuration options
    +-- examples/
    |   +-- security-audit.md
    |   +-- code-refactoring.md
    |   +-- document-analysis.md
    |   +-- dependency-mapping.md
    +-- troubleshooting.md      # Common issues and solutions
    +-- faq.md                  # Frequently asked questions
    +-- advanced/
        +-- custom-prompts.md
        +-- environments.md
        +-- cost-optimization.md
```

### 10.2 Getting Started Guide

```markdown
# Getting Started with RLM in Claude Code

## What is RLM?

RLM (Recursive Language Model) is a powerful feature that allows Claude Code
to analyze content that would normally be too large to process at once.

Think of it like this: Instead of trying to read an entire book at once,
RLM reads it chapter by chapter, takes notes, and then answers your questions
based on the complete understanding.

## When Should You Use RLM?

Use RLM when you need to:
- Analyze your entire codebase
- Process documents longer than 100 pages
- Review large pull requests
- Refactor code across many files

## Your First RLM Command

Try this command in Claude Code:

    /rlm summarize this project's architecture

Claude will analyze your project structure and provide a comprehensive summary.

## What to Expect

1. **Confirmation** - Claude will show you what it plans to analyze
2. **Progress** - You'll see real-time updates as analysis proceeds
3. **Results** - A structured summary with findings and recommendations
```

### 10.3 Troubleshooting Guide

```markdown
# RLM Troubleshooting

## "Analysis is taking too long"

**Cause**: Large codebase or complex analysis

**Solutions**:
1. Reduce scope: `/rlm analyze src/auth/ only`
2. Use quick mode: `/rlm --preset quick analyze...`
3. Increase iterations: `/rlm --max-iterations 50...`

## "Token limit exceeded"

**Cause**: Analysis generated too much output

**Solutions**:
1. Analyze in smaller chunks
2. Use a more focused query
3. Increase token budget in settings

## "Analysis stopped unexpectedly"

**Cause**: Error during processing

**Solutions**:
1. Check `/rlm-status` for details
2. View error in activity log
3. Retry with `/rlm-retry`
```

### 10.4 Interactive Tutorials

```
Tutorial: Your First Security Audit
====================================

Step 1 of 5: Starting the Audit
--------------------------------
Type this command and press Enter:

    /rlm audit security vulnerabilities

[Input field]

[Hint: You can also say "Check my code for security issues"]

---

Step 2 of 5: Understanding the Confirmation
-------------------------------------------
Claude is asking for confirmation. This shows:
- How many files will be analyzed
- Estimated time
- Estimated cost

Click [Start Audit] to proceed.

---

Step 3 of 5: Watching Progress
------------------------------
Notice the progress panel showing:
- Current iteration (step)
- Which file is being analyzed
- Recent findings

[Continue] [Skip to results]
```

### 10.5 Video Content Suggestions

1. **"RLM in 60 Seconds"** - Quick overview video
2. **"Your First RLM Analysis"** - Step-by-step walkthrough
3. **"RLM for Security Teams"** - Domain-specific guide
4. **"Optimizing RLM for Large Codebases"** - Advanced tips
5. **"Understanding RLM Costs"** - Cost management guide

---

## 11. Success Metrics

### 11.1 User Experience Metrics

| Metric | Target | Measurement |
|--------|--------|-------------|
| Time to first successful RLM | < 2 minutes | Track from first /rlm command |
| User understanding rate | > 80% | Survey after first use |
| Feature adoption | 40% of eligible users | Track RLM usage vs large context tasks |
| Task completion rate | > 90% | RLM sessions that complete successfully |
| Error recovery rate | > 70% | Users who continue after error |

### 11.2 Performance Metrics

| Metric | Target | Measurement |
|--------|--------|-------------|
| Progress update latency | < 500ms | Time from event to UI update |
| Result rendering time | < 2s | Time to display final results |
| Configuration load time | < 100ms | Settings panel open time |

---

## 12. Open Questions for User Research

1. What terminology resonates best with non-technical users?
2. How much cost transparency is helpful vs overwhelming?
3. Should auto-activation be opt-in or opt-out by default?
4. What level of progress detail do users actually want?
5. How should we handle interruptions (user closes tab, connection lost)?

---

## Appendix A: Glossary

| Term | Definition |
|------|------------|
| **RLM** | Recursive Language Model - enables handling of very large contexts |
| **Iteration** | One cycle of LLM thinking and code execution |
| **Sub-query** | A nested LLM call made during code execution |
| **REPL** | Read-Eval-Print Loop - the code execution environment |
| **Context** | The content being analyzed (code, documents, etc.) |
| **FINAL()** | The function used to return the final answer |

---

## Appendix B: Command Reference

```
/rlm [query]                    - Start RLM analysis with given query
/rlm-analyze [query]            - Deep analysis mode
/rlm-refactor [description]     - Systematic refactoring
/rlm-review [target]            - Code review mode
/rlm-docs [target]              - Documentation generation
/rlm-status                     - Check current RLM status
/rlm-cancel                     - Cancel running RLM
/rlm-retry                      - Retry last failed RLM
/rlm-config                     - Open configuration panel
/rlm-config --reset             - Reset to defaults
/rlm-config --export            - Export configuration
/rlm --verbose [query]          - Run with verbose output
/rlm --preset [name] [query]    - Run with preset configuration
/rlm --max-iterations N [query] - Override max iterations
```

---

*Document Version: 1.0*
*Agent: 4 of 6*
*Focus: User Experience and Practical Workflows*
*Date: January 2026*
