# Agent 6 Plan Review: RLM-Claude Code Integration (Agent/Subagent Architecture)

## Critique Summary

Agent 6's plan presents an ambitious vision for integrating RLM with Claude Code through native agent spawning, but contains **fundamental misconceptions about Claude Code's architecture** that undermine its viability. The core assumption that Claude Code exposes a "Task tool" for spawning subagents is incorrect - no such tool exists in Claude Code's public interface. The tools available are: Bash, Read, Write, Edit, Glob, Grep, WebFetch, WebSearch, NotebookEdit, and TodoWrite.

While the conceptual framework of "agent-as-environment" is intellectually interesting, the plan conflates Claude Code's internal implementation (which may use subagents) with user-accessible capabilities (which do not include subagent spawning).

**Bottom line**: The plan requires significant revision to align with Claude Code's actual capabilities. The hybrid approach and skill-based guidance remain valuable, but the execution mechanism must be completely redesigned.

---

## Strengths

### 1. Conceptual Clarity
- The mapping between RLM primitives and potential Claude Code equivalents is well-structured
- Clear articulation of when native vs Python RLM approaches are appropriate
- Good understanding of the trade-offs between stateful REPL and stateless agents

### 2. Hybrid Architecture Recognition
- Correctly identifies that some tasks need computation (Python) while others need reasoning (LLM)
- The decision matrix for choosing between approaches is practical
- Acknowledges that a pure replacement of Python RLM is not always appropriate

### 3. Aggregation Patterns
- File-based context sharing is a legitimate mechanism
- Hierarchical aggregation pattern for large result sets is sound
- Structured output protocols enable reliable parsing

### 4. Risk Awareness
- Infinite recursion prevention is well-addressed
- Cost control considerations are mentioned
- Security inheritance model is correctly understood

### 5. Comprehensive Documentation
- The plan is detailed and well-organized
- Appendices provide useful templates
- Timeline is realistic for actual implementation work

---

## Weaknesses & Fixes

### Critical Issue 1: Task Tool Does Not Exist

**Problem**: The entire plan assumes Claude Code exposes a "Task" tool that can spawn subagents:
```
# From the plan - THIS IS INCORRECT
Task(
    description="...",
    allowed_tools=["Read", "Grep", "WebSearch"]
)
```

**Reality**: Claude Code's available tools are:
- `Bash` - Execute shell commands
- `Read` - Read file contents
- `Write` - Write file contents
- `Edit` - Edit files with find/replace
- `Glob` - Find files by pattern
- `Grep` - Search file contents
- `WebFetch` - Fetch and analyze web pages
- `WebSearch` - Search the web
- `NotebookEdit` - Edit Jupyter notebooks
- `TodoWrite` - Manage task lists

There is **no Task tool, no subagent spawning capability, and no way to programmatically create parallel agent instances**.

**Fix**: Redesign the integration around Claude Code's actual capabilities:
1. Use **Skills** to guide Claude Code's reasoning process (not to spawn agents)
2. Use **Bash tool** to invoke Python RLM for recursive processing
3. Use **file-based communication** for context passing
4. Rely on Claude Code's **single-agent iterative processing** rather than multi-agent parallelism

---

### Critical Issue 2: Agent-as-Environment Misconception

**Problem**: The plan proposes a `ClaudeCodeAgentEnv` class that "spawns subagents":
```python
# From the plan - THIS CANNOT WORK
def execute_code(self, task_prompt: str) -> REPLResult:
    result = self._spawn_subagent(task_prompt)  # No API for this
    return REPLResult(stdout=result.response, ...)
```

**Reality**:
- Claude Code cannot be called programmatically from Python
- There's no SDK or API for spawning Claude Code agents from code
- The Environment abstraction assumes code execution, not agent invocation

**Fix**: Keep environments as code execution environments. For Claude Code integration:
1. Claude Code is the **outer orchestrator**, not an inner environment
2. Claude Code can invoke Python RLM via Bash (not the reverse)
3. Create a **Claude Code skill** that guides the agent through RLM-like decomposition

---

### Critical Issue 3: Parallel Execution Claims

