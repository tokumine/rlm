# Agent 1: RLM Integration into Claude Code - Detailed Design Plan

**Author**: Agent 1
**Date**: 2026-01-04
**Approach**: Streaming-First Native Integration with Embedded Environment

---

## Executive Summary

This plan proposes integrating RLM (Recursive Language Models) into Claude Code as a native skill with a **streaming-first architecture**. The key innovation is treating Claude Code itself as both the orchestrator AND a valid RLM environment, allowing seamless recursive self-calls while maintaining the interactive, real-time nature of Claude Code sessions.

The design prioritizes:
- **Real-time visibility** into RLM iterations via streaming progress
- **Native Claude integration** using the session's existing Claude connection
- **Workspace-aware context** leveraging Claude Code's file access capabilities
- **Security-first execution** via embedded sandboxing

---

## 1. Architecture Design

### 1.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│  Claude Code Session                                                             │
│  ┌──────────────────────────────────────────────────────────────────────────────┐│
│  │ Skill: rlm                                                                   ││
│  │ ┌────────────────┐    ┌─────────────────┐    ┌───────────────────────────┐   ││
│  │ │ Context        │───►│ RLM Orchestrator │───►│ ClaudeCodeEnvironment    │   ││
│  │ │ Assembler      │    │ (Streaming)      │    │ (Sandboxed Python REPL)  │   ││
│  │ │                │    │                  │    │                          │   ││
│  │ │ - File picker  │    │ - Iteration loop │    │ - Restricted builtins    │   ││
│  │ │ - Glob context │    │ - Progress emit  │    │ - llm_query via subagent │   ││
│  │ │ - User input   │    │ - FINAL detect   │    │ - Workspace file access  │   ││
│  │ └────────────────┘    └────────┬─────────┘    └───────────────────────────┘   ││
│  │                                │                                              ││
│  │                                ▼                                              ││
│  │                       ┌─────────────────┐                                     ││
│  │                       │ Claude Subagent │◄───── llm_query() calls             ││
│  │                       │ (Task tool)     │                                     ││
│  │                       └─────────────────┘                                     ││
│  └──────────────────────────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Core Components

| Component | Location | Responsibility |
|-----------|----------|----------------|
| **RLM Skill Definition** | `.claude/skills/rlm.md` | Skill prompt and activation patterns |
| **RLM Orchestrator** | `rlm/integrations/claude_code/orchestrator.py` | Main RLM loop with streaming output |
| **Context Assembler** | `rlm/integrations/claude_code/context.py` | Gathers context from workspace/user |
| **ClaudeCodeEnvironment** | `rlm/integrations/claude_code/environment.py` | Sandboxed REPL extending BaseEnv |
| **Claude Subagent Client** | `rlm/integrations/claude_code/client.py` | Routes llm_query to Claude via Task tool |
| **Progress Emitter** | `rlm/integrations/claude_code/progress.py` | Streams iteration updates to user |

### 1.3 Key Design Decisions

1. **No External TCP Server**: Unlike standard RLM, we bypass `LMHandler` entirely. The Claude Code session IS the LM, so `llm_query()` calls invoke a Claude subagent directly.

2. **Embedded Environment**: The `ClaudeCodeEnvironment` runs Python in Claude Code's existing sandbox (the Bash tool's Python), avoiding Docker/Modal overhead.

3. **Streaming Progress**: Each iteration emits structured progress updates visible to the user in real-time, not just a final result.

4. **Workspace Integration**: Context can be assembled from files in the workspace using Glob/Read, making RLM workspace-aware.

---

## 2. Skill Invocation

### 2.1 Activation Patterns

The RLM skill should be triggered when:

1. **Explicit invocation**: User says "use RLM", "analyze recursively", "use recursive reasoning"
2. **Long-context tasks**: Detected prompts involving analysis of large files/codebases
3. **Complex decomposition**: Tasks requiring divide-and-conquer strategies
4. **Semantic analysis**: Natural language questions about code semantics

### 2.2 Skill Definition File

**File**: `.claude/skills/rlm.md`

