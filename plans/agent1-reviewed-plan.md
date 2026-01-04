# Agent 1 Plan Review: RLM-Claude Code Integration

**Reviewer**: Agent 2 (Critical Review)
**Date**: 2026-01-04
**Original Plan**: `/home/user/rlm/plans/agent1-initial-plan.md`

---

## Critique Summary

Agent 1's plan presents an ambitious vision for integrating RLM into Claude Code, but contains **fundamental architectural misconceptions** that make the proposed implementation unworkable. The plan conflates Claude Code's skill system with Python code execution, proposes a security model with known bypasses, and critically misunderstands how Python code running in Claude Code could communicate with Claude's LLM capabilities.

The core issue is the "Task tool callback" mechanism: **there is no way for Python code running in Claude Code's Bash environment to invoke Claude's tools**. Claude Code's tools (Task, Glob, Read, etc.) are invoked by the LLM in response to prompts, not programmatically from user code. This invalidates the entire `ClaudeCodeSubagentClient` design.

---

## Strengths

### 1. Clear Vision and Goals
The plan articulates a compelling use case: leveraging RLM's recursive reasoning capabilities within Claude Code sessions for complex tasks like codebase analysis.

### 2. Streaming Progress UX
The progress update design (`[RLM] Iteration 1: Examining context...`) is well-thought-out and would provide good user visibility into RLM execution.

### 3. Environment Comparison Table
The comparison between `LocalREPL`, `DockerREPL`, `ModalREPL`, and the proposed `ClaudeCodeEnvironment` helps clarify tradeoffs.

### 4. Thorough Risk Assessment
Section 9 identifies legitimate risks including subagent latency, context size limits, sandbox escapes, and user experience issues.

### 5. Context Assembly Design
The `ContextAssembler` and `ContextSpec` classes provide a reasonable abstraction for gathering files and data.

### 6. Code Examples
The detailed code samples make the intent clear and would be helpful for actual implementation.

---

## Weaknesses & Fixes

### Critical Issue 1: Task Tool Callback is Impossible

**Problem**: The plan assumes Python code can invoke Claude's "Task tool" via a callback:

```python
class ClaudeCodeSubagentClient(BaseLM):
    def __init__(self, task_invoker: callable = None, **kwargs):
        self.task_invoker = task_invoker  # HOW IS THIS WIRED?

    def completion(self, prompt: str) -> str:
        response = self.task_invoker(prompt)  # CANNOT WORK
        return response
```

**Why it fails**:
- Claude Code's tools are invoked by the LLM, not by user code
- Python running via `Bash` has no callback mechanism into Claude's session
- There is no API or socket for user code to invoke Claude Code tools

**Fix**: Use one of these viable approaches:
1. **External RLM Service**: Run RLM as a CLI command that Claude Code invokes via Bash
2. **HTTP Broker Pattern**: Similar to `ModalREPL`, run an HTTP server that bridges Python and LLM calls
3. **MCP Integration**: Expose RLM as an MCP server that Claude Code connects to

---

### Critical Issue 2: Skill System Misunderstanding

**Problem**: The plan proposes a skill with YAML frontmatter:

```yaml
triggers:
  - pattern: "analyze this (codebase|repository|project)"
  - context_size_threshold: 50000
```

**Why it fails**:
- Claude Code skills are Markdown files that expand prompts when invoked
- Skills don't have YAML frontmatter with trigger patterns
- Skills don't auto-activate based on context size thresholds
- Skills are invoked explicitly with the Skill tool, not automatically

**Fix**: Design as a proper Claude Code skill that:
- Provides instructions to Claude on how to use RLM
- Gets invoked via `/rlm` slash command or explicit skill invocation
- Expands into a prompt that guides Claude's behavior

---

### Critical Issue 3: Python Sandbox is Bypassable

**Problem**: The security model relies on restricted builtins:

```python
_CLAUDE_CODE_SAFE_BUILTINS = {
    "eval": None,
    "exec": None,
    "__import__": None,
    # ...
}
```

**Why it fails**: Python sandbox escapes are well-documented:

```python
# Trivial bypass via class hierarchy
().__class__.__bases__[0].__subclasses__()[xxx].__init__.__globals__['__builtins__']['eval']('malicious')

# Bypass via attribute chains
getattr(getattr(__builtins__, '__class__'), '__bases__')[0].__subclasses__()
```

