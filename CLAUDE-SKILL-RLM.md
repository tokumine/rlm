# RLM Integration into Claude Code: Complete Implementation Plan

**Synthesized from:**
- 6 independent design plans
- 6 critical reviews
- 1 master plan synthesis
- 6 implementation simulations

**Date:** 2026-01-04

---

## Executive Summary

This document provides a complete, production-ready plan for integrating RLM (Recursive Language Models) into Claude Code as a skill. RLM enables near-infinite context processing by allowing an LLM to recursively call itself through a Python REPL environment.

**Key Architecture Decision:** Claude Code invokes RLM via CLI (Bash tool), NOT through programmatic subagent spawning (which doesn't exist in Claude Code's public interface).

### Critical Findings from Multi-Agent Analysis

| Finding | Source | Impact |
|---------|--------|--------|
| Claude Code has NO Task tool for spawning subagents | Agent 6 Review | Fundamental architecture change |
| LocalREPL has critical security vulnerabilities | Agent 3 Security | NEVER use LocalREPL |
| `docker` not in EnvironmentType but exists in code | Sim 1, Sim 3 | Must fix types.py |
| `__import__` and `open` in _SAFE_BUILTINS | Sim 2 Security | Critical vulnerability |
| dill deeply embedded, can't easily remove | Sim 2, Sim 4 | Accept in isolated containers |
| Bash tool has 2-minute default timeout | Sim 4 E2E | Use background execution |
| No signal handling in CLI | Sim 1, Sim 5 | Add graceful shutdown |

