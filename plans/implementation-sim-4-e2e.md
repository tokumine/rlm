# Implementation Simulation Report 4: End-to-End Workflow Analysis

**Agent:** Implementation Simulation Agent 4 of 6
**Focus:** Complete end-to-end workflow trace and integration point analysis
**Date:** 2026-01-04

---

## Executive Summary

This report traces the complete data flow when a user requests "Analyze my codebase for security issues" through Claude Code with RLM integration. I identify **14 critical integration issues** across 6 workflow phases, with particular concerns around:

1. **Tmp file race conditions** and path collisions
2. **Context file size limits** not enforced at creation
3. **Process spawning timeouts** and background execution gaps
4. **Result parsing failures** when stdout/stderr interleave
5. **Missing graceful interrupt handling** for long-running tasks

---

## 1. Complete End-to-End Trace

### Phase 1: User Request Reception

```
USER INPUT: "Analyze my codebase for security issues"
     |
     v
+-------------------+
| Claude Code Agent |
| (Single Agent)    |
+-------------------+
```

**Data at this point:**
- User prompt string: "Analyze my codebase for security issues"
- Working directory: `/home/user/rlm` (example)
- No context gathered yet

**What Claude Code does (per skill guidance):**
1. Recognizes keywords: "codebase", "analyze", "security"
2. Consults `.claude/skills/rlm.md` for decision framework
3. Decides: "Need to assess scope before recommending RLM"

---

### Phase 2: Scope Assessment

```
Claude Code executes:
  Glob("**/*.py") --> [list of 47 Python files]
  Glob("**/*.js") --> [list of 12 JavaScript files]

     |
     v
Scope calculation:
  - 59 total files
  - Need to estimate size
```

**INTEGRATION ISSUE #1: Size Estimation Gap**

The skill guidance says "suggest RLM for >200K chars" but Claude Code has no built-in way to calculate total character count without reading all files first.

```python
# Current approach would require:
for file in files:
    content = Read(file)  # This already loads into context!
    total_chars += len(content)

# PROBLEM: By the time you know you need RLM,
# you've already loaded everything into context!
```

**Proposed Fix:**
```bash
# Use wc -c to get byte counts without loading files
find . -name "*.py" -exec wc -c {} + | tail -1
```

---

### Phase 3: Context Gathering and File Preparation

**If RLM is needed, Claude Code must:**
1. Read all target files
2. Structure them into JSON
3. Write to temp file

**INTEGRATION ISSUE #2: File Path Collisions**

The master plan uses fixed paths like `/tmp/rlm_context.json`:

```bash
# What the plan suggests:
cat > /tmp/rlm_context.json << 'EOF'
{"task": "...", "files": [...]}
EOF
```

**Problem:** Multiple Claude Code sessions or concurrent RLM invocations will collide.

**Trace of collision scenario:**
```
Session A: cat > /tmp/rlm_context.json (47 files)
Session B: cat > /tmp/rlm_context.json (12 files)  <-- OVERWRITES A!
Session A: python -m rlm.cli --context /tmp/rlm_context.json
           --> Reads B's context, wrong files!
```

**Proposed Fix:**
```bash
# Generate unique file names
CONTEXT_FILE="/tmp/rlm_context_$(date +%s)_$$.json"
OUTPUT_FILE="/tmp/rlm_results_$(date +%s)_$$.json"
```

---

**INTEGRATION ISSUE #3: HEREDOC Escaping Problems**

The skill guidance uses this pattern:
```bash
cat > /tmp/ctx.json << 'EOF'
{"files": [{"content": "...file with quotes..."}]}
EOF
```

**Problem:** If file content contains `EOF` on its own line, the HEREDOC terminates early.

**Trace of failure:**
```python
# Example Python file content:
"""
End Of File marker: EOF
"""

# When embedded in HEREDOC:
cat > /tmp/ctx.json << 'EOF'
{"files": [{"content": "End Of File marker: EOF  <-- HEREDOC ENDS HERE!
"}]}
EOF  <-- This becomes content, not terminator
```

**Data corruption result:**
```json
// Truncated/malformed JSON
{"files": [{"content": "End Of File marker:
```

**Proposed Fix:**
```bash
# Use base64 encoding for content or unique delimiter
DELIM="RLM_CTX_$(date +%s)"
cat > /tmp/ctx.json << "$DELIM"
...
$DELIM
```

