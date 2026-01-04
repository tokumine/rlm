# Implementation Simulation Report 5: Error Scenarios and Edge Cases

**Agent:** Implementation Simulation Agent 5 of 6
**Focus:** Error handling, failure modes, edge cases
**Date:** 2026-01-04
**Based on:** MASTER-PLAN.md analysis and codebase review

---

## Executive Summary

This report simulates seven critical error scenarios that can occur during RLM execution when integrated with Claude Code. For each scenario, we trace the error path through the codebase, identify what the user currently sees, and propose improvements with concrete code snippets.

**Key Finding:** The current codebase lacks robust error handling in several critical areas. Most notably:
- No signal handling for graceful shutdown (Ctrl+C)
- No retry logic for API rate limits
- No validation of context file size before loading
- Minimal Docker availability checking
- No cleanup of orphaned containers on crash

---

## Scenario 1: RLM Process Crashes

### 1.1 Error Path Trace

```
User invokes: python -m rlm.cli --context-file ctx.json --output-file out.json
    |
    v
cli.py:main() starts
    |
    v
RLM.__init__() creates instance
    |
    v
RLM.completion() called
    |
    v
_spawn_completion_context() starts Docker container + LMHandler
    |
    v
[CRASH] - Python exception/segfault/kill signal
    |
    v
Docker container continues running (orphaned)
LMHandler socket server continues (thread leak)
Temp directory /tmp/docker_repl_* not cleaned up
Output file not written
```

### 1.2 Current Behavior

**From `/rlm/core/rlm.py` lines 127-133:**
```python
try:
    yield lm_handler, environment
finally:
    # Cleanup
    lm_handler.stop()
    if hasattr(environment, "cleanup"):
        environment.cleanup()
```

**Issues:**
1. If Python crashes (segfault, kill -9), the `finally` block never runs
2. Docker container started in `DockerREPL.setup()` becomes orphaned
3. No PID file or container ID file for recovery
4. No watchdog or health check mechanism

### 1.3 What User Sees

```
$ python -m rlm.cli --context-file ctx.json --output-file out.json
Killed
$ # No output file created
$ docker ps
CONTAINER ID   IMAGE             COMMAND               STATUS
a1b2c3d4e5f6   python:3.11-slim  "tail -f /dev/null"   Up 5 minutes
```

The user gets:
- No output file (partial results lost)
- Silent orphaned container consuming resources
- No indication of what went wrong

### 1.4 Proposed Improvements

**A. Container ID tracking file:**

```python
# In docker_repl.py, after container starts:
import os
import atexit

class DockerREPL(NonIsolatedEnv):
    def setup(self):
        # ... existing code to start container ...
        self.container_id = result.stdout.strip()

        # NEW: Write container ID to tracking file
        self._pid_file = f"/tmp/rlm_container_{os.getpid()}.id"
        with open(self._pid_file, 'w') as f:
            f.write(self.container_id)

        # Register cleanup on normal exit
        atexit.register(self._atexit_cleanup)

    def _atexit_cleanup(self):
        """Cleanup handler for atexit."""
        self.cleanup()
        if hasattr(self, '_pid_file') and os.path.exists(self._pid_file):
            os.unlink(self._pid_file)
```

**B. CLI orphan cleanup on startup:**

```python
# In cli.py, at startup:
import glob
import subprocess

def cleanup_orphaned_containers():
    """Clean up containers from previous crashed runs."""
    for pid_file in glob.glob("/tmp/rlm_container_*.id"):
        try:
            with open(pid_file, 'r') as f:
                container_id = f.read().strip()

            # Check if parent process is still running
            pid = int(pid_file.split('_')[-1].replace('.id', ''))
            try:
                os.kill(pid, 0)  # Process exists
            except OSError:
                # Process gone, cleanup container
                subprocess.run(
                    ["docker", "stop", container_id],
                    capture_output=True, timeout=10
                )
                os.unlink(pid_file)
                print(f"Cleaned up orphaned container: {container_id[:12]}")
        except Exception:
            pass

def main():
    cleanup_orphaned_containers()
    # ... rest of main ...
```

**C. Partial results on crash:**

```python
# In cli.py, wrap main execution:
import signal

class PartialResultsHandler:
    def __init__(self, output_file: Path):
        self.output_file = output_file
        self.partial_results = []

    def add_iteration(self, iteration_data: dict):
        self.partial_results.append(iteration_data)

    def save_partial(self, reason: str):
        output = {
            "status": "partial",
            "error": f"Execution interrupted: {reason}",
            "partial_iterations": self.partial_results,
        }
        with open(self.output_file, "w") as f:
            json.dump(output, f, indent=2)

# Usage in main():
handler = PartialResultsHandler(args.output_file)
signal.signal(signal.SIGTERM, lambda s, f: handler.save_partial("SIGTERM"))
```

---

## Scenario 2: API Rate Limits Hit

### 2.1 Error Path Trace

