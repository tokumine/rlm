# Agent 6: RLM Integration with Claude Code's Agent/Subagent Architecture

## Executive Summary

This plan details how to integrate RLM (Recursive Language Models) into Claude Code by leveraging its native agent spawning capabilities. Rather than simply wrapping Python RLM, we propose a **hybrid architecture** that uses Claude Code's Task tool as a first-class execution environment while preserving Python RLM for computation-heavy operations.

The key insight is that Claude Code subagents can serve as **semantic execution environments** - capable of reasoning, tool use, and recursive decomposition - while Python REPL remains the **computational execution environment** for numerical and data processing tasks.

---

## 1. Task Tool Integration: Leveraging Claude Code's Subagent Spawning

### Current RLM Architecture
```
RLM.completion(prompt)
    |
    v
LMHandler (TCP Server) <---> Environment (LocalREPL/Modal/Docker)
    |                              |
    v                              v
LLM API calls              exec(code) with llm_query()
```

### Proposed Task Tool Integration
```
Claude Code Agent
    |
    +--> Task Tool (Subagent 1): "Analyze context structure"
    |         |
    |         +--> Task Tool (Subagent 1.1): "Process chunk A"
    |         +--> Task Tool (Subagent 1.2): "Process chunk B"
    |
    +--> Task Tool (Subagent 2): "Synthesize results"
```

### Integration Strategy

**a) Task Tool as `llm_query()` Replacement**

The Task tool in Claude Code naturally maps to RLM's `llm_query()` function:

```python
# RLM Python approach
answer = llm_query(f"Summarize this chunk: {chunk}")

# Claude Code Task equivalent
# Parent agent spawns child task:
# Task: "Summarize this text chunk: [chunk content]"
# Child returns summary to parent
```

**b) Skill-Based Invocation**

Create an RLM skill that the parent agent can invoke:

```markdown
# RLM Recursive Processing Skill (in .claude/skills/rlm/rlm.md)

When processing large contexts, you should:
1. Assess the context size and structure
2. Determine decomposition strategy
3. Spawn parallel Task agents for independent chunks
4. Aggregate results recursively
5. Return FINAL answer when complete

Available primitives:
- spawn_task(prompt, context): Create focused subagent
- spawn_parallel_tasks(prompts): Create multiple concurrent subagents
- aggregate_results(results): Combine subagent outputs
```

**c) Context Injection via Task Description**

```python
# The Task tool accepts a description - this becomes the "context"
Task(
    description=f"""
    You are a subagent processing a chunk of a larger document.

    CONTEXT: {chunk_content}

    TASK: {specific_task}

    Return your findings in structured format.
    """,
    allowed_tools=["Read", "Grep", "WebSearch"]  # Restricted tool access
)
```

---

## 2. Agent-as-Environment: Claude Code Subagents as RLM Environments

### Conceptual Mapping

| RLM Component | Claude Code Equivalent |
|---------------|------------------------|
| `BaseEnv` | Task tool instance |
| `context` variable | Task description + file paths |
| `llm_query()` | Nested Task tool calls |
| `llm_query_batched()` | Parallel Task invocations |
| `FINAL()` | Task completion message |
| `execute_code()` | Agent's Bash tool usage |

### Agent Environment Class

```python
# Conceptual: rlm/environments/claude_code_agent.py

class ClaudeCodeAgentEnv(BaseEnv):
    """
    Environment where 'execution' means spawning a Claude Code subagent.
    The subagent performs reasoning + tool use instead of Python code execution.
    """

    def __init__(self, parent_agent_context: str, **kwargs):
        super().__init__(**kwargs)
        self.parent_context = parent_agent_context
        self.subagent_results = []

    def setup(self):
        """Prepare agent spawning infrastructure."""
        self.task_queue = []
        self.completed_tasks = {}

    def load_context(self, context_payload: dict | list | str):
        """
        Instead of loading into Python namespace, prepare context
        for distribution to subagents.
        """
        if isinstance(context_payload, str):
            self.context_chunks = self._smart_chunk(context_payload)
        elif isinstance(context_payload, list):
            self.context_chunks = context_payload
        else:
            self.context_chunks = list(context_payload.values())

    def execute_code(self, task_prompt: str) -> REPLResult:
        """
        'Execute' by spawning a subagent with the given prompt.
        The 'code' here is actually a natural language task specification.
        """
        # In Claude Code, this maps to Task tool invocation
        # Returns the subagent's response as stdout
        result = self._spawn_subagent(task_prompt)

        return REPLResult(
            stdout=result.response,
            stderr="" if result.success else result.error,
            locals={"last_result": result.response},
            execution_time=result.execution_time,
            rlm_calls=[]  # Subagent tracks its own calls
        )

    def _spawn_subagent(self, prompt: str) -> AgentResult:
        """
        Maps to Claude Code's Task tool invocation.
        """
        # This would be implemented as Task tool call
        pass
```