Or better:
```bash
# Write via Python/jq for proper escaping
python3 -c "import json,sys; json.dump({'task':'...','files':[...]}, open('/tmp/ctx.json','w'))"
```

---

**INTEGRATION ISSUE #4: Context File Size Limits**

The master plan mentions "Works with contexts up to 10MB" but nothing enforces this.

**Trace of oversized context:**
```
Claude Code gathers 500 files:
  - Total size: 45MB
  - Writes to /tmp/rlm_context.json

RLM CLI loads:
  with open(args.context_file, 'r') as f:
      context = json.load(f)  # 45MB JSON parsed into memory

  # Then passed to RLM:
  result = rlm.completion(prompt=json.dumps(context))
  # Now it's a 45MB string being processed!
```

**Memory impact:**
- JSON parsing: ~3x memory overhead = 135MB
- String in Python: another 45MB
- Anthropic API token count: ~11M tokens (at ~4 chars/token)
- API will reject or cost thousands of dollars

**Proposed Fix:**
```python
# In cli.py - add size validation
MAX_CONTEXT_SIZE = 10 * 1024 * 1024  # 10MB

file_size = os.path.getsize(args.context_file)
if file_size > MAX_CONTEXT_SIZE:
    print(f"Error: Context file too large ({file_size / 1024 / 1024:.1f}MB). Max: 10MB")
    sys.exit(1)
```

---

### Phase 4: RLM Process Spawning

**Command executed by Claude Code:**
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

**INTEGRATION ISSUE #5: Long-Running Process Timeout**

Claude Code's Bash tool has a default 120-second (2 minute) timeout:

```
Bash tool timeout: 120000ms (2 minutes default)
Max timeout: 600000ms (10 minutes)
```

But RLM analysis can take 10-60 minutes for large codebases.

**Trace of timeout failure:**
```
0:00  - RLM starts, Docker container spins up
0:30  - First iteration completes
1:00  - Iteration 5 in progress
2:00  - TIMEOUT! Bash tool kills process
       - Docker container orphaned (still running)
       - Partial results lost
       - User sees: "Command timed out"
```

**Proposed Fix A: Use run_in_background:**
```python
# Claude Code invokes:
Bash(
    command="python -m rlm.cli ...",
    run_in_background=True
)

# Then poll for completion:
while True:
    output = BashOutput(bash_id=bg_id)
    if "Results written to" in output:
        break
    time.sleep(10)
```

**Proposed Fix B: Progress file for long tasks:**
```python
# RLM writes progress to file
with open("/tmp/rlm_progress.json", "w") as f:
    json.dump({"iteration": i, "status": "running"}, f)

# Claude Code can check progress without blocking
```

---

**INTEGRATION ISSUE #6: Docker Not Available**

The master plan defaults to Docker, but Claude Code environments may not have Docker installed.

**Trace of Docker failure:**
```
$ python -m rlm.cli --environment docker ...

DockerREPL.__init__():
  subprocess.run(["docker", "run", ...])

Result: FileNotFoundError: [Errno 2] No such file or directory: 'docker'

Output:
  {"status": "error", "error": "Failed to start container: docker not found"}
```

**User sees:**
- Cryptic error about Docker
- No fallback offered

**Proposed Fix:**
```python
# In cli.py - detect Docker availability
def check_docker():
    try:
        result = subprocess.run(["docker", "info"], capture_output=True)
        return result.returncode == 0
    except FileNotFoundError:
        return False

if args.environment == "docker" and not check_docker():
    print("Warning: Docker not available. Please install Docker or use --environment modal")
    sys.exit(1)
```

---

**INTEGRATION ISSUE #7: Environment Variable Propagation**

RLM needs `ANTHROPIC_API_KEY` but Claude Code's Bash tool may not have it.

**Trace of API key failure:**
```
# Claude Code session has key in env
$ echo $ANTHROPIC_API_KEY
sk-ant-xxxxx

# But when Claude Code invokes via Bash tool:
$ python -m rlm.cli ...
# Inside RLM:
client = anthropic.Anthropic()  # Tries to read ANTHROPIC_API_KEY
# Error: AuthenticationError: No API key provided
```

**Why this happens:**
- Claude Code runs in its own process
- Bash tool spawns subprocess
- Environment variable inheritance depends on shell configuration