```
RLM.completion() running iteration loop
    |
    v
_completion_turn() called
    |
    v
lm_handler.completion(prompt) called
    |
    v
AnthropicClient.completion() called
    |
    v
self.client.messages.create(**kwargs)
    |
    v
[EXCEPTION] anthropic.RateLimitError: 429 Too Many Requests
    |
    v
Exception propagates up (no catch)
    |
    v
RLM.completion() try/except catches it
    |
    v
cli.py writes error to output file
```

### 2.2 Current Behavior

**From `/rlm/clients/anthropic.py` lines 44-47:**
```python
response = self.client.messages.create(**kwargs)
self._track_cost(response, model)
return response.content[0].text
```

**Issues:**
1. No retry logic - first 429 fails the entire run
2. No exponential backoff
3. No distinction between temporary rate limits and account-level limits
4. Batched requests (`asyncio.gather`) all fail if one hits rate limit

### 2.3 What User Sees

```
$ python -m rlm.cli --context-file ctx.json --output-file out.json
Error: 429 Too Many Requests
$ cat out.json
{
  "status": "error",
  "error": "429 Too Many Requests",
  "error_type": "RateLimitError"
}
```

All progress lost, even if RLM was on iteration 25 of 30.

### 2.4 Proposed Improvements

**A. Retry decorator with exponential backoff:**

```python
# New file: rlm/utils/retry.py
import time
import functools
from typing import Type
import anthropic

def with_retry(
    max_retries: int = 5,
    base_delay: float = 1.0,
    max_delay: float = 60.0,
    retryable_exceptions: tuple[Type[Exception], ...] = (
        anthropic.RateLimitError,
        anthropic.APIConnectionError,
        anthropic.InternalServerError,
    ),
):
    """Decorator for retrying API calls with exponential backoff."""
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            last_exception = None
            for attempt in range(max_retries + 1):
                try:
                    return func(*args, **kwargs)
                except retryable_exceptions as e:
                    last_exception = e
                    if attempt == max_retries:
                        raise

                    # Calculate delay with jitter
                    delay = min(base_delay * (2 ** attempt), max_delay)
                    jitter = delay * 0.1 * (2 * __import__('random').random() - 1)
                    actual_delay = delay + jitter

                    # Log retry attempt
                    print(f"Rate limited. Retrying in {actual_delay:.1f}s "
                          f"(attempt {attempt + 1}/{max_retries})")
                    time.sleep(actual_delay)

            raise last_exception
        return wrapper
    return decorator
```

**B. Apply to Anthropic client:**

```python
# In anthropic.py:
from rlm.utils.retry import with_retry

class AnthropicClient(BaseLM):
    @with_retry(max_retries=5, base_delay=2.0)
    def completion(self, prompt: str | list[dict[str, Any]], model: str | None = None) -> str:
        messages, system = self._prepare_messages(prompt)
        # ... rest of method
```

**C. Batched request handling with individual retries:**

```python
# In lm_handler.py, modify _handle_batched:
async def _handle_batched_with_retries(
    self, request: LMRequest, handler: "LMHandler"
) -> LMResponse:
    """Handle batched requests with individual retry logic."""
    client = handler.get_client(request.model)
    results = []

    for i, prompt in enumerate(request.prompts):
        for attempt in range(3):
            try:
                content = await client.acompletion(prompt)
                results.append(content)
                break
            except anthropic.RateLimitError:
                if attempt == 2:
                    results.append(f"Error: Rate limit exceeded after retries")
                else:
                    await asyncio.sleep(2 ** attempt)

    # ... rest of method
```

**D. Rate limit status in output:**

```python
# In cli.py output:
output = {
    "status": "success",
    "response": result.response,
    "rate_limit_info": {
        "retries_performed": retry_count,
        "total_delay_seconds": total_retry_delay,
    },
    # ...
}
```

---

## Scenario 3: Context File Too Large

### 3.1 Error Path Trace

```
cli.py:main() parses args
    |
    v
open(args.context_file, 'r') - reads entire file into memory
    |
    v
json.load(f) - parses entire JSON
    |
    v
[SCENARIO A] MemoryError: Not enough memory for 2GB file
    |
    v
[SCENARIO B] File loads but RLM.completion() fails
    |
    v
DockerREPL.load_context() - tries to escape/embed content
    |
    v
[SCENARIO C] Generated Python code exceeds Docker exec limits
```

### 3.2 Current Behavior

**From proposed `cli.py` in MASTER-PLAN.md lines 125-126:**
```python
with open(args.context_file, 'r', encoding='utf-8') as f:
    context = json.load(f)
```

**From `/rlm/environments/docker_repl.py` lines 251-256:**
```python
def load_context(self, context_payload: dict | list | str):
    if isinstance(context_payload, str):
        escaped = context_payload.replace("\\", "\\\\").replace('"""', '\\"\\"\\"')
        self.execute_code(f'context = """{escaped}"""')
    else:
        self.execute_code(f"import json; context = json.loads('{json.dumps(context_payload)}')")
```