**Fix**:
1. Rely on Claude Code's existing container-level sandboxing instead of Python-level
2. For stronger isolation, use the existing `ModalREPL` or `DockerREPL`
3. Accept that `LocalREPL`-style execution has inherent risks (documented in RLM already)

---

### Critical Issue 4: Path Traversal Vulnerability

**Problem**: The workspace path check is flawed:

```python
if not str(filepath).startswith(str(self.workspace_root.resolve())):
    return f"Error: Access denied..."
```

**Why it fails**:
- `/workspace` startswith `/workspace-other` would incorrectly pass
- Symlinks could point outside workspace
- Race conditions possible between check and use

**Fix**: Use `pathlib.Path.is_relative_to()` (Python 3.9+):

```python
try:
    filepath.resolve().relative_to(self.workspace_root.resolve())
except ValueError:
    return f"Error: Access denied - {path} is outside workspace"
```

---

### Critical Issue 5: Missing Orchestrator Implementation

**Problem**: The plan references `orchestrator.py` as a core component but never provides its implementation. This is the heart of RLM - the iteration loop.

**What's missing**:
- How the main loop gets LLM responses
- How code blocks are parsed from responses
- How execution results are fed back
- How FINAL detection works
- How message history is maintained

**Fix**: The orchestrator must be fully specified. In the revised plan, I provide a complete implementation that works with Claude Code's actual architecture.

---

### Critical Issue 6: Ignores Existing RLM Communication Patterns

**Problem**: The plan proposes a novel "subagent" pattern but ignores how RLM actually handles LLM communication:

1. **Non-isolated envs** use `LMHandler` - a socket-based TCP server
2. **Isolated envs** use HTTP broker pattern (see `ModalREPL`)
3. Both patterns require the environment to communicate with an external LLM service

**Fix**: Use the existing patterns:
- For Claude Code integration, the **HTTP broker pattern** is most applicable
- Or simply invoke RLM as an external CLI tool

---

### Issue 7: Overengineered File Structure

**Problem**: Proposes 9+ new files for what could be simpler.

**Fix**: Minimize new code by leveraging existing RLM infrastructure:
- Reuse `LocalREPL` or create a thin wrapper
- Use existing `LMHandler` for LLM communication
- Add Claude Code-specific entry points without duplicating core logic

---

### Issue 8: No Token/Cost Management

**Problem**: Each `llm_query()` call costs money. The plan mentions "show token counts" as a risk mitigation but provides no implementation.

**Fix**: Add explicit cost tracking and user confirmation for large operations:
- Estimate tokens before execution
- Require confirmation above thresholds
- Display running totals

---

## Revised Plan

### Architecture Overview

After analyzing Claude Code's actual capabilities and RLM's architecture, I propose **two viable integration approaches**:

**Approach A: CLI-Based Integration (Recommended)**
- RLM runs as an external process invoked via Bash
- Claude Code orchestrates by calling `rlm query ...`
- Simple, leverages existing RLM code, minimal changes needed

**Approach B: MCP Server Integration (Future)**
- RLM exposed as an MCP (Model Context Protocol) server
- Claude Code connects via MCP for bidirectional communication
- More elegant but requires MCP implementation

This revised plan focuses on **Approach A** as the practical path forward.

---

### 1. Revised Architecture

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│  Claude Code Session                                                             │
│                                                                                  │
│    User: "Use RLM to analyze this codebase for security issues"                  │
│                                                                                  │
│    Claude Code (with RLM skill loaded):                                          │
│    1. Gathers context files using Glob/Read                                      │
│    2. Writes context to temp file                                                │
│    3. Invokes RLM via Bash:                                                      │
│       $ rlm query --context /tmp/context.json --query "Find security issues"    │
│    4. Streams RLM output to user                                                 │
│    5. Presents final answer                                                      │
│                                                                                  │
│  ┌─────────────────────────────────────────────────────────────────────────────┐ │
│  │  RLM Process (separate Python process)                                      │ │
│  │                                                                             │ │
│  │  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐                   │ │
│  │  │ RLM Core     │───►│ LMHandler    │───►│ Anthropic    │                   │ │
│  │  │ (rlm.py)     │    │ (socket srv) │    │ API Client   │                   │ │
│  │  │              │    │              │    │              │                   │ │
│  │  │ - Iteration  │    │ - Routes LLM │    │ - Makes API  │                   │ │
│  │  │   loop       │    │   requests   │    │   calls      │                   │ │
│  │  │ - Code exec  │    │              │    │              │                   │ │
│  │  │ - FINAL      │    │              │    │              │                   │ │
│  │  └──────────────┘    └──────────────┘    └──────────────┘                   │ │
│  │         │                                                                   │ │
│  │         ▼                                                                   │ │
│  │  ┌──────────────┐                                                           │ │
│  │  │ LocalREPL    │  Python sandbox for code execution                        │ │
│  │  └──────────────┘                                                           │ │
│  └─────────────────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### 2. Component Design