**Problem**: The plan claims:
> "In Claude Code, multiple Task tool calls in the same message are executed in parallel"
> "Practical limit: ~10-20 concurrent subagents recommended"

**Reality**:
- Claude Code does support parallel tool calls, but for tools like Read, Grep, Bash
- These are tool executions, not agent spawns
- There's no way to run 10-20 parallel "subagents" - Claude Code is a single agent

**Fix**: For parallelism:
1. Use Python RLM's `llm_query_batched()` which uses `asyncio.gather`
2. Use Bash to invoke Python scripts that handle parallel LLM calls
3. Accept that Claude Code itself operates sequentially (one agent, iterative processing)

---

### Major Issue 4: Skills Cannot Spawn Agents

**Problem**: The plan proposes skills with "primitives" like:
```markdown
Available primitives:
- spawn_task(prompt, context): Create focused subagent
- spawn_parallel_tasks(prompts): Create multiple concurrent subagents
```

**Reality**: Skills are markdown instruction files. They:
- Provide guidance and patterns for Claude to follow
- Cannot execute code or spawn processes
- Cannot create new agent instances

**Fix**: Redesign skills to be **instructional guides**, not programmatic interfaces:
- Describe reasoning patterns Claude should follow
- Provide templates for structured decomposition
- Guide when to use Bash to invoke Python RLM

---

### Major Issue 5: Depth Tracking Via Prompts is Fragile

**Problem**: The plan suggests passing depth as prompt context:
```
RECURSION DEPTH TRACKING:
- Current depth: {depth}
- Maximum depth: {max_depth}
```

**Reality**: This relies on the LLM correctly interpreting and propagating depth information, which is unreliable.

**Fix**:
- Use Python RLM's built-in `depth` and `max_depth` parameters (already implemented)
- Pass depth as arguments to Python scripts invoked via Bash
- Use file-based state that includes iteration/depth counters

---

### Moderate Issue 6: Token Economics Not Addressed

**Problem**: The plan doesn't quantify the cost of passing context repeatedly.

**Reality**: If each "subagent" (via Bash script) receives the full context:
- 100K token document split into 10 chunks
- Each chunk still needs task context, instructions, output format
- Aggregation requires reading all results
- Total token usage can exceed 5-10x the original context

**Fix**: Include cost estimates and optimization strategies:
- Chunk size optimization (balance parallelism vs overhead)
- Summary-based aggregation (compress before passing up)
- Caching for repeated patterns
- Budget enforcement via RLM's max_iterations

---

### Moderate Issue 7: Statelessness Workarounds Are Expensive

**Problem**: The plan acknowledges statelessness but proposes workarounds that are token-intensive:
```python
task_prompt = f"""
PREVIOUS RESULTS: {json.dumps(accumulated_results)}
CURRENT CHUNK ({i+1}/{len(chunks)}): {chunk}
"""
```

**Reality**: For large accumulated_results, this explodes context size.

**Fix**:
- Use **file-based state** instead of prompt-based state
- Write intermediate results to JSON files
- Pass file paths, not contents, in prompts
- Use streaming/append patterns for large aggregations

---

## Revised Plan

# RLM Integration with Claude Code: A Practical Approach

## Executive Summary

This revised plan integrates RLM capabilities with Claude Code through a **skill-guided orchestration pattern**. Rather than treating Claude Code as an environment that spawns subagents (which is not possible), we position Claude Code as an **intelligent orchestrator** that can invoke Python RLM when recursive processing is needed.

The integration uses three mechanisms:
1. **Skills** - Markdown files that guide Claude Code's reasoning
2. **Bash invocation** - Claude Code calling Python RLM scripts
3. **File-based communication** - Passing context and results via JSON files

---

## 1. Architecture Overview

### Claude Code as Orchestrator

```
User Request
    |
    v
[Claude Code Agent]
    |
    +--> Assess: Is this a large context / decomposable task?
    |
    +--> YES: Invoke Python RLM via Bash
    |         |
    |         v
    |    python -m rlm.cli --context context.json --task "..."
    |         |
    |         v
    |    [RLM handles recursive decomposition]
    |         |
    |         v
    |    Results written to results.json
    |         |
    |         v
    |    Claude Code reads and interprets results
    |
    +--> NO: Process directly with Claude Code tools
             (Read, Grep, WebSearch, etc.)
```