**Issues:**
1. No size check before loading file
2. Entire file loaded into memory at once
3. `json.dumps()` duplicates memory usage
4. Docker `exec` has command-line length limits (~2MB on Linux)
5. No streaming for large contexts

### 3.3 What User Sees

```
$ python -m rlm.cli --context-file huge_context.json --output-file out.json
Killed  # OOM killer
```

Or:
```
$ python -m rlm.cli --context-file medium_context.json --output-file out.json
Error: Argument list too long
```

### 3.4 Proposed Improvements

**A. Context size validation in CLI:**

```python
# In cli.py:
import os

MAX_CONTEXT_SIZE_MB = 50  # Configurable limit
MAX_CONTEXT_SIZE_BYTES = MAX_CONTEXT_SIZE_MB * 1024 * 1024

def validate_context_file(context_file: Path) -> None:
    """Validate context file before loading."""
    if not context_file.exists():
        raise FileNotFoundError(f"Context file not found: {context_file}")

    file_size = context_file.stat().st_size

    if file_size > MAX_CONTEXT_SIZE_BYTES:
        raise ValueError(
            f"Context file too large: {file_size / 1024 / 1024:.1f}MB "
            f"(max: {MAX_CONTEXT_SIZE_MB}MB). "
            f"Consider chunking the context or using streaming mode."
        )

    # Warn for large files
    if file_size > MAX_CONTEXT_SIZE_BYTES / 2:
        print(f"Warning: Large context file ({file_size / 1024 / 1024:.1f}MB). "
              f"Processing may be slow.", file=sys.stderr)
```

**B. File-based context passing to Docker:**

```python
# In docker_repl.py:
def load_context(self, context_payload: dict | list | str):
    """Load context via file instead of command line."""
    import json

    # Write context to shared volume
    context_path = os.path.join(self.temp_dir, "context.json")
    with open(context_path, 'w') as f:
        if isinstance(context_payload, str):
            json.dump({"raw": context_payload}, f)
        else:
            json.dump(context_payload, f)

    # Load from file inside container
    load_code = '''
import json
with open("/workspace/context.json", "r") as f:
    _ctx = json.load(f)
context = _ctx.get("raw", _ctx) if isinstance(_ctx.get("raw"), str) else _ctx
'''
    self.execute_code(load_code)
```

**C. Streaming JSON parser for very large files:**

```python
# In cli.py, for contexts > 10MB:
import ijson  # streaming JSON parser

def load_large_context(context_file: Path) -> dict:
    """Stream-parse large JSON files."""
    with open(context_file, 'rb') as f:
        # Parse items array incrementally
        items = []
        for item in ijson.items(f, 'items.item'):
            items.append(item)
            if len(items) % 100 == 0:
                print(f"Loaded {len(items)} items...", file=sys.stderr)

        # Re-read for task (small)
        f.seek(0)
        parser = ijson.parse(f)
        task = None
        for prefix, event, value in parser:
            if prefix == 'task' and event == 'string':
                task = value
                break

        return {"task": task, "items": items}
```

**D. Context chunking helper:**

```python
# New file: rlm/utils/chunking.py
def chunk_context(context: dict, max_chunk_size: int = 10_000_000) -> list[dict]:
    """Split large context into processable chunks."""
    items = context.get("items", [])
    task = context.get("task", "")

    chunks = []
    current_chunk = {"task": task, "items": [], "_chunk_index": 0}
    current_size = len(task)

    for item in items:
        item_size = len(json.dumps(item))
        if current_size + item_size > max_chunk_size and current_chunk["items"]:
            chunks.append(current_chunk)
            current_chunk = {
                "task": task,
                "items": [],
                "_chunk_index": len(chunks)
            }
            current_size = len(task)

        current_chunk["items"].append(item)
        current_size += item_size

    if current_chunk["items"]:
        chunks.append(current_chunk)

    return chunks
```

---

## Scenario 4: Docker Not Installed

### 4.1 Error Path Trace

```
cli.py:main() parses args (--environment docker)
    |
    v
RLM.__init__() stores environment_type="docker"
    |
    v
RLM.completion() called
    |
    v
_spawn_completion_context() called
    |
    v
get_environment("docker", env_kwargs) called
    |
    v
DockerREPL.__init__() called
    |
    v
DockerREPL.setup() called
    |
    v
subprocess.run(["docker", "run", ...])
    |
    v
[EXCEPTION] FileNotFoundError: [Errno 2] No such file: 'docker'
    |
    v
Or: subprocess returns non-zero (Docker daemon not running)
```

### 4.2 Current Behavior

**From `/rlm/environments/docker_repl.py` lines 222-241:**
```python
result = subprocess.run(
    [
        "docker", "run", "-d", "--rm",
        # ...
    ],
    capture_output=True,
    text=True,
)
if result.returncode != 0:
    raise RuntimeError(f"Failed to start container: {result.stderr}")
```

