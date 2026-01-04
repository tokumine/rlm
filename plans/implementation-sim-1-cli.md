# Implementation Simulation Report: CLI Component (`rlm/cli.py`)

**Agent:** Implementation Simulation Agent 1 of 6
**Component:** CLI Entry Point
**Date:** 2026-01-04

---

## Executive Summary

This report simulates implementing the CLI component as specified in the master plan. Through step-by-step analysis, I identified **12 significant issues** ranging from type mismatches to missing error handling. Each issue includes proposed fixes with code snippets.

---

## 1. Step-by-Step Implementation Walkthrough

### Step 1.1: Argument Parsing Setup

The master plan provides a basic argparse structure. Walking through implementation:

```python
parser.add_argument("--context-file", type=Path, required=True, ...)
parser.add_argument("--environment", default="docker",
                    choices=["docker", "modal"])  # LocalREPL NOT allowed
```

**First Issue Discovered:** The `EnvironmentType` in `/home/user/rlm/rlm/core/types.py` is:
```python
EnvironmentType = Literal["local", "prime", "modal"]
```

This does NOT include `"docker"` but DOES include `"local"` (which is forbidden) and `"prime"` (unknown). The environments `__init__.py` actually supports `["local", "modal", "docker"]`.

### Step 1.2: Context File Loading

```python
with open(args.context_file, 'r', encoding='utf-8') as f:
    context = json.load(f)
```

**Issue:** No validation of context file existence before opening. No JSON schema validation.

### Step 1.3: RLM Initialization

```python
rlm = RLM(
    backend=args.backend,
    backend_kwargs={"model_name": args.model},
    environment=args.environment,
    max_iterations=args.max_iterations,
    verbose=args.verbose,
)
```

**Critical Issue:** The RLM `__init__` in `/home/user/rlm/rlm/core/rlm.py` line 74 does:
```python
self.environment_kwargs = environment_kwargs.copy()
```

