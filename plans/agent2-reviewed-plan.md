# Agent 2 Plan Review: RLM-Claude Code Integration

## Critique Summary

Agent 2's plan is **ambitious and thorough** but suffers from **significant over-engineering** that would make implementation impractical within any reasonable timeframe. The plan proposes enterprise-grade infrastructure (microservices, Kubernetes, vector databases, multi-level caching) for what should be a straightforward skill integration. Most critically, it **misunderstands Claude Code's architecture** - Claude Code uses markdown-based slash commands, not a formal plugin system with manifests and TypeScript interfaces.

The plan also conflates "scalability" with "complexity". RLM already handles the core challenge of processing large contexts through recursive decomposition. The integration layer doesn't need to replicate this complexity - it needs to expose RLM's capabilities cleanly.

---

## Strengths

### Well-Done Aspects

1. **Comprehensive Documentation**: The plan is well-structured with clear sections, diagrams, and code examples.

2. **Multi-Model Concept**: The tiered model routing idea (root/workhorse/speed) is valid and aligns with RLM's existing `other_backends` support.

3. **Caching Recognition**: Identifying that repeated sub-queries can benefit from caching is correct, though the implementation is overcomplicated.

4. **Testing Strategy**: The test structure (unit/integration/performance/edge cases) is well-organized.

5. **Risk Identification**: Security, reliability, and cost risks are correctly identified.

6. **Progress Visualization**: The idea of showing RLM execution progress to users is valuable for long-running tasks.

7. **Checkpoint/Resume Concept**: For very long tasks, pause/resume is genuinely useful (though implementation is overcomplicated).

---

## Weaknesses & Fixes

### Critical Issues

| Issue | Problem | Fix |
|-------|---------|-----|
| **Architecture Mismatch** | Proposes plugin manifests and TypeScript interfaces, but Claude Code uses markdown slash commands | Implement as a simple `.claude/commands/rlm.md` slash command |
| **Microservices Overkill** | Containerized RLM service, gRPC, Kubernetes pods for a library that runs in-process | RLM is designed as a library - use it directly, no service layer |
| **12-Week Timeline** | Far too aggressive for proposed scope; also far too long for actual need | Realistic: 2-3 weeks for practical integration |
| **Container Pool** | "Pre-warmed 3-5 containers" is expensive and unnecessary for CLI tool | Use RLM's existing environment system on-demand |
| **L3 Semantic Cache** | Vector DB with embeddings adds massive infrastructure dependency | Simple LRU cache is sufficient for initial integration |

### Moderate Issues

| Issue | Problem | Fix |
|-------|---------|-----|
| **Environment State Serialization** | Claims to serialize Python locals, which fails for non-serializable objects (file handles, closures, connections) | Checkpoint only serializable state; accept limitations |
| **AdaptiveBatcher** | LLM APIs don't support true batching; this adds latency without benefit | Use RLM's existing `llm_query_batched` which handles concurrency |
| **FastAPI Service Wrapper** | Adds latency, deployment complexity, network errors | Call RLM directly as a library |
| **WebSocket Updates** | Complex for a CLI tool | Use simple callback/polling for progress updates |
| **Task Detection ML** | "Adaptive learning" and "ML signals" add undefined complexity | Use simple heuristics and explicit triggers |

### Minor Issues

| Issue | Problem | Fix |
|-------|---------|-----|
| **"Near-infinite context"** | Oversells capabilities; still limited by per-call context windows | Accurate messaging: "large context processing via decomposition" |
| **Mermaid Trace Diagrams** | Nice-to-have, not essential | Defer to later phase |
| **Budget Tracking** | Complex with "tier downgrade strategies" | Simple token counting and cost estimation |

---

## Revised Plan

# RLM-Claude Code Integration: Practical Implementation

## Executive Summary

This plan integrates RLM (Recursive Language Models) into Claude Code as a slash command skill. The integration enables users to process large contexts that exceed normal context windows through RLM's recursive decomposition approach. The focus is on **simplicity, reliability, and developer experience** - not enterprise infrastructure.

**Key Principle**: RLM is already a well-designed library. The integration layer should be thin, exposing its capabilities without adding unnecessary complexity.

---

## 1. Architecture: Simple and Direct

### 1.1 High-Level Design