**Issues:**
1. No pre-flight check for Docker installation
2. Error message is cryptic (`Failed to start container: ...`)
3. No fallback suggestion (Modal, etc.)
4. No guidance on how to install Docker

### 4.3 What User Sees

```
$ python -m rlm.cli --context-file ctx.json --output-file out.json --environment docker
Error: [Errno 2] No such file or directory: 'docker'
```

Or:
```
$ python -m rlm.cli --context-file ctx.json --output-file out.json --environment docker
Error: Failed to start container: Cannot connect to the Docker daemon at unix:///var/run/docker.sock. Is the docker daemon running?
```

### 4.4 Proposed Improvements

**A. Docker availability check in CLI:**

```python
# In cli.py:
import shutil
import subprocess

class DockerNotAvailableError(Exception):
    """Raised when Docker is not available."""
    pass

def check_docker_availability() -> tuple[bool, str]:
    """Check if Docker is available and running.

    Returns:
        (is_available, message) tuple
    """
    # Check if docker binary exists
    docker_path = shutil.which("docker")
    if not docker_path:
        return False, (
            "Docker is not installed.\n"
            "Install Docker: https://docs.docker.com/get-docker/\n"
            "Or use --environment modal for cloud execution."
        )

    # Check if daemon is running
    try:
        result = subprocess.run(
            ["docker", "info"],
            capture_output=True,
            text=True,
            timeout=10
        )
        if result.returncode != 0:
            if "permission denied" in result.stderr.lower():
                return False, (
                    "Permission denied accessing Docker.\n"
                    "Try: sudo usermod -aG docker $USER && newgrp docker"
                )
            return False, (
                "Docker daemon is not running.\n"
                "Start it with: sudo systemctl start docker\n"
                "Or: open Docker Desktop"
            )
    except subprocess.TimeoutExpired:
        return False, "Docker daemon not responding (timeout)."

    # Check if we can pull images
    try:
        result = subprocess.run(
            ["docker", "images", "-q", "python:3.11-slim"],
            capture_output=True,
            text=True,
            timeout=5
        )
        if not result.stdout.strip():
            print("Note: Docker image 'python:3.11-slim' not found locally. "
                  "Will be pulled on first run.", file=sys.stderr)
    except Exception:
        pass

    return True, "Docker is available"

# In main():
if args.environment == "docker":
    available, message = check_docker_availability()
    if not available:
        print(f"Error: {message}", file=sys.stderr)

        # Offer alternative
        print("\nAlternative options:", file=sys.stderr)
        print("  1. Install Docker and retry", file=sys.stderr)
        print("  2. Use Modal (cloud): --environment modal", file=sys.stderr)
        sys.exit(1)
```

**B. Environment fallback in skill file:**

```markdown
# In .claude/skills/rlm.md, add section:

## Environment Fallback

If Docker is not available, use Modal (cloud-based):

1. Install Modal: `pip install modal`
2. Authenticate: `modal token new`
3. Use Modal environment: `--environment modal`

Modal provides:
- No local Docker required
- Automatic scaling
- Pre-warmed containers
```

**C. Helpful error message in DockerREPL:**

```python
# In docker_repl.py:
def setup(self):
    """Start the proxy server and Docker container."""
    # Pre-flight checks with helpful messages
    try:
        version_result = subprocess.run(
            ["docker", "version", "--format", "{{.Server.Version}}"],
            capture_output=True,
            text=True,
            timeout=5
        )
        if version_result.returncode != 0:
            raise RuntimeError(
                "Docker daemon is not running.\n"
                "Please start Docker and try again.\n"
                "Alternatively, use --environment modal for cloud execution."
            )
    except FileNotFoundError:
        raise RuntimeError(
            "Docker is not installed.\n"
            "Install from: https://docs.docker.com/get-docker/\n"
            "Alternatively, use --environment modal for cloud execution."
        )

    # ... rest of setup
```

---

## Scenario 5: User Presses Ctrl+C

### 5.1 Error Path Trace

```
RLM.completion() running iteration 15 of 30
    |
    v
User presses Ctrl+C
    |
    v
Python raises KeyboardInterrupt
    |
    v
Exception propagates through:
    - _completion_turn()
    - completion() loop
    - _spawn_completion_context()
    |
    v
finally block in _spawn_completion_context runs:
    - lm_handler.stop()  <- May not complete if interrupted
    - environment.cleanup()  <- May not complete
    |
    v
DockerREPL.cleanup() tries subprocess.run(["docker", "stop", ...])
    |
    v
[PROBLEM] subprocess.run may also be interrupted
    |
    v
Container potentially left running
Output file not written
All progress lost
```

### 5.2 Current Behavior

**Issues:**
1. No signal handler for SIGINT (Ctrl+C)
2. No partial results saved
3. Cleanup may be interrupted before completion
4. No confirmation prompt for interrupt
5. No graceful shutdown period

### 5.3 What User Sees