```markdown
---
name: rlm
description: |
  Recursive Language Model reasoning for complex tasks involving large contexts,
  code analysis, or problems requiring iterative decomposition. Use when the
  task involves analyzing extensive content that benefits from systematic
  chunking and recursive sub-queries.
triggers:
  - pattern: "analyze this (codebase|repository|project)"
  - pattern: "using RLM"
  - pattern: "recursively (analyze|process|examine)"
  - pattern: "summarize all (files|documents) in"
  - context_size_threshold: 50000  # chars
---

# RLM Skill - Recursive Language Model Reasoning

You are now operating in RLM (Recursive Language Model) mode. This enables you
to handle near-infinite context by programmatically examining, decomposing, and
recursively querying yourself.

## Available Tools in RLM Mode

When RLM mode is active, you gain access to a Python REPL with special functions:

- `context` - Variable containing the assembled context (files, user input, etc.)
- `llm_query(prompt: str) -> str` - Query Claude for analysis/reasoning
- `llm_query_batched(prompts: List[str]) -> List[str]` - Concurrent multi-query
- `FINAL(answer: str)` - Provide your final answer
- `FINAL_VAR(var_name: str)` - Return a variable as the final answer

## Execution Strategy

1. First, examine `context` to understand its structure and size
2. Design a chunking/decomposition strategy appropriate for the task
3. Use `llm_query()` or `llm_query_batched()` to analyze chunks
4. Aggregate results and build toward your answer
5. Call `FINAL()` when you have the complete answer

## Example Pattern

```repl
# Examine context structure
print(f"Context type: {type(context)}, length: {len(context)}")

# Chunk analysis
chunks = [context[i:i+10000] for i in range(0, len(context), 10000)]
analyses = llm_query_batched([
    f"Analyze this code section:\n{chunk}" for chunk in chunks
])

# Aggregate
final = llm_query(f"Synthesize these analyses: {analyses}")
```
Then: FINAL(final)
```

### 2.3 User Interaction Flow

```
User: "Use RLM to analyze all Python files in this repo and find potential bugs"

Claude Code:
1. Detects RLM trigger pattern
2. Loads RLM skill
3. Assembles context (globs *.py files, reads contents)
4. Displays: "Starting RLM analysis with {N} files ({X} chars total)"
5. Executes RLM loop, streaming each iteration:

   [Iteration 1] Examining context structure...
   [Iteration 2] Chunking 15 files into 3 batches...
   [Iteration 3] Analyzing batch 1/3 via sub-query...
   ...
   [Iteration 7] FINAL answer detected

6. Returns final analysis to user
```

---

## 3. Context Handling

### 3.1 Context Sources

| Source | Assembly Method | Use Case |
|--------|-----------------|----------|
| **Files** | Glob + Read tools | Codebase analysis |
| **User prompt** | Direct string | Question answering |
| **Structured data** | JSON/dict | Multi-document tasks |
| **Previous context** | Session state | Iterative refinement |

### 3.2 Context Assembler Implementation

```python
# rlm/integrations/claude_code/context.py

from dataclasses import dataclass
from typing import Any
from pathlib import Path


@dataclass
class ContextSpec:
    """Specification for context assembly."""
    glob_patterns: list[str] | None = None
    file_paths: list[str] | None = None
    raw_text: str | None = None
    structured_data: dict[str, Any] | None = None
    max_chars: int = 10_000_000  # 10MB default limit


class ContextAssembler:
    """Assembles context from various sources for RLM processing."""

    def __init__(self, workspace_root: Path):
        self.workspace_root = workspace_root

    def assemble(self, spec: ContextSpec) -> str | dict | list:
        """
        Assemble context from specification.

        Returns structured context suitable for RLM consumption.
        """
        context_parts = []

        # Glob-based file collection
        if spec.glob_patterns:
            for pattern in spec.glob_patterns:
                files = self._glob_files(pattern)
                for filepath in files:
                    content = self._read_file(filepath)
                    context_parts.append({
                        "path": str(filepath),
                        "content": content
                    })

        # Direct file paths
        if spec.file_paths:
            for filepath in spec.file_paths:
                content = self._read_file(Path(filepath))
                context_parts.append({
                    "path": filepath,
                    "content": content
                })

        # Raw text input
        if spec.raw_text:
            context_parts.append({
                "type": "user_input",
                "content": spec.raw_text
            })

        # Structured data passthrough
        if spec.structured_data:
            context_parts.append({
                "type": "structured",
                "content": spec.structured_data
            })

        # Apply size limit
        return self._apply_limit(context_parts, spec.max_chars)

    def _glob_files(self, pattern: str) -> list[Path]:
        """Use Claude Code's Glob tool to find files."""
        # This will be implemented to call the Glob tool
        return list(self.workspace_root.glob(pattern))

    def _read_file(self, path: Path) -> str:
        """Read file content with truncation if needed."""
        try:
            return path.read_text(encoding='utf-8', errors='replace')
        except Exception as e:
            return f"[Error reading {path}: {e}]"

    def _apply_limit(self, parts: list[dict], max_chars: int) -> list[dict]:
        """Truncate context to fit within limit."""
        total = sum(len(p.get("content", "")) for p in parts)
        if total <= max_chars:
            return parts

        # Proportional truncation
        ratio = max_chars / total
        for part in parts:
            if "content" in part:
                limit = int(len(part["content"]) * ratio)
                part["content"] = part["content"][:limit] + "\n[TRUNCATED]"

        return parts
```