**Proposed Fix:**
```bash
# Explicitly pass API key (read from env)
ANTHROPIC_API_KEY="$ANTHROPIC_API_KEY" python -m rlm.cli ...
```

---

### Phase 5: RLM Execution and Iteration Loop

**Internal RLM data flow:**
```
cli.py entry
     |
     v
RLM.__init__()
  - backend="anthropic"
  - environment="docker"
     |
     v
RLM.completion(prompt=context_json)
     |
     v
_spawn_completion_context()
  |
  +---> LMHandler.start()
  |       - Opens socket on port X
  |       - Ready to receive LLM requests
  |
  +---> DockerREPL.__init__()
          - Starts HTTP proxy on port Y
          - docker run -d ... container_id
          - pip install dill requests (in container)
          - Container talks to proxy at host.docker.internal:Y
     |
     v
for i in range(30):  # max_iterations
  |
  +---> lm_handler.completion(current_prompt)
  |       - Calls Anthropic API
  |       - Returns LLM response text
  |
  +---> find_code_blocks(response)
  |       - Regex: ```repl\s*\n(.*?)\n```
  |       - Returns list of code strings
  |
  +---> For each code_block:
  |       environment.execute_code(code)
  |         - base64 encode code
  |         - docker exec container python -c "script"
  |         - Captures stdout/stderr
  |         - Returns REPLResult
  |
  +---> find_final_answer(response)
          - Checks for FINAL(...) or FINAL_VAR(...)
          - If found, loop exits
     |
     v
Write results to output_file
```

**INTEGRATION ISSUE #8: Verbose Output Interleaving**

When `--verbose` is used, RLM prints rich console output to stdout. This interleaves with the final "Results written to" message:

**Trace of output parsing problem:**
```
RLM stdout:
  [Rich panel: RLM Configuration]
  [Rich panel: Iteration 1]
  [Rich panel: Code Execution]
  Results written to /tmp/rlm_results.json
  [Rich panel: Summary]

Claude Code's Bash output:
  "... rich formatting ...\nResults written to /tmp/rlm_results.json\n... more rich ..."
```

**Problem:** Claude Code may have difficulty parsing which line indicates completion, especially with ANSI escape codes.

**Proposed Fix:**
```python
# Write completion to stderr for easy filtering
print(f"Results written to {args.output_file}", file=sys.stderr)

# Or use structured status output
print(json.dumps({"status": "complete", "output_file": str(args.output_file)}))
```

---

**INTEGRATION ISSUE #9: Code Execution Result Truncation**

In `parsing.py`:
```python
def format_iteration(iteration, max_character_length=20000):
    ...
    if len(result) > max_character_length:
        result = result[:max_character_length] + f"... + [{len(result) - max_character_length} chars...]"
```

**Problem:** If security analysis produces large output (e.g., listing all vulnerabilities with code snippets), the truncation loses critical findings.

**Trace of information loss:**
```
Security scan finds 50 vulnerabilities
  - Each with file path, line number, code snippet
  - Total output: 45,000 characters

After truncation:
  - Only first 20,000 chars preserved
  - Last 25 vulnerabilities lost
  - User sees: "... + [25000 chars...]"
  - No indication that 25 vulnerabilities were dropped!
```

**Proposed Fix:**
```python
# Structured truncation preserving count
if len(result) > max_character_length:
    # Try to preserve structured data
    try:
        data = json.loads(result)
        if isinstance(data, list):
            truncated_count = len(data) - int(max_character_length / avg_item_size)
            result = json.dumps(data[:shown_count]) + f"\n[{truncated_count} more items...]"
    except:
        result = result[:max_character_length] + f"... [{len(result) - max_character_length} chars...]"
```

---

**INTEGRATION ISSUE #10: Docker State Serialization with dill**

In `docker_repl.py`:
```python
def _build_exec_script(code, proxy_port):
    return '''
try:
    import dill
except ImportError:
    import pickle as dill

...
def save_state(s):
    ...
    with open(STATE, "wb") as f:
        dill.dump(clean, f)
'''
```

**Problem:** The master plan explicitly bans dill/pickle for security, but Docker REPL still uses it internally for state persistence between code executions.

**Security Trace:**
```
Iteration 1: Code defines function with embedded malicious payload
Iteration 2: dill.load() deserializes the function
             - dill can execute arbitrary code during deserialization
             - Attacker could escape container? (depends on Docker config)
```