### Key Differences from Python REPL

1. **Semantic Execution**: Subagents can reason about tasks, not just execute code
2. **Tool Access**: Subagents have access to Bash, Read, Grep, WebSearch
3. **Recursive Reasoning**: Each subagent can spawn its own subagents
4. **No State Persistence**: Each task is stateless (unlike Python REPL)

---

## 3. Recursive Agent Calls: Implementing `llm_query()` with Native Agent Spawning

### Direct Mapping

```python
# Original RLM llm_query implementation
def _llm_query(self, prompt: str, model: str | None = None) -> str:
    request = LMRequest(prompt=prompt, model=model)
    response = send_lm_request(self.lm_handler_address, request)
    return response.chat_completion.response

# Claude Code native equivalent (pseudocode for skill)
def agent_query(prompt: str, tools: list[str] | None = None) -> str:
    """
    Spawn a subagent with the given prompt.
    The subagent can use specified tools to complete the task.
    """
    # Implemented via Task tool call
    return Task(
        description=prompt,
        allowed_tools=tools or ["Read", "Grep", "WebSearch"]
    ).result
```

### Implementation in Claude Code Skill

```
## Recursive Query Pattern

When you need to query a sub-agent (equivalent to llm_query):

1. **Formulate the subquery** with clear:
   - Context boundaries
   - Expected output format
   - Success criteria

2. **Invoke Task tool**:
   Task: [Your subquery prompt]
   Context: [Relevant context slice]
   Tools: [Restricted tool set for subtask]

3. **Process response**:
   - Validate output format
   - Extract relevant information
   - Handle errors gracefully

4. **Aggregate into parent context**:
   - Store in running buffer
   - Update progress tracking
```

### Depth Control

```python
# RLM has max_depth parameter
# Claude Code equivalent via skill instructions:

"""
RECURSION DEPTH TRACKING:
- Current depth: {depth}
- Maximum depth: {max_depth}

If depth >= max_depth:
    DO NOT spawn further subagents
    Answer directly with available information

Else:
    You may spawn subagents for complex subtasks
    Pass depth={depth+1} to child tasks
"""
```

---

## 4. Batched Agent Execution: Parallelizing Sub-queries

### RLM's Batched Approach

```python
# RLM uses asyncio.gather for concurrent LLM calls
async def run_all():
    tasks = [client.acompletion(prompt) for prompt in prompts]
    return await asyncio.gather(*tasks)
```

### Claude Code Parallel Task Pattern

In Claude Code, multiple Task tool calls in the same message are executed in parallel:

```
## Parallel Processing Pattern

When you have N independent chunks to process:

1. **Identify independent tasks** that have no data dependencies

2. **Issue parallel Task calls** in a SINGLE response:
   - Task 1: Process chunk A
   - Task 2: Process chunk B
   - Task 3: Process chunk C
   (All execute concurrently)

3. **Wait for all results** before proceeding

4. **Aggregate results** in follow-up step
```

### Implementation Strategy

```python
# Conceptual implementation for agent orchestration

class ParallelAgentOrchestrator:
    """
    Manages parallel subagent execution.
    Maps to issuing multiple Task tool calls simultaneously.
    """

    def spawn_parallel_tasks(
        self,
        prompts: list[str],
        contexts: list[str] | None = None
    ) -> list[str]:
        """
        In Claude Code, this translates to issuing multiple
        Task tool invocations in a single response block.
        All tasks run concurrently.
        """
        # Claude Code executes all Task calls in parallel
        # Results are collected when all complete
        pass
```