### 3.3 Context Metadata

The context is enriched with metadata to help the RLM reason about structure:

```python
def build_context_metadata(context: list[dict]) -> dict:
    """Build metadata about assembled context."""
    return {
        "total_files": len([p for p in context if "path" in p]),
        "total_chars": sum(len(p.get("content", "")) for p in context),
        "file_types": _count_extensions(context),
        "structure": "list of dicts with 'path' and 'content' keys",
        "largest_file": _find_largest(context),
        "smallest_file": _find_smallest(context),
    }
```

---

## 4. LLM Integration

### 4.1 Subagent Architecture

The key insight is that Claude Code can spawn subagents via the **Task tool**. We use this to implement `llm_query()`:

```
┌─────────────────────────────────────────────────────────────────┐
│  Main Claude Code Session (RLM Orchestrator)                    │
│                                                                 │
│    llm_query("analyze this chunk")                              │
│                    │                                            │
│                    ▼                                            │
│    ┌─────────────────────────────────────────────────────────┐  │
│    │  Task Tool Invocation                                   │  │
│    │  "Analyze the following code chunk and identify..."     │  │
│    │                                                         │  │
│    │  [Subagent Claude processes query]                      │  │
│    │                                                         │  │
│    │  Returns: "The analysis shows..."                       │  │
│    └─────────────────────────────────────────────────────────┘  │
│                    │                                            │
│                    ▼                                            │
│    result = "The analysis shows..."                             │
└─────────────────────────────────────────────────────────────────┘
```

### 4.2 Claude Subagent Client

```python
# rlm/integrations/claude_code/client.py

from typing import Any
from rlm.clients.base_lm import BaseLM
from rlm.core.types import ModelUsageSummary, UsageSummary


class ClaudeCodeSubagentClient(BaseLM):
    """
    LM Client that routes queries through Claude Code's subagent mechanism.

    Instead of making API calls, this client leverages the fact that we're
    running inside Claude Code and can spawn task-based subagents.
    """

    def __init__(
        self,
        model_name: str = "claude-code-subagent",
        task_invoker: callable = None,
        **kwargs
    ):
        super().__init__(model_name=model_name, **kwargs)
        self.task_invoker = task_invoker
        self.call_count = 0
        self.total_chars_in = 0
        self.total_chars_out = 0

    def completion(self, prompt: str | list[dict[str, Any]], model: str | None = None) -> str:
        """
        Execute completion via Claude Code subagent.

        The task_invoker is a callback that invokes the Task tool with
        the given prompt and returns the subagent's response.
        """
        # Flatten prompt if it's a message list
        if isinstance(prompt, list):
            prompt = self._messages_to_string(prompt)

        self.call_count += 1
        self.total_chars_in += len(prompt)

        # Invoke via Task tool callback
        if self.task_invoker:
            response = self.task_invoker(prompt)
        else:
            response = f"[Mock response for: {prompt[:100]}...]"

        self.total_chars_out += len(response)
        return response

    async def acompletion(self, prompt: str | list[dict[str, Any]], model: str | None = None) -> str:
        """Async version - same as sync for subagent pattern."""
        return self.completion(prompt, model)

    def _messages_to_string(self, messages: list[dict[str, Any]]) -> str:
        """Convert message list to single string prompt."""
        parts = []
        for msg in messages:
            role = msg.get("role", "user")
            content = msg.get("content", "")
            parts.append(f"[{role.upper()}]: {content}")
        return "\n\n".join(parts)

    def get_usage_summary(self) -> UsageSummary:
        return UsageSummary(
            model_usage_summaries={
                self.model_name: ModelUsageSummary(
                    total_calls=self.call_count,
                    total_input_tokens=self.total_chars_in // 4,  # rough estimate
                    total_output_tokens=self.total_chars_out // 4,
                )
            }
        )

    def get_last_usage(self) -> ModelUsageSummary:
        return ModelUsageSummary(
            total_calls=1,
            total_input_tokens=0,
            total_output_tokens=0,
        )
```

### 4.3 Batched Query Optimization

For `llm_query_batched()`, we can spawn multiple parallel Task invocations:

```python
async def batched_completion(self, prompts: list[str]) -> list[str]:
    """Execute multiple prompts concurrently via parallel subagents."""
    import asyncio

    async def invoke_one(prompt: str) -> str:
        return await asyncio.to_thread(self.task_invoker, prompt)

    tasks = [invoke_one(p) for p in prompts]
    return await asyncio.gather(*tasks)
```

---

## 5. Environment Selection

### 5.1 Recommended Environment: ClaudeCodeEnvironment

For Claude Code integration, I recommend a **new custom environment** that:

1. **Uses Claude Code's existing sandbox** - Python via Bash tool
2. **Has workspace awareness** - Can reference files via paths
3. **Streams output** - Real-time visibility into execution

### 5.2 Security Considerations

| Risk | Mitigation |
|------|------------|
| **Code injection** | Restricted builtins (no eval/exec/compile) |
| **File system access** | Limit to workspace directory only |
| **Network access** | Disabled by default, opt-in for specific domains |
| **Resource exhaustion** | Timeout per code block, memory limits |
| **Infinite recursion** | Max depth limit, iteration caps |

### 5.3 ClaudeCodeEnvironment Implementation

```python
# rlm/integrations/claude_code/environment.py

import io
import sys
import time
import tempfile
import json
from pathlib import Path
from typing import Any
from contextlib import contextmanager

from rlm.environments.base_env import NonIsolatedEnv
from rlm.core.types import REPLResult, RLMChatCompletion


# Restricted builtins - more locked down than LocalREPL
_CLAUDE_CODE_SAFE_BUILTINS = {
    # Allowed
    "print": print,
    "len": len,
    "str": str,
    "int": int,
    "float": float,
    "list": list,
    "dict": dict,
    "set": set,
    "tuple": tuple,
    "bool": bool,
    "range": range,
    "enumerate": enumerate,
    "zip": zip,
    "map": map,
    "filter": filter,
    "sorted": sorted,
    "reversed": reversed,
    "min": min,
    "max": max,
    "sum": sum,
    "abs": abs,
    "round": round,
    "any": any,
    "all": all,
    "isinstance": isinstance,
    "type": type,
    "hasattr": hasattr,
    "getattr": getattr,
    "repr": repr,
    "format": format,
    "iter": iter,
    "next": next,

    # Exceptions
    "Exception": Exception,
    "ValueError": ValueError,
    "TypeError": TypeError,
    "KeyError": KeyError,
    "IndexError": IndexError,

    # Blocked (explicitly None)
    "eval": None,
    "exec": None,
    "compile": None,
    "globals": None,
    "locals": None,
    "open": None,  # Use workspace-aware file access instead
    "input": None,
    "__import__": None,  # Controlled imports only
}

# Allowed imports - curated safe list
_ALLOWED_IMPORTS = {
    "re", "json", "math", "collections", "itertools",
    "functools", "operator", "string", "textwrap",
    "datetime", "time", "random", "statistics",
    "pathlib", "typing", "dataclasses", "enum",
}


class ClaudeCodeEnvironment(NonIsolatedEnv):
    """
    Sandboxed Python environment for RLM execution within Claude Code.

    Features:
    - Restricted builtins for security
    - Workspace-aware file access
    - Streaming output capability
    - llm_query via subagent pattern
    """

    def __init__(
        self,
        workspace_root: str | Path,
        llm_query_fn: callable,
        llm_query_batched_fn: callable,
        context_payload: dict | list | str | None = None,
        output_callback: callable | None = None,
        max_output_chars: int = 50000,
        timeout_seconds: float = 60.0,
        **kwargs
    ):
        super().__init__(**kwargs)

        self.workspace_root = Path(workspace_root)
        self.llm_query_fn = llm_query_fn
        self.llm_query_batched_fn = llm_query_batched_fn
        self.output_callback = output_callback
        self.max_output_chars = max_output_chars
        self.timeout_seconds = timeout_seconds

        self._pending_llm_calls: list[RLMChatCompletion] = []

        self.setup()

        if context_payload is not None:
            self.load_context(context_payload)

    def setup(self):
        """Initialize the execution namespace."""
        self.globals: dict[str, Any] = {
            "__builtins__": _CLAUDE_CODE_SAFE_BUILTINS.copy(),
            "__name__": "__rlm_repl__",
        }
        self.locals: dict[str, Any] = {}

        # Add helper functions
        self.globals["llm_query"] = self._llm_query
        self.globals["llm_query_batched"] = self._llm_query_batched
        self.globals["FINAL_VAR"] = self._final_var
        self.globals["read_file"] = self._read_file
        self.globals["list_files"] = self._list_files

        # Add controlled import mechanism
        self.globals["import_module"] = self._controlled_import

    def _llm_query(self, prompt: str, model: str | None = None) -> str:
        """Query Claude via subagent."""
        try:
            start = time.perf_counter()
            result = self.llm_query_fn(prompt)
            elapsed = time.perf_counter() - start

            # Track call
            self._pending_llm_calls.append(RLMChatCompletion(
                root_model="claude-code-subagent",
                prompt=prompt,
                response=result,
                usage_summary=None,
                execution_time=elapsed,
            ))

            return result
        except Exception as e:
            return f"Error in llm_query: {e}"

    def _llm_query_batched(self, prompts: list[str], model: str | None = None) -> list[str]:
        """Query Claude with multiple prompts concurrently."""
        try:
            return self.llm_query_batched_fn(prompts)
        except Exception as e:
            return [f"Error in llm_query_batched: {e}"] * len(prompts)

    def _final_var(self, variable_name: str) -> str:
        """Return a variable's value as the final answer."""
        name = variable_name.strip().strip("\"'")
        if name in self.locals:
            return str(self.locals[name])
        return f"Error: Variable '{name}' not found"

    def _read_file(self, path: str) -> str:
        """Read a file from the workspace (workspace-scoped)."""
        filepath = self.workspace_root / path

        # Security: ensure path is within workspace
        try:
            filepath = filepath.resolve()
            if not str(filepath).startswith(str(self.workspace_root.resolve())):
                return f"Error: Access denied - {path} is outside workspace"
        except Exception:
            return f"Error: Invalid path - {path}"

        try:
            return filepath.read_text(encoding='utf-8', errors='replace')
        except FileNotFoundError:
            return f"Error: File not found - {path}"
        except Exception as e:
            return f"Error reading {path}: {e}"

    def _list_files(self, pattern: str = "**/*") -> list[str]:
        """List files in workspace matching pattern."""
        try:
            files = list(self.workspace_root.glob(pattern))
            return [str(f.relative_to(self.workspace_root)) for f in files if f.is_file()]
        except Exception as e:
            return [f"Error: {e}"]

    def _controlled_import(self, module_name: str):
        """Import from allowed modules only."""
        if module_name not in _ALLOWED_IMPORTS:
            raise ImportError(f"Module '{module_name}' is not allowed. Allowed: {_ALLOWED_IMPORTS}")

        import importlib
        return importlib.import_module(module_name)

    def load_context(self, context_payload: dict | list | str):
        """Make context available to executed code."""
        if isinstance(context_payload, str):
            self.locals["context"] = context_payload
        else:
            self.locals["context"] = context_payload

    @contextmanager
    def _capture_output(self):
        """Capture stdout/stderr during execution."""
        old_stdout, old_stderr = sys.stdout, sys.stderr
        stdout_buf, stderr_buf = io.StringIO(), io.StringIO()

        try:
            sys.stdout, sys.stderr = stdout_buf, stderr_buf
            yield stdout_buf, stderr_buf
        finally:
            sys.stdout, sys.stderr = old_stdout, old_stderr

    def execute_code(self, code: str) -> REPLResult:
        """Execute code in the sandboxed namespace."""
        start_time = time.perf_counter()
        self._pending_llm_calls = []

        with self._capture_output() as (stdout_buf, stderr_buf):
            try:
                combined = {**self.globals, **self.locals}
                exec(code, combined, combined)

                # Update locals with new variables
                for key, value in combined.items():
                    if key not in self.globals and not key.startswith("_"):
                        self.locals[key] = value

                stdout = stdout_buf.getvalue()
                stderr = stderr_buf.getvalue()

            except Exception as e:
                stdout = stdout_buf.getvalue()
                stderr = stderr_buf.getvalue() + f"\n{type(e).__name__}: {e}"

        # Truncate output if needed
        if len(stdout) > self.max_output_chars:
            stdout = stdout[:self.max_output_chars] + "\n[OUTPUT TRUNCATED]"

        # Stream output if callback provided
        if self.output_callback and stdout:
            self.output_callback(stdout)

        return REPLResult(
            stdout=stdout,
            stderr=stderr,
            locals={k: repr(v)[:1000] for k, v in self.locals.items()},
            execution_time=time.perf_counter() - start_time,
            rlm_calls=self._pending_llm_calls.copy(),
        )

    def cleanup(self):
        """Clean up resources."""
        self.globals.clear()
        self.locals.clear()
```