#### 2.1 Skill Definition (Correct Format)

**File**: `.claude/commands/rlm.md` (slash command, not skill)

```markdown
# RLM Analysis Command

You are now operating in RLM (Recursive Language Model) mode. This enables
systematic analysis of large contexts through programmatic decomposition.

## How RLM Works

RLM is a separate Python process that you invoke via the command line. It:
1. Takes a context file and query as input
2. Iteratively reasons about the problem using code execution
3. Makes sub-LLM calls to analyze chunks
4. Returns a final synthesized answer

## Usage Pattern

1. **Gather Context**: Use Glob and Read to collect relevant files
2. **Prepare Context File**: Write the context to a JSON or text file
3. **Invoke RLM**: Call the `rlm` CLI with the context and query
4. **Present Results**: Show the final answer to the user

## Example Workflow

```bash
# Step 1: Create context file with relevant code
cat > /tmp/rlm_context.json << 'EOF'
{
  "files": [
    {"path": "src/main.py", "content": "..."},
    {"path": "src/utils.py", "content": "..."}
  ],
  "query": "Find potential security vulnerabilities"
}
EOF

# Step 2: Run RLM analysis
rlm query \
  --context /tmp/rlm_context.json \
  --backend anthropic \
  --model claude-sonnet-4-20250514 \
  --verbose
```

## Important Notes

- RLM runs as a separate process with its own API key
- Ensure ANTHROPIC_API_KEY is set in the environment
- Large contexts may take several minutes to process
- Progress is streamed to stdout in real-time
```

#### 2.2 CLI Entry Point Enhancement

**File**: `rlm/cli.py` (new file)

```python
"""
RLM Command-Line Interface for Claude Code integration.
"""

import argparse
import json
import sys
from pathlib import Path
from typing import Any

from rlm.core.rlm import RLM


def parse_args() -> argparse.Namespace:
    parser = argparse.ArgumentParser(
        description="Recursive Language Model - CLI for Claude Code integration"
    )

    subparsers = parser.add_subparsers(dest="command", required=True)

    # Query command
    query_parser = subparsers.add_parser("query", help="Run RLM query on context")
    query_parser.add_argument(
        "--context",
        type=Path,
        required=True,
        help="Path to context file (JSON or text)"
    )
    query_parser.add_argument(
        "--query",
        type=str,
        help="Query string (optional if in context file)"
    )
    query_parser.add_argument(
        "--backend",
        type=str,
        default="anthropic",
        choices=["anthropic", "openai", "portkey"],
        help="LLM backend to use"
    )
    query_parser.add_argument(
        "--model",
        type=str,
        default="claude-sonnet-4-20250514",
        help="Model name"
    )
    query_parser.add_argument(
        "--max-iterations",
        type=int,
        default=30,
        help="Maximum iterations before forcing answer"
    )
    query_parser.add_argument(
        "--verbose",
        action="store_true",
        help="Show detailed progress"
    )
    query_parser.add_argument(
        "--output",
        type=Path,
        help="Write result to file instead of stdout"
    )

    return parser.parse_args()


def load_context(path: Path) -> dict[str, Any] | str:
    """Load context from file."""
    content = path.read_text()

    if path.suffix == ".json":
        return json.loads(content)
    else:
        return content


def run_query(args: argparse.Namespace) -> int:
    """Execute RLM query."""
    # Load context
    context = load_context(args.context)

    # Extract query if embedded in context
    query = args.query
    if isinstance(context, dict) and "query" in context:
        query = context.get("query", query)

    if not query:
        print("Error: No query provided (use --query or include in context file)", file=sys.stderr)
        return 1

    # Configure RLM
    backend_kwargs = {"model_name": args.model}

    rlm = RLM(
        backend=args.backend,
        backend_kwargs=backend_kwargs,
        environment="local",
        environment_kwargs={},
        max_iterations=args.max_iterations,
        verbose=args.verbose,
    )

    # Run completion
    try:
        result = rlm.completion(prompt=context, root_prompt=query)

        output = result.response

        if args.output:
            args.output.write_text(output)
            print(f"Result written to {args.output}")
        else:
            print("\n" + "=" * 60)
            print("FINAL ANSWER:")
            print("=" * 60)
            print(output)

        return 0

    except Exception as e:
        print(f"Error: {e}", file=sys.stderr)
        return 1


def main() -> int:
    args = parse_args()

    if args.command == "query":
        return run_query(args)

    return 0


if __name__ == "__main__":
    sys.exit(main())
```