### Parallel Execution Limits

- Claude Code allows multiple parallel tool calls
- Practical limit: ~10-20 concurrent subagents recommended
- Each subagent has independent context and tool access
- Results collected as array in order of invocation

---

## 5. Context Passing: Efficient Inter-Agent Communication

### Challenge

RLM's Python REPL maintains persistent state across iterations:
```python
# In LocalREPL, variables persist
chunk_results = []
for chunk in chunks:
    result = llm_query(f"Process: {chunk}")
    chunk_results.append(result)  # State accumulates
```

Claude Code subagents are **stateless** - each Task starts fresh.

### Solutions

**a) Context-in-Prompt Pattern**

Pass accumulated context in the task description:

```python
# Parent agent maintains state, passes to children
accumulated_results = []

for i, chunk in enumerate(chunks):
    task_prompt = f"""
    PREVIOUS RESULTS: {json.dumps(accumulated_results)}

    CURRENT CHUNK ({i+1}/{len(chunks)}): {chunk}

    TASK: Process this chunk considering previous findings.
    """
    result = spawn_task(task_prompt)
    accumulated_results.append(result)
```

**b) File-Based Context Sharing**

Use filesystem as shared state:

```python
# Parent writes context to file
context_file = "/tmp/rlm_context_{session_id}.json"
write_json(context_file, {"chunks": chunks, "results": []})

# Child agents read/write to shared file
task_prompt = f"""
Read context from: {context_file}
Process your assigned chunk.
Append result to the results array in the file.
"""
```

**c) Structured Output Protocol**

Define consistent output format for aggregation:

```
## Output Format for Subagents

Always return results in this JSON structure:
{{
    "chunk_id": <assigned chunk identifier>,
    "status": "success" | "partial" | "failed",
    "findings": [<list of key findings>],
    "confidence": <0.0-1.0>,
    "metadata": {{<any additional context>}}
}}

This enables reliable aggregation by parent agent.
```

**d) Hierarchical Aggregation**

For very large contexts, use tree-structured aggregation:

```
Level 0 (Root):     [Final Aggregator]
                           |
Level 1:        [Agg 1]   [Agg 2]   [Agg 3]
                  |          |          |
Level 2:     [C1][C2]   [C3][C4]   [C5][C6]  (Chunk processors)
```

---

## 6. Native Integration: RLM-like Skill Native to Claude Code

### Design: `rlm-native` Skill

Rather than wrapping Python RLM, create a **native Claude Code skill** that embodies RLM principles.

#### Skill File: `.claude/skills/rlm-native/skill.md`

```markdown
# RLM-Native: Recursive Language Model Skill for Claude Code

## Purpose
Enable Claude Code to handle arbitrarily large contexts through
recursive decomposition and parallel subagent processing.

## When to Use
- Context exceeds comfortable single-pass processing (~100K tokens)
- Task requires systematic analysis of large documents
- Problem naturally decomposes into independent sub-problems
- Need to aggregate insights from multiple sources

## Core Primitives

### 1. ASSESS_CONTEXT
Before processing, analyze the context:
- Total size (characters/tokens)
- Natural structure (sections, documents, chunks)
- Decomposition strategy (equal chunks vs semantic boundaries)

### 2. DECOMPOSE
Split the context into manageable pieces:
- By size: Equal character/token chunks
- By structure: Headers, paragraphs, documents
- By semantics: Topic boundaries, logical units

### 3. PARALLEL_PROCESS
Spawn concurrent subagents for independent chunks.
Use Task tool with multiple invocations in single response.

### 4. AGGREGATE
Combine subagent results:
- Sequential aggregation for order-dependent tasks
- Parallel aggregation for independent results
- Hierarchical aggregation for very large result sets

### 5. RECURSE (if needed)
If aggregated result is still too large:
- Treat aggregated results as new context
- Apply DECOMPOSE -> PARALLEL_PROCESS -> AGGREGATE again

### 6. FINALIZE
Return the final synthesized answer.

## Execution Flow

```
ASSESS_CONTEXT
    |
    v