### 5.4 Environment Comparison

| Environment | Isolation | Speed | Workspace Access | Best For |
|-------------|-----------|-------|------------------|----------|
| **ClaudeCodeEnvironment** | Medium | Fast | Full | Claude Code integration |
| LocalREPL | Low | Fast | Host system | Local development |
| DockerREPL | High | Slow | Mounted volumes | Untrusted code |
| ModalREPL | Very High | Slow | Cloud only | Production/security |

**Recommendation**: Use `ClaudeCodeEnvironment` for Claude Code integration since:
- It shares Claude Code's existing sandbox constraints
- No Docker/container overhead
- Direct workspace access for file operations
- Real-time output streaming

---

## 6. User Experience

### 6.1 Progress Updates

The skill should provide real-time feedback during RLM execution:

```
[RLM] Starting recursive analysis...
[RLM] Context: 12 files, 156,432 characters
[RLM] Iteration 1: Examining context structure
  > Context is a list of 12 Python files
  > Largest file: src/main.py (42,103 chars)
  > Planning 3-chunk analysis strategy

[RLM] Iteration 2: Analyzing chunk 1/3
  > Querying sub-LLM with 52K chars
  > Found: 3 potential issues in authentication module

[RLM] Iteration 3: Analyzing chunk 2/3
  > Querying sub-LLM with 48K chars
  > Found: Memory leak pattern in data processing

[RLM] Iteration 4: Analyzing chunk 3/3
  > Querying sub-LLM with 56K chars
  > Found: No issues in utility modules

[RLM] Iteration 5: Synthesizing results
  > Aggregating 3 chunk analyses
  > Generating final report

[RLM] Complete! (5 iterations, 23.4s, 4 sub-queries)
```