```
+------------------------------------------------------------------+
|                      Claude Code Session                          |
|                                                                   |
|  User types: /rlm analyze all files in src/                       |
|                           |                                       |
|                           v                                       |
|  +---------------------------+    +---------------------------+   |
|  |   .claude/commands/rlm.md |    |   rlm_skill.py            |   |
|  |   (Slash command def)     |--->|   (Python integration)    |   |
|  +---------------------------+    +---------------------------+   |
|                                              |                    |
|                                              v                    |
|                                   +------------------+            |
|                                   |   RLM Library    |            |
|                                   |   (rlm.RLM)      |            |
|                                   +------------------+            |
|                                              |                    |
|                      +----------+------------+------------+       |
|                      |          |            |            |       |
|                      v          v            v            v       |
|                  LocalREPL  DockerREPL  ModalREPL   LMHandler     |
|                                                     (sub-calls)   |
+------------------------------------------------------------------+
```

### 1.2 Component Overview

| Component | Purpose | Complexity |
|-----------|---------|------------|
| `rlm.md` | Slash command definition | Minimal |
| `rlm_skill.py` | Thin wrapper around RLM | Low |
| RLM library | Core recursive processing | Already exists |

**No additional services, containers, or infrastructure required.**

---

## 2. Slash Command Implementation

### 2.1 Command Definition

```markdown
<!-- .claude/commands/rlm.md -->
# RLM - Recursive Language Model Processing

Process large contexts or complex tasks using recursive decomposition.

## Usage
/rlm <task description>
/rlm --file <path> <question about file>
/rlm --dir <path> <question about directory>

## Examples
- /rlm summarize all Python files in src/
- /rlm --file large_doc.pdf What are the key findings?
- /rlm compare the implementations in module_a/ and module_b/

## Options
- --env: Environment type (local, docker, modal). Default: local
- --max-iter: Maximum iterations. Default: 30
- --verbose: Show detailed progress
- --model: Override model for sub-calls

When activated, this skill will:
1. Gather the specified context (files, directories, or inline content)
2. Initialize an RLM session with appropriate configuration
3. Execute recursive decomposition to process the context
4. Return the synthesized result

$ARGUMENTS
```

### 2.2 Python Integration

```python
# rlm_skill.py - Thin integration layer

import os
from pathlib import Path
from typing import Any, Callable

from rlm import RLM
from rlm.logger import RLMLogger


class RLMSkill:
    """
    Minimal integration of RLM for Claude Code.
    Focuses on simplicity and reliability.
    """

    def __init__(
        self,
        model_name: str = "claude-sonnet-4-20250514",
        environment: str = "local",
        max_iterations: int = 30,
        verbose: bool = True,
        on_progress: Callable[[dict], None] | None = None,
    ):
        self.model_name = model_name
        self.environment = environment
        self.max_iterations = max_iterations
        self.verbose = verbose
        self.on_progress = on_progress

    def process(
        self,
        task: str,
        context: str | list[str] | dict[str, Any] | None = None,
        files: list[Path] | None = None,
        directory: Path | None = None,
    ) -> str:
        """
        Process a task with optional context using RLM.

        Args:
            task: The task description / question
            context: Direct context (string, list, or dict)
            files: List of file paths to include as context
            directory: Directory to scan for context

        Returns:
            The RLM's final answer
        """
        # Build context from various sources
        full_context = self._build_context(context, files, directory)

        # Configure RLM
        rlm = RLM(
            backend="anthropic",
            backend_kwargs={
                "model_name": self.model_name,
                "api_key": os.getenv("ANTHROPIC_API_KEY"),
            },
            environment=self.environment,
            environment_kwargs={},
            max_iterations=self.max_iterations,
            verbose=self.verbose,
        )

        # Execute and return
        result = rlm.completion(prompt=full_context, root_prompt=task)
        return result.response

    def _build_context(
        self,
        context: str | list[str] | dict | None,
        files: list[Path] | None,
        directory: Path | None,
    ) -> str | list[str] | dict:
        """Build context from various input sources."""
        if context is not None:
            return context

        if files:
            return self._read_files(files)

        if directory:
            return self._read_directory(directory)

        return ""

    def _read_files(self, paths: list[Path]) -> list[str]:
        """Read multiple files into context list."""
        contents = []
        for path in paths:
            if path.exists() and path.is_file():
                try:
                    content = path.read_text(encoding="utf-8", errors="replace")
                    contents.append(f"=== {path} ===\n{content}")
                except Exception as e:
                    contents.append(f"=== {path} ===\n[Error reading: {e}]")
        return contents

    def _read_directory(
        self,
        directory: Path,
        extensions: set[str] | None = None,
        max_files: int = 100,
    ) -> list[str]:
        """Recursively read files from directory."""
        if extensions is None:
            extensions = {".py", ".js", ".ts", ".md", ".txt", ".json", ".yaml", ".yml"}

        files = []
        for path in directory.rglob("*"):
            if path.is_file() and path.suffix in extensions:
                files.append(path)
                if len(files) >= max_files:
                    break

        return self._read_files(files)
```