**This contradicts Section 3.1 of Master Plan:**
> "State is NEVER serialized with dill/pickle - JSON only"

**Proposed Fix:**
```python
# Use JSON-only state with type serialization
def save_state(s):
    clean = {k: _to_json_safe(v) for k, v in s.items()}
    with open(STATE, "w") as f:
        json.dump(clean, f)

def _to_json_safe(value):
    if isinstance(value, (str, int, float, bool, type(None))):
        return value
    if isinstance(value, (list, tuple)):
        return [_to_json_safe(v) for v in value]
    if isinstance(value, dict):
        return {str(k): _to_json_safe(v) for k, v in value.items()}
    return repr(value)  # Fallback to string representation
```

---

### Phase 6: Result Reading and Presentation

**Data flow:**
```
/tmp/rlm_results.json exists
     |
     v
Claude Code: Read("/tmp/rlm_results.json")
     |
     v
Parse JSON result:
{
  "status": "success",
  "response": "Analysis found 12 security issues...",
  "execution_time": 245.6,
  "usage": {...}
}
     |
     v
Present to user in formatted output
```

**INTEGRATION ISSUE #11: Result File Not Found**

If RLM crashes before writing output, the file doesn't exist:

**Trace:**
```
RLM starts
  - Loads context
  - Starts Docker container
  - Iteration 1: API call
  - API rate limit error (or network timeout)
  - Exception raised before try/except in cli.py

Result:
  - /tmp/rlm_results.json does NOT exist
  - No error output written
  - stdout has partial verbose output then crash
```

**Claude Code sees:**
```
Bash output: [partial output + traceback]
Then tries: Read("/tmp/rlm_results.json")
Error: File not found
```

**Proposed Fix:**
```python
# In cli.py - always write output, even on early failure
def main():
    output = {"status": "error", "error": "Unknown error"}
    try:
        # ... existing code ...
    except Exception as e:
        output = {"status": "error", "error": str(e), "error_type": type(e).__name__}
    finally:
        if args.output_file:
            with open(args.output_file, "w") as f:
                json.dump(output, f, indent=2)
```

---

**INTEGRATION ISSUE #12: Graceful Interrupt Not Implemented**

Master plan Section 4.4 promises:
> "Interrupt (Ctrl+C) shows partial results"

But the CLI has no signal handler:

**Trace of Ctrl+C:**
```
User: (presses Ctrl+C in terminal)
     |
     v
Claude Code: (receives SIGINT)
  - Bash tool terminates subprocess
  - RLM process receives SIGTERM
  - Python default: raise KeyboardInterrupt
  - RLM dies immediately
  - No partial results written
  - Docker container still running (orphaned)
```

**Proposed Fix:**
```python
import signal

partial_result = None

def handle_interrupt(signum, frame):
    global partial_result
    if partial_result:
        output = {
            "status": "partial",
            "response": partial_result.response,
            "iterations_completed": partial_result.iteration,
            "interrupted": True
        }
        with open(args.output_file, "w") as f:
            json.dump(output, f, indent=2)
    sys.exit(130)

signal.signal(signal.SIGINT, handle_interrupt)
signal.signal(signal.SIGTERM, handle_interrupt)
```

---

**INTEGRATION ISSUE #13: Docker Container Cleanup on Error**

DockerREPL has cleanup in `__exit__` and `__del__`, but these aren't called on process kill:

**Trace:**
```
RLM starts
  - DockerREPL.__init__() starts container abc123
  - container_id = "abc123"
  - Iterations running...

Process killed (timeout or Ctrl+C)
  - DockerREPL.__del__() NOT called (process terminated)
  - container abc123 still running

$ docker ps
CONTAINER ID   IMAGE              STATUS
abc123         python:3.11-slim   Up 5 minutes
```

Over time: zombie containers accumulate.

**Proposed Fix:**
```python
# Track container ID in external file
CONTAINER_TRACKING_FILE = "/tmp/rlm_containers.txt"

def register_container(container_id):
    with open(CONTAINER_TRACKING_FILE, "a") as f:
        f.write(f"{container_id}\n")

def cleanup_orphaned_containers():
    if os.path.exists(CONTAINER_TRACKING_FILE):
        with open(CONTAINER_TRACKING_FILE) as f:
            for cid in f:
                subprocess.run(["docker", "stop", cid.strip()], capture_output=True)
        os.remove(CONTAINER_TRACKING_FILE)

# At CLI start:
cleanup_orphaned_containers()
```