Is context manageable? --YES--> Process directly, FINALIZE
    |
    NO
    v
DECOMPOSE into N chunks
    |
    v
PARALLEL_PROCESS (spawn N subagents)
    |
    v
Collect all results
    |
    v
AGGREGATE results
    |
    v
Is aggregation complete? --YES--> FINALIZE
    |
    NO
    v
RECURSE (treat aggregate as new context)
```

## Depth Tracking

Each invocation includes:
- current_depth: How deep in recursion tree
- max_depth: Limit to prevent infinite recursion
- parent_task_id: For tracing lineage

At max_depth: Answer with available information, no further spawning.

## Example Usage

User: "Analyze this 50-document corpus and find all mentions of AI safety"

Agent applies RLM-native:
1. ASSESS: 50 docs, ~2M chars total, natural doc boundaries
2. DECOMPOSE: 10 subagents, 5 docs each
3. PARALLEL_PROCESS: Spawn 10 Tasks in parallel
4. AGGREGATE: Combine safety mentions from all subagents
5. FINALIZE: "Found 247 AI safety mentions across 50 documents..."
```

### Implementation Files

```
.claude/skills/rlm-native/
    skill.md           # Main skill definition
    prompts/
        assess.md      # Context assessment prompt
        decompose.md   # Decomposition strategies
        aggregate.md   # Aggregation patterns
    examples/
        document_analysis.md
        code_review.md
        research_synthesis.md
```

---

## 7. Hybrid Approach: When to Use Native Agents vs Python RLM

### Decision Matrix

| Characteristic | Use Native Agents | Use Python RLM |
|----------------|-------------------|----------------|
| Task type | Reasoning, analysis | Computation, data processing |
| Tool needs | Read, Grep, Web | Python libraries |
| State | Stateless OK | Needs persistent state |
| Parallelism | Natural parallel tasks | Async batch processing |
| Output | Text, summaries | Numerical, structured data |
| Debugging | Agent traces | Python debugger |

### Hybrid Architecture

```
User Request
    |
    v
[Claude Code Main Agent]
    |
    +--> Is this a reasoning/analysis task?
    |        |
    |        YES --> Use RLM-Native Skill
    |                   |
    |                   +--> Spawn Task subagents
    |                   +--> Aggregate results
    |
    +--> Is this a computation/data task?
             |
             YES --> Invoke Python RLM via Bash
                        |
                        +--> rlm.completion(context)
                        +--> Python REPL execution
```

### Example Hybrid Workflow

Task: "Analyze this 10GB dataset and summarize patterns"

```
1. [Native Agent] Assess task structure
   - Determines: needs both computation and reasoning

2. [Python RLM via Bash] Process raw data
   - Uses pandas/numpy for data loading
   - Computes statistical summaries
   - Outputs structured intermediate results

3. [Native Agents] Analyze intermediate results
   - Spawn parallel subagents to interpret patterns
   - Each subagent focuses on different aspect

4. [Native Agent] Synthesize final answer
   - Aggregate subagent insights
   - Generate human-readable summary
```

### Implementation: Hybrid Skill

```markdown
# Hybrid RLM Skill (.claude/skills/rlm-hybrid/skill.md)

## Task Classification

Before processing, classify the task:

1. **Pure Reasoning**: Text analysis, summarization, Q&A
   --> Use RLM-Native (Task subagents)

2. **Pure Computation**: Math, data processing, simulations
   --> Use Python RLM via Bash tool

3. **Hybrid**: Combination of both
   --> Orchestrate between native and Python

## Python RLM Invocation

When computation is needed:
```bash
python -c "
from rlm import RLM
rlm = RLM(backend='anthropic', ...)
result = rlm.completion(context)
print(result.response)
"
```

## Seamless Handoff

Results from Python RLM can be passed to native subagents:
1. Python RLM writes results to temp file
2. Native subagent reads and interprets
3. Reasoning continues in native agent context
```