#### 2.3 Entry Point Registration

**File**: `pyproject.toml` (add to existing)

```toml
[project.scripts]
rlm = "rlm.cli:main"
```

### 3. Context Handling

For Claude Code integration, context assembly happens in Claude Code (using Glob/Read), not in RLM. RLM receives pre-assembled context.

**Context File Format** (JSON):

```json
{
  "files": [
    {
      "path": "src/main.py",
      "content": "def main():\n    ..."
    },
    {
      "path": "src/utils.py",
      "content": "def helper():\n    ..."
    }
  ],
  "metadata": {
    "total_files": 2,
    "total_chars": 15432,
    "workspace": "/home/user/project"
  },
  "query": "Find potential bugs in this code"
}
```

**Context File Format** (Plain text):

```
# File: src/main.py
def main():
    ...

# File: src/utils.py
def helper():
    ...

---
Query: Find potential bugs in this code
```

### 4. Claude Code Integration Workflow

When a user asks Claude Code to use RLM:

```
User: "Use RLM to analyze all Python files in src/ for security issues"

Claude Code:
1. [Glob] Find all **/*.py files in src/
2. [Read] Read each file's content
3. [Bash] Create context file:
   cat > /tmp/rlm_context.json << 'EOF'
   {"files": [...], "query": "..."}
   EOF
4. [Bash] Run RLM:
   rlm query --context /tmp/rlm_context.json --verbose
5. Stream output to user as RLM runs
6. Present final answer when complete
```

### 5. Progress Streaming

RLM's existing `VerbosePrinter` already provides streaming output. For Claude Code integration, ensure output is line-buffered:

**File**: `rlm/logger.py` (modify existing)

```python
class VerbosePrinter:
    """Prints verbose output to console."""

    def __init__(self, enabled: bool = False, stream: bool = True):
        self.enabled = enabled
        self.stream = stream

        if stream:
            # Ensure line-buffered output for streaming
            import sys
            if hasattr(sys.stdout, 'reconfigure'):
                sys.stdout.reconfigure(line_buffering=True)

    def print_iteration(self, iteration: RLMIteration, iter_num: int):
        if not self.enabled:
            return

        print(f"\n[RLM] Iteration {iter_num}")
        print(f"  Response preview: {iteration.response[:100]}...")

        for i, block in enumerate(iteration.code_blocks):
            print(f"  Code block {i+1}:")
            print(f"    {block.code[:60]}...")
            if block.result.stdout:
                print(f"    Output: {block.result.stdout[:100]}...")

        # Flush for streaming
        sys.stdout.flush()
```

### 6. Security Model

**Accept Claude Code's existing sandbox**: Claude Code already runs in a sandboxed container environment. Rather than implementing a flawed Python-level sandbox, we:

1. **Trust the container**: Claude Code's Bash runs in an isolated environment
2. **Use LocalREPL as-is**: The existing `LocalREPL` is appropriate for this context
3. **Document limitations**: Make clear that code execution has access to the container's filesystem

If stronger isolation is needed, use:
- `ModalREPL` for cloud-based sandboxing
- `DockerREPL` for local container isolation

### 7. Error Handling

```python
# rlm/cli.py additions

class RLMCLIError(Exception):
    """Base exception for CLI errors."""
    pass

class ContextLoadError(RLMCLIError):
    """Failed to load context file."""
    pass

class QueryError(RLMCLIError):
    """RLM query failed."""
    pass


def run_query_safe(args: argparse.Namespace) -> int:
    """Execute RLM query with proper error handling."""
    try:
        return run_query(args)
    except FileNotFoundError as e:
        print(f"[RLM] Error: Context file not found: {e}", file=sys.stderr)
        return 1
    except json.JSONDecodeError as e:
        print(f"[RLM] Error: Invalid JSON in context file: {e}", file=sys.stderr)
        return 1
    except KeyboardInterrupt:
        print("\n[RLM] Interrupted by user", file=sys.stderr)
        return 130
    except Exception as e:
        print(f"[RLM] Error: {e}", file=sys.stderr)
        if args.verbose:
            import traceback
            traceback.print_exc()
        return 1
```