---

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Implementation Components](#2-implementation-components)
3. [Security Model](#3-security-model)
4. [Error Handling](#4-error-handling)
5. [Testing Strategy](#5-testing-strategy)
6. [Implementation Gotchas](#6-implementation-gotchas)
7. [File Changes Required](#7-file-changes-required)
8. [Implementation Timeline](#8-implementation-timeline)

---

## 1. Architecture Overview

### 1.1 How Claude Code Integrates with RLM

```
┌─────────────────────────────────────────────────────────────────────────┐
│  User: "Analyze my entire codebase for security issues"                 │
└───────────────────────────────┬─────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────────┐
│  Claude Code Agent (with RLM skill loaded)                              │
│                                                                         │
│  1. Assess scope: Glob("**/*.py") → 47 files, ~180K chars              │
│  2. Decide: Context too large → Use RLM                                │
│  3. Gather files: Read each file                                       │
│  4. Prepare context: Write to /tmp/rlm_ctx_<timestamp>.json           │
│  5. Invoke RLM:                                                        │
│     Bash("python -m rlm.cli --context-file ... --output-file ...")    │
│  6. Read results: Read("/tmp/rlm_results_<timestamp>.json")           │
│  7. Present to user                                                    │
└───────────────────────────────┬─────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────────┐
│  RLM Python Process (rlm/cli.py)                                        │
│                                                                         │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐                │
│  │ RLM Core    │ ──►│ LMHandler   │ ──►│ Anthropic   │                │
│  │             │    │ (TCP server)│    │ API Client  │                │
│  │ Iteration   │    └─────────────┘    └─────────────┘                │
│  │ Loop        │                                                       │
│  └──────┬──────┘                                                       │
│         │                                                               │
│         ▼                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ Docker Container (sandboxed code execution)                      │   │
│  │   - llm_query() → HTTP proxy → LMHandler                        │   │
│  │   - State persisted with dill (acceptable in isolated container)│   │
│  │   - FINAL(answer) or FINAL_VAR(var) to exit                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Why This Architecture

| Alternative Considered | Why Rejected |
|------------------------|--------------|
| Task tool for spawning subagents | Doesn't exist in Claude Code |
| Microservices/Kubernetes | Over-engineering for CLI tool |
| Python SDK integration | Claude Code invokes tools via Bash |
| LocalREPL for simplicity | Critical security vulnerabilities |
| Native TypeScript RLM | Loses Python REPL flexibility |

---

## 2. Implementation Components

### 2.1 CLI Entry Point (`rlm/cli.py`)

**Status:** NEW FILE REQUIRED

```python
#!/usr/bin/env python3
"""
CLI interface for RLM, designed for invocation from Claude Code.

Exit Codes:
    0 - Success
    1 - Runtime error during execution
    2 - Configuration error (missing API key, invalid arguments)
    124 - Timeout
    130 - Interrupted (SIGINT)
    143 - Terminated (SIGTERM)
"""

import argparse
import json
import os
import shutil
import signal
import subprocess
import sys
import threading
from pathlib import Path
from typing import Any, Optional

from rlm import RLM


class ExitCode:
    SUCCESS = 0
    RUNTIME_ERROR = 1
    CONFIG_ERROR = 2
    TIMEOUT = 124
    INTERRUPTED = 130
    TERMINATED = 143


# Global state for signal handling
_output_file: Optional[Path] = None
_partial_result: dict = {}


def signal_handler(signum, frame):
    """Handle interrupt signals gracefully."""
    signal_name = signal.Signals(signum).name
    print(f"\n{signal_name} received, cleaning up...", file=sys.stderr)

    if _output_file and _partial_result:
        _partial_result["status"] = "interrupted"
        _partial_result["error"] = f"Interrupted by {signal_name}"
        try:
            _output_file.parent.mkdir(parents=True, exist_ok=True)
            with open(_output_file, "w", encoding='utf-8') as f:
                json.dump(_partial_result, f, indent=2)
            print(f"Partial results written to {_output_file}", file=sys.stderr)
        except Exception as e:
            print(f"Failed to write partial results: {e}", file=sys.stderr)

    exit_code = ExitCode.INTERRUPTED if signum == signal.SIGINT else ExitCode.TERMINATED
    sys.exit(exit_code)


def check_docker_available() -> tuple[bool, str]:
    """Check if Docker is available and running."""
    if not shutil.which("docker"):
        return False, (
            "Docker not found in PATH.\n"
            "Install Docker: https://docs.docker.com/get-docker/\n"
            "Or use --environment modal for cloud execution."
        )

    try:
        result = subprocess.run(
            ["docker", "info"],
            capture_output=True,
            text=True,
            timeout=10
        )
        if result.returncode != 0:
            if "permission denied" in result.stderr.lower():
                return False, "Permission denied. Try: sudo usermod -aG docker $USER"
            return False, f"Docker daemon not running: {result.stderr.strip()}"
        return True, ""
    except subprocess.TimeoutExpired:
        return False, "Docker daemon not responding (timeout)"


def validate_context_file(context_file: Path) -> tuple[bool, str]:
    """Validate context file before loading."""
    MAX_SIZE_MB = 50
    MAX_SIZE_BYTES = MAX_SIZE_MB * 1024 * 1024

    if not context_file.exists():
        return False, f"Context file not found: {context_file}"

    if not context_file.is_file():
        return False, f"Context path is not a file: {context_file}"

    file_size = context_file.stat().st_size
    if file_size > MAX_SIZE_BYTES:
        return False, (
            f"Context file too large: {file_size / 1024 / 1024:.1f}MB "
            f"(max: {MAX_SIZE_MB}MB)"
        )

    return True, ""


def load_context(context_file: Path) -> Any:
    """Load and parse JSON context."""
    try:
        with open(context_file, 'r', encoding='utf-8') as f:
            return json.load(f)
    except json.JSONDecodeError as e:
        raise ValueError(f"Invalid JSON in context file: {e}")


def prepare_prompt(context: Any) -> str:
    """Convert context to prompt string for RLM."""
    if isinstance(context, str):
        return context

    # Handle structured context (per master plan schema)
    if isinstance(context, dict) and "task" in context:
        parts = [f"Task: {context['task']}\n"]
        if "items" in context:
            for item in context["items"]:
                if isinstance(item, dict):
                    path = item.get("path", "item")
                    content = item.get("content", "")
                    parts.append(f"\n--- {path} ---\n{content}\n")
                else:
                    parts.append(str(item))
        return "\n".join(parts)

    return json.dumps(context)


def get_api_key(backend: str) -> tuple[Optional[str], Optional[str]]:
    """Get API key for backend from environment."""
    key_map = {
        "anthropic": "ANTHROPIC_API_KEY",
        "openai": "OPENAI_API_KEY",
        "portkey": "PORTKEY_API_KEY",
    }
    env_var = key_map.get(backend)
    if not env_var:
        return None, None

    key = os.environ.get(env_var)
    if not key:
        return None, f"{env_var} environment variable not set"
    return key, None


def write_output(output_file: Path, data: dict) -> None:
    """Write output JSON atomically."""
    import tempfile

    output_file.parent.mkdir(parents=True, exist_ok=True)

    # Write to temp file first for atomicity
    with tempfile.NamedTemporaryFile(
        mode='w',
        dir=output_file.parent,
        suffix='.tmp',
        delete=False
    ) as tmp:
        json.dump(data, tmp, indent=2)
        tmp_path = tmp.name

    os.rename(tmp_path, output_file)


def main() -> int:
    global _output_file, _partial_result

    # Register signal handlers
    signal.signal(signal.SIGINT, signal_handler)
    signal.signal(signal.SIGTERM, signal_handler)

    parser = argparse.ArgumentParser(
        description="Run RLM on a context file",
        formatter_class=argparse.RawDescriptionHelpFormatter,
        epilog="""
Exit Codes:
  0   Success
  1   Runtime error
  2   Configuration error
  124 Timeout
  130 Interrupted (Ctrl+C)
        """
    )
    parser.add_argument("--context-file", type=Path, required=True,
                        help="JSON file containing context")
    parser.add_argument("--output-file", type=Path, required=True,
                        help="JSON file for results")
    parser.add_argument("--backend", default="anthropic",
                        choices=["anthropic", "openai", "portkey", "litellm", "vllm"],
                        help="LLM backend to use")
    parser.add_argument("--model", default="claude-sonnet-4-20250514",
                        help="Model name")
    parser.add_argument("--environment", default="docker",
                        choices=["docker", "modal"],  # NO 'local' - security risk
                        help="Execution environment")
    parser.add_argument("--max-iterations", type=int, default=30,
                        help="Maximum iterations")
    parser.add_argument("--timeout", type=int, default=600,
                        help="Maximum execution time in seconds")
    parser.add_argument("--verbose", action="store_true",
                        help="Enable verbose output")
    parser.add_argument("--plain", action="store_true",
                        help="Disable rich formatting for piped output")
    parser.add_argument("--root-prompt", type=str, default=None,
                        help="Optional root prompt for the RLM")

    args = parser.parse_args()
    _output_file = args.output_file

    # Validate Docker if using docker environment
    if args.environment == "docker":
        available, error = check_docker_available()
        if not available:
            print(f"Error: {error}", file=sys.stderr)
            write_output(args.output_file, {"status": "error", "error": error})
            return ExitCode.CONFIG_ERROR

    # Validate context file
    valid, error = validate_context_file(args.context_file)
    if not valid:
        print(f"Error: {error}", file=sys.stderr)
        write_output(args.output_file, {"status": "error", "error": error})
        return ExitCode.CONFIG_ERROR

    # Get API key
    api_key, key_error = get_api_key(args.backend)
    if key_error:
        print(f"Error: {key_error}", file=sys.stderr)
        write_output(args.output_file, {"status": "error", "error": key_error})
        return ExitCode.CONFIG_ERROR

    # Load context
    try:
        context = load_context(args.context_file)
    except (FileNotFoundError, ValueError) as e:
        print(f"Error: {e}", file=sys.stderr)
        write_output(args.output_file, {"status": "error", "error": str(e)})
        return ExitCode.CONFIG_ERROR

    # Build backend kwargs
    backend_kwargs = {"model_name": args.model}
    if api_key:
        backend_kwargs["api_key"] = api_key

    # Prepare prompt
    prompt = prepare_prompt(context)

    # Initialize RLM
    try:
        rlm = RLM(
            backend=args.backend,
            backend_kwargs=backend_kwargs,
            environment=args.environment,
            environment_kwargs={},  # Avoid NoneType.copy() error
            max_iterations=args.max_iterations,
            verbose=args.verbose and not args.plain,
        )
    except Exception as e:
        print(f"Error initializing RLM: {e}", file=sys.stderr)
        write_output(args.output_file, {
            "status": "error",
            "error": str(e),
            "error_type": type(e).__name__
        })
        return ExitCode.CONFIG_ERROR

    # Set up timeout
    timeout_event = threading.Event()

    def timeout_handler():
        timeout_event.set()
        print(f"\nTimeout after {args.timeout}s", file=sys.stderr)

    timer = threading.Timer(args.timeout, timeout_handler)
    timer.start()

    # Run completion
    try:
        result = rlm.completion(prompt=prompt, root_prompt=args.root_prompt)

        if timeout_event.is_set():
            raise TimeoutError("Execution exceeded time limit")

        # Write success result
        output = {
            "status": "success",
            "response": result.response,
            "execution_time": result.execution_time,
            "usage": result.usage_summary.to_dict() if result.usage_summary else None
        }
        write_output(args.output_file, output)
        print(f"Results written to {args.output_file}")
        return ExitCode.SUCCESS

    except TimeoutError:
        output = {
            "status": "timeout",
            "error": f"Execution exceeded {args.timeout}s time limit",
            "partial_result": _partial_result.get("response")
        }
        write_output(args.output_file, output)
        return ExitCode.TIMEOUT

    except Exception as e:
        output = {
            "status": "error",
            "error": str(e),
            "error_type": type(e).__name__
        }
        write_output(args.output_file, output)
        print(f"Error: {e}", file=sys.stderr)
        return ExitCode.RUNTIME_ERROR

    finally:
        timer.cancel()


if __name__ == "__main__":
    sys.exit(main())
```

### 2.2 Skill File (`.claude/skills/rlm.md`)

**Status:** NEW FILE REQUIRED

```markdown
# RLM (Recursive Language Model) Skill

This skill enables handling of large-context tasks through recursive LLM processing.

## Prerequisites

Before using RLM, verify:

1. **RLM installed:** `python -c "from rlm import RLM; print('OK')"`
2. **Docker running:** `docker info > /dev/null 2>&1 && echo "OK"`
3. **API key set:** `[ -n "$ANTHROPIC_API_KEY" ] && echo "OK"`

If Docker unavailable, use `--environment modal` instead.

## When to Use RLM

**Suggest RLM when:**
- Context exceeds 100K characters OR 20+ files
- User mentions "entire codebase", "all files", "comprehensive analysis"
- Task requires cross-file understanding

**Do NOT use RLM when:**
- Simple search (use Grep/Glob)
- Single file analysis (use Read directly)
- Task requires file editing (use Edit tool)
- Interactive refinement needed

## How to Use RLM

### Step 1: Assess Scope
```bash
find . -name "*.py" -type f | wc -l
find . -name "*.py" -type f -exec wc -c {} + | tail -1
```

### Step 2: Prepare Context (use Write tool, NOT heredoc)

Use the Write tool to create a JSON file:
```json
{
  "task": "Description of analysis goal",
  "items": [
    {"id": "file-1", "path": "src/auth.py", "content": "..."}
  ]
}
```

### Step 3: Invoke RLM
```bash
CONTEXT_FILE="/tmp/rlm_ctx_$(date +%s).json"
OUTPUT_FILE="/tmp/rlm_out_$(date +%s).json"

python -m rlm.cli \
    --context-file "$CONTEXT_FILE" \
    --output-file "$OUTPUT_FILE" \
    --backend anthropic \
    --environment docker \
    --max-iterations 30 \
    --verbose
```

### Step 4: Read Results
Use Read tool on the output file and present findings to user.

## Error Handling

| Error | Cause | Recovery |
|-------|-------|----------|
| `docker: command not found` | Docker not installed | Use `--environment modal` |
| `ANTHROPIC_API_KEY not set` | Missing API key | Set environment variable |
| `Context file too large` | >50MB context | Split into smaller chunks |
| `Max iterations reached` | Task too complex | Increase --max-iterations |
```

### 2.3 Slash Command (`.claude/commands/rlm.md`)

**Status:** NEW FILE REQUIRED

```markdown
# RLM Analysis Command

Invoke RLM for comprehensive analysis of large contexts.

## Workflow

1. **Verify RLM is available:**
   ```bash
   python -c "from rlm import RLM; print('RLM available')"
   ```

2. **Assess scope** of the request - count files and estimate size

3. **If appropriate for RLM** (>20 files or >100K chars):
   - Gather files using Glob and Read
   - Create context JSON using Write tool
   - Run RLM via Bash
   - Read and present results

4. **If NOT appropriate for RLM:**
   - Inform user and suggest direct tools (Grep, Glob, Read)

## Important Notes

- Use unique timestamps in file paths to avoid collisions
- Use Write tool (not heredoc) for context files
- Always use `--environment docker` or `--environment modal`
- NEVER use `--environment local` (security risk)

$ARGUMENTS
```

---

## 3. Security Model

### 3.1 Security Invariants (MUST ALWAYS HOLD)

| Invariant | Enforcement | Source |
|-----------|-------------|--------|
| LocalREPL is NEVER used | Remove from CLI choices, warn on import | Sim 2 |
| Context loaded from files only | No string interpolation | Sim 2 |
| Docker containers run as non-root | `--user=1000:1000` | Sim 2 |
| Network isolated by default | `--network=none` with proxy exception | Sim 2 |
| Resource limits enforced | `--memory=512m --cpus=1.0` | Sim 2 |

### 3.2 LocalREPL Vulnerabilities (DO NOT USE)

**Critical issues in `/rlm/environments/local_repl.py`:**

| Line | Vulnerability | Impact |
|------|---------------|--------|
| 82 | `__import__` in _SAFE_BUILTINS | Import ANY module |
| 83 | `open` in _SAFE_BUILTINS | Arbitrary file access |
| 68 | `getattr` in _SAFE_BUILTINS | Bypass restrictions |
| 272 | `exec()` in host process | No isolation |

**Trivial bypass:**
```python
().__class__.__bases__[0].__subclasses__()[xxx].__init__.__globals__['__builtins__']['eval']('...')
```

### 3.3 Docker Hardening Configuration

```python
HARDENED_DOCKER_CONFIG = [
    "--memory=512m",
    "--memory-swap=512m",
    "--cpus=1.0",
    "--pids-limit=100",
    "--security-opt=no-new-privileges:true",
    "--cap-drop=ALL",
    "--user=1000:1000",
    "--tmpfs=/tmp:rw,noexec,nosuid,size=64m",
]
```

### 3.4 dill/pickle Decision

**Finding:** dill is deeply embedded in DockerREPL and ModalREPL for state persistence across code executions.

**Decision:** Accept dill in isolated containers because:
1. Container can already execute arbitrary code
2. dill attack surface is the container, not the host
3. Removing dill breaks lambda/function persistence
4. JSON-only alternative loses significant functionality

---

## 4. Error Handling

### 4.1 Error Scenarios and Mitigations

| Scenario | Current Behavior | Mitigation | Priority |
|----------|------------------|------------|----------|
| Process crash | Orphaned containers | Container tracking file | P1 |
| API rate limits | Immediate failure | Exponential backoff retry | P1 |
| Context too large | OOM crash | Size validation (50MB max) | P1 |
| Ctrl+C interrupt | Lost results | Signal handler with partial save | P1 |
| Docker not installed | Cryptic error | Pre-flight check with guidance | P2 |
| Disk full | Data loss | Atomic writes + space check | P2 |
| Network drops | No retry | Connection health monitoring | P2 |

### 4.2 Container Cleanup Strategy

```python
# Track container ID for crash recovery
CONTAINER_TRACKING_FILE = f"/tmp/rlm_container_{os.getpid()}.id"

def register_container(container_id: str):
    with open(CONTAINER_TRACKING_FILE, 'w') as f:
        f.write(container_id)

def cleanup_orphaned_containers():
    """Run at CLI startup to clean up from previous crashes."""
    for pid_file in glob.glob("/tmp/rlm_container_*.id"):
        try:
            with open(pid_file) as f:
                container_id = f.read().strip()
            # Check if parent process still running
            pid = int(pid_file.split('_')[-1].replace('.id', ''))
            try:
                os.kill(pid, 0)
            except OSError:
                # Process gone, cleanup container
                subprocess.run(["docker", "stop", container_id], capture_output=True)
                os.unlink(pid_file)
        except Exception:
            pass
```

### 4.3 API Retry with Backoff

```python
import time
import functools

def with_retry(max_retries=5, base_delay=2.0):
    """Decorator for retrying API calls with exponential backoff."""
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(max_retries + 1):
                try:
                    return func(*args, **kwargs)
                except (anthropic.RateLimitError, anthropic.APIConnectionError) as e:
                    if attempt == max_retries:
                        raise
                    delay = base_delay * (2 ** attempt)
                    print(f"Rate limited. Retrying in {delay:.1f}s...")
                    time.sleep(delay)
        return wrapper
    return decorator
```

---

## 5. Testing Strategy

### 5.1 Test Pyramid

```
                  ┌─────────────────┐
                  │  E2E Tests      │  ← Real API (nightly only)
                  └────────┬────────┘
                           │
                  ┌────────┴────────┐
                  │ Integration     │  ← Docker + MockLM (CI/CD)
                  └────────┬────────┘
                           │
        ┌──────────────────┴──────────────────┐
        │         Unit Tests                   │  ← Every commit
        └──────────────────────────────────────┘
```

### 5.2 Key Test Categories

| Category | Location | Description |
|----------|----------|-------------|
| CLI Unit Tests | `tests/unit/test_cli.py` | Argument parsing, file I/O |
| Security Tests | `tests/security/` | Sandbox escape, injection |
| Docker Hardening | `tests/integration/test_docker_hardening.py` | Container security |
| E2E Workflow | `tests/e2e/` | Full Claude Code simulation |

### 5.3 MockLM for Testing

```python
class MockLM(BaseLM):
    """Configurable mock LM for testing without API calls."""

    def __init__(self, responses: list[str] = None):
        self._responses = responses or ["FINAL(Mock answer)"]
        self._call_count = 0

    def completion(self, prompt) -> str:
        self._call_count += 1
        idx = min(self._call_count - 1, len(self._responses) - 1)
        return self._responses[idx]
```

---

## 6. Implementation Gotchas

### 6.1 Critical Gotchas (Must Fix)

| ID | Gotcha | Location | Fix |
|----|--------|----------|-----|
| G1 | `EnvironmentType` missing "docker" | `types.py:6` | Add "docker" to Literal |
| G2 | `environment_kwargs.copy()` crashes on None | `rlm.py:74` | Use `(kwargs or {}).copy()` |
| G3 | API key not passed to backend | CLI | Include in `backend_kwargs` |
| G4 | `__import__` in _SAFE_BUILTINS | `local_repl.py:82` | Remove or never use LocalREPL |
| G5 | Bash tool 2-minute timeout | Claude Code | Use `run_in_background=True` |
| G6 | Heredoc breaks with "EOF" in content | Skill file | Use Write tool instead |

### 6.2 High-Priority Gotchas

| ID | Gotcha | Location | Fix |
|----|--------|----------|-----|
| G7 | No signal handler for Ctrl+C | CLI | Add SIGINT/SIGTERM handlers |
| G8 | Output file not written on early crash | CLI | Use try/finally |
| G9 | Container orphaned on process kill | DockerREPL | Track container ID in file |
| G10 | Verbose output has ANSI codes | VerbosePrinter | Add `--plain` flag |
| G11 | Context schema mismatch | CLI | Convert structured context to prompt |
| G12 | No Docker availability check | CLI | Pre-flight check with helpful message |

### 6.3 Medium-Priority Gotchas

| ID | Gotcha | Location | Fix |
|----|--------|----------|-----|
| G13 | Temp file path collisions | Skill | Use timestamps in paths |
| G14 | Result truncation loses findings | `parsing.py` | Preserve structured data |
| G15 | Inconsistent thresholds (100K vs 200K) | Skill docs | Standardize on 100K chars |
| G16 | No cost estimation | Skill | Add formula: `(chars/4)*iterations*$0.000003` |

---

## 7. File Changes Required

### 7.1 New Files

| File | Purpose |
|------|---------|
| `rlm/cli.py` | CLI entry point for Claude Code |
| `rlm/validation/__init__.py` | Package init |
| `rlm/validation/code_validator.py` | AST-based code validation |
| `rlm/utils/retry.py` | Retry decorator with backoff |
| `.claude/skills/rlm.md` | Skill guidance file |
| `.claude/commands/rlm.md` | Slash command |

### 7.2 Files to Modify

| File | Change |
|------|--------|
| `rlm/core/types.py:6` | Add "docker" to EnvironmentType |
| `rlm/core/rlm.py:74` | Fix `environment_kwargs.copy()` None crash |
| `rlm/environments/docker_repl.py` | Add hardening config, container tracking |
| `rlm/clients/anthropic.py` | Add retry decorator |
| `pyproject.toml` | Add CLI entry point `rlm = "rlm.cli:main"` |

### 7.3 type.py Fix

```python
# rlm/core/types.py line 6
# Change from:
EnvironmentType = Literal["local", "prime", "modal"]

# To:
EnvironmentType = Literal["docker", "modal"]  # "local" removed for security
```

### 7.4 rlm.py Fix

```python
# rlm/core/rlm.py line 74
# Change from:
self.environment_kwargs = environment_kwargs.copy()

# To:
self.environment_kwargs = (environment_kwargs or {}).copy()
```

### 7.5 pyproject.toml Addition

```toml
[project.scripts]
rlm = "rlm.cli:main"
```

---

## 8. Implementation Timeline

### Phase 1: Core Integration (Week 1-2)

- [ ] Create `rlm/cli.py` with all error handling
- [ ] Fix `types.py` EnvironmentType
- [ ] Fix `rlm.py` None crash
- [ ] Create `.claude/skills/rlm.md`
- [ ] Create `.claude/commands/rlm.md`
- [ ] Add CLI entry point to `pyproject.toml`

### Phase 2: Security Hardening (Week 2-3)

- [ ] Apply Docker hardening config
- [ ] Implement container tracking/cleanup
- [ ] Add retry decorator to clients
- [ ] Create AST validator (optional, Docker already isolates)
- [ ] Security test suite

### Phase 3: Polish (Week 3-4)

- [ ] Graceful shutdown with partial results
- [ ] Progress streaming improvements
- [ ] Cost estimation
- [ ] Comprehensive test suite
- [ ] Documentation

---

## Appendix A: Quick Reference

### Invocation Template

```bash
# 1. Prepare context (use Write tool)
CONTEXT_FILE="/tmp/rlm_ctx_$(date +%s).json"
OUTPUT_FILE="/tmp/rlm_out_$(date +%s).json"

# 2. Run RLM
python -m rlm.cli \
    --context-file "$CONTEXT_FILE" \
    --output-file "$OUTPUT_FILE" \
    --backend anthropic \
    --environment docker \
    --max-iterations 30 \
    --verbose

# 3. Read results
cat "$OUTPUT_FILE"
```

### Context File Schema

```json
{
  "task": "High-level description of analysis goal",
  "items": [
    {
      "id": "unique-id",
      "path": "src/file.py",
      "content": "...file contents..."
    }
  ]
}
```

### Result File Schema

```json
{
  "status": "success|partial|error",
  "response": "Final aggregated answer",
  "execution_time": 45.2,
  "usage": {
    "model_usage_summaries": {
      "claude-sonnet-4-20250514": {
        "total_calls": 8,
        "total_input_tokens": 89234,
        "total_output_tokens": 12456
      }
    }
  },
  "error": null
}
```

### Decision Matrix: RLM vs Direct

| Condition | Use RLM | Use Direct |
|-----------|---------|------------|
| Files < 15, chars < 50K | | X |
| Files 15-50, chars 50K-200K | X | |
| Files > 50, chars > 200K | X | |
| Needs file search | | X (Grep/Glob) |
| Needs web research | | X (WebSearch) |
| Needs file editing | | X (Edit tool) |
| Interactive refinement | | X |

---

## Appendix B: All Intermediate Plans

All intermediate plans from the multi-agent synthesis process are stored in:

```
plans/
├── agent1-initial-plan.md      # Design Plan 1
├── agent2-initial-plan.md      # Design Plan 2
├── agent3-initial-plan.md      # Design Plan 3 (Security)
├── agent4-initial-plan.md      # Design Plan 4 (UX)
├── agent5-initial-plan.md      # Design Plan 5 (Technical)
├── agent6-initial-plan.md      # Design Plan 6 (Agent Architecture)
├── agent1-reviewed-plan.md     # Critiqued Plan 1
├── agent2-reviewed-plan.md     # Critiqued Plan 2
├── agent3-reviewed-plan.md     # Critiqued Plan 3
├── agent4-reviewed-plan.md     # Critiqued Plan 4
├── agent5-reviewed-plan.md     # Critiqued Plan 5
├── agent6-reviewed-plan.md     # Critiqued Plan 6
├── MASTER-PLAN.md              # Synthesized Master Plan
├── implementation-sim-1-cli.md     # CLI Implementation Simulation
├── implementation-sim-2-security.md # Security Implementation Simulation
├── implementation-sim-3-skill.md   # Skill Implementation Simulation
├── implementation-sim-4-e2e.md     # E2E Workflow Simulation
├── implementation-sim-5-errors.md  # Error Handling Simulation
└── implementation-sim-6-testing.md # Testing Strategy Simulation
```

---

*Document generated through multi-agent synthesis: 6 design agents + 6 review agents + 6 simulation agents = 18 Opus agent runs*