---

**INTEGRATION ISSUE #14: Result Schema Mismatch**

Master Plan Section 5.3 defines result schema:
```json
{
  "status": "success|partial|error",
  "response": "Final aggregated answer",
  "execution_time": 45.2,
  "iterations_used": 12,
  "usage": {...},
  "item_results": [...],
  "error": null
}
```

But `cli.py` in master plan writes:
```json
{
  "status": "success",
  "response": result.response,
  "execution_time": result.execution_time,
  "usage": result.usage_summary.to_dict()
}
```

**Missing fields:**
- `iterations_used`
- `item_results`
- `error` (for success case)

**Proposed Fix:**
```python
output = {
    "status": "success",
    "response": result.response,
    "execution_time": result.execution_time,
    "iterations_used": iterations_completed,  # Need to track this
    "usage": result.usage_summary.to_dict() if result.usage_summary else None,
    "item_results": [],  # RLM doesn't currently track this
    "error": None
}
```

---

## 2. Data Flow Summary

```
USER REQUEST
    |
    v
+------------------+
| "Analyze my      |
| codebase for     |
| security issues" |
+------------------+
    |
    v (Claude Code assesses)
+------------------+
| Scope Assessment |
| - Glob **/*.py   |
| - Count files    |
| - Estimate size  |  <-- ISSUE #1: No size estimation
+------------------+
    |
    v (Claude Code gathers)
+------------------+
| Context Gathering|
| - Read files     |
| - Structure JSON |  <-- ISSUE #3: HEREDOC escaping
| - Write to /tmp  |  <-- ISSUE #2: Path collision
+------------------+                <-- ISSUE #4: Size limits
    |
    v (Claude Code invokes)
+------------------+
| RLM CLI Spawn    |
| - Bash tool call |  <-- ISSUE #5: Timeout
| - Pass args      |  <-- ISSUE #6: Docker check
| - Env variables  |  <-- ISSUE #7: API key propagation
+------------------+
    |
    v (RLM executes)
+------------------+
| RLM Iteration    |
| - LM Handler     |
| - Docker REPL    |  <-- ISSUE #10: dill usage
| - Code execution |  <-- ISSUE #9: Truncation
| - 30 iterations  |  <-- ISSUE #8: Verbose interleave
+------------------+
    |
    v (RLM writes)
+------------------+
| Results File     |
| - /tmp/results   |  <-- ISSUE #11: Not always written
| - JSON format    |  <-- ISSUE #14: Schema mismatch
| - Partial if ^C  |  <-- ISSUE #12: No interrupt handler
+------------------+                <-- ISSUE #13: Container cleanup
    |
    v (Claude Code reads)
+------------------+
| Read results     |
| - Parse JSON     |
| - Present user   |
+------------------+
    |
    v
USER SEES RESULTS
```

---

## 3. Issues Discovered at Integration Points

### Critical Issues (Must Fix)

| # | Issue | Impact | Fix Effort |
|---|-------|--------|------------|
| 5 | Process timeout | Task killed mid-analysis | Medium |
| 10 | dill usage in Docker | Security violation | Medium |
| 11 | Missing result file | Silent failure | Low |
| 12 | No interrupt handling | Lost partial results | Medium |

### High Priority Issues

| # | Issue | Impact | Fix Effort |
|---|-------|--------|------------|
| 2 | Path collisions | Data corruption | Low |
| 3 | HEREDOC escaping | Malformed context | Medium |
| 4 | Size limits | OOM/cost explosion | Low |
| 7 | API key propagation | Authentication failure | Low |

### Medium Priority Issues

| # | Issue | Impact | Fix Effort |
|---|-------|--------|------------|
| 1 | Size estimation | Suboptimal decisions | Low |
| 6 | Docker availability | Unclear error | Low |
| 8 | Verbose interleaving | Parsing difficulty | Low |
| 13 | Container cleanup | Resource leak | Medium |
| 14 | Schema mismatch | Integration fragility | Low |

### Low Priority Issues

| # | Issue | Impact | Fix Effort |
|---|-------|--------|------------|
| 9 | Result truncation | Information loss | Medium |

---

## 4. Proposed Fixes Summary

### Immediate Fixes (Before Phase 1 Complete)