### Key Insight

Claude Code excels at:
- File exploration and search
- Web research
- Iterative reasoning with tool feedback
- Orchestrating complex workflows

Python RLM excels at:
- Recursive LLM calls with `llm_query()`
- Parallel batch processing with `llm_query_batched()`
- Persistent state across iterations
- Computation-heavy processing

**The integration lets each system do what it does best.**

---

## 2. Skill-Based Guidance (Not Spawning)

### Skill File: `.claude/skills/rlm-orchestrator/skill.md`

```markdown
# RLM Orchestrator Skill

## Purpose
Guide Claude Code in handling large context tasks by appropriately
delegating to Python RLM for recursive processing.

## When to Activate
- User provides documents exceeding ~50K tokens
- Task requires analyzing multiple files systematically
- Problem naturally decomposes into repeated subtasks
- Need parallel processing of independent chunks

## Decision Framework

### Step 1: Assess the Task
Ask yourself:
1. How large is the total context?
2. Does it decompose into independent chunks?
3. Is this primarily reasoning (Claude) or computation (Python)?
4. Do I need parallel LLM calls?

### Step 2: Choose Approach

**Use Direct Claude Code Processing When:**
- Context fits comfortably in my window
- Task requires tool access (file search, web)
- Interactive refinement is needed
- Single-pass analysis is sufficient

**Use Python RLM Delegation When:**
- Context exceeds comfortable processing size
- Task requires many parallel LLM calls
- Need persistent state across iterations
- Batch processing of similar items

### Step 3: Execute

**For Direct Processing:**
Use Read, Grep, Glob, WebSearch tools iteratively.
Maintain state in your reasoning.
Produce final answer when complete.

**For RLM Delegation:**
1. Prepare context file (JSON with task + data)
2. Invoke RLM via Bash
3. Read results file
4. Interpret and present to user

## RLM Invocation Pattern

When delegating to Python RLM:

1. **Prepare Context**
```bash
# Write context to temp file
cat > /tmp/rlm_context.json << 'EOF'
{
  "task": "Summarize each document and find common themes",
  "documents": [...list of document contents...]
}
EOF
```

2. **Invoke RLM**
```bash
cd /path/to/project && python -c "
from rlm import RLM

rlm = RLM(
    backend='anthropic',
    backend_kwargs={'model_name': 'claude-sonnet-4-20250514'},
    environment='local',
    max_iterations=30
)

with open('/tmp/rlm_context.json') as f:
    import json
    context = json.load(f)

result = rlm.completion(json.dumps(context))

with open('/tmp/rlm_results.json', 'w') as f:
    json.dump({'response': result.response, 'usage': result.usage_summary.to_dict()}, f)
"
```

3. **Read Results**
Use the Read tool to read /tmp/rlm_results.json
Parse and interpret the results for the user

## Examples

### Example 1: Analyzing 100 Code Files
User: "Review all Python files in this repo for security issues"

Approach:
1. Use Glob to find all .py files
2. If < 20 files: process directly with Read tool
3. If >= 20 files: prepare file list, invoke RLM
4. RLM processes files in parallel chunks
5. Read aggregated results, present findings

### Example 2: Research Synthesis
User: "Summarize these 50 research papers"

Approach:
1. This exceeds comfortable direct processing
2. Prepare JSON with paper contents
3. Invoke RLM with task "Summarize each paper, then synthesize"
4. RLM handles recursive summarization
5. Present final synthesis to user
```

---

## 3. Bash-Based RLM Invocation

### Command-Line Interface

Create a CLI wrapper for easy invocation:

**File: `rlm/cli.py`**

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
                        help="LLM backend to use")
    parser.add_argument("--model", default="claude-sonnet-4-20250514",
                        help="Model name")
    parser.add_argument("--max-iterations", type=int, default=30,
                        help="Maximum iterations")
    parser.add_argument("--max-depth", type=int, default=1,
                        help="Maximum recursion depth")
    parser.add_argument("--root-prompt", type=str, default=None,
                        help="Optional root prompt for the model")

    args = parser.parse_args()

    # Load context
    with open(args.context_file) as f:
        context = json.load(f)

    # Initialize RLM
    rlm = RLM(
        backend=args.backend,
        backend_kwargs={"model_name": args.model},
        environment="local",
        max_iterations=args.max_iterations,
        max_depth=args.max_depth,
    )

    # Run completion
    result = rlm.completion(
        prompt=json.dumps(context) if isinstance(context, dict) else context,
        root_prompt=args.root_prompt
    )

    # Write results
    output = {
        "response": result.response,
        "execution_time": result.execution_time,
        "usage": result.usage_summary.to_dict() if result.usage_summary else None
    }

    with open(args.output_file, "w") as f:
        json.dump(output, f, indent=2)

    print(f"Results written to {args.output_file}")


if __name__ == "__main__":
    main()
```

### Invocation from Claude Code

Claude Code can now invoke RLM cleanly:

```bash
python -m rlm.cli \
    --context-file /tmp/context.json \
    --output-file /tmp/results.json \
    --backend anthropic \
    --model claude-sonnet-4-20250514 \
    --max-iterations 30
```

---

## 4. File-Based Context Passing

### Context Schema

```json
{
  "task": "High-level description of what to accomplish",
  "context_type": "documents|code|data|mixed",
  "items": [
    {
      "id": "item-1",
      "type": "document|file|chunk",
      "content": "...",
      "metadata": {}
    }
  ],
  "instructions": {
    "per_item": "What to do with each item",
    "aggregation": "How to combine results",
    "output_format": "Expected structure of output"
  }
}
```

### Results Schema

```json
{
  "status": "success|partial|failed",
  "response": "Final aggregated answer",
  "item_results": [
    {
      "id": "item-1",
      "status": "success|failed",
      "result": "...",
      "confidence": 0.0-1.0
    }
  ],
  "execution_time": 45.2,
  "usage": {
    "total_tokens": 150000,
    "prompt_tokens": 100000,
    "completion_tokens": 50000
  },
  "metadata": {
    "iterations": 12,
    "depth_reached": 1
  }
}
```

---

## 5. Hybrid Workflow Patterns

### Pattern 1: Search-Then-Process

```
Claude Code:
1. Use Glob/Grep to find relevant files
2. Use Read to sample a few files
3. Determine: can I handle this directly?
   - YES: Continue with Claude Code
   - NO: Prepare context, invoke RLM

RLM (if needed):
4. Receive file list + task
5. Process each file with llm_query()
6. Aggregate results
7. Return to Claude Code

Claude Code:
8. Read RLM results
9. Present findings with context
```

### Pattern 2: Interactive Refinement

```
Round 1:
- Claude Code does initial analysis
- Identifies areas needing deeper investigation

Round 2:
- Claude Code prepares focused context
- Invokes RLM for deep analysis
- Reads results

Round 3:
- Claude Code synthesizes findings
- Answers user follow-up questions
```

### Pattern 3: Parallel Batch Processing

```
Claude Code:
1. Identify N independent items to process
2. Write all items to context.json
3. Invoke RLM once

RLM:
4. Uses llm_query_batched() internally
5. Processes all items in parallel
6. Writes aggregated results