```
$ python -m rlm.cli --context-file ctx.json --output-file out.json
RLM Analysis in Progress...
Iteration: 15 of 30
^C
Traceback (most recent call last):
  File "cli.py", line 45, in main
    result = rlm.completion(...)
  ...
KeyboardInterrupt
$ # No output file, container may still be running
```

### 5.4 Proposed Improvements

**A. Graceful shutdown handler:**

```python
# In cli.py:
import signal
import threading

class GracefulShutdown:
    """Handle graceful shutdown on Ctrl+C."""

    def __init__(self):
        self.shutdown_requested = False
        self.shutdown_event = threading.Event()
        self.partial_results = []
        self.output_file = None

        # Register signal handlers
        signal.signal(signal.SIGINT, self._handle_sigint)
        signal.signal(signal.SIGTERM, self._handle_sigint)

    def _handle_sigint(self, signum, frame):
        if self.shutdown_requested:
            # Second Ctrl+C: force exit
            print("\nForce exiting...", file=sys.stderr)
            sys.exit(130)

        self.shutdown_requested = True
        print("\n\nShutdown requested. Saving partial results...", file=sys.stderr)
        print("Press Ctrl+C again to force exit.", file=sys.stderr)
        self.shutdown_event.set()

    def should_stop(self) -> bool:
        """Check if shutdown was requested."""
        return self.shutdown_requested

    def add_iteration_result(self, iteration: dict):
        """Store iteration for partial results."""
        self.partial_results.append(iteration)

    def save_partial_results(self, reason: str = "User interrupted"):
        """Save partial results to output file."""
        if not self.output_file:
            return

        output = {
            "status": "partial",
            "error": reason,
            "iterations_completed": len(self.partial_results),
            "partial_results": self.partial_results,
            "message": "Execution was interrupted. Partial results saved."
        }

        try:
            with open(self.output_file, 'w') as f:
                json.dump(output, f, indent=2)
            print(f"Partial results saved to {self.output_file}", file=sys.stderr)
        except Exception as e:
            print(f"Failed to save partial results: {e}", file=sys.stderr)

# Global shutdown handler
shutdown_handler = GracefulShutdown()
```

**B. Integrate with RLM iteration loop:**

```python
# Modified RLM.completion() - conceptual changes needed in rlm.py:
def completion(
    self,
    prompt: str | dict[str, Any],
    root_prompt: str | None = None,
    shutdown_check: callable = None,  # NEW parameter
) -> RLMChatCompletion:
    # ...

    for i in range(self.max_iterations):
        # Check for shutdown request
        if shutdown_check and shutdown_check():
            # Return partial results
            return RLMChatCompletion(
                root_model=self.backend_kwargs.get("model_name", "unknown"),
                prompt=prompt,
                response="[Execution interrupted by user]",
                usage_summary=lm_handler.get_usage_summary(),
                execution_time=time.perf_counter() - time_start,
                status="interrupted",  # NEW field
            )

        # ... rest of iteration
```

**C. Protected cleanup with timeout:**

```python
# In docker_repl.py:
import signal

def cleanup(self):
    """Cleanup with protection against interruption."""
    def cleanup_with_timeout():
        if self.container_id:
            try:
                subprocess.run(
                    ["docker", "stop", self.container_id],
                    capture_output=True,
                    timeout=10  # Don't wait forever
                )
            except subprocess.TimeoutExpired:
                # Force kill if stop times out
                subprocess.run(
                    ["docker", "kill", self.container_id],
                    capture_output=True,
                    timeout=5
                )
            self.container_id = None

        if self.proxy_server:
            self.proxy_server.shutdown()
            self.proxy_server = None

        if os.path.exists(self.temp_dir):
            shutil.rmtree(self.temp_dir, ignore_errors=True)

    # Ignore SIGINT during cleanup
    old_handler = signal.signal(signal.SIGINT, signal.SIG_IGN)
    try:
        cleanup_with_timeout()
    finally:
        signal.signal(signal.SIGINT, old_handler)
```

**D. User feedback during shutdown:**

```python
# In verbose.py, add method:
def print_shutdown_progress(self, stage: str):
    """Print shutdown progress."""
    if not self.enabled:
        return

    stages = {
        "saving": "Saving partial results...",
        "stopping_container": "Stopping Docker container...",
        "closing_connections": "Closing API connections...",
        "complete": "Cleanup complete.",
    }

    message = Text()
    message.append("Shutdown: ", style=STYLE_WARNING)
    message.append(stages.get(stage, stage), style=STYLE_MUTED)
    self.console.print(message)
```

---

## Scenario 6: Disk Full

### 6.1 Error Path Trace

```
RLM running, writing to Docker volume
    |
    v
DockerREPL.execute_code() called
    |
    v
Container tries to write state.dill to /workspace/
    |
    v
[SCENARIO A] Host disk full - volume write fails
    |
    v
Container Python script fails with IOError
    |
    v
Error returned as stderr
    |
    v
[SCENARIO B] cli.py tries to write output file
    |
    v
json.dump() fails with OSError: No space left on device
    |
    v
[SCENARIO C] temp_dir creation fails
    |
    v
tempfile.mkdtemp() raises OSError
```