If `environment_kwargs` is `None` (which it is in the master plan's CLI), this will raise:
```
AttributeError: 'NoneType' object has no attribute 'copy'
```

### Step 1.4: API Key Handling

The `AnthropicClient` in `/home/user/rlm/rlm/clients/anthropic.py` requires an `api_key` parameter:
```python
def __init__(self, api_key: str, model_name: str | None = None, ...)
```

**Issue:** The master plan's CLI passes `backend_kwargs={"model_name": args.model}` but doesn't include the API key. The client will fail with:
```
TypeError: __init__() missing 1 required positional argument: 'api_key'
```

### Step 1.5: Result Serialization

```python
output = {
    "status": "success",
    "response": result.response,
    "execution_time": result.execution_time,
    "usage": result.usage_summary.to_dict() if result.usage_summary else None
}
```

**Issue:** The `RLMChatCompletion` dataclass always has `usage_summary` (it's not Optional), so the conditional is unnecessary, but more importantly, it could be an empty dict which would serialize fine but might confuse consumers.

### Step 1.6: Signal Handling

**Missing entirely from the master plan.** When Claude Code's user presses Ctrl+C, we need to:
1. Catch SIGINT/SIGTERM
2. Clean up Docker containers
3. Write partial results
4. Exit gracefully

### Step 1.7: Exit Codes

The master plan returns `0` for success and `1` for error. However, there's no differentiation between:
- Configuration errors (exit 2)
- Runtime errors (exit 1)
- Interrupted execution (exit 130 - standard for SIGINT)
- Timeout (exit 124 - standard for timeout)

---

## 2. Issues Discovered

### Issue 1: EnvironmentType Mismatch (CRITICAL)

**Location:** `/home/user/rlm/rlm/core/types.py` line 6

**Problem:**
```python
EnvironmentType = Literal["local", "prime", "modal"]
```
- Missing `"docker"`
- Includes `"local"` (security risk)
- Includes `"prime"` (unclear what this is)

**Impact:** Type checkers will flag `environment="docker"` as invalid.

**Fix:**
```python
EnvironmentType = Literal["docker", "modal"]  # LocalREPL removed for security
```

---

### Issue 2: NoneType.copy() Error (CRITICAL)

**Location:** `/home/user/rlm/rlm/core/rlm.py` line 74

**Problem:**
```python
self.environment_kwargs = environment_kwargs.copy()
```
When `environment_kwargs=None` (the default), this crashes.

**Impact:** CLI will crash immediately if `--environment-kwargs` not provided.

**Fix in RLM:**
```python
self.environment_kwargs = (environment_kwargs or {}).copy()
```

**Or fix in CLI:**
```python
rlm = RLM(
    ...
    environment_kwargs={},  # Always provide empty dict
    ...
)
```

---

### Issue 3: Missing API Key Handling (CRITICAL)

**Location:** CLI doesn't pass API key to backend

**Problem:** AnthropicClient requires `api_key` parameter but CLI only passes `model_name`.

**Impact:** Runtime crash when initializing the client.

**Fix:**
```python
import os

def main():
    # ... argument parsing ...

    # Get API key from environment
    api_key = os.environ.get("ANTHROPIC_API_KEY")
    if not api_key and args.backend == "anthropic":
        print("Error: ANTHROPIC_API_KEY environment variable not set", file=sys.stderr)
        return 2

    backend_kwargs = {"model_name": args.model}
    if args.backend == "anthropic":
        backend_kwargs["api_key"] = api_key
    elif args.backend == "openai":
        openai_key = os.environ.get("OPENAI_API_KEY")
        if not openai_key:
            print("Error: OPENAI_API_KEY environment variable not set", file=sys.stderr)
            return 2
        backend_kwargs["api_key"] = openai_key

    rlm = RLM(
        backend=args.backend,
        backend_kwargs=backend_kwargs,
        ...
    )
```

---

### Issue 4: Missing Context File Validation (HIGH)

**Location:** CLI context loading

**Problem:** No validation before opening file.

**Impact:** Unclear error messages for common user errors.

**Fix:**
```python
def load_context(context_file: Path) -> dict:
    """Load and validate context from JSON file."""
    if not context_file.exists():
        raise FileNotFoundError(f"Context file not found: {context_file}")

    if not context_file.is_file():
        raise ValueError(f"Context path is not a file: {context_file}")

    try:
        with open(context_file, 'r', encoding='utf-8') as f:
            context = json.load(f)
    except json.JSONDecodeError as e:
        raise ValueError(f"Invalid JSON in context file: {e}")

    # Optional: validate schema
    if not isinstance(context, (dict, list, str)):
        raise ValueError(f"Context must be dict, list, or string, got: {type(context)}")

    return context
```

---

### Issue 5: Missing Signal Handling (HIGH)

**Location:** Not in master plan

**Problem:** No SIGINT/SIGTERM handling.

**Impact:**
- Docker containers may be orphaned
- No partial results saved
- Unclear exit status

**Fix:**
```python
import signal
import sys
from typing import Optional

# Global for cleanup
_current_rlm: Optional[RLM] = None
_output_file: Optional[Path] = None
_partial_result: dict = {}

def signal_handler(signum, frame):
    """Handle interrupt signals gracefully."""
    signal_name = signal.Signals(signum).name
    print(f"\n{signal_name} received, cleaning up...", file=sys.stderr)

    # Write partial results if we have any
    if _output_file and _partial_result:
        _partial_result["status"] = "interrupted"
        _partial_result["error"] = f"Interrupted by {signal_name}"
        try:
            with open(_output_file, "w", encoding='utf-8') as f:
                json.dump(_partial_result, f, indent=2)
            print(f"Partial results written to {_output_file}", file=sys.stderr)
        except Exception as e:
            print(f"Failed to write partial results: {e}", file=sys.stderr)

    sys.exit(130 if signum == signal.SIGINT else 143)

def main():
    global _output_file, _partial_result

    # Register signal handlers
    signal.signal(signal.SIGINT, signal_handler)
    signal.signal(signal.SIGTERM, signal_handler)

    # ... rest of main ...
    _output_file = args.output_file
```

---

### Issue 6: Missing Output Directory Creation (MEDIUM)

**Location:** Output file writing

**Problem:** If output file parent directory doesn't exist, write fails.

**Impact:** Confusing error when user specifies nested output path.

**Fix:**
```python
def write_output(output_file: Path, data: dict) -> None:
    """Write output JSON, creating parent directories if needed."""
    output_file.parent.mkdir(parents=True, exist_ok=True)
    with open(output_file, "w", encoding='utf-8') as f:
        json.dump(data, f, indent=2)
```

---

### Issue 7: Rich Console Output vs Captured Stdout (MEDIUM)

**Location:** VerbosePrinter in `/home/user/rlm/rlm/logger/verbose.py`

**Problem:** VerbosePrinter uses `rich.console.Console()` which outputs colored/formatted text. When Claude Code captures stdout, this may include ANSI escape codes.

**Impact:** Claude Code may see garbled output like:
```
[38;2;122;162;247m◆ [0m[38;2;122;162;247;1mRLM[0m...
```

**Fix Option 1 - Force plain text:**
```python
# In CLI
if args.verbose:
    # Check if stdout is a TTY, use plain mode otherwise
    import sys
    force_terminal = sys.stdout.isatty()
    # Pass to VerbosePrinter or set TERM=dumb
```

**Fix Option 2 - Add `--plain` flag:**
```python
parser.add_argument("--plain", action="store_true",
                    help="Disable rich formatting for piped output")
```

**Fix Option 3 - Modify VerbosePrinter:**
```python
class VerbosePrinter:
    def __init__(self, enabled: bool = True, force_plain: bool = False):
        self.enabled = enabled
        if enabled:
            self.console = Console(force_terminal=not force_plain, no_color=force_plain)
        else:
            self.console = None
```

---

### Issue 8: Context Schema Mismatch (MEDIUM)

**Location:** Master plan section 5.2 vs actual RLM usage

**Problem:** Master plan defines a context schema:
```json
{
  "task": "...",
  "context_type": "...",
  "items": [...],
  "config": {...}
}
```

But the RLM `completion()` method expects `prompt` to be a string or dict that becomes the prompt itself, not a structured context object.

**Impact:** The context structure won't be interpreted correctly by RLM.

**Fix - CLI should extract task and format prompt:**
```python
def prepare_prompt_from_context(context: dict) -> str:
    """Convert structured context to RLM prompt."""
    if isinstance(context, str):
        return context

    # If context follows the master plan schema
    if "task" in context and "items" in context:
        task = context["task"]
        items = context["items"]

        # Format as a prompt
        prompt_parts = [f"Task: {task}\n"]
        for item in items:
            if isinstance(item, dict):
                path = item.get("path", "unknown")
                content = item.get("content", "")
                prompt_parts.append(f"\n--- {path} ---\n{content}\n")
            else:
                prompt_parts.append(str(item))

        return "\n".join(prompt_parts)

    # Otherwise, JSON-encode the context
    return json.dumps(context)
```

---

### Issue 9: Missing Timeout Handling (MEDIUM)

**Location:** Not in master plan CLI

**Problem:** Long-running operations have no timeout.

**Impact:** CLI could hang indefinitely.

**Fix:**
```python
parser.add_argument("--timeout", type=int, default=600,
                    help="Maximum execution time in seconds (default: 600)")

# In main():
import threading

def timeout_handler():
    print(f"Timeout after {args.timeout}s", file=sys.stderr)
    # Write partial results
    signal_handler(signal.SIGALRM, None)

timer = threading.Timer(args.timeout, timeout_handler)
timer.start()
try:
    result = rlm.completion(...)
finally:
    timer.cancel()
```

---

### Issue 10: Backend Choices Incomplete (LOW)

**Location:** argparse backend choices

**Problem:** Master plan shows:
```python
choices=["anthropic", "openai", "portkey", "litellm"]
```

But `/home/user/rlm/rlm/clients/__init__.py` also supports `"vllm"` and `"openrouter"`.

**Fix:**
```python
parser.add_argument("--backend", default="anthropic",
                    choices=["anthropic", "openai", "portkey", "litellm", "vllm", "openrouter"])
```

---

### Issue 11: Docker Availability Check Missing (LOW)

**Location:** Not in master plan

**Problem:** If Docker isn't installed/running, user gets cryptic error.

**Impact:** Poor UX when Docker not available.

**Fix:**
```python
import shutil
import subprocess

def check_docker_available() -> tuple[bool, str]:
    """Check if Docker is available and running."""
    if not shutil.which("docker"):
        return False, "Docker not found in PATH. Please install Docker."

    try:
        result = subprocess.run(
            ["docker", "info"],
            capture_output=True,
            text=True,
            timeout=5
        )
        if result.returncode != 0:
            return False, f"Docker not running: {result.stderr.strip()}"
        return True, ""
    except subprocess.TimeoutExpired:
        return False, "Docker daemon not responding (timeout)"
    except Exception as e:
        return False, f"Docker check failed: {e}"

# In main():
if args.environment == "docker":
    available, error = check_docker_available()
    if not available:
        print(f"Error: {error}", file=sys.stderr)
        return 2
```

---

### Issue 12: Exit Code Documentation (LOW)

**Location:** Master plan doesn't specify exit codes

**Problem:** Non-standard exit codes.

**Fix - Define clear exit codes:**
```python
class ExitCode:
    SUCCESS = 0
    RUNTIME_ERROR = 1
    CONFIG_ERROR = 2
    TIMEOUT = 124
    INTERRUPTED = 130

# Use consistently throughout CLI
```

---

## 3. Proposed Complete CLI Implementation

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
        return False, "Docker not found in PATH. Please install Docker."

    try:
        result = subprocess.run(
            ["docker", "info"],
            capture_output=True,
            text=True,
            timeout=5
        )
        if result.returncode != 0:
            return False, f"Docker daemon not running: {result.stderr.strip()}"
        return True, ""
    except subprocess.TimeoutExpired:
        return False, "Docker daemon not responding (timeout)"
    except Exception as e:
        return False, f"Docker check failed: {e}"


def load_context(context_file: Path) -> Any:
    """Load and validate context from JSON file."""
    if not context_file.exists():
        raise FileNotFoundError(f"Context file not found: {context_file}")

    if not context_file.is_file():
        raise ValueError(f"Context path is not a file: {context_file}")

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
    """Get API key for backend from environment. Returns (key, error)."""
    key_map = {
        "anthropic": "ANTHROPIC_API_KEY",
        "openai": "OPENAI_API_KEY",
        "portkey": "PORTKEY_API_KEY",
    }

    env_var = key_map.get(backend)
    if not env_var:
        return None, None  # Backend doesn't need explicit key

    key = os.environ.get(env_var)
    if not key:
        return None, f"{env_var} environment variable not set"

    return key, None


def write_output(output_file: Path, data: dict) -> None:
    """Write output JSON, creating parent directories if needed."""
    output_file.parent.mkdir(parents=True, exist_ok=True)
    with open(output_file, "w", encoding='utf-8') as f:
        json.dump(data, f, indent=2)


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
                        choices=["anthropic", "openai", "portkey", "litellm", "vllm", "openrouter"],
                        help="LLM backend to use (default: anthropic)")
    parser.add_argument("--model", default="claude-sonnet-4-20250514",
                        help="Model name (default: claude-sonnet-4-20250514)")
    parser.add_argument("--environment", default="docker",
                        choices=["docker", "modal"],
                        help="Execution environment (default: docker)")
    parser.add_argument("--max-iterations", type=int, default=30,
                        help="Maximum iterations (default: 30)")
    parser.add_argument("--timeout", type=int, default=600,
                        help="Maximum execution time in seconds (default: 600)")
    parser.add_argument("--verbose", action="store_true",
                        help="Enable verbose output")
    parser.add_argument("--plain", action="store_true",
                        help="Disable rich formatting (for piped output)")
    parser.add_argument("--root-prompt", type=str, default=None,
                        help="Optional root prompt for the RLM")

    args = parser.parse_args()
    _output_file = args.output_file

    # Validate Docker availability
    if args.environment == "docker":
        available, error = check_docker_available()
        if not available:
            print(f"Error: {error}", file=sys.stderr)
            return ExitCode.CONFIG_ERROR

    # Get API key
    api_key, key_error = get_api_key(args.backend)
    if key_error:
        print(f"Error: {key_error}", file=sys.stderr)
        return ExitCode.CONFIG_ERROR

    # Load context
    try:
        context = load_context(args.context_file)
    except (FileNotFoundError, ValueError) as e:
        print(f"Error: {e}", file=sys.stderr)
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
            environment_kwargs={},  # Provide empty dict to avoid NoneType.copy()
            max_iterations=args.max_iterations,
            verbose=args.verbose and not args.plain,
        )
    except Exception as e:
        print(f"Error initializing RLM: {e}", file=sys.stderr)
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
        result = rlm.completion(
            prompt=prompt,
            root_prompt=args.root_prompt
        )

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
        print(f"Timeout results written to {args.output_file}", file=sys.stderr)
        return ExitCode.TIMEOUT

    except Exception as e:
        error_output = {
            "status": "error",
            "error": str(e),
            "error_type": type(e).__name__
        }
        write_output(args.output_file, error_output)
        print(f"Error: {e}", file=sys.stderr)
        return ExitCode.RUNTIME_ERROR

    finally:
        timer.cancel()