---

## 3. Activation Strategy

### 3.1 Explicit Activation Only (Phase 1)

For the initial release, use **explicit activation only**:

- `/rlm <task>` - User explicitly invokes RLM
- No auto-detection (too risky for false positives)

### 3.2 Simple Heuristics (Phase 2)

After gaining user feedback, add optional suggestions:

```python
def should_suggest_rlm(context_size: int, task_type: str) -> bool:
    """
    Simple heuristic for suggesting RLM use.
    Returns True if RLM might help, but doesn't auto-activate.
    """
    # Large context (>200K chars)
    if context_size > 200_000:
        return True

    # Multi-file operations
    if "all files" in task_type.lower() or "every file" in task_type.lower():
        return True

    # Comparison tasks
    if "compare" in task_type.lower() and "files" in task_type.lower():
        return True

    return False
```

**No ML, no "adaptive learning", no complex detection engines.**

---

## 4. Multi-Model Support

### 4.1 Simple Tiered Approach

RLM already supports multiple backends via `other_backends`. Use this directly:

```python
def create_rlm_with_tiers(
    root_model: str = "claude-sonnet-4-20250514",
    sub_model: str = "claude-sonnet-4-20250514",
) -> RLM:
    """
    Create RLM with tiered model configuration.

    Root model: Used for orchestration and final synthesis
    Sub model: Used for chunk analysis via llm_query()
    """
    return RLM(
        backend="anthropic",
        backend_kwargs={
            "model_name": root_model,
            "api_key": os.getenv("ANTHROPIC_API_KEY"),
        },
        other_backends=["anthropic"],
        other_backend_kwargs=[{
            "model_name": sub_model,
            "api_key": os.getenv("ANTHROPIC_API_KEY"),
        }],
        environment="local",
        max_iterations=30,
    )
```

### 4.2 User Configuration

Allow users to override via command flags:

```
/rlm --model claude-opus-4-5-20251101 --sub-model claude-haiku analyze this codebase
```

---

## 5. Caching (Minimal)

### 5.1 Simple In-Memory Cache

For the initial release, a simple LRU cache for repeated sub-queries:

```python
from functools import lru_cache
from hashlib import sha256


class SimpleCache:
    """
    Simple LRU cache for RLM sub-query responses.
    No Redis, no vector DB, no semantic matching.
    """

    def __init__(self, maxsize: int = 500):
        self._cache: dict[str, str] = {}
        self._maxsize = maxsize
        self._access_order: list[str] = []

    def _make_key(self, prompt: str, model: str) -> str:
        content = f"{model}:{prompt}"
        return sha256(content.encode()).hexdigest()[:32]

    def get(self, prompt: str, model: str) -> str | None:
        key = self._make_key(prompt, model)
        if key in self._cache:
            # Move to end (most recently used)
            self._access_order.remove(key)
            self._access_order.append(key)
            return self._cache[key]
        return None

    def set(self, prompt: str, model: str, response: str) -> None:
        key = self._make_key(prompt, model)

        # Evict if at capacity
        while len(self._cache) >= self._maxsize:
            oldest = self._access_order.pop(0)
            del self._cache[oldest]

        self._cache[key] = response
        self._access_order.append(key)
```

### 5.2 Future Enhancement

Semantic caching can be added later if metrics show significant benefit. Don't pre-optimize.

---

## 6. Progress Reporting

### 6.1 Simple Callback System

Use RLM's existing verbose output, enhanced with callbacks:

```python
from dataclasses import dataclass
from typing import Callable


@dataclass
class ProgressUpdate:
    iteration: int
    max_iterations: int
    phase: str  # "thinking", "executing", "sub_query"
    message: str
    tokens_used: int


class ProgressReporter:
    """Simple progress reporting for RLM execution."""

    def __init__(self, callback: Callable[[ProgressUpdate], None] | None = None):
        self.callback = callback
        self.iteration = 0
        self.tokens_used = 0

    def on_iteration_start(self, iteration: int, max_iterations: int):
        self.iteration = iteration
        if self.callback:
            self.callback(ProgressUpdate(
                iteration=iteration,
                max_iterations=max_iterations,
                phase="thinking",
                message=f"Iteration {iteration}/{max_iterations}",
                tokens_used=self.tokens_used,
            ))

    def on_code_execution(self, code_preview: str):
        if self.callback:
            self.callback(ProgressUpdate(
                iteration=self.iteration,
                max_iterations=30,
                phase="executing",
                message=f"Executing: {code_preview[:50]}...",
                tokens_used=self.tokens_used,
            ))

    def on_complete(self, final_answer: str):
        if self.callback:
            self.callback(ProgressUpdate(
                iteration=self.iteration,
                max_iterations=self.iteration,
                phase="complete",
                message="Done",
                tokens_used=self.tokens_used,
            ))
```