### 6.2 Current Behavior

**From `/rlm/environments/docker_repl.py` lines 131-138:**
```python
def save_state(s):
    clean = {{k: v for k, v in s.items() if not k.startswith("_")}}
    for k in list(clean.keys()):
        try:
            dill.dumps(clean[k])
        except:
            del clean[k]
    with open(STATE, "wb") as f:
        dill.dump(clean, f)  # <- No error handling for disk full
```

**Issues:**
1. No disk space check before operations
2. No cleanup of old temp directories
3. State file grows unbounded
4. No graceful handling of write failures
5. Output file write can fail, losing all results

### 6.3 What User Sees

```
$ python -m rlm.cli --context-file ctx.json --output-file out.json
Error: [Errno 28] No space left on device: '/tmp/docker_repl_xxx/state.dill'
```

Or:
```
$ python -m rlm.cli --context-file ctx.json --output-file out.json
(runs for 10 minutes, completes successfully internally)
Error: [Errno 28] No space left on device: 'out.json'
$ # Results completely lost!
```

### 6.4 Proposed Improvements

**A. Disk space check before starting:**

```python
# In cli.py:
import shutil

MIN_DISK_SPACE_MB = 500  # Require 500MB free

def check_disk_space(path: str = "/tmp") -> tuple[bool, str]:
    """Check if enough disk space is available."""
    try:
        usage = shutil.disk_usage(path)
        free_mb = usage.free / (1024 * 1024)

        if free_mb < MIN_DISK_SPACE_MB:
            return False, (
                f"Insufficient disk space: {free_mb:.0f}MB free "
                f"(need {MIN_DISK_SPACE_MB}MB).\n"
                f"Free up space in {path} and retry."
            )

        if free_mb < MIN_DISK_SPACE_MB * 2:
            print(f"Warning: Low disk space ({free_mb:.0f}MB free)",
                  file=sys.stderr)

        return True, f"{free_mb:.0f}MB available"

    except OSError as e:
        return False, f"Cannot check disk space: {e}"

# In main():
ok, msg = check_disk_space("/tmp")
if not ok:
    print(f"Error: {msg}", file=sys.stderr)
    sys.exit(1)

# Also check output directory
output_dir = args.output_file.parent
ok, msg = check_disk_space(str(output_dir))
if not ok:
    print(f"Error: {msg}", file=sys.stderr)
    sys.exit(1)
```

**B. Atomic output file writing:**

```python
# In cli.py:
import tempfile

def write_output_safely(output_file: Path, data: dict) -> None:
    """Write output file atomically to prevent data loss."""
    output_dir = output_file.parent

    # Write to temp file first
    try:
        with tempfile.NamedTemporaryFile(
            mode='w',
            dir=output_dir,
            suffix='.tmp',
            delete=False
        ) as tmp:
            json.dump(data, tmp, indent=2)
            tmp_path = tmp.name

        # Atomic rename
        os.rename(tmp_path, output_file)

    except OSError as e:
        # Try to write to stderr at minimum
        print(f"CRITICAL: Failed to write output: {e}", file=sys.stderr)
        print(f"Results JSON: {json.dumps(data)[:1000]}...", file=sys.stderr)

        # Try alternative location
        alt_path = Path.home() / f"rlm_results_{os.getpid()}.json"
        try:
            with open(alt_path, 'w') as f:
                json.dump(data, f, indent=2)
            print(f"Results saved to fallback: {alt_path}", file=sys.stderr)
        except:
            pass

        raise
```

**C. State file size limiting:**

```python
# In docker_repl.py, modify the exec script:
MAX_STATE_SIZE = 50 * 1024 * 1024  # 50MB limit

def save_state(s):
    clean = {k: v for k, v in s.items() if not k.startswith("_")}

    # Remove large objects first
    for k in list(clean.keys()):
        try:
            serialized = dill.dumps(clean[k])
            if len(serialized) > 10 * 1024 * 1024:  # 10MB per object
                del clean[k]
                print(f"Warning: Dropped large object '{k}' from state")
        except:
            del clean[k]

    # Check total size
    try:
        total_serialized = dill.dumps(clean)
        if len(total_serialized) > MAX_STATE_SIZE:
            print(f"Warning: State too large ({len(total_serialized)} bytes), "
                  f"keeping only most recent variables")
            # Keep only newest N items
            clean = dict(list(clean.items())[-10:])
    except:
        clean = {}

    try:
        with open(STATE, "wb") as f:
            dill.dump(clean, f)
    except OSError as e:
        print(f"Warning: Could not save state: {e}")
```

**D. Cleanup old temp directories:**