### 8. Implementation Steps

#### Phase 1: CLI Foundation (2-3 days)

1. **Create CLI module**: `rlm/cli.py` with argument parsing and query execution
2. **Add entry point**: Register `rlm` command in `pyproject.toml`
3. **Test CLI**: Verify `rlm query --context file.json --verbose` works
4. **Streaming output**: Ensure verbose output is line-buffered

#### Phase 2: Claude Code Integration (2-3 days)

5. **Create slash command**: `.claude/commands/rlm.md` with usage instructions
6. **Write integration tests**: Test Claude Code invoking RLM via Bash
7. **Document workflow**: Add Claude Code integration guide

#### Phase 3: Polish (1-2 days)

8. **Error messages**: Improve user-facing error messages
9. **Progress formatting**: Enhance verbose output format
10. **Documentation**: Update README and AGENTS.md

### 9. File Structure (Minimal Changes)

```
rlm/
├── cli.py                    # NEW: CLI entry point
├── core/
│   └── rlm.py               # EXISTING: No changes needed
├── environments/
│   └── local_repl.py        # EXISTING: No changes needed
├── logger.py                 # MODIFY: Add streaming support
└── ...

.claude/
└── commands/
    └── rlm.md               # NEW: Slash command for Claude Code

pyproject.toml               # MODIFY: Add CLI entry point
```

**Total new files**: 2
**Modified files**: 2

This is significantly simpler than Agent 1's proposal of 9+ new files.

### 10. Alternative: MCP Integration (Future)

For a more elegant long-term solution, RLM could be exposed as an MCP server:

```python
# rlm/mcp_server.py (future)

from mcp import Server, Tool

class RLMServer(Server):
    tools = [
        Tool(
            name="rlm_query",
            description="Run RLM analysis on context",
            parameters={
                "context": {"type": "string", "description": "Context to analyze"},
                "query": {"type": "string", "description": "Question to answer"},
            }
        )
    ]

    async def rlm_query(self, context: str, query: str) -> str:
        rlm = RLM(...)
        result = rlm.completion(context, query)
        return result.response
```

This would allow Claude Code to invoke RLM as a tool rather than via Bash, enabling:
- Bidirectional streaming
- Structured responses
- Better error handling

However, this requires MCP infrastructure and is recommended as a Phase 2 enhancement.

### 11. Success Criteria

#### Functional Requirements
- [ ] `rlm query --context file.json` works from command line
- [ ] Claude Code can invoke RLM via Bash tool
- [ ] Progress streams in real-time during execution
- [ ] Final answer is returned correctly
- [ ] Errors are handled gracefully

#### Performance Requirements
- [ ] CLI starts within 2 seconds
- [ ] First iteration output within 5 seconds of start
- [ ] Works with contexts up to 1MB

#### Integration Requirements
- [ ] `.claude/commands/rlm.md` provides clear usage guidance
- [ ] Works with both JSON and plain text context files
- [ ] Compatible with existing RLM backends (Anthropic, OpenAI)

---

## Summary of Changes from Original Plan

| Aspect | Agent 1's Plan | Revised Plan |
|--------|----------------|--------------|
| **Architecture** | Python callbacks to Task tool | CLI invocation via Bash |
| **Skill System** | YAML triggers, auto-activation | Slash command, explicit invocation |
| **Security** | Python sandbox (bypassable) | Trust container, use existing LocalREPL |
| **LLM Communication** | task_invoker callback | Existing LMHandler/API |
| **New Files** | 9+ files | 2 files |
| **Orchestrator** | Not provided | Uses existing RLM core |
| **Context Assembly** | New ContextAssembler | Done by Claude Code |

---

## Conclusion

Agent 1's plan had the right vision but proposed an implementation that cannot work due to fundamental misunderstandings about Claude Code's architecture. The revised plan:

1. **Works with Claude Code's actual capabilities** - Bash invocation, not tool callbacks
2. **Leverages existing RLM infrastructure** - No need to reimplement the core
3. **Is minimal and practical** - 2 new files instead of 9+
4. **Has a clear upgrade path** - MCP integration for future enhancement

The key insight is that RLM should run as an **external process** that Claude Code orchestrates, not as code running inside Claude Code that somehow calls back into Claude's LLM capabilities.

---

*End of Agent 2 Review*