### 6.2 CLI Display

For CLI, use simple progress indicators:

```
[RLM] Iteration 3/30 - Analyzing chunk 2 of 5...
[RLM] Sub-query: "Summarize authentication logic"
[RLM] Iteration 4/30 - Synthesizing results...
[RLM] Complete (4 iterations, 45,230 tokens)
```

---

## 7. Error Handling

### 7.1 Fail Fast, Clear Messages

Following RLM's philosophy of "fail fast, fail loud":

```python
class RLMSkillError(Exception):
    """Base exception for RLM skill errors."""
    pass


class ContextTooLargeError(RLMSkillError):
    """Context exceeds RLM's processing capability."""

    def __init__(self, size: int, limit: int):
        super().__init__(
            f"Context size ({size:,} chars) exceeds limit ({limit:,} chars). "
            "Consider filtering to specific files or directories."
        )


class EnvironmentError(RLMSkillError):
    """Environment setup or execution failed."""
    pass


class ModelError(RLMSkillError):
    """LLM API error."""
    pass


def run_with_error_handling(skill: RLMSkill, task: str, **kwargs) -> str:
    """Execute RLM skill with clear error messages."""
    try:
        return skill.process(task, **kwargs)
    except TimeoutError:
        raise RLMSkillError(
            "RLM execution timed out. Try a smaller context or simpler task."
        )
    except Exception as e:
        if "rate_limit" in str(e).lower():
            raise RLMSkillError(
                "API rate limit reached. Wait a moment and try again."
            )
        if "context_length" in str(e).lower():
            raise RLMSkillError(
                "Model context limit reached during processing. "
                "RLM will try to handle this, but the task may be too complex."
            )
        raise RLMSkillError(f"RLM processing failed: {e}")
```

---

## 8. Implementation Timeline

### Phase 1: Core Integration (Week 1)

**Days 1-2: Basic slash command**
- Create `.claude/commands/rlm.md`
- Create `rlm_skill.py` with basic `process()` function
- Test with simple tasks

**Days 3-4: File/directory context**
- Implement `_read_files()` and `_read_directory()`
- Add file extension filtering
- Test with codebase analysis

**Day 5: Error handling and edge cases**
- Add proper error messages
- Handle timeouts
- Test failure scenarios

### Phase 2: Polish (Week 2)

**Days 1-2: Progress reporting**
- Implement `ProgressReporter`
- Add CLI display
- Test user experience

**Days 3-4: Multi-model support**
- Add `--model` and `--sub-model` flags
- Test different model combinations
- Document cost implications

**Day 5: Documentation and examples**
- Write user documentation
- Create example use cases
- Final testing

### Phase 3: Optional Enhancements (Week 3+)

Only if metrics show need:
- Simple in-memory cache
- Suggestion heuristics (not auto-activation)
- Additional environment support

---

## 9. Testing Strategy

### 9.1 Unit Tests

```python
# tests/skill/test_rlm_skill.py

import pytest
from pathlib import Path
from rlm_skill import RLMSkill


class TestRLMSkill:

    def test_build_context_from_string(self):
        skill = RLMSkill()
        context = skill._build_context("test content", None, None)
        assert context == "test content"

    def test_build_context_from_files(self, tmp_path):
        # Create test files
        file1 = tmp_path / "a.py"
        file1.write_text("print('hello')")
        file2 = tmp_path / "b.py"
        file2.write_text("print('world')")

        skill = RLMSkill()
        context = skill._build_context(None, [file1, file2], None)

        assert len(context) == 2
        assert "hello" in context[0]
        assert "world" in context[1]

    def test_read_directory_respects_extensions(self, tmp_path):
        # Create files with various extensions
        (tmp_path / "code.py").write_text("python")
        (tmp_path / "data.json").write_text("{}")
        (tmp_path / "image.png").write_bytes(b"binary")

        skill = RLMSkill()
        context = skill._read_directory(tmp_path, extensions={".py"})

        assert len(context) == 1
        assert "python" in context[0]

    def test_read_directory_respects_max_files(self, tmp_path):
        # Create many files
        for i in range(50):
            (tmp_path / f"file{i}.py").write_text(f"content {i}")

        skill = RLMSkill()
        context = skill._read_directory(tmp_path, max_files=10)

        assert len(context) == 10
```