### 6.2 Progress Emitter Implementation

```python
# rlm/integrations/claude_code/progress.py

from dataclasses import dataclass
from typing import Literal
from datetime import datetime


@dataclass
class ProgressUpdate:
    """Structured progress update for user visibility."""
    iteration: int
    phase: Literal["start", "code", "llm_query", "result", "final"]
    message: str
    details: dict | None = None
    timestamp: datetime = None

    def __post_init__(self):
        if self.timestamp is None:
            self.timestamp = datetime.now()

    def format(self) -> str:
        """Format for display to user."""
        prefix = f"[RLM] Iteration {self.iteration}"

        if self.phase == "start":
            return f"{prefix}: {self.message}"
        elif self.phase == "code":
            return f"  > Executing: {self.message[:60]}..."
        elif self.phase == "llm_query":
            return f"  > Sub-query: {self.message}"
        elif self.phase == "result":
            return f"  > Result: {self.message}"
        elif self.phase == "final":
            return f"[RLM] Complete! {self.message}"

        return f"{prefix}: {self.message}"


class ProgressEmitter:
    """Emits progress updates during RLM execution."""

    def __init__(self, callback: callable = None):
        self.callback = callback or print
        self.start_time = None
        self.updates: list[ProgressUpdate] = []

    def start(self, context_summary: str):
        """Emit start message."""
        self.start_time = datetime.now()
        self._emit(ProgressUpdate(
            iteration=0,
            phase="start",
            message=f"Starting recursive analysis...\n[RLM] {context_summary}"
        ))

    def iteration_start(self, iteration: int, message: str):
        """Emit iteration start."""
        self._emit(ProgressUpdate(
            iteration=iteration,
            phase="start",
            message=message
        ))

    def code_execution(self, iteration: int, code_snippet: str):
        """Emit code execution update."""
        # Show first line of code
        first_line = code_snippet.split('\n')[0]
        self._emit(ProgressUpdate(
            iteration=iteration,
            phase="code",
            message=first_line
        ))

    def llm_query(self, iteration: int, prompt_preview: str, chars: int):
        """Emit LLM query update."""
        self._emit(ProgressUpdate(
            iteration=iteration,
            phase="llm_query",
            message=f"Querying ({chars:,} chars): {prompt_preview[:40]}..."
        ))

    def result(self, iteration: int, output_preview: str):
        """Emit result update."""
        self._emit(ProgressUpdate(
            iteration=iteration,
            phase="result",
            message=output_preview[:100]
        ))

    def complete(self, iterations: int, sub_queries: int):
        """Emit completion message."""
        elapsed = (datetime.now() - self.start_time).total_seconds()
        self._emit(ProgressUpdate(
            iteration=iterations,
            phase="final",
            message=f"({iterations} iterations, {elapsed:.1f}s, {sub_queries} sub-queries)"
        ))

    def _emit(self, update: ProgressUpdate):
        """Emit update via callback."""
        self.updates.append(update)
        self.callback(update.format())
```

### 6.3 Error Handling