1. **Use unique temp file paths:**
```bash
CONTEXT_FILE="/tmp/rlm_ctx_$(date +%s)_$$.json"
```

2. **Add size validation in cli.py:**
```python
if os.path.getsize(args.context_file) > 10_000_000:
    sys.exit("Context too large")
```

3. **Always write output file:**
```python
finally:
    with open(args.output_file, "w") as f:
        json.dump(output, f)
```

4. **Add Docker availability check:**
```python
if not shutil.which("docker"):
    sys.exit("Docker not found")
```

### Phase 2 Fixes

5. **Background process with polling:**
```python
# Use run_in_background=True
# Poll with BashOutput
```

6. **Signal handlers for graceful shutdown:**
```python
signal.signal(signal.SIGTERM, handle_interrupt)
```

7. **Replace dill with JSON state:**
```python
# Modify _build_exec_script to use json only
```

### Phase 3 Fixes

8. **Container tracking and cleanup:**
```python
# External tracking file
# Cleanup at startup
```

9. **Proper context file creation:**
```python
# Use Python script instead of HEREDOC
python3 -c "import json; json.dump(context, open('/tmp/ctx.json', 'w'))"
```

---

## 5. Recommended Testing Workflow

After implementing fixes, test with these scenarios:

1. **Basic flow:** Small codebase (5 files) - verify happy path
2. **Timeout handling:** Large codebase with 600s timeout
3. **Interrupt handling:** Ctrl+C during iteration 5
4. **Docker failure:** Run without Docker installed
5. **Path collision:** Launch 2 concurrent sessions
6. **Size limit:** Context > 10MB
7. **API error:** Invalid API key / rate limit
8. **Container cleanup:** Kill process, verify no orphans

---

## Appendix A: Complete Data Structure Trace

### Context File (Input)
```json
{
  "task": "Find security vulnerabilities in this codebase",
  "context_type": "code",
  "items": [
    {
      "id": "src-auth-py",
      "type": "file",
      "path": "src/auth.py",
      "content": "import os\ndef login(user, password):\n    query = f\"SELECT * FROM users WHERE name='{user}'\"\n    ..."
    },
    // ... 46 more files
  ],
  "config": {
    "max_iterations": 30,
    "environment": "docker",
    "verbose": true
  }
}
```

### RLM Internal State (Per Iteration)
```python
RLMIteration(
    prompt=[
        {"role": "system", "content": "You are RLM..."},
        {"role": "user", "content": "Context length: 180000 chars..."},
        {"role": "assistant", "content": "I'll analyze for SQL injection..."},
        {"role": "user", "content": "Code executed: [...] Output: [...]"}
    ],
    response="I found a SQL injection vulnerability in auth.py...",
    code_blocks=[
        CodeBlock(
            code="results = []\nfor file in context['items']:\n    ...",
            result=REPLResult(
                stdout="Found 3 vulnerabilities",
                stderr="",
                locals={"results": "[...]"},
                execution_time=2.3,
                rlm_calls=[]
            )
        )
    ],
    final_answer=None,
    iteration_time=8.5
)
```

### Result File (Output)
```json
{
  "status": "success",
  "response": "## Security Analysis Report\n\n### Critical Issues\n\n1. **SQL Injection** in src/auth.py:12\n   ...",
  "execution_time": 245.6,
  "iterations_used": 8,
  "usage": {
    "model_usage_summaries": {
      "claude-sonnet-4-20250514": {
        "total_calls": 8,
        "total_input_tokens": 89234,
        "total_output_tokens": 12456
      }
    }
  },
  "item_results": [],
  "error": null
}
```

---

## Appendix B: Error Scenarios and Expected Behavior

| Scenario | Current Behavior | Expected Behavior |
|----------|------------------|-------------------|
| Docker not installed | Cryptic subprocess error | Clear message + exit |
| API key missing | anthropic.AuthenticationError | Clear message + exit |
| Context > 10MB | OOM or huge API cost | Reject with size error |
| Timeout at 2 min | Process killed, no output | Partial results saved |
| Ctrl+C interrupt | Immediate death | Graceful shutdown + partial |
| Rate limit hit | Exception, no output | Retry with backoff |
| Network error | Exception, no output | Retry 3 times, then fail gracefully |
| Container crash | Cryptic docker error | Report container error, cleanup |

---

*End of Implementation Simulation Report 4*