---

## 8. Implementation: Steps to Build Agent-Native RLM

### Phase 1: Foundation (Week 1-2)

**1.1 Create Skill Directory Structure**
```bash
mkdir -p .claude/skills/rlm-native/{prompts,examples}
```

**1.2 Implement Core Skill Definition**
- Write `skill.md` with RLM principles
- Define primitives: ASSESS, DECOMPOSE, PROCESS, AGGREGATE, FINALIZE
- Establish output formats and protocols

**1.3 Create Prompt Templates**
```
prompts/
    assess_context.md    # How to evaluate context size/structure
    chunk_processor.md   # Template for processing subagents
    aggregator.md        # Template for combining results
```

### Phase 2: Parallel Processing (Week 3-4)

**2.1 Implement Parallel Task Pattern**
- Document how to spawn multiple Tasks in single response
- Create examples showing parallel chunk processing
- Establish result collection patterns

**2.2 Build Context Passing Mechanisms**
- File-based context sharing
- Structured output protocols
- Aggregation strategies

**2.3 Add Depth Control**
- Track recursion depth across subagents
- Implement max_depth enforcement
- Create graceful degradation patterns

### Phase 3: Python RLM Integration (Week 5-6)

**3.1 Create Python RLM Wrapper**
- Bash script to invoke RLM from Claude Code
- Result parsing and integration
- Error handling

**3.2 Implement Hybrid Orchestration**
- Task classification logic
- Seamless handoff between native and Python
- State synchronization

**3.3 Build Logging/Visualization**
- Trace subagent spawning
- Log aggregation patterns
- Integrate with RLM visualizer

### Phase 4: Testing & Optimization (Week 7-8)

**4.1 Create Test Suite**
```
tests/
    test_context_assessment.md
    test_parallel_processing.md
    test_aggregation.md
    test_hybrid_workflows.md
```

**4.2 Performance Optimization**
- Optimal chunk sizes
- Parallel subagent limits
- Caching strategies

**4.3 Documentation**
- User guide
- Examples for common use cases
- Troubleshooting guide

### Deliverables

| Phase | Deliverable | Description |
|-------|-------------|-------------|
| 1 | `skill.md` | Core RLM-native skill definition |
| 1 | Prompt templates | Reusable prompts for each primitive |
| 2 | Parallel processing | Multi-Task spawning pattern |
| 2 | Context protocols | Structured I/O formats |
| 3 | Hybrid skill | Python RLM integration |
| 3 | Orchestration logic | Task classification and routing |
| 4 | Test suite | Comprehensive tests |
| 4 | Documentation | User-facing docs |

---

## 9. Comparison: Python RLM vs Native Agent-Based Approach

### Feature Comparison

| Feature | Python RLM | Native Agent-Based |
|---------|------------|-------------------|
| **Execution Environment** | Python REPL | Claude Code subagents |
| **State Management** | Persistent Python namespace | Stateless (context in prompts) |
| **Parallelism** | asyncio.gather | Parallel Task tool calls |
| **Tool Access** | Python stdlib + packages | Read, Grep, Bash, WebSearch |
| **Recursion Control** | max_depth parameter | Skill-enforced depth tracking |
| **Context Passing** | Python variables | Prompt injection / files |
| **Debugging** | Python debugger, logs | Agent trace, tool outputs |
| **Sandboxing** | Docker, Modal, Prime | Claude Code sandbox |

### Advantages of Python RLM

1. **Computational Power**
   - Full Python ecosystem (numpy, pandas, etc.)
   - Efficient numerical processing
   - Complex data structures

2. **State Persistence**
   - Variables survive across iterations
   - Build up results incrementally
   - Complex control flow

3. **Existing Infrastructure**
   - Modal/Docker sandboxing
   - LMHandler for routing
   - Visualization tools

4. **Provider Agnostic**
   - Works with any LLM provider
   - Easy model switching
   - Cost optimization

### Advantages of Native Agent-Based

1. **Semantic Understanding**
   - Subagents can reason, not just execute
   - Natural language task specification
   - Adaptive problem-solving