```python
class RLMError(Exception):
    """Base exception for RLM errors."""
    pass

class ContextAssemblyError(RLMError):
    """Failed to assemble context."""
    pass

class ExecutionTimeoutError(RLMError):
    """Code execution exceeded timeout."""
    pass

class MaxIterationsError(RLMError):
    """Reached maximum iteration limit without FINAL."""
    pass

class SubqueryError(RLMError):
    """Sub-LLM query failed."""
    pass
```

User-facing error messages:

```
[RLM] Error: Failed to read file 'nonexistent.py' - file not found
  > Continuing with available context...

[RLM] Error: Sub-query timed out after 30s
  > Retrying with smaller context...

[RLM] Warning: Reached iteration limit (30)
  > Forcing final answer from current state...
```

---

## 7. Implementation Steps

### Phase 1: Core Infrastructure (Week 1)

1. **Create skill definition file**
   ```bash
   mkdir -p .claude/skills
   touch .claude/skills/rlm.md
   ```

2. **Implement ClaudeCodeEnvironment**
   ```bash
   mkdir -p rlm/integrations/claude_code
   touch rlm/integrations/claude_code/__init__.py
   touch rlm/integrations/claude_code/environment.py
   ```

3. **Implement Context Assembler**
   ```bash
   touch rlm/integrations/claude_code/context.py
   ```

4. **Add unit tests**
   ```bash
   mkdir -p tests/integrations/claude_code
   touch tests/integrations/claude_code/test_environment.py
   touch tests/integrations/claude_code/test_context.py
   ```

### Phase 2: Subagent Integration (Week 2)

5. **Implement ClaudeCodeSubagentClient**
   ```bash
   touch rlm/integrations/claude_code/client.py
   ```

6. **Create RLM Orchestrator for Claude Code**
   ```bash
   touch rlm/integrations/claude_code/orchestrator.py
   ```

7. **Implement Progress Emitter**
   ```bash
   touch rlm/integrations/claude_code/progress.py
   ```

8. **Integration tests with mock Task tool**

### Phase 3: Skill Integration (Week 3)

9. **Complete skill definition with examples**
   - Add trigger patterns
   - Add usage documentation
   - Add example workflows

10. **End-to-end testing**
    - Test with real Claude Code sessions
    - Test various context sizes
    - Test error scenarios

11. **Performance optimization**
    - Parallel sub-query batching
    - Context streaming for large files
    - Caching for repeated queries

### Phase 4: Polish (Week 4)

12. **User experience refinements**
    - Improve progress formatting
    - Add verbose/quiet modes
    - Better error messages

13. **Documentation**
    - Update AGENTS.md
    - Add integration guide
    - API reference

14. **Security review**
    - Audit sandbox restrictions
    - Test path traversal prevention
    - Validate import restrictions

---

## 8. File Structure

```
rlm/
├── integrations/
│   └── claude_code/
│       ├── __init__.py
│       ├── client.py           # ClaudeCodeSubagentClient
│       ├── context.py          # ContextAssembler, ContextSpec
│       ├── environment.py      # ClaudeCodeEnvironment
│       ├── orchestrator.py     # Main RLM loop for Claude Code
│       ├── progress.py         # ProgressEmitter, ProgressUpdate
│       └── errors.py           # Custom exceptions
│
├── skills/                      # Skill definition templates
│   └── rlm.md                  # Template for .claude/skills/rlm.md
│
└── tests/
    └── integrations/
        └── claude_code/
            ├── __init__.py
            ├── test_environment.py
            ├── test_context.py
            ├── test_client.py
            ├── test_orchestrator.py
            └── conftest.py      # Fixtures
```

### New Files to Create

| File | Purpose |
|------|---------|
| `rlm/integrations/__init__.py` | Integration package marker |
| `rlm/integrations/claude_code/__init__.py` | Claude Code integration exports |
| `rlm/integrations/claude_code/client.py` | Subagent-based LLM client |
| `rlm/integrations/claude_code/context.py` | Context assembly from workspace |
| `rlm/integrations/claude_code/environment.py` | Sandboxed execution environment |
| `rlm/integrations/claude_code/orchestrator.py` | Main orchestration logic |
| `rlm/integrations/claude_code/progress.py` | Progress streaming |
| `rlm/integrations/claude_code/errors.py` | Error types |
| `rlm/skills/rlm.md` | Skill template |

### Files to Modify

| File | Changes |
|------|---------|
| `rlm/__init__.py` | Export integration module |
| `rlm/environments/__init__.py` | Register ClaudeCodeEnvironment |
| `rlm/clients/__init__.py` | Register ClaudeCodeSubagentClient |
| `pyproject.toml` | Add optional [claude-code] extras |
| `AGENTS.md` | Add Claude Code integration docs |

