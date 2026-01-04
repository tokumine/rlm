# Master Plan: RLM Integration into Claude Code as a Skill

**Synthesized from 6 independent design plans + 6 critical reviews**
**Date:** 2026-01-04

---

## Executive Summary

This master plan integrates RLM (Recursive Language Models) into Claude Code as a skill, enabling near-infinite context processing through recursive decomposition. After comprehensive analysis from multiple perspectives (architecture, security, UX, technical implementation, agent architecture), we recommend a **CLI-based integration** approach that leverages RLM as an external Python process orchestrated by Claude Code via Bash.

**Key Insight:** Claude Code is a single-agent system with tool access (Bash, Read, Glob, etc.) but **no subagent spawning capability**. Many initial designs incorrectly assumed a "Task tool" for spawning agents - this does not exist. The integration must work within Claude Code's actual architecture.

---

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Core Components](#2-core-components)
3. [Security Model](#3-security-model)
4. [User Experience](#4-user-experience)
5. [Implementation Details](#5-implementation-details)
6. [Agreements Across Plans](#6-agreements-across-plans)
7. [Disagreements and Resolutions](#7-disagreements-and-resolutions)
8. [Identified Risks and Mitigations](#8-identified-risks-and-mitigations)
9. [Implementation Timeline](#9-implementation-timeline)
10. [Success Criteria](#10-success-criteria)

---

## 1. Architecture Overview

### 1.1 High-Level Design

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│  Claude Code Session                                                             │
│                                                                                  │
│    User: "Analyze this large codebase for security issues"                      │
│                                                                                  │
│    ┌─────────────────────────────────────────────────────────────────────────┐  │
│    │  Claude Code Agent (with RLM skill loaded)                              │  │
│    │                                                                         │  │
│    │  1. Assess: Is this a large context / decomposable task?               │  │
│    │     └── YES: Prepare context, invoke RLM                               │  │
│    │     └── NO: Process directly with Claude Code tools                    │  │
│    │                                                                         │  │
│    │  2. Prepare context file (JSON)                                        │  │
│    │  3. Invoke RLM via Bash:                                               │  │
│    │     $ python -m rlm.cli --context /tmp/ctx.json --output /tmp/out.json │  │
│    │  4. Stream RLM output to user                                          │  │
│    │  5. Read results and present to user                                   │  │
│    └─────────────────────────────────────────────────────────────────────────┘  │
│                                        │                                         │
│                                        ▼                                         │
│  ┌─────────────────────────────────────────────────────────────────────────────┐│
│  │  RLM Process (separate Python process)                                      ││
│  │                                                                             ││
│  │  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐                  ││
│  │  │ RLM Core     │───►│ LMHandler    │───►│ Anthropic    │                  ││
│  │  │ (rlm.py)     │    │ (socket srv) │    │ API Client   │                  ││
│  │  │              │    │              │    │              │                  ││
│  │  │ - Iteration  │    │ - Routes LLM │    │ - Makes API  │                  ││
│  │  │   loop       │    │   requests   │    │   calls      │                  ││
│  │  │ - Code exec  │    │              │    │              │                  ││
│  │  └──────────────┘    └──────────────┘    └──────────────┘                  ││
│  │         │                                                                   ││
│  │         ▼                                                                   ││
│  │  ┌──────────────┐                                                          ││
│  │  │ Docker/Modal │  Sandboxed code execution                                ││
│  │  │ Environment  │  (NEVER use LocalREPL in production)                     ││
│  │  └──────────────┘                                                          ││
│  └─────────────────────────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Key Architectural Decisions

| Decision | Rationale | Source |
|----------|-----------|--------|
| **CLI-based invocation** | Claude Code can only invoke external processes via Bash; no programmatic SDK | Agent 1, 6 reviews |
| **File-based context passing** | Prevents injection attacks, enables large contexts | Agent 3 review |
| **Docker/Modal default environment** | LocalREPL has critical security vulnerabilities | Agent 3 review |
| **Skill as guidance, not trigger** | Claude Code skills are instructional prompts, not auto-activating modules | Agent 4 review |
| **JSON-only state serialization** | dill/pickle allows arbitrary code execution | Agent 3 review |

---

## 2. Core Components

### 2.1 CLI Entry Point (`rlm/cli.py`)

```python
#!/usr/bin/env python3
"""
CLI interface for RLM, designed for invocation from Claude Code.
"""

import argparse
import json
import sys
from pathlib import Path

from rlm import RLM


def main():
    parser = argparse.ArgumentParser(description="Run RLM on a context")
    parser.add_argument("--context-file", type=Path, required=True,
                        help="JSON file containing context")
    parser.add_argument("--output-file", type=Path, required=True,
                        help="JSON file for results")
    parser.add_argument("--backend", default="anthropic",
                        choices=["anthropic", "openai", "portkey", "litellm"])
    parser.add_argument("--model", default="claude-sonnet-4-20250514")
    parser.add_argument("--environment", default="docker",
                        choices=["docker", "modal"])  # LocalREPL NOT allowed
    parser.add_argument("--max-iterations", type=int, default=30)
    parser.add_argument("--verbose", action="store_true")
    parser.add_argument("--root-prompt", type=str, default=None)

    args = parser.parse_args()

    # Load context from file (NOT string interpolation)
    with open(args.context_file, 'r', encoding='utf-8') as f:
        context = json.load(f)

    # Initialize RLM with secure defaults
    rlm = RLM(
        backend=args.backend,
        backend_kwargs={"model_name": args.model},
        environment=args.environment,
        max_iterations=args.max_iterations,
        verbose=args.verbose,
    )

    # Run completion
    try:
        result = rlm.completion(
            prompt=json.dumps(context) if isinstance(context, dict) else context,
            root_prompt=args.root_prompt
        )

        # Write results to file (JSON-only, no dill)
        output = {
            "status": "success",
            "response": result.response,
            "execution_time": result.execution_time,
            "usage": result.usage_summary.to_dict() if result.usage_summary else None
        }

        with open(args.output_file, "w", encoding='utf-8') as f:
            json.dump(output, f, indent=2)

        print(f"Results written to {args.output_file}")
        return 0

    except Exception as e:
        error_output = {
            "status": "error",
            "error": str(e),
            "error_type": type(e).__name__
        }
        with open(args.output_file, "w", encoding='utf-8') as f:
            json.dump(error_output, f, indent=2)

        print(f"Error: {e}", file=sys.stderr)
        return 1


if __name__ == "__main__":
    sys.exit(main())
```

### 2.2 Skill File (`.claude/skills/rlm.md`)

```markdown
# RLM (Recursive Language Model) Skill

This skill enables handling of large-context tasks that exceed normal context limits
through recursive decomposition and processing.

## When to Consider Using RLM

Suggest RLM to the user when:
- Their request involves 20+ files or 200K+ characters of content
- They mention "entire codebase", "all files", "comprehensive analysis"
- A previous attempt was limited by context size
- The task requires cross-file understanding (dependencies, patterns, refactoring)
- Processing documents longer than 100K characters

## How to Use RLM

RLM runs as an external Python process that you invoke via Bash.

### Step 1: Prepare Context File

Write the context to a JSON file:

```bash
cat > /tmp/rlm_context.json << 'EOF'
{
  "task": "Find security vulnerabilities in this codebase",
  "files": [
    {"path": "src/auth.py", "content": "...file contents..."},
    {"path": "src/db.py", "content": "...file contents..."}
  ]
}
EOF
```

### Step 2: Invoke RLM

```bash
python -m rlm.cli \
    --context-file /tmp/rlm_context.json \
    --output-file /tmp/rlm_results.json \
    --backend anthropic \
    --model claude-sonnet-4-20250514 \
    --environment docker \
    --max-iterations 30 \
    --verbose
```

### Step 3: Read Results

Use the Read tool to read /tmp/rlm_results.json and present findings to the user.

## Decision Framework

### Use Direct Claude Code Processing When:
- Context fits comfortably in window (< 100K chars)
- Task requires tool access (file search, web research)
- Interactive refinement is needed
- Single-pass analysis is sufficient

### Delegate to RLM When:
- Context exceeds comfortable processing size
- Task requires many parallel LLM calls
- Need persistent state across iterations
- Batch processing of similar items
- Recursive decomposition is natural

## Important Notes

- **Security**: Always use --environment docker or modal (NEVER local)
- **API Key**: Ensure ANTHROPIC_API_KEY is set in environment
- **Cost**: Large contexts may incur significant API costs - estimate before running
- **Time**: Processing may take several minutes for large contexts
- **Progress**: Use --verbose for real-time progress updates
```

### 2.3 Slash Command (`.claude/commands/rlm.md`)

```markdown
# RLM Analysis Command

Invoke RLM to analyze large contexts through recursive decomposition.

## Usage

When you receive this command, follow these steps:

1. **Assess the task**: Understand what the user wants to analyze
2. **Gather context**: Use Glob and Read to collect relevant files
3. **Prepare context file**: Write collected content to JSON
4. **Invoke RLM**: Run via Bash with appropriate parameters
5. **Present results**: Read output file and summarize for user

## Workflow

1. First, scan the workspace to understand scope:
   - Count files matching the target pattern
   - Estimate total content size
   - Determine if RLM is needed (> 20 files or > 100K chars)

2. If RLM is needed, prepare and execute:
   ```bash
   # Write context
   cat > /tmp/rlm_context.json << 'EOF'
   {contents gathered from files}
   EOF

   # Run RLM
   python -m rlm.cli --context-file /tmp/rlm_context.json \
       --output-file /tmp/rlm_results.json --verbose
   ```

3. Present results with structure:
   - Summary of findings
   - Detailed findings by category
   - File locations with line numbers
   - Execution statistics

$ARGUMENTS
```

---

## 3. Security Model

### 3.1 Security Invariants

These conditions MUST always hold:

1. **LocalREPL is NEVER used** - Critical vulnerabilities identified
2. **All code passes AST validation** before execution
3. **State is NEVER serialized with dill/pickle** - JSON only
4. **Context is NEVER loaded via string interpolation** - File-based only
5. **Network is isolated by default** - Docker uses `--network=none`
6. **Resource limits are enforced at container level**
7. **All actions are logged** - Append-only audit trail
8. **Containers run as non-root user**

### 3.2 Environment Security Comparison

| Environment | Risk Level | Use Case | Recommendation |
|-------------|------------|----------|----------------|
| LocalREPL | **CRITICAL** | NEVER USE | Removed from options |
| DockerREPL | LOW (hardened) | Development, testing | Default for local |
| ModalREPL | VERY LOW | Production | Default for cloud |

### 3.3 Docker Hardening Configuration

```python
SECURE_DOCKER_CONFIG = [
    # Resource limits
    "--memory=512m",
    "--memory-swap=512m",
    "--cpus=1.0",
    "--pids-limit=100",

    # Security options
    "--security-opt=no-new-privileges:true",
    "--cap-drop=ALL",

    # User (non-root)
    "--user=1000:1000",

    # Network isolation
    "--network=none",

    # Temp filesystem
    "--tmpfs=/tmp:rw,noexec,nosuid,size=64m",
]
```

### 3.4 Code Validation (AST-based)

```python
BLOCKED_MODULES = {
    'subprocess', 'os.system', 'os.popen', 'pty', 'pexpect',
    'ctypes', 'cffi', 'pdb', 'signal',
    'multiprocessing', 'pickle', 'dill', 'cloudpickle',
}

DANGEROUS_ATTRS = {
    '__class__', '__bases__', '__mro__', '__subclasses__',
    '__code__', '__globals__', '__reduce__',
}
```

---

## 4. User Experience

### 4.1 Interaction Patterns (CLI-Optimized)

**Pattern A: Explicit Slash Command**
```
User: /rlm Analyze all Python files for security issues
```

**Pattern B: Natural Language Detection**
```
User: Review my entire codebase for type hints

Claude Code: This task involves analyzing 47 Python files (~180K chars).
I recommend using RLM for comprehensive analysis.

Options:
  1) Start RLM analysis (recommended)
  2) Analyze a sample of key files directly
  3) Learn more about RLM

Enter choice [1]:
```

### 4.2 Progress Display

```
RLM Analysis in Progress
------------------------
Phase: Analyzing files
Iteration: 7 of 30
Progress: [===========>                    ] 35%

Current file: src/auth/handlers.py
  Status: Examining authentication patterns...

Stats:
  Files processed: 12/47
  Findings so far: 8
  Tokens: 24,500 input / 6,200 output
  Elapsed: 1m 23s

Press Ctrl+C to interrupt
```

### 4.3 Result Presentation

```
================================================================================
                           RLM ANALYSIS COMPLETE
================================================================================

SUMMARY
-------
Scope: 47 files across 8 modules
Time: 3m 42s
Iterations: 12
Estimated cost: ~$0.23

CRITICAL ISSUES (2)
-------------------
1. SQL Injection Risk
   File: src/db/queries.py:45
   Fix: Use parameterized queries

2. Weak Password Hashing
   File: src/auth/passwords.py:12
   Fix: Use bcrypt or argon2

HIGH ISSUES (5)
---------------
[...]

================================================================================
Full report: .claude/rlm-logs/analysis-2026-01-04.json
================================================================================
```

### 4.4 Error Handling

| Error Type | User Message | Recovery |
|------------|--------------|----------|
| Timeout | "Analysis reached maximum iterations" | Offer to continue or adjust scope |
| API Error | "Connection issue with AI service" | Auto-retry with backoff |
| Code Error | "Error during analysis step" | Show error, offer to skip and continue |
| Cost Limit | "Token budget exceeded" | Show partial results |

---

## 5. Implementation Details

### 5.1 File Structure

```
rlm/
├── cli.py                    # NEW: CLI entry point
├── core/
│   └── rlm.py               # EXISTING: No changes needed
├── environments/
│   ├── docker_repl.py       # EXISTING: Add hardening
│   └── modal_repl.py        # EXISTING: No changes needed
├── bridge/                   # OPTIONAL: For advanced integration
│   └── jsonrpc_server.py    # JSON-RPC over stdio
└── validation/               # NEW: Security validation
    ├── code_validator.py    # AST-based validation
    └── sanitizer.py         # Error sanitization

.claude/
├── skills/
│   └── rlm.md               # NEW: Skill guidance file
└── commands/
    ├── rlm.md               # NEW: General RLM command
    ├── rlm-analyze.md       # NEW: Deep analysis preset
    └── rlm-quick.md         # NEW: Fast analysis preset

pyproject.toml               # MODIFY: Add CLI entry point
```

### 5.2 Context File Schema

```json
{
  "task": "High-level description of what to accomplish",
  "context_type": "documents|code|data|mixed",
  "items": [
    {
      "id": "item-1",
      "type": "document|file|chunk",
      "path": "src/auth.py",
      "content": "...file contents..."
    }
  ],
  "config": {
    "max_iterations": 30,
    "environment": "docker",
    "verbose": true
  }
}
```

### 5.3 Results File Schema

```json
{
  "status": "success|partial|error",
  "response": "Final aggregated answer",
  "execution_time": 45.2,
  "iterations_used": 12,
  "usage": {
    "total_input_tokens": 89234,
    "total_output_tokens": 12456
  },
  "item_results": [
    {
      "id": "item-1",
      "status": "success",
      "findings": [...]
    }
  ],
  "error": null
}
```

---

## 6. Agreements Across Plans

All 6 reviewed plans converged on these decisions:

| Topic | Agreement | Confidence |
|-------|-----------|------------|
| **Invocation Method** | CLI via Bash (not programmatic SDK) | HIGH |
| **Skill Role** | Instructional guidance (not auto-activation) | HIGH |
| **Context Passing** | File-based JSON (not string interpolation) | HIGH |
| **State Serialization** | JSON only (no dill/pickle) | HIGH |
| **Default Environment** | Docker or Modal (not LocalREPL) | HIGH |
| **Progress Streaming** | Line-based stdout with VerbosePrinter | MEDIUM |
| **Error Handling** | Graceful degradation with partial results | HIGH |
| **Cost Awareness** | Estimate before execution, track during | MEDIUM |

---

## 7. Disagreements and Resolutions

### 7.1 Simple CLI vs JSON-RPC Bridge

**Agent 1/6 (Simple CLI):**
- Invoke RLM as simple subprocess
- One process per request
- Minimal new code

**Agent 5 (JSON-RPC Bridge):**
- Long-running Python process
- Session persistence across calls
- More complex but more capable

**Resolution:** Start with Simple CLI (Phase 1), add JSON-RPC bridge as optional enhancement (Phase 2) for users needing session persistence.

### 7.2 Microservices vs Library

**Agent 2 (Microservices):**
- Containerized RLM service
- Kubernetes deployment
- Pre-warmed container pools

**All Other Agents (Library):**
- RLM as Python library
- Direct invocation
- Minimal infrastructure

**Resolution:** Use RLM as library. Microservices is over-engineering for a CLI tool.

### 7.3 Auto-Detection vs Explicit Invocation

**Agent 4 (Auto-detection):**
- ML-based task detection
- Automatic RLM suggestions

**Agent 1/3/5/6 (Explicit):**
- User explicitly invokes RLM
- Simple heuristics only

**Resolution:** Explicit invocation only (Phase 1). Simple heuristics for suggestions (Phase 2). No ML-based detection.

### 7.4 Native Agent RLM vs Python RLM

**Agent 6 (Native):**
- Use Claude Code's Task tool for recursive calls
- Agent-as-environment pattern

**All Reviews (Python RLM):**
- Task tool doesn't exist
- Use Python RLM via Bash

**Resolution:** Python RLM only. The "native agent" approach is not possible with Claude Code's current architecture.

---

## 8. Identified Risks and Mitigations

### 8.1 Critical Risks

| Risk | Impact | Likelihood | Mitigation |
|------|--------|------------|------------|
| **LocalREPL sandbox escape** | System compromise | HIGH | Remove LocalREPL as option |
| **dill deserialization attack** | Code execution | HIGH | JSON-only serialization |
| **Context injection** | Arbitrary execution | MEDIUM | File-based context loading |
| **Resource exhaustion (DoS)** | Service disruption | MEDIUM | Container limits, timeouts |

### 8.2 High Risks

| Risk | Impact | Likelihood | Mitigation |
|------|--------|------------|------------|
| **API key leakage** | Account compromise | MEDIUM | Environment variables only |
| **Network exfiltration** | Data theft | LOW | `--network=none` default |
| **Cost overrun** | Budget exceeded | MEDIUM | Token tracking, warnings |
| **Process hang** | Stuck execution | MEDIUM | Timeouts, Ctrl+C handling |

### 8.3 Operational Risks

| Risk | Impact | Likelihood | Mitigation |
|------|--------|------------|------------|
| **User confusion** | Poor adoption | MEDIUM | Clear skill documentation |
| **Docker not installed** | Can't run RLM | MEDIUM | Fall back with warning |
| **Rate limiting** | Failed requests | LOW | Exponential backoff retry |

---

## 9. Implementation Timeline

### Phase 1: Core Integration (Week 1-2)

**Deliverables:**
- `rlm/cli.py` - CLI entry point
- `.claude/skills/rlm.md` - Skill guidance
- `.claude/commands/rlm.md` - Slash command
- Docker hardening applied

**Tasks:**
1. Create CLI with argument parsing
2. Implement file-based context loading
3. Add JSON-only result output
4. Write skill markdown
5. Test with sample contexts

### Phase 2: Security Hardening (Week 2-3)

**Deliverables:**
- AST-based code validator
- Error sanitizer
- Audit logging
- Security test suite

**Tasks:**
1. Implement AST validator
2. Add dill/pickle blocking
3. Harden Docker configuration
4. Create security tests

### Phase 3: UX Polish (Week 3-4)

**Deliverables:**
- Progress streaming
- Error handling
- Cost estimation
- Preset configurations

**Tasks:**
1. Enhance VerbosePrinter for CLI
2. Implement graceful interrupts
3. Add cost tracking
4. Create `/rlm-quick` and `/rlm-thorough` presets

### Phase 4: Optional Enhancements (Week 5+)

**Optional deliverables:**
- JSON-RPC bridge for session persistence
- Process pool for performance
- Result caching

---

## 10. Success Criteria

### 10.1 Functional Requirements

- [ ] `python -m rlm.cli --context file.json --output result.json` works
- [ ] Claude Code can invoke RLM via Bash tool
- [ ] Progress streams in real-time during execution
- [ ] Final answer is returned correctly
- [ ] Errors are handled gracefully with partial results

### 10.2 Security Requirements

- [ ] LocalREPL is not available as an option
- [ ] All code passes AST validation
- [ ] dill/pickle serialization is blocked
- [ ] Context loading uses file-based approach only
- [ ] Docker containers run with hardened config

### 10.3 Performance Requirements

- [ ] CLI starts within 2 seconds
- [ ] First iteration output within 5 seconds
- [ ] Works with contexts up to 10MB
- [ ] Handles 100+ file codebases

### 10.4 UX Requirements

- [ ] Progress updates every iteration
- [ ] Clear error messages with recovery options
- [ ] Results formatted for terminal readability
- [ ] Interrupt (Ctrl+C) shows partial results

---

## Appendix A: Why Not Task Tool / Subagents?

Multiple initial designs assumed Claude Code has a "Task tool" that spawns subagents. This is incorrect.

**Claude Code's actual tools:**
- Bash, Read, Write, Edit, Glob, Grep, WebFetch, WebSearch, NotebookEdit, TodoWrite

**What doesn't exist:**
- Task tool for spawning subagents
- Programmatic agent API
- Parallel agent execution
- Agent-as-environment pattern

**Correct approach:**
- Claude Code is the single orchestrator
- RLM runs as external Python process
- Communication via files (context.json, results.json)
- Claude Code invokes RLM via Bash tool

---

## Appendix B: LocalREPL Vulnerabilities

LocalREPL (`/rlm/environments/local_repl.py`) has critical security issues:

1. **Line 82**: `__import__` in safe builtins - allows importing ANY module
2. **Line 83**: `open` in safe builtins - allows arbitrary file access
3. **Line 272**: `exec()` runs in host process - no isolation
4. **Line 68**: `getattr` allows bypassing blocked builtins

**Trivial bypass:**
```python
().__class__.__bases__[0].__subclasses__()[xxx].__init__.__globals__['__builtins__']['eval']('malicious')
```

**Recommendation:** NEVER use LocalREPL. Always use Docker or Modal.

---

## Appendix C: Quick Reference

### When to Use Direct Claude Code
- [ ] Context < 100K characters
- [ ] Need file search (Glob, Grep)
- [ ] Need web research (WebSearch)
- [ ] Interactive refinement needed

### When to Delegate to RLM
- [ ] Context > 100K characters
- [ ] Many similar items to process
- [ ] Need parallel LLM calls (batched)
- [ ] Recursive decomposition required

### CLI Invocation Template
```bash
# Prepare context
cat > /tmp/ctx.json << 'EOF'
{"task": "...", "items": [...]}
EOF

# Run RLM
python -m rlm.cli \
    --context-file /tmp/ctx.json \
    --output-file /tmp/results.json \
    --environment docker \
    --verbose

# Check results
cat /tmp/results.json
```

---

*End of Master Plan*