2. **Tool Integration**
   - Native access to Read, Grep, WebSearch
   - Can explore filesystem
   - Web research capabilities

3. **No Infrastructure Needed**
   - Works within Claude Code directly
   - No TCP servers or sandboxes
   - Simpler deployment

4. **Unified Experience**
   - Consistent with Claude Code paradigm
   - Familiar to Claude Code users
   - Integrated logging/tracing

### Disadvantages of Python RLM

1. **Setup Complexity**
   - Requires Python environment
   - TCP server management
   - Sandbox configuration

2. **Limited Reasoning**
   - Code execution, not reasoning
   - Cannot adapt strategies dynamically
   - Rigid control flow

3. **Integration Overhead**
   - Must invoke via Bash
   - Parse results back
   - State synchronization

### Disadvantages of Native Agent-Based

1. **No Persistent State**
   - Must pass all context each time
   - Token-expensive for large state
   - Complex aggregation needed

2. **Limited Computation**
   - No numpy/pandas
   - Bash-only for code execution
   - Not optimized for data processing

3. **Depth Limits**
   - Subagent spawning has practical limits
   - Deep recursion can be expensive
   - Harder to debug deep chains

### When to Choose Each

**Choose Python RLM when:**
- Heavy numerical computation required
- Need persistent state across many iterations
- Processing structured data (CSV, JSON, databases)
- Already have Python RLM infrastructure

**Choose Native Agent-Based when:**
- Task is primarily reasoning/analysis
- Need to search files or web
- Want simpler setup
- Tasks naturally decompose into independent subtasks

**Choose Hybrid when:**
- Task has both computation and reasoning components
- Need Python for data prep, agents for interpretation
- Want best of both worlds

---

## 10. Future Vision: The Ideal End State

### Short-Term (6 months)

**10.1 Mature RLM-Native Skill**
- Production-ready skill with comprehensive documentation
- Battle-tested on various use cases
- Community contributions and examples

**10.2 Seamless Hybrid Mode**
- Automatic task classification
- Transparent handoff between native and Python
- Unified logging across both modes

**10.3 Performance Optimization**
- Smart chunking algorithms
- Optimal parallelism heuristics
- Caching for repeated patterns

### Medium-Term (1-2 years)

**10.4 Unified RLM Protocol**
- Standard protocol for recursive agent systems
- Interoperability between different agent frameworks
- Shared tooling and visualization

**10.5 Hierarchical Agent Architectures**
```
[Orchestrator Agent]
    |
    +--> [Domain Expert Agent: Code]
    |        |
    |        +--> [Subagent: File Analysis]
    |        +--> [Subagent: Test Generation]
    |
    +--> [Domain Expert Agent: Research]
    |        |
    |        +--> [Subagent: Paper Search]
    |        +--> [Subagent: Synthesis]
    |
    +--> [Domain Expert Agent: Data]
             |
             +--> [Python RLM: Processing]
             +--> [Subagent: Interpretation]
```

**10.6 Adaptive Recursion**
- Dynamic depth adjustment based on task complexity
- Automatic parallelism tuning
- Cost-aware execution strategies

### Long-Term (3-5 years)

**10.7 Self-Improving RLM**
- Agents that learn optimal decomposition strategies
- Fine-tuned models for specific RLM roles
- Automated skill generation

**10.8 Federated RLM**
- Distributed agents across multiple machines
- Cloud-native scaling
- Enterprise-grade reliability

**10.9 Universal Context Handling**
- Truly infinite context through intelligent caching
- Semantic indexing of large corpora
- Real-time streaming processing

### The Ideal End State

```
User: "Analyze all of GitHub and tell me the state of open source AI"

[Universal RLM System]
    |
    +--> [Context Assessment]
    |        "GitHub = ~300M repos, need massive parallelism"
    |
    +--> [Strategy Selection]
    |        "Use federated agents with semantic indexing"
    |
    +--> [Distributed Execution]
    |        1000s of parallel agents across cloud
    |        Each specializes: code analysis, README parsing, etc.
    |
    +--> [Hierarchical Aggregation]
    |        Results flow up tree of aggregator agents
    |        Progressive summarization
    |
    +--> [Synthesis]
    |        Final agent produces comprehensive report
    |
    +--> [Confidence & Citation]
             Report includes sources, confidence intervals
             Links to specific repos/code
```