---

## 9. Risks and Mitigations

### 9.1 Technical Risks

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| **Subagent latency** | Medium | Medium | Implement caching, batch queries, set reasonable timeouts |
| **Context size limits** | High | Medium | Progressive summarization, smart chunking |
| **Sandbox escapes** | Low | High | Defense in depth, minimal builtins, path validation |
| **Infinite loops** | Medium | Low | Hard iteration limits, timeout per block |
| **Memory exhaustion** | Medium | Medium | Output size limits, variable cleanup |

### 9.2 Integration Risks

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| **Task tool API changes** | Low | High | Abstract subagent interface, version checks |
| **Skill loading failures** | Medium | Medium | Graceful fallback, clear error messages |
| **Claude Code version incompatibility** | Medium | High | Feature detection, minimum version requirements |

### 9.3 User Experience Risks

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| **Confusing output** | Medium | Medium | Clear progress prefixes, structured updates |
| **Unexpected costs** | Medium | High | Show token counts, confirm before large operations |
| **Long wait times** | High | Medium | Streaming updates, estimated time remaining |

### 9.4 Contingency Plans

1. **If subagent pattern fails**: Fall back to direct API calls via AnthropicClient
2. **If sandbox is too restrictive**: Offer opt-in "trusted mode" with full LocalREPL
3. **If context is too large**: Implement automatic summarization layer before RLM

---

## 10. Success Criteria

### 10.1 Functional Requirements

- [ ] RLM skill activates on appropriate prompts
- [ ] Context assembly from glob patterns works
- [ ] Python code executes in sandbox correctly
- [ ] `llm_query()` invokes subagent and returns response
- [ ] `FINAL()` terminates loop and returns answer
- [ ] Progress updates stream in real-time

### 10.2 Non-Functional Requirements

- [ ] First iteration starts within 2 seconds of invocation
- [ ] Sub-queries complete within 30 seconds each
- [ ] Total RLM execution under 5 minutes for typical tasks
- [ ] Memory usage stays under 500MB

### 10.3 Security Requirements

- [ ] No file access outside workspace
- [ ] Blocked builtins cannot be bypassed
- [ ] Import restrictions enforced
- [ ] No network access from sandbox

---

## Appendix A: Example Session

```
User: Use RLM to analyze all Python files in src/ and find functions
      longer than 50 lines that should be refactored.

Claude Code: [Loading RLM skill...]

[RLM] Starting recursive analysis...
[RLM] Context: 8 Python files, 23,456 characters

[RLM] Iteration 1: Examining context
```repl
print(f"Files: {len(context)}")
for f in context:
    print(f"  {f['path']}: {len(f['content'])} chars")
```
  > Files: 8
  > src/main.py: 8234 chars
  > src/utils.py: 4521 chars
  > ...

[RLM] Iteration 2: Extracting functions
```repl
re = import_module('re')
functions = []
for file in context:
    matches = re.findall(r'def (\w+)\([^)]*\):', file['content'])
    # Count lines per function...
    functions.append(...)
print(f"Found {len(functions)} functions")
```
  > Found 34 functions

[RLM] Iteration 3: Analyzing long functions
```repl
long_functions = [f for f in functions if f['lines'] > 50]
analyses = llm_query_batched([
    f"Analyze this function and suggest refactoring:\n{f['code']}"
    for f in long_functions
])
```
  > Sub-query: Analyzing 4 long functions...

[RLM] Iteration 4: Compiling report
```repl
report = llm_query(f"Create a refactoring report:\n{analyses}")
print(report)
```

FINAL(report)

[RLM] Complete! (4 iterations, 18.2s, 5 sub-queries)

## Refactoring Report

### 1. `process_data()` in src/main.py (67 lines)
**Issues**: Does too many things - parsing, validation, and transformation
**Suggestion**: Split into `parse_input()`, `validate_data()`, `transform_data()`

### 2. `generate_report()` in src/reports.py (54 lines)
**Issues**: Mixed formatting and data logic
**Suggestion**: Extract `ReportFormatter` class

...
```

---

## Appendix B: Alternative Approaches Considered

### B.1 Docker-Based Environment

**Rejected because**: Adds latency and complexity for Claude Code's already-sandboxed context.

### B.2 Separate API Server

**Rejected because**: Requires running infrastructure outside Claude Code, complicates deployment.

### B.3 Pure Prompt-Based RLM

**Rejected because**: Loses the power of actual code execution and state management.

### B.4 MCP Integration

**Considered for future**: Could expose RLM as an MCP server, allowing other tools to use it.

---

*End of Agent 1 Integration Plan*