### 9.2 Integration Tests

```python
# tests/skill/test_integration.py

import pytest
from unittest.mock import patch, MagicMock
from rlm_skill import RLMSkill


class TestRLMIntegration:

    @pytest.mark.integration
    def test_simple_task_completes(self):
        """Verify RLM completes a simple task."""
        skill = RLMSkill(max_iterations=5)
        result = skill.process(
            task="What is 2^10?",
            context="Calculate powers of 2",
        )
        assert "1024" in result

    @pytest.mark.integration
    def test_file_analysis(self, tmp_path):
        """Verify file analysis works."""
        test_file = tmp_path / "example.py"
        test_file.write_text("def hello(): return 'world'")

        skill = RLMSkill(max_iterations=5)
        result = skill.process(
            task="What does the hello function return?",
            files=[test_file],
        )
        assert "world" in result.lower()


class TestErrorHandling:

    def test_missing_api_key_error(self):
        """Clear error when API key missing."""
        with patch.dict("os.environ", {}, clear=True):
            skill = RLMSkill()
            with pytest.raises(ValueError, match="API"):
                skill.process("test")

    def test_nonexistent_file_handled(self, tmp_path):
        """Gracefully handle missing files."""
        skill = RLMSkill()
        context = skill._read_files([tmp_path / "nonexistent.py"])
        assert len(context) == 0  # or contains error message
```

### 9.3 Manual Testing Checklist

```markdown
## Pre-Release Testing

### Basic Functionality
- [ ] `/rlm "Calculate 2^10"` returns correct answer
- [ ] `/rlm --file README.md "Summarize this"` works
- [ ] `/rlm --dir src/ "List all functions"` works

### Error Cases
- [ ] Missing API key shows clear error
- [ ] Invalid file path shows clear error
- [ ] Timeout shows clear message

### Progress Display
- [ ] Iteration count updates
- [ ] Sub-query activity shown
- [ ] Completion message displayed

### Model Options
- [ ] `--model` flag works
- [ ] `--sub-model` flag works
- [ ] Invalid model name shows error
```

---

## 10. Security Considerations

### 10.1 Environment Selection

| Environment | Use Case | Risk Level |
|-------------|----------|------------|
| `local` | Trusted tasks, development | Medium |
| `docker` | Untrusted content | Low |
| `modal` | Production, external input | Very Low |

**Default to `local` for simplicity, document security implications.**

### 10.2 Input Sanitization

```python
def sanitize_file_path(path: str, allowed_base: Path) -> Path | None:
    """
    Sanitize file path to prevent directory traversal.
    Returns None if path is outside allowed base.
    """
    try:
        resolved = Path(path).resolve()
        if allowed_base.resolve() in resolved.parents or resolved == allowed_base.resolve():
            return resolved
        return None
    except Exception:
        return None
```

### 10.3 API Key Handling

- Read from environment variables only
- Never log API keys
- Never include in error messages

---

## 11. What This Plan Does NOT Include

Explicitly excluding from initial scope:

1. **Microservices architecture** - RLM works as a library
2. **Container orchestration** - Use RLM's built-in environments
3. **Vector database caching** - Simple LRU sufficient
4. **Kubernetes deployment** - Not needed for CLI tool
5. **WebSocket real-time updates** - Callbacks sufficient
6. **ML-based task detection** - Simple heuristics only
7. **Automatic activation** - Explicit only, to avoid surprises
8. **TypeScript plugin interfaces** - Claude Code uses markdown commands
9. **gRPC communication** - Direct library calls
10. **"Enterprise-grade observability"** - Verbose logging is enough

---

## 12. Success Criteria

### Minimum Viable Product

- [ ] `/rlm` command works in Claude Code
- [ ] Can process files and directories
- [ ] Shows progress during execution
- [ ] Clear error messages
- [ ] Documentation exists

### Quality Targets

| Metric | Target |
|--------|--------|
| First response latency | <3 seconds |
| Completion rate | >95% of valid tasks |
| User satisfaction | Positive feedback on UX |

---

## Conclusion

This revised plan focuses on **practical integration** rather than theoretical enterprise architecture. Key changes from the original:

1. **10x simpler architecture** - Direct library usage, no microservices
2. **Realistic timeline** - 2-3 weeks instead of 12
3. **Correct integration approach** - Markdown slash commands, not plugin manifests
4. **Progressive enhancement** - Start simple, add complexity only if needed
5. **Explicit activation** - No risky auto-detection

The goal is to get RLM capabilities into Claude Code users' hands quickly and reliably, then iterate based on real usage feedback.