```python
# In docker_repl.py or cli.py:
import glob
import time

def cleanup_old_temp_dirs(max_age_hours: int = 24):
    """Clean up temp directories from old RLM runs."""
    cutoff = time.time() - (max_age_hours * 3600)

    for temp_dir in glob.glob("/tmp/docker_repl_*"):
        try:
            mtime = os.path.getmtime(temp_dir)
            if mtime < cutoff:
                shutil.rmtree(temp_dir, ignore_errors=True)
                print(f"Cleaned up old temp dir: {temp_dir}")
        except:
            pass
```

---

## Scenario 7: Network Drops Mid-Execution

### 7.1 Error Path Trace

```
RLM.completion() running iteration
    |
    v
_completion_turn() -> lm_handler.completion()
    |
    v
AnthropicClient.completion() called
    |
    v
self.client.messages.create(**kwargs)
    |
    v
[NETWORK DROP] Connection reset / timeout
    |
    v
anthropic.APIConnectionError raised
    |
    v
Exception propagates up (no retry)
    |
    v
Entire RLM execution fails
```

**Also affects:**
- Docker container making LLM requests via proxy
- Socket communication between container and host

### 7.2 Current Behavior

**From `/rlm/core/comms_utils.py` lines 176-177:**
```python
sock.settimeout(timeout)
sock.connect(address)
```

**From `/rlm/environments/docker_repl.py` lines 107-111:**
```python
r = requests.post(f"{{PROXY}}/llm_query", json={{"prompt": prompt, "model": model}}, timeout=300)
```

**Issues:**
1. No retry logic for transient network failures
2. 300-second timeout may be too long (stalls indefinitely)
3. No connection health monitoring
4. No graceful degradation (e.g., cache previous responses)
5. Socket connections don't handle partial disconnects well

### 7.3 What User Sees

```
$ python -m rlm.cli --context-file ctx.json --output-file out.json
(hangs for several minutes)
Error: Connection reset by peer
```

Or:
```
$ python -m rlm.cli --context-file ctx.json --output-file out.json
Error: Request failed: ('Connection aborted.', RemoteDisconnected('Remote end closed connection without response'))
```

### 7.4 Proposed Improvements

**A. Connection health monitoring:**

```python
# New file: rlm/utils/network.py
import socket
import time
from typing import Optional
from dataclasses import dataclass

@dataclass
class NetworkHealth:
    is_healthy: bool
    last_check: float
    error: Optional[str] = None

class NetworkMonitor:
    """Monitor network connectivity."""

    def __init__(self, check_host: str = "api.anthropic.com", check_port: int = 443):
        self.check_host = check_host
        self.check_port = check_port
        self._last_health: Optional[NetworkHealth] = None
        self._check_interval = 30  # seconds

    def check_connectivity(self) -> NetworkHealth:
        """Check if we can reach the API endpoint."""
        now = time.time()

        # Use cached result if recent
        if (self._last_health and
            now - self._last_health.last_check < self._check_interval):
            return self._last_health

        try:
            sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
            sock.settimeout(5)
            sock.connect((self.check_host, self.check_port))
            sock.close()
            self._last_health = NetworkHealth(is_healthy=True, last_check=now)
        except Exception as e:
            self._last_health = NetworkHealth(
                is_healthy=False,
                last_check=now,
                error=str(e)
            )

        return self._last_health

    def wait_for_network(self, timeout: float = 60) -> bool:
        """Wait for network to become available."""
        start = time.time()
        while time.time() - start < timeout:
            health = self.check_connectivity()
            if health.is_healthy:
                return True
            print(f"Waiting for network... ({health.error})")
            time.sleep(5)
        return False
```

**B. Retry wrapper with network awareness:**

```python
# In rlm/utils/retry.py:
import anthropic
import httpx

NETWORK_ERRORS = (
    anthropic.APIConnectionError,
    httpx.ConnectError,
    httpx.ReadTimeout,
    httpx.WriteTimeout,
    ConnectionResetError,
    ConnectionRefusedError,
    BrokenPipeError,
    OSError,  # Includes network unreachable
)

def with_network_retry(
    max_retries: int = 5,
    base_delay: float = 2.0,
    network_monitor: Optional[NetworkMonitor] = None,
):
    """Decorator for retrying on network failures."""
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            last_exception = None

            for attempt in range(max_retries + 1):
                # Check network health before attempting
                if network_monitor:
                    health = network_monitor.check_connectivity()
                    if not health.is_healthy:
                        print(f"Network unavailable: {health.error}")
                        if not network_monitor.wait_for_network(timeout=30):
                            raise ConnectionError("Network unavailable")

                try:
                    return func(*args, **kwargs)
                except NETWORK_ERRORS as e:
                    last_exception = e
                    if attempt == max_retries:
                        raise

                    delay = base_delay * (2 ** attempt)
                    print(f"Network error: {e}. Retrying in {delay:.1f}s...")
                    time.sleep(delay)

            raise last_exception
        return wrapper
    return decorator
```

**C. Improved socket handling in comms_utils:**