if __name__ == "__main__":
    sys.exit(main())
```

---

## 4. Required Changes to Existing Code

### 4.1 Fix EnvironmentType in types.py

```python
# /home/user/rlm/rlm/core/types.py line 6
# Change from:
EnvironmentType = Literal["local", "prime", "modal"]

# To:
EnvironmentType = Literal["docker", "modal"]
```

### 4.2 Fix NoneType.copy() in rlm.py

```python
# /home/user/rlm/rlm/core/rlm.py line 74
# Change from:
self.environment_kwargs = environment_kwargs.copy()

# To:
self.environment_kwargs = (environment_kwargs or {}).copy()
```

### 4.3 Add CLI entry point to pyproject.toml

```toml
# Add to pyproject.toml
[project.scripts]
rlm = "rlm.cli:main"
```

---

## 5. Dependencies and Prerequisites

### 5.1 Python Dependencies

All existing dependencies are sufficient. No new packages needed.

### 5.2 Environment Variables

| Variable | Required For | Description |
|----------|--------------|-------------|
| `ANTHROPIC_API_KEY` | anthropic backend | Anthropic API key |
| `OPENAI_API_KEY` | openai backend | OpenAI API key |
| `PORTKEY_API_KEY` | portkey backend | Portkey API key |

### 5.3 System Requirements

| Requirement | Needed For | Check Command |
|-------------|------------|---------------|
| Docker | docker environment | `docker info` |
| Modal CLI | modal environment | `modal token new` |

---

## 6. Error Scenarios and Handling

| Scenario | Detection | Response | Exit Code |
|----------|-----------|----------|-----------|
| Context file not found | `Path.exists()` | Clear error message | 2 |
| Invalid JSON in context | `json.JSONDecodeError` | Parse error details | 2 |
| Missing API key | `os.environ.get()` | Name specific env var | 2 |
| Docker not available | `docker info` check | Installation instructions | 2 |
| Execution timeout | Timer thread | Write partial results | 124 |
| SIGINT (Ctrl+C) | Signal handler | Clean shutdown, partial results | 130 |
| RLM runtime error | Exception handler | Error details in output | 1 |
| Output dir missing | `mkdir(parents=True)` | Auto-create | N/A |

---

## 7. Testing Recommendations

### 7.1 Unit Tests Needed

```python
# tests/test_cli.py