Claude Code:
7. Reads single results file
8. Presents unified findings
```

---

## 6. Implementation Steps

### Phase 1: CLI Interface (Week 1)

**Deliverables:**
- `rlm/cli.py` - Command-line interface for RLM
- Context/results JSON schemas
- Basic error handling and logging

**Tasks:**
1. Create CLI argument parser
2. Implement context loading from JSON
3. Implement results writing to JSON
4. Add timeout handling for long operations
5. Test with sample contexts

### Phase 2: Skill Development (Week 2)

**Deliverables:**
- `.claude/skills/rlm-orchestrator/skill.md`
- Decision framework for direct vs RLM processing
- Example invocation patterns

**Tasks:**
1. Write skill markdown with clear guidance
2. Define threshold heuristics (when to delegate)
3. Create example workflows
4. Document common patterns

### Phase 3: Integration Testing (Week 3)

**Deliverables:**
- Test cases for various scenarios
- Performance benchmarks
- Error handling documentation

**Tasks:**
1. Test small context (direct processing)
2. Test large context (RLM delegation)
3. Test hybrid workflows
4. Measure token usage and costs
5. Document failure modes

### Phase 4: Optimization (Week 4)

**Deliverables:**
- Optimized chunk sizes
- Caching mechanisms
- Cost tracking

**Tasks:**
1. Tune RLM parameters for Claude Code usage
2. Implement result caching where appropriate
3. Add cost estimation to skill guidance
4. Performance optimization

---

## 7. Comparison: Original Plan vs Revised

| Aspect | Original Plan | Revised Plan |
|--------|---------------|--------------|
| Core Mechanism | Task tool spawning subagents | Bash invoking Python RLM |
| Parallelism | Parallel Task tool calls | RLM's llm_query_batched() |
| State Management | Context in prompts | File-based JSON |
| Skill Role | Programmatic primitives | Instructional guidance |
| Agent Architecture | Multi-agent tree | Single orchestrator + RLM |
| Feasibility | Not possible (Task tool doesn't exist) | Fully implementable today |

---

## 8. Limitations and Trade-offs

### What We Lose
1. **Native agent parallelism** - No true parallel Claude Code agents
2. **Seamless context sharing** - Must serialize to files
3. **Interactive subagents** - RLM processes are batch, not interactive

### What We Gain
1. **Actual feasibility** - Works with real Claude Code capabilities
2. **Clear separation** - Claude Code orchestrates, RLM computes
3. **Flexibility** - Can use any RLM backend (not just Anthropic)
4. **Debuggability** - File-based state is inspectable

### Acceptable Trade-offs
- Extra file I/O overhead (minimal for typical use cases)
- Two-system complexity (but each does what it's best at)
- Learning curve (users must understand when to use each)

---

## 9. Future Enhancements

### Short-term (If Claude Code Adds Features)
- If Claude Code exposes agent spawning API: revisit multi-agent design
- If Claude Code adds parallel tool execution: leverage for file processing
- If Claude Code adds persistent state: reduce file I/O overhead

### Medium-term (RLM Improvements)
- Streaming results (write partial results as processing continues)
- Progress reporting (Claude Code can poll for status)
- Resource limits (memory, time, token budgets)
- Visualization integration (RLMLogger output for Claude Code)

### Long-term (Unified Experience)
- Native RLM integration in Claude Code (Anthropic-provided)
- Shared context management between systems
- Unified cost tracking and optimization

---

## 10. Conclusion

This revised plan provides a **practical, implementable path** for integrating RLM capabilities with Claude Code. By acknowledging Claude Code's actual limitations (no subagent spawning) and leveraging its strengths (tool use, reasoning, orchestration), we create a hybrid system that delivers recursive language model capabilities without requiring non-existent features.

The key insight is that Claude Code and Python RLM serve complementary roles:
- **Claude Code**: Interactive orchestration, tool use, user interface
- **Python RLM**: Batch recursive processing, parallel LLM calls, computation

Together, they enable handling of arbitrarily large contexts while maintaining a coherent user experience.

---

## Appendix A: Quick Reference

### When to Use Direct Claude Code
- [ ] Context < 50K tokens
- [ ] Need file search (Glob, Grep)
- [ ] Need web research (WebSearch)
- [ ] Interactive refinement needed
- [ ] Single-pass analysis sufficient

### When to Delegate to RLM
- [ ] Context > 50K tokens
- [ ] Many similar items to process
- [ ] Need parallel LLM calls
- [ ] Recursive decomposition required
- [ ] Computation-heavy analysis

### Invocation Template
```bash
# Prepare context
cat > /tmp/rlm_context.json << 'EOF'
{"task": "...", "items": [...]}
EOF

# Run RLM
python -m rlm.cli \
    --context-file /tmp/rlm_context.json \
    --output-file /tmp/rlm_results.json

# Read results
cat /tmp/rlm_results.json
```

---

## Appendix B: Skill Installation

To use this integration, add the skill to your project:

```bash
mkdir -p .claude/skills/rlm-orchestrator
# Copy skill.md content from Section 2
```

The skill will automatically guide Claude Code when processing large contexts.