```python
# In comms_utils.py:
def socket_request(
    address: tuple[str, int],
    data: dict,
    timeout: int = 300,
    connect_timeout: int = 10,
    max_retries: int = 3,
) -> dict:
    """Send request with improved error handling."""
    last_error = None

    for attempt in range(max_retries):
        try:
            with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as sock:
                # Separate connect and read timeouts
                sock.settimeout(connect_timeout)
                sock.connect(address)
                sock.settimeout(timeout)

                socket_send(sock, data)
                return socket_recv(sock)

        except socket.timeout as e:
            last_error = e
            if "connect" in str(e).lower() or attempt == 0:
                # Connection timeout - retry immediately
                continue
            # Read timeout - likely legitimate slow response
            raise TimeoutError(f"Request timed out after {timeout}s")

        except ConnectionError as e:
            last_error = e
            if attempt < max_retries - 1:
                time.sleep(1 * (attempt + 1))
                continue
            raise

        except Exception as e:
            raise

    raise last_error
```

**D. Request timeout configuration:**

```python
# In cli.py, add timeout configuration:
parser.add_argument("--api-timeout", type=int, default=120,
                    help="API request timeout in seconds")
parser.add_argument("--connect-timeout", type=int, default=10,
                    help="Connection timeout in seconds")

# Pass to RLM/clients:
backend_kwargs = {
    "model_name": args.model,
    "timeout": args.api_timeout,
    "connect_timeout": args.connect_timeout,
}
```

**E. Checkpoint-based recovery:**

```python
# In rlm.py, add checkpointing:
class RLM:
    def __init__(self, ..., checkpoint_dir: Path = None):
        self.checkpoint_dir = checkpoint_dir

    def _save_checkpoint(self, iteration: int, message_history: list, usage: dict):
        """Save checkpoint for recovery."""
        if not self.checkpoint_dir:
            return

        checkpoint = {
            "iteration": iteration,
            "message_history": message_history,
            "usage": usage,
            "timestamp": time.time(),
        }

        checkpoint_file = self.checkpoint_dir / f"checkpoint_{iteration}.json"
        with open(checkpoint_file, 'w') as f:
            json.dump(checkpoint, f)

    def _load_latest_checkpoint(self) -> Optional[dict]:
        """Load the latest checkpoint for recovery."""
        if not self.checkpoint_dir or not self.checkpoint_dir.exists():
            return None

        checkpoints = sorted(self.checkpoint_dir.glob("checkpoint_*.json"))
        if not checkpoints:
            return None

        with open(checkpoints[-1], 'r') as f:
            return json.load(f)
```

---

## Summary: Error Handling Improvements Matrix

| Scenario | Current State | Risk Level | Proposed Fix Priority |
|----------|---------------|------------|----------------------|
| Process Crash | No cleanup, orphaned containers | HIGH | P1 - Container tracking |
| Rate Limits | No retry, immediate failure | MEDIUM | P1 - Exponential backoff |
| Large Context | OOM, no validation | HIGH | P1 - Size limits |
| No Docker | Cryptic error | LOW | P2 - Pre-flight check |
| Ctrl+C | Lost results, partial cleanup | MEDIUM | P1 - Signal handling |
| Disk Full | Data loss | HIGH | P1 - Space check + atomic writes |
| Network Drop | No retry, timeout issues | MEDIUM | P2 - Retry logic |

---

## Recommended Implementation Order

### Phase 1: Critical (Week 1)
1. **Graceful shutdown handler** - Prevents data loss on Ctrl+C
2. **Container tracking file** - Enables orphan cleanup
3. **Context size validation** - Prevents OOM crashes
4. **Atomic output file writing** - Prevents result loss

### Phase 2: Important (Week 2)
5. **API retry with backoff** - Handles transient failures
6. **Docker availability check** - Better user experience
7. **Disk space validation** - Prevents late failures

### Phase 3: Polish (Week 3)
8. **Network health monitoring** - Proactive failure detection
9. **Checkpoint-based recovery** - Resume interrupted runs
10. **Improved timeout configuration** - User control

---

## Testing Recommendations

For each error scenario, create integration tests:

```python
# tests/test_error_scenarios.py

def test_graceful_shutdown():
    """Test that Ctrl+C saves partial results."""
    # Start RLM in subprocess
    # Send SIGINT after N iterations
    # Verify partial results file exists
    pass

def test_container_cleanup_on_crash():
    """Test that containers are cleaned up after crash."""
    # Start RLM, get container ID
    # Kill process with SIGKILL
    # Run CLI again
    # Verify orphan cleanup happened
    pass

def test_rate_limit_retry():
    """Test exponential backoff on rate limits."""
    # Mock API to return 429
    # Verify retry happens with increasing delay
    # Eventually succeeds or fails gracefully
    pass

def test_large_context_rejection():
    """Test that oversized contexts are rejected early."""
    # Create 100MB context file
    # Run CLI
    # Verify immediate rejection with helpful message
    pass
```

---

*End of Implementation Simulation Report 5*