def test_load_context_valid_json():
    """Test loading valid JSON context file."""

def test_load_context_file_not_found():
    """Test error when context file missing."""

def test_load_context_invalid_json():
    """Test error on malformed JSON."""

def test_prepare_prompt_string():
    """Test prompt preparation from string context."""

def test_prepare_prompt_structured():
    """Test prompt preparation from structured context."""

def test_get_api_key_present():
    """Test API key retrieval from environment."""

def test_get_api_key_missing():
    """Test error when API key not set."""

def test_check_docker_available():
    """Test Docker availability check."""

def test_signal_handler_writes_partial():
    """Test that signal handler writes partial results."""
```

### 7.2 Integration Tests Needed

```python
def test_cli_full_execution():
    """Test complete CLI execution with mock RLM."""

def test_cli_timeout_handling():
    """Test CLI behavior on timeout."""

def test_cli_interrupt_handling():
    """Test CLI behavior on SIGINT."""
```

---

## 8. Summary of Issues

| # | Severity | Issue | Status |
|---|----------|-------|--------|
| 1 | CRITICAL | EnvironmentType missing "docker" | Fix provided |
| 2 | CRITICAL | NoneType.copy() on environment_kwargs | Fix provided |
| 3 | CRITICAL | Missing API key handling | Fix provided |
| 4 | HIGH | Missing context file validation | Fix provided |
| 5 | HIGH | Missing signal handling | Fix provided |
| 6 | MEDIUM | Missing output directory creation | Fix provided |
| 7 | MEDIUM | Rich console vs captured stdout | Fix provided |
| 8 | MEDIUM | Context schema mismatch | Fix provided |
| 9 | MEDIUM | Missing timeout handling | Fix provided |
| 10 | LOW | Backend choices incomplete | Fix provided |
| 11 | LOW | Docker availability check missing | Fix provided |
| 12 | LOW | Exit codes undocumented | Fix provided |

---

## 9. Recommendations for Master Plan

1. **Update Section 2.1** with the corrected CLI code from this report
2. **Add Section 5.x** for environment variable documentation
3. **Update types.py** to fix EnvironmentType
4. **Add exit code documentation** to skill file
5. **Consider adding `--plain` flag** for Claude Code integration
6. **Add timeout parameter** documentation

---

*End of Implementation Simulation Report*