The ideal end state is an RLM system that:
1. **Scales infinitely** - from single documents to entire internets
2. **Adapts automatically** - chooses optimal strategy without user input
3. **Remains coherent** - maintains semantic consistency across recursion
4. **Is cost-efficient** - optimizes for both time and compute cost
5. **Is transparent** - full traceability of how answers were derived
6. **Is composable** - can be combined with other agent systems
7. **Is self-improving** - learns from past executions

---

## Appendix A: Technical Implementation Details

### A.1 Task Tool Invocation Patterns

**Single Sequential Task:**
```
Parent agent issues Task tool call
    |
    v
Child agent executes, returns result
    |
    v
Parent continues with result
```

**Multiple Parallel Tasks:**
```
Parent issues N Task tool calls in single response
    |
    +---> Task 1 executes
    +---> Task 2 executes
    +---> Task 3 executes
    |
    v (all complete)
Parent receives array of N results
```

### A.2 Context Size Guidelines

| Context Size | Recommended Approach |
|--------------|---------------------|
| < 50K tokens | Direct processing, no decomposition |
| 50K - 200K tokens | Single level of decomposition |
| 200K - 1M tokens | Two levels of decomposition |
| > 1M tokens | Hierarchical multi-level decomposition |

### A.3 Subagent Prompt Template

```
You are a specialized subagent in a recursive language model system.

PARENT TASK: [Original user request]

YOUR ASSIGNMENT: [Specific subtask for this agent]

CONTEXT SLICE:
---
[Relevant portion of context for this agent]
---

PREVIOUS FINDINGS (from sibling agents):
[Any relevant results from parallel agents]

INSTRUCTIONS:
1. Focus ONLY on your assigned context slice
2. Be thorough but concise
3. Format output as JSON for easy aggregation
4. If you find something requiring deeper analysis, note it for parent

OUTPUT FORMAT:
{
    "task_id": "[assigned ID]",
    "status": "complete|partial|needs_recursion",
    "findings": [...],
    "confidence": 0.0-1.0,
    "notes_for_parent": "..."
}
```

### A.4 Aggregation Prompt Template

```
You are an aggregation agent combining results from multiple subagents.

ORIGINAL TASK: [User's original request]

SUBAGENT RESULTS:
---
[JSON array of all subagent outputs]
---

INSTRUCTIONS:
1. Synthesize findings across all subagents
2. Resolve any conflicts or contradictions
3. Identify any gaps requiring further processing
4. Produce coherent final answer

If results are too large to synthesize directly,
indicate that hierarchical aggregation is needed.

OUTPUT: [Final synthesized answer or aggregation plan]
```

---

## Appendix B: Risk Mitigation

### B.1 Infinite Recursion Prevention
- Hard max_depth limit (default: 5)
- Token budget tracking across recursion tree
- Circuit breakers for runaway execution

### B.2 Cost Control
- Estimate token usage before spawning subagents
- User confirmation for large operations
- Abort mechanisms for expensive paths

### B.3 Quality Assurance
- Validation of subagent outputs
- Consistency checks during aggregation
- Fallback to direct processing if agents fail

### B.4 Security Considerations
- Subagents inherit parent's permissions
- No escalation of privileges
- Sandbox enforcement for any code execution

---

## Summary

This integration plan presents a comprehensive strategy for bringing RLM capabilities to Claude Code through its native agent/subagent architecture. The key innovations are:

1. **Task tool as execution primitive** - replacing Python REPL with agent spawning
2. **Parallel agent processing** - leveraging Claude Code's concurrent tool calls
3. **Hybrid architecture** - combining native agents with Python RLM when needed
4. **Native RLM skill** - a pure Claude Code implementation of RLM principles
5. **Clear migration path** - phased implementation over 8 weeks

The future vision points toward a unified, scalable, self-improving recursive agent system capable of handling arbitrarily large contexts while maintaining coherence and traceability.
