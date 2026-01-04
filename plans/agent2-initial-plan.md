# Agent 2: RLM-Claude Code Integration Plan

## Executive Summary

This document presents a comprehensive integration plan for bringing RLM (Recursive Language Models) into Claude Code as a skill, with a focus on **scalable microservices architecture**, **intelligent task routing**, **multi-model orchestration**, and **enterprise-grade observability**. The goal is to enable Claude Code users to seamlessly leverage RLM's recursive decomposition capabilities for near-infinite context processing while maintaining the developer experience users expect.

---

## 1. Architecture Design: Microservices and Modular Isolation

### 1.1 High-Level Architecture Overview

```
                                    +------------------------------------------+
                                    |          Claude Code Host Process        |
                                    |                                          |
                                    |  +----------------------------------+    |
                                    |  |       RLM Skill Controller       |    |
                                    |  |  - Task Detection Engine         |    |
                                    |  |  - Session Manager               |    |
                                    |  |  - Model Router                  |    |
                                    |  +----------------------------------+    |
                                    |              |            |              |
                                    +--------------+------------+--------------+
                                                   |            |
                                    +--------------+            +--------------+
                                    |                                          |
                          +---------v----------+              +----------------v---------+
                          |   RLM Core Service |              |  Environment Orchestrator |
                          |  (Containerized)   |              |    (Pluggable Backends)   |
                          +--------------------+              +---------------------------+
                          |  - LMHandler       |              |  - LocalREPL              |
                          |  - Client Registry |              |  - DockerREPL             |
                          |  - Cost Tracker    |              |  - ModalREPL              |
                          +--------+-----------+              |  - CloudCodeSandbox (new) |
                                   |                          +------------+--------------+
                                   |                                       |
                          +--------v-----------+              +------------v--------------+
                          |  Model Gateway     |              |   Execution Sandbox Pool  |
                          |  (Load Balanced)   |              |   (Pre-warmed Containers) |
                          +--------------------+              +---------------------------+
                          |  - Claude API      |              |  - Warm pool: 3-5 ready   |
                          |  - OpenAI API      |              |  - Auto-scaling 0-20      |
                          |  - Local Models    |              |  - Resource limits        |
                          +--------------------+              +---------------------------+
```

### 1.2 Component Isolation Strategy

#### 1.2.1 RLM Skill Controller (In-Process)

The skill controller runs within the Claude Code process but maintains strict boundaries:

```python
# Proposed structure: claude_code/skills/rlm/controller.py
class RLMSkillController:
    """
    Lightweight in-process controller that orchestrates RLM operations.
    Responsibilities:
    - Task detection and routing decisions
    - Session lifecycle management
    - User interaction and progress reporting
    - Delegation to containerized RLM service
    """

    def __init__(self, config: RLMSkillConfig):
        self.task_detector = TaskDetectionEngine(config.detection_rules)
        self.session_manager = SessionManager(config.persistence)
        self.model_router = ModelRouter(config.model_preferences)
        self.rlm_client = RLMServiceClient(config.service_endpoint)

    async def should_activate(self, context: TaskContext) -> ActivationDecision:
        """Determine if RLM should handle this task."""
        return await self.task_detector.analyze(context)

    async def execute(self, task: Task, session_id: str) -> RLMResult:
        """Execute task via RLM with full lifecycle management."""
        pass
```

#### 1.2.2 RLM Core Service (Containerized Microservice)

The heavy lifting happens in an isolated container:

```dockerfile
# Dockerfile.rlm-service
FROM python:3.12-slim

# Install RLM with minimal dependencies
WORKDIR /app
COPY rlm/ ./rlm/
COPY pyproject.toml .
RUN pip install -e . --no-cache-dir

# Security hardening
RUN useradd -r -s /bin/false rlmuser
USER rlmuser

# Health check endpoint
EXPOSE 8000
CMD ["python", "-m", "rlm.service", "--host", "0.0.0.0", "--port", "8000"]
```

**Service API Design:**

```python
# rlm/service/__init__.py
from fastapi import FastAPI, BackgroundTasks
from pydantic import BaseModel

app = FastAPI(title="RLM Service")

class RLMCompletionRequest(BaseModel):
    session_id: str
    prompt: str | dict
    config: RLMConfig
    checkpoint_id: str | None = None  # Resume from checkpoint

class RLMCompletionResponse(BaseModel):
    session_id: str
    status: Literal["running", "completed", "failed", "checkpointed"]
    result: str | None
    checkpoint_id: str | None
    usage: UsageSummary
    iterations: int

@app.post("/completion")
async def completion(request: RLMCompletionRequest, background: BackgroundTasks):
    """Start or resume an RLM completion."""
    pass

@app.get("/session/{session_id}/status")
async def get_status(session_id: str):
    """Get current status and progress of an RLM session."""
    pass

@app.post("/session/{session_id}/cancel")
async def cancel(session_id: str):
    """Cancel a running RLM session with cleanup."""
    pass
```

#### 1.2.3 Environment Orchestrator (Pluggable Sandbox Manager)

```python
# rlm/environments/orchestrator.py
class EnvironmentOrchestrator:
    """
    Manages a pool of pre-warmed execution environments for rapid task execution.
    Supports multiple backend types with automatic failover.
    """

    def __init__(self, config: EnvironmentPoolConfig):
        self.pool: dict[EnvironmentType, list[BaseEnv]] = {}
        self.warm_pool_size = config.warm_pool_size
        self.backends_priority = config.backends_priority

    async def acquire(
        self,
        env_type: EnvironmentType = "auto",
        timeout: float = 30.0,
        resource_requirements: ResourceRequirements | None = None
    ) -> BaseEnv:
        """
        Acquire an execution environment from the pool.
        Auto-selection considers: security level, resource needs, availability.
        """
        if env_type == "auto":
            env_type = self._select_optimal_backend(resource_requirements)

        # Try to get from warm pool first
        env = self._try_warm_pool(env_type)
        if env:
            return env

        # Fall back to cold start with timeout
        return await self._cold_start(env_type, timeout)

    async def release(self, env: BaseEnv, reuse: bool = True):
        """
        Release environment back to pool or terminate.
        Reusable environments are cleaned and returned to warm pool.
        """
        if reuse and await self._can_reuse(env):
            await self._sanitize_for_reuse(env)
            self._return_to_pool(env)
        else:
            await env.cleanup()
```

### 1.3 Container Orchestration Options

| Deployment Mode | Use Case | Latency | Isolation | Resource Efficiency |
|----------------|----------|---------|-----------|---------------------|
| **Sidecar Container** | Local development | Low (~50ms) | Medium | High (shared host) |
| **Kubernetes Pod** | Production/Cloud | Medium (~200ms) | High | Medium (pool overhead) |
| **AWS Lambda/Modal** | Burst workloads | Variable | Very High | Excellent (pay-per-use) |
| **Local Process** | Simple tasks | Minimal | Low | Very High |

---

## 2. Skill Activation: Smart Detection System

### 2.1 Task Detection Engine Architecture

The detection engine analyzes incoming tasks to determine if RLM should be activated vs. regular Claude processing.

```python
# claude_code/skills/rlm/detection.py
from dataclasses import dataclass
from enum import Enum
import re

class ActivationReason(Enum):
    CONTEXT_TOO_LARGE = "context_exceeds_window"
    DECOMPOSABLE_TASK = "task_benefits_from_decomposition"
    EXPLICIT_REQUEST = "user_explicitly_requested"
    MULTI_DOCUMENT = "multiple_documents_referenced"
    ITERATIVE_ANALYSIS = "requires_iterative_analysis"
    CODE_GENERATION_COMPLEX = "complex_code_with_dependencies"

class ActivationDecision:
    should_activate: bool
    confidence: float  # 0.0 - 1.0
    reasons: list[ActivationReason]
    suggested_config: RLMConfig | None

class TaskDetectionEngine:
    """
    Multi-signal detection engine that determines RLM activation.
    Uses heuristics, ML signals, and explicit triggers.
    """

    def __init__(self, config: DetectionConfig):
        self.context_threshold = config.context_threshold  # e.g., 100K chars
        self.confidence_threshold = config.confidence_threshold  # e.g., 0.7
        self.patterns = self._compile_patterns(config.task_patterns)

    async def analyze(self, context: TaskContext) -> ActivationDecision:
        signals = []

        # Signal 1: Context size analysis
        signals.append(self._analyze_context_size(context))

        # Signal 2: Task complexity patterns
        signals.append(self._analyze_task_patterns(context))

        # Signal 3: Multi-document detection
        signals.append(self._analyze_document_structure(context))

        # Signal 4: Explicit user triggers
        signals.append(self._check_explicit_triggers(context))

        # Signal 5: Historical performance (if available)
        signals.append(await self._check_historical_signals(context))

        return self._aggregate_signals(signals)

    def _analyze_context_size(self, context: TaskContext) -> DetectionSignal:
        """Analyze if context size warrants RLM processing."""
        total_chars = sum(len(str(item)) for item in context.items)

        if total_chars > self.context_threshold * 2:
            return DetectionSignal(
                reason=ActivationReason.CONTEXT_TOO_LARGE,
                confidence=0.95,
                metadata={"total_chars": total_chars}
            )
        elif total_chars > self.context_threshold:
            return DetectionSignal(
                reason=ActivationReason.CONTEXT_TOO_LARGE,
                confidence=0.7,
                metadata={"total_chars": total_chars}
            )
        return DetectionSignal(reason=None, confidence=0.0)

    def _analyze_task_patterns(self, context: TaskContext) -> DetectionSignal:
        """
        Pattern matching for tasks that benefit from RLM:
        - "analyze all files in..."
        - "compare these N documents..."
        - "find all occurrences across..."
        - "summarize the entire codebase..."
        """
        decomposition_patterns = [
            r"analyze\s+(?:all|every|each)\s+(?:files?|documents?)",
            r"compare\s+(?:these|all|multiple)\s+\d+\s+",
            r"find\s+(?:all|every)\s+(?:occurrences?|instances?|mentions?)\s+(?:across|in\s+all)",
            r"summarize\s+(?:the\s+)?(?:entire|whole|full)\s+(?:codebase|project|repository)",
            r"process\s+(?:each|every|all)\s+(?:file|document|item)\s+(?:and|to)",
            r"(?:batch|bulk)\s+(?:process|analyze|transform)",
        ]

        query = context.user_query.lower()
        matches = []
        for pattern in decomposition_patterns:
            if re.search(pattern, query):
                matches.append(pattern)

        if matches:
            confidence = min(0.9, 0.5 + 0.15 * len(matches))
            return DetectionSignal(
                reason=ActivationReason.DECOMPOSABLE_TASK,
                confidence=confidence,
                metadata={"matched_patterns": matches}
            )
        return DetectionSignal(reason=None, confidence=0.0)
```

### 2.2 Explicit Activation Triggers

Users can explicitly request RLM processing:

```python
# Detection of explicit triggers in user input
EXPLICIT_TRIGGERS = {
    # Direct skill invocation
    "/rlm": ActivationReason.EXPLICIT_REQUEST,
    "@rlm": ActivationReason.EXPLICIT_REQUEST,

    # Descriptive triggers
    "use recursive": ActivationReason.EXPLICIT_REQUEST,
    "recursively process": ActivationReason.EXPLICIT_REQUEST,
    "decompose this": ActivationReason.EXPLICIT_REQUEST,

    # Context indicators
    "this is too long": ActivationReason.CONTEXT_TOO_LARGE,
    "huge codebase": ActivationReason.CONTEXT_TOO_LARGE,
}
```

### 2.3 Activation Decision Flow

```
                          User Request
                               |
                               v
                   +------------------------+
                   |   Pre-flight Analysis  |
                   |  - Measure context     |
                   |  - Parse task type     |
                   |  - Check triggers      |
                   +------------------------+
                               |
                               v
                   +------------------------+
                   |    Signal Aggregation  |
                   |  - Weight signals      |
                   |  - Calculate confidence|
                   +------------------------+
                               |
                               v
              +----------------+----------------+
              |                                 |
    Confidence >= 0.7              Confidence < 0.7
              |                                 |
              v                                 v
    +------------------+            +-------------------+
    | Activate RLM     |            | Confidence > 0.4? |
    | - Show indicator |            +-------------------+
    | - Start session  |                    |       |
    +------------------+              Yes   |       | No
                                           v       v
                               +------------+   +------------+
                               | Ask User   |   | Use Normal |
                               | Preference |   | Processing |
                               +------------+   +------------+
```

### 2.4 Adaptive Learning (Future Enhancement)

```python
# Track activation outcomes for future improvement
@dataclass
class ActivationOutcome:
    decision: ActivationDecision
    actual_performance: PerformanceMetrics  # tokens, time, quality
    user_feedback: UserFeedback | None

class AdaptiveDetectionEngine(TaskDetectionEngine):
    """
    Learns from past activation decisions to improve future ones.
    Adjusts thresholds and pattern weights based on outcomes.
    """

    async def record_outcome(self, outcome: ActivationOutcome):
        """Record outcome for future learning."""
        await self.outcome_store.save(outcome)

        # Periodic retraining of thresholds
        if await self._should_retrain():
            await self._update_thresholds()
```

---

## 3. Multi-Model Support: Tiered Model Architecture

### 3.1 Model Tier Strategy

RLM naturally involves different types of LLM calls with varying requirements:

| Tier | Purpose | Speed | Quality | Cost | Example Models |
|------|---------|-------|---------|------|----------------|
| **Root Model** | Main reasoning, orchestration | Medium | Highest | High | Claude Opus 4.5, GPT-4o |
| **Workhorse** | Sub-queries, analysis chunks | Fast | High | Medium | Claude Sonnet, GPT-4o-mini |
| **Speed Tier** | Simple extractions, checks | Fastest | Good | Low | Claude Haiku, GPT-4o-nano |

### 3.2 Intelligent Model Router

```python
# rlm/routing/model_router.py
from dataclasses import dataclass
from typing import Callable

@dataclass
class ModelTier:
    name: str
    backend: ClientBackend
    model_name: str
    max_tokens: int
    cost_per_1k_input: float
    cost_per_1k_output: float
    avg_latency_ms: float
    quality_score: float  # 0-1, based on benchmarks

class ModelRouter:
    """
    Routes LLM calls to appropriate model tiers based on task requirements.
    Supports dynamic routing, fallbacks, and cost optimization.
    """

    def __init__(self, config: ModelRouterConfig):
        self.tiers = {
            "root": config.root_tier,
            "workhorse": config.workhorse_tier,
            "speed": config.speed_tier,
        }
        self.budget_tracker = BudgetTracker(config.budget_limits)
        self.fallback_chain = config.fallback_chain

    def select_model(
        self,
        task_type: TaskType,
        context_size: int,
        priority: Priority = Priority.BALANCED,
        budget_remaining: float | None = None,
    ) -> ModelTier:
        """
        Select optimal model based on task requirements and constraints.

        Task Types:
        - ORCHESTRATION: Main RLM reasoning (root tier)
        - CHUNK_ANALYSIS: Processing context chunks (workhorse)
        - EXTRACTION: Simple data extraction (speed tier)
        - SYNTHESIS: Combining sub-results (workhorse or root)
        - VALIDATION: Checking results (speed tier)
        """

        # Map task types to default tiers
        tier_mapping = {
            TaskType.ORCHESTRATION: "root",
            TaskType.CHUNK_ANALYSIS: "workhorse",
            TaskType.EXTRACTION: "speed",
            TaskType.SYNTHESIS: "workhorse",
            TaskType.VALIDATION: "speed",
        }

        default_tier = tier_mapping.get(task_type, "workhorse")
        selected = self.tiers[default_tier]

        # Adjust based on priority
        if priority == Priority.QUALITY:
            selected = self._upgrade_tier(selected)
        elif priority == Priority.SPEED:
            selected = self._downgrade_tier(selected)
        elif priority == Priority.COST:
            selected = self._cheapest_viable(task_type, context_size)

        # Check budget constraints
        if budget_remaining is not None:
            estimated_cost = self._estimate_cost(selected, context_size)
            if estimated_cost > budget_remaining:
                selected = self._fit_budget(task_type, budget_remaining)

        return selected

    def create_rlm_config(
        self,
        task: Task,
        user_preferences: UserPreferences,
    ) -> dict:
        """
        Create full RLM configuration with multi-model setup.
        """
        root_model = self.select_model(TaskType.ORCHESTRATION, task.context_size)
        workhorse = self.select_model(TaskType.CHUNK_ANALYSIS, task.context_size)
        speed_model = self.select_model(TaskType.EXTRACTION, task.context_size)

        return {
            "backend": root_model.backend,
            "backend_kwargs": {
                "model_name": root_model.model_name,
                "api_key": self._get_api_key(root_model.backend),
            },
            "other_backends": [workhorse.backend, speed_model.backend],
            "other_backend_kwargs": [
                {"model_name": workhorse.model_name, "api_key": self._get_api_key(workhorse.backend)},
                {"model_name": speed_model.model_name, "api_key": self._get_api_key(speed_model.backend)},
            ],
        }
```

### 3.3 Dynamic Model Selection in Code

The RLM prompts can be enhanced to leverage model tiers:

```python
# Enhanced llm_query with model hints
def llm_query(
    prompt: str,
    model: str | None = None,
    task_hint: str | None = None,  # "extraction", "analysis", "synthesis"
) -> str:
    """
    Query an LLM with optional model selection.

    Args:
        prompt: The prompt to send
        model: Explicit model name, or None for auto-selection
        task_hint: Hint for automatic model selection

    Examples:
        # Simple extraction - uses speed tier
        result = llm_query("Extract the date from: ...", task_hint="extraction")

        # Deep analysis - uses workhorse tier
        analysis = llm_query("Analyze the code patterns in: ...", task_hint="analysis")

        # Final synthesis - may use root tier
        final = llm_query("Synthesize findings: ...", task_hint="synthesis")
    """
    pass
```

---

## 4. Caching and Optimization

### 4.1 Multi-Level Caching Architecture

```
                    +---------------------------+
                    |    L1: Request Cache      |
                    |  (In-Memory, LRU, 1000)   |
                    |  TTL: 5 minutes           |
                    |  Key: hash(prompt+model)  |
                    +---------------------------+
                               |
                               v
                    +---------------------------+
                    |    L2: Session Cache      |
                    |  (Redis/SQLite, per-task) |
                    |  TTL: 1 hour              |
                    |  Key: session_id + chunk  |
                    +---------------------------+
                               |
                               v
                    +---------------------------+
                    |   L3: Semantic Cache      |
                    |  (Vector DB, similarity)  |
                    |  TTL: 24 hours            |
                    |  Threshold: 0.95 cosine   |
                    +---------------------------+
```

### 4.2 Cache Implementation

```python
# rlm/cache/manager.py
from hashlib import sha256
from typing import Any
import numpy as np

class RLMCacheManager:
    """
    Multi-level caching for RLM operations.
    Reduces redundant LLM calls significantly for iterative tasks.
    """

    def __init__(self, config: CacheConfig):
        self.l1_cache = LRUCache(maxsize=config.l1_size)  # In-memory
        self.l2_cache = SessionCache(config.l2_backend)    # Persistent per-session
        self.l3_cache = SemanticCache(config.embedding_model) if config.enable_semantic else None

        self.stats = CacheStats()

    async def get(
        self,
        prompt: str,
        model: str,
        session_id: str | None = None,
        semantic_threshold: float = 0.95,
    ) -> CacheResult | None:
        """
        Attempt to retrieve cached response, checking all levels.
        """
        cache_key = self._compute_key(prompt, model)

        # L1: Exact match in memory
        if result := self.l1_cache.get(cache_key):
            self.stats.l1_hits += 1
            return CacheResult(value=result, level="L1", exact_match=True)

        # L2: Exact match in session store
        if session_id and (result := await self.l2_cache.get(session_id, cache_key)):
            self.stats.l2_hits += 1
            self.l1_cache.set(cache_key, result)  # Promote to L1
            return CacheResult(value=result, level="L2", exact_match=True)

        # L3: Semantic similarity search
        if self.l3_cache:
            similar = await self.l3_cache.find_similar(prompt, threshold=semantic_threshold)
            if similar:
                self.stats.l3_hits += 1
                return CacheResult(
                    value=similar.response,
                    level="L3",
                    exact_match=False,
                    similarity=similar.score,
                    original_prompt=similar.prompt,
                )

        self.stats.misses += 1
        return None

    async def set(
        self,
        prompt: str,
        model: str,
        response: str,
        session_id: str | None = None,
        metadata: dict | None = None,
    ):
        """Store response in all applicable cache levels."""
        cache_key = self._compute_key(prompt, model)

        # Always store in L1
        self.l1_cache.set(cache_key, response)

        # Store in L2 if session-scoped
        if session_id:
            await self.l2_cache.set(session_id, cache_key, response, metadata)

        # Store in L3 for semantic retrieval
        if self.l3_cache:
            await self.l3_cache.store(prompt, response, model, metadata)

    def _compute_key(self, prompt: str, model: str) -> str:
        """Compute cache key from prompt and model."""
        content = f"{model}:{prompt}"
        return sha256(content.encode()).hexdigest()[:32]
```

### 4.3 Deduplication and Batching

```python
# rlm/optimization/deduplication.py
class RequestDeduplicator:
    """
    Deduplicates identical in-flight requests to avoid redundant LLM calls.
    Critical for RLM where similar sub-queries may be issued concurrently.
    """

    def __init__(self):
        self.pending: dict[str, asyncio.Future] = {}
        self.lock = asyncio.Lock()

    async def deduplicated_call(
        self,
        key: str,
        call_fn: Callable[[], Awaitable[str]],
    ) -> str:
        """
        Execute call_fn only once per unique key, sharing result with all waiters.
        """
        async with self.lock:
            if key in self.pending:
                # Another request is in flight - wait for its result
                return await self.pending[key]

            # First request - create future and execute
            future = asyncio.get_event_loop().create_future()
            self.pending[key] = future

        try:
            result = await call_fn()
            future.set_result(result)
            return result
        except Exception as e:
            future.set_exception(e)
            raise
        finally:
            async with self.lock:
                self.pending.pop(key, None)


class AdaptiveBatcher:
    """
    Batches multiple LLM requests for efficient processing.
    Adapts batch size based on latency requirements and queue depth.
    """

    def __init__(self, config: BatchConfig):
        self.max_batch_size = config.max_batch_size
        self.max_wait_ms = config.max_wait_ms
        self.queue: list[BatchItem] = []
        self.processing = False

    async def submit(self, prompt: str, model: str) -> str:
        """Submit request and wait for batched result."""
        future = asyncio.get_event_loop().create_future()
        item = BatchItem(prompt=prompt, model=model, future=future)

        self.queue.append(item)
        self._maybe_start_batch()

        return await future

    def _maybe_start_batch(self):
        """Start batch processing if conditions are met."""
        if self.processing:
            return

        should_start = (
            len(self.queue) >= self.max_batch_size or
            self._oldest_item_age_ms() >= self.max_wait_ms
        )

        if should_start:
            asyncio.create_task(self._process_batch())
```

### 4.4 Cost Optimization Strategies

```python
# rlm/optimization/cost.py
class CostOptimizer:
    """
    Optimizes RLM execution for cost while maintaining quality.
    """

    def __init__(self, budget: Budget):
        self.budget = budget
        self.spent = 0.0

    def optimize_chunk_strategy(
        self,
        context_size: int,
        task_complexity: TaskComplexity,
    ) -> ChunkStrategy:
        """
        Determine optimal chunking strategy to minimize costs.

        Strategies:
        1. Large chunks + fewer calls (cheaper for simple tasks)
        2. Small chunks + parallel calls (faster but more overhead)
        3. Hierarchical summarization (cheaper for large contexts)
        """
        if task_complexity == TaskComplexity.SIMPLE:
            # Simple extraction - use large chunks, speed tier
            return ChunkStrategy(
                chunk_size=100_000,  # chars
                overlap=1000,
                model_tier="speed",
                parallel=True,
            )
        elif task_complexity == TaskComplexity.MEDIUM:
            # Analysis - balanced approach
            return ChunkStrategy(
                chunk_size=50_000,
                overlap=2000,
                model_tier="workhorse",
                parallel=True,
            )
        else:
            # Complex reasoning - hierarchical with quality model
            return ChunkStrategy(
                chunk_size=30_000,
                overlap=3000,
                model_tier="workhorse",
                parallel=False,  # Sequential for dependent reasoning
                hierarchical=True,  # Summarize, then synthesize
            )

    def should_continue(self, iteration: int, spent: float) -> ContinuationDecision:
        """Determine if RLM should continue based on budget."""
        remaining = self.budget.total - spent
        estimated_per_iteration = spent / max(iteration, 1)

        if remaining < estimated_per_iteration * 0.5:
            return ContinuationDecision(
                continue_=False,
                reason="budget_exhausted",
                action="force_final_answer",
            )
        elif remaining < estimated_per_iteration * 2:
            return ContinuationDecision(
                continue_=True,
                reason="budget_low",
                action="switch_to_speed_tier",
            )
        return ContinuationDecision(continue_=True)
```

---

## 5. State Persistence and Checkpointing

### 5.1 Checkpoint Architecture

Long-running RLM operations need robust state management:

```python
# rlm/persistence/checkpoint.py
from dataclasses import dataclass, asdict
import json
from datetime import datetime

@dataclass
class RLMCheckpoint:
    """Complete snapshot of RLM execution state."""

    # Identity
    session_id: str
    checkpoint_id: str
    created_at: datetime

    # Configuration
    config: dict  # Full RLM config

    # Execution state
    current_iteration: int
    max_iterations: int
    message_history: list[dict]  # Full conversation history

    # Environment state
    environment_type: str
    environment_locals: dict  # Serialized REPL locals

    # Results so far
    partial_results: list[dict]  # Intermediate findings
    llm_calls_made: int
    tokens_used: UsageSummary

    # Metadata
    original_prompt: str
    root_prompt: str | None

    def to_json(self) -> str:
        return json.dumps(asdict(self), default=str, indent=2)

    @classmethod
    def from_json(cls, data: str) -> "RLMCheckpoint":
        return cls(**json.loads(data))


class CheckpointManager:
    """
    Manages RLM checkpoints for pause/resume and crash recovery.
    """

    def __init__(self, storage: CheckpointStorage):
        self.storage = storage
        self.auto_checkpoint_interval = 5  # Every N iterations

    async def create_checkpoint(
        self,
        session: RLMSession,
        reason: str = "manual",
    ) -> RLMCheckpoint:
        """Create a checkpoint from current session state."""
        checkpoint = RLMCheckpoint(
            session_id=session.id,
            checkpoint_id=self._generate_id(),
            created_at=datetime.utcnow(),
            config=session.config,
            current_iteration=session.iteration,
            max_iterations=session.max_iterations,
            message_history=session.message_history.copy(),
            environment_type=session.environment_type,
            environment_locals=await self._serialize_env_state(session.environment),
            partial_results=session.partial_results.copy(),
            llm_calls_made=session.llm_call_count,
            tokens_used=session.usage_summary,
            original_prompt=session.original_prompt,
            root_prompt=session.root_prompt,
        )

        await self.storage.save(checkpoint)
        return checkpoint

    async def restore_session(
        self,
        checkpoint: RLMCheckpoint,
    ) -> RLMSession:
        """Restore an RLM session from checkpoint."""
        # Recreate RLM with original config
        rlm = RLM(**checkpoint.config)

        # Restore environment state
        environment = await self._restore_environment(
            checkpoint.environment_type,
            checkpoint.environment_locals,
        )

        # Create session with restored state
        session = RLMSession(
            rlm=rlm,
            environment=environment,
            iteration=checkpoint.current_iteration,
            message_history=checkpoint.message_history,
            partial_results=checkpoint.partial_results,
        )

        return session

    async def _serialize_env_state(self, env: BaseEnv) -> dict:
        """Serialize environment state for checkpointing."""
        if hasattr(env, 'locals'):
            # Filter serializable values
            serializable = {}
            for key, value in env.locals.items():
                try:
                    json.dumps(value)
                    serializable[key] = value
                except (TypeError, ValueError):
                    serializable[key] = repr(value)
            return serializable
        return {}
```

### 5.2 Auto-Recovery System

```python
# rlm/persistence/recovery.py
class AutoRecoveryManager:
    """
    Automatic recovery from interruptions and failures.
    """

    def __init__(self, checkpoint_manager: CheckpointManager):
        self.checkpoint_manager = checkpoint_manager
        self.recovery_strategies = [
            self._try_latest_checkpoint,
            self._try_partial_reconstruction,
            self._start_fresh_with_context,
        ]

    async def recover_session(self, session_id: str) -> RecoveryResult:
        """
        Attempt to recover a session using available strategies.
        """
        for strategy in self.recovery_strategies:
            result = await strategy(session_id)
            if result.success:
                return result

        return RecoveryResult(
            success=False,
            reason="all_strategies_failed",
        )

    async def _try_latest_checkpoint(self, session_id: str) -> RecoveryResult:
        """Recover from most recent checkpoint."""
        checkpoints = await self.checkpoint_manager.list_checkpoints(session_id)
        if not checkpoints:
            return RecoveryResult(success=False, reason="no_checkpoints")

        latest = max(checkpoints, key=lambda c: c.created_at)
        session = await self.checkpoint_manager.restore_session(latest)

        return RecoveryResult(
            success=True,
            session=session,
            checkpoint_used=latest,
            iterations_lost=0,  # Perfect recovery
        )
```

### 5.3 User-Facing Pause/Resume

```python
# Integration with Claude Code skill interface
class RLMSkillPauseResume:
    """
    User-facing pause/resume functionality for long RLM operations.
    """

    async def pause(self, session_id: str, reason: str = "user_requested") -> PauseResult:
        """
        Pause a running RLM session.
        Creates checkpoint and suspends execution gracefully.
        """
        session = self.session_manager.get(session_id)
        if not session:
            return PauseResult(success=False, error="session_not_found")

        # Signal pause (waits for current iteration to complete)
        await session.request_pause()

        # Create checkpoint
        checkpoint = await self.checkpoint_manager.create_checkpoint(
            session,
            reason=reason,
        )

        # Cleanup resources but preserve state
        await session.suspend()

        return PauseResult(
            success=True,
            checkpoint_id=checkpoint.checkpoint_id,
            can_resume=True,
            state_summary=self._summarize_state(session),
        )

    async def resume(
        self,
        session_id: str,
        checkpoint_id: str | None = None,
    ) -> ResumeResult:
        """
        Resume a paused RLM session.
        Restores from checkpoint and continues execution.
        """
        # Find checkpoint to restore
        if checkpoint_id:
            checkpoint = await self.checkpoint_manager.get(checkpoint_id)
        else:
            checkpoint = await self.checkpoint_manager.get_latest(session_id)

        if not checkpoint:
            return ResumeResult(success=False, error="checkpoint_not_found")

        # Restore session
        session = await self.checkpoint_manager.restore_session(checkpoint)

        # Resume execution
        asyncio.create_task(self._continue_execution(session))

        return ResumeResult(
            success=True,
            session_id=session.id,
            resumed_from_iteration=checkpoint.current_iteration,
            estimated_remaining=self._estimate_remaining(session),
        )
```

---

## 6. Monitoring and Debugging

### 6.1 Real-Time Execution Visualization

```python
# rlm/monitoring/live_view.py
from dataclasses import dataclass
from enum import Enum

class ExecutionPhase(Enum):
    INITIALIZING = "initializing"
    THINKING = "thinking"
    EXECUTING_CODE = "executing_code"
    QUERYING_SUB_LLM = "querying_sub_llm"
    PROCESSING_RESULTS = "processing_results"
    SYNTHESIZING = "synthesizing"
    FINALIZING = "finalizing"

@dataclass
class LiveExecutionState:
    """Real-time state for visualization."""
    session_id: str
    phase: ExecutionPhase
    iteration: int
    total_iterations: int

    # Current activity
    current_activity: str
    progress_percent: float

    # Metrics
    elapsed_time: float
    tokens_used: int
    estimated_cost: float
    llm_calls_made: int

    # Code execution (if in that phase)
    current_code: str | None
    code_output: str | None

    # Sub-calls (if querying)
    pending_subcalls: int
    completed_subcalls: int

class LiveExecutionMonitor:
    """
    Provides real-time execution state for Claude Code UI.
    """

    def __init__(self, session: RLMSession):
        self.session = session
        self.subscribers: list[Callable] = []
        self._state_lock = asyncio.Lock()

    def subscribe(self, callback: Callable[[LiveExecutionState], None]):
        """Subscribe to state updates."""
        self.subscribers.append(callback)

    async def get_state(self) -> LiveExecutionState:
        """Get current execution state snapshot."""
        async with self._state_lock:
            return LiveExecutionState(
                session_id=self.session.id,
                phase=self._determine_phase(),
                iteration=self.session.iteration,
                total_iterations=self.session.max_iterations,
                current_activity=self._describe_activity(),
                progress_percent=self._calculate_progress(),
                elapsed_time=self.session.elapsed_time,
                tokens_used=self.session.total_tokens,
                estimated_cost=self.session.estimated_cost,
                llm_calls_made=self.session.llm_call_count,
                current_code=self._get_current_code(),
                code_output=self._get_current_output(),
                pending_subcalls=self._pending_subcalls(),
                completed_subcalls=self._completed_subcalls(),
            )

    async def emit_update(self, event: str, data: dict):
        """Emit state update to all subscribers."""
        state = await self.get_state()
        for subscriber in self.subscribers:
            await subscriber(state, event, data)
```

### 6.2 Structured Logging System

```python
# rlm/monitoring/logging.py
import structlog
from typing import Any

class RLMStructuredLogger:
    """
    Structured logging for RLM operations.
    Captures execution trace with full context for debugging.
    """

    def __init__(self, session_id: str, log_level: str = "INFO"):
        self.session_id = session_id
        self.logger = structlog.get_logger().bind(
            session_id=session_id,
            component="rlm",
        )

    def iteration_start(self, iteration: int, context_size: int):
        self.logger.info(
            "iteration_started",
            iteration=iteration,
            context_size=context_size,
        )

    def llm_call(
        self,
        model: str,
        prompt_length: int,
        response_length: int,
        latency_ms: float,
        tokens: dict,
        call_type: str,  # "root", "subcall", "batched"
    ):
        self.logger.info(
            "llm_call_completed",
            model=model,
            prompt_length=prompt_length,
            response_length=response_length,
            latency_ms=latency_ms,
            input_tokens=tokens.get("input"),
            output_tokens=tokens.get("output"),
            call_type=call_type,
        )

    def code_execution(
        self,
        code_length: int,
        execution_time_ms: float,
        has_error: bool,
        variables_created: list[str],
        subcalls_made: int,
    ):
        self.logger.info(
            "code_executed",
            code_length=code_length,
            execution_time_ms=execution_time_ms,
            has_error=has_error,
            variables_created=variables_created,
            subcalls_made=subcalls_made,
        )

    def checkpoint_created(self, checkpoint_id: str, iteration: int):
        self.logger.info(
            "checkpoint_created",
            checkpoint_id=checkpoint_id,
            iteration=iteration,
        )

    def error(self, error_type: str, message: str, **context):
        self.logger.error(
            "error_occurred",
            error_type=error_type,
            message=message,
            **context,
        )
```

### 6.3 Debug Trace Export

```python
# rlm/monitoring/trace_export.py
@dataclass
class ExecutionTrace:
    """Complete execution trace for debugging and analysis."""

    session_id: str
    config: dict
    start_time: datetime
    end_time: datetime | None

    iterations: list[IterationTrace]
    final_result: str | None

    # Aggregate metrics
    total_llm_calls: int
    total_tokens: dict
    total_cost: float
    total_code_executions: int

    def to_jsonl(self) -> str:
        """Export as JSON Lines for analysis."""
        lines = []
        lines.append(json.dumps({
            "type": "session_start",
            "session_id": self.session_id,
            "config": self.config,
            "start_time": self.start_time.isoformat(),
        }))

        for iteration in self.iterations:
            lines.append(json.dumps({
                "type": "iteration",
                **iteration.to_dict(),
            }))

        lines.append(json.dumps({
            "type": "session_end",
            "end_time": self.end_time.isoformat() if self.end_time else None,
            "final_result": self.final_result,
            "metrics": {
                "total_llm_calls": self.total_llm_calls,
                "total_tokens": self.total_tokens,
                "total_cost": self.total_cost,
            },
        }))

        return "\n".join(lines)

    def to_mermaid_diagram(self) -> str:
        """Generate Mermaid diagram of execution flow."""
        lines = ["graph TD"]

        for i, iteration in enumerate(self.iterations):
            node_id = f"iter{i}"
            lines.append(f"    {node_id}[Iteration {i+1}]")

            if i > 0:
                lines.append(f"    iter{i-1} --> {node_id}")

            for j, code in enumerate(iteration.code_blocks):
                code_id = f"{node_id}_code{j}"
                lines.append(f"    {code_id}{{Code Block {j+1}}}")
                lines.append(f"    {node_id} --> {code_id}")

                for k, subcall in enumerate(code.subcalls):
                    subcall_id = f"{code_id}_sub{k}"
                    lines.append(f"    {subcall_id}([{subcall.model}])")
                    lines.append(f"    {code_id} --> {subcall_id}")

        return "\n".join(lines)
```

### 6.4 Claude Code UI Integration

```typescript
// Proposed UI components for Claude Code

interface RLMExecutionPanel {
  // Header with session info
  sessionId: string;
  status: "running" | "paused" | "completed" | "failed";

  // Progress indicator
  currentIteration: number;
  maxIterations: number;
  progressPercent: number;

  // Live activity
  currentPhase: string;
  currentActivity: string;

  // Expandable sections
  iterations: IterationView[];

  // Metrics
  metrics: {
    elapsed: string;
    tokensUsed: number;
    estimatedCost: string;
    llmCalls: number;
  };

  // Actions
  onPause: () => void;
  onResume: () => void;
  onCancel: () => void;
  onExportTrace: () => void;
}

interface IterationView {
  number: number;
  llmResponse: string;  // Collapsible
  codeBlocks: CodeBlockView[];
  subcalls: SubcallView[];
  duration: string;
}
```

---

## 7. Implementation Steps (Scalability Focus)

### Phase 1: Foundation (Weeks 1-3)

#### Week 1: Core Infrastructure
```
Day 1-2: Set up project structure
  - Create claude_code/skills/rlm/ directory structure
  - Define interfaces and base classes
  - Set up development environment with Docker

Day 3-4: Basic skill registration
  - Implement skill manifest for Claude Code
  - Basic activation (explicit only via /rlm)
  - Simple pass-through to existing RLM

Day 5: Integration testing
  - End-to-end test with simple tasks
  - Verify basic functionality works
```

#### Week 2: Service Architecture
```
Day 1-2: RLM service containerization
  - Create Dockerfile.rlm-service
  - Implement FastAPI service wrapper
  - Health checks and basic monitoring

Day 3-4: Communication layer
  - gRPC/REST API between skill controller and service
  - Connection pooling and timeout handling
  - Error propagation

Day 5: Local development mode
  - In-process fallback when container unavailable
  - Hot-reload for development
```

#### Week 3: Environment Orchestration
```
Day 1-2: Environment pool manager
  - Implement EnvironmentOrchestrator
  - Pre-warming of Docker containers
  - Resource cleanup on session end

Day 3-4: Multi-environment support
  - Local REPL for simple tasks
  - Docker REPL for isolated execution
  - Modal REPL for cloud burst

Day 5: Environment selection logic
  - Auto-selection based on task requirements
  - Fallback chain implementation
```

### Phase 2: Intelligence Layer (Weeks 4-6)

#### Week 4: Task Detection
```
Day 1-2: Detection engine core
  - Implement TaskDetectionEngine
  - Context size analysis
  - Pattern matching rules

Day 3-4: Signal aggregation
  - Multi-signal combination
  - Confidence scoring
  - Activation decision logic

Day 5: User interaction
  - Confirmation prompts for uncertain cases
  - Explicit trigger handling
```

#### Week 5: Multi-Model Routing
```
Day 1-2: Model tier configuration
  - Define model tiers (root, workhorse, speed)
  - Cost and latency metadata
  - API key management

Day 3-4: Intelligent routing
  - Task type to tier mapping
  - Budget-aware selection
  - Dynamic tier adjustment

Day 5: Enhanced llm_query
  - Task hints in prompts
  - Model selection in sub-calls
```

#### Week 6: Caching System
```
Day 1-2: L1 in-memory cache
  - LRU implementation
  - Exact match lookup
  - TTL management

Day 3-4: L2 session cache
  - SQLite/Redis backend
  - Session-scoped storage
  - Cache invalidation

Day 5: Request deduplication
  - In-flight request sharing
  - Batching optimizer
```

### Phase 3: Reliability & UX (Weeks 7-9)

#### Week 7: Checkpointing
```
Day 1-2: Checkpoint data model
  - Define RLMCheckpoint structure
  - Serialization of all state components
  - Storage backend (file/database)

Day 3-4: Auto-checkpointing
  - Periodic checkpoint creation
  - Pre-iteration snapshots
  - Checkpoint pruning

Day 5: Recovery system
  - Restore from checkpoint
  - State validation
  - Graceful continuation
```

#### Week 8: Pause/Resume
```
Day 1-2: Pause mechanics
  - Graceful pause signaling
  - Current iteration completion
  - Resource suspension

Day 3-4: Resume flow
  - Checkpoint selection
  - State restoration
  - Execution continuation

Day 5: User commands
  - /rlm pause, /rlm resume commands
  - Status reporting
  - Session listing
```

#### Week 9: Monitoring UI
```
Day 1-2: Live state tracking
  - LiveExecutionMonitor implementation
  - WebSocket updates to Claude Code

Day 3-4: Progress visualization
  - Iteration progress display
  - Code execution highlighting
  - Sub-call visualization

Day 5: Debug tools
  - Trace export
  - Log viewing
  - Performance metrics
```

### Phase 4: Optimization & Polish (Weeks 10-12)

#### Week 10: Performance Optimization
```
- Semantic caching with embeddings
- Parallel sub-call execution
- Response streaming
- Memory optimization
```

#### Week 11: Cost Optimization
```
- Budget tracking and limits
- Cost estimation before execution
- Tier downgrade strategies
- Usage reporting
```

#### Week 12: Documentation & Launch
```
- User documentation
- API documentation
- Example use cases
- Performance benchmarks
- Launch preparation
```

---

## 8. API Design: Skill Interface

### 8.1 Skill Manifest

```yaml
# claude_code/skills/rlm/manifest.yaml
name: rlm
display_name: "Recursive Language Model"
version: "1.0.0"
description: >
  Enable near-infinite context processing through recursive decomposition.
  Automatically activated for large documents, multi-file analysis, and
  complex tasks that benefit from iterative reasoning.

triggers:
  explicit:
    - "/rlm"
    - "@rlm"
  auto_detect:
    enabled: true
    confidence_threshold: 0.7

capabilities:
  - long_context_processing
  - multi_document_analysis
  - iterative_reasoning
  - code_execution

resource_requirements:
  min_memory_mb: 512
  requires_network: true
  requires_sandbox: true

configuration:
  user_configurable:
    - max_iterations
    - preferred_environment
    - cost_limit
  admin_only:
    - model_tier_mapping
    - environment_pool_size
```

### 8.2 TypeScript Interface (for Claude Code)

```typescript
// types/rlm-skill.ts

export interface RLMSkillConfig {
  // Activation settings
  autoDetect: boolean;
  confidenceThreshold: number;

  // Execution settings
  maxIterations: number;
  defaultEnvironment: "local" | "docker" | "modal";

  // Model settings
  rootModel: string;
  workhouseModel: string;
  speedModel: string;

  // Resource limits
  maxCostPerTask: number;  // USD
  maxExecutionTimeSeconds: number;

  // Persistence
  enableCheckpoints: boolean;
  checkpointIntervalIterations: number;
}

export interface RLMActivationRequest {
  taskContext: TaskContext;
  userQuery: string;
  files?: FileReference[];
  explicitActivation?: boolean;
}

export interface RLMActivationResponse {
  shouldActivate: boolean;
  confidence: number;
  reasons: ActivationReason[];
  suggestedConfig?: Partial<RLMSkillConfig>;
  estimatedCost?: CostEstimate;
  estimatedTime?: TimeEstimate;
}

export interface RLMExecutionRequest {
  sessionId: string;
  prompt: string | ContextPayload;
  rootPrompt?: string;
  config: RLMSkillConfig;
  checkpointId?: string;  // Resume from checkpoint
}

export interface RLMExecutionResponse {
  sessionId: string;
  status: "running" | "completed" | "failed" | "paused";
  result?: string;
  usage: UsageSummary;
  iterations: number;
  checkpointId?: string;
}

export interface RLMProgressUpdate {
  sessionId: string;
  iteration: number;
  maxIterations: number;
  phase: ExecutionPhase;
  activity: string;
  progress: number;  // 0-100
  metrics: {
    elapsedSeconds: number;
    tokensUsed: number;
    estimatedCost: number;
    llmCalls: number;
  };
}

// Event types for real-time updates
export type RLMEvent =
  | { type: "progress"; data: RLMProgressUpdate }
  | { type: "iteration_complete"; data: IterationSummary }
  | { type: "code_executed"; data: CodeExecutionResult }
  | { type: "checkpoint_created"; data: CheckpointInfo }
  | { type: "completed"; data: RLMExecutionResponse }
  | { type: "error"; data: RLMError };
```

### 8.3 Python SDK Interface

```python
# claude_code/skills/rlm/sdk.py
from dataclasses import dataclass
from typing import AsyncIterator, Callable

@dataclass
class RLMSkillOptions:
    """Configuration options for RLM skill."""

    # Activation
    auto_detect: bool = True
    confidence_threshold: float = 0.7

    # Execution
    max_iterations: int = 30
    environment: str = "auto"  # "local", "docker", "modal", "auto"

    # Models
    root_model: str | None = None  # Use default
    workhorse_model: str | None = None
    speed_model: str | None = None

    # Limits
    max_cost: float | None = None  # USD
    max_time: float | None = None  # seconds

    # Features
    enable_caching: bool = True
    enable_checkpoints: bool = True
    verbose: bool = False

class RLMSkill:
    """
    RLM skill interface for Claude Code.

    Example usage:
        skill = RLMSkill(options)

        # Check if RLM should handle this task
        decision = await skill.should_activate(context)

        # Execute with RLM
        async for event in skill.execute(prompt, context):
            if event.type == "progress":
                print(f"Progress: {event.data.progress}%")
            elif event.type == "completed":
                print(f"Result: {event.data.result}")
    """

    def __init__(self, options: RLMSkillOptions | None = None):
        self.options = options or RLMSkillOptions()
        self._controller = RLMSkillController(self.options)

    async def should_activate(
        self,
        context: TaskContext,
    ) -> ActivationDecision:
        """
        Analyze context to determine if RLM should be used.

        Returns:
            ActivationDecision with:
            - should_activate: bool
            - confidence: float (0-1)
            - reasons: list of activation reasons
            - suggested_config: optimized config for this task
        """
        return await self._controller.should_activate(context)

    async def execute(
        self,
        prompt: str | dict,
        context: TaskContext | None = None,
        root_prompt: str | None = None,
        resume_from: str | None = None,  # checkpoint_id
    ) -> AsyncIterator[RLMEvent]:
        """
        Execute task with RLM, yielding events for progress tracking.

        Args:
            prompt: Main prompt or context payload
            context: Additional task context
            root_prompt: Simple prompt visible to root model
            resume_from: Checkpoint ID to resume from

        Yields:
            RLMEvent objects for progress, completions, errors
        """
        session = await self._controller.create_session(
            prompt=prompt,
            context=context,
            root_prompt=root_prompt,
            checkpoint_id=resume_from,
        )

        async for event in session.run():
            yield event

    async def pause(self, session_id: str) -> CheckpointInfo:
        """Pause execution and create checkpoint."""
        return await self._controller.pause(session_id)

    async def resume(
        self,
        session_id: str,
        checkpoint_id: str | None = None,
    ) -> AsyncIterator[RLMEvent]:
        """Resume execution from checkpoint."""
        async for event in self._controller.resume(session_id, checkpoint_id):
            yield event

    async def cancel(self, session_id: str) -> None:
        """Cancel execution and cleanup resources."""
        await self._controller.cancel(session_id)

    async def get_status(self, session_id: str) -> SessionStatus:
        """Get current status of a session."""
        return await self._controller.get_status(session_id)

    async def list_sessions(
        self,
        status: str | None = None,
    ) -> list[SessionInfo]:
        """List all sessions, optionally filtered by status."""
        return await self._controller.list_sessions(status)
```

---

## 9. Testing Strategy

### 9.1 Test Categories

```
tests/
  unit/
    test_task_detection.py      # Detection engine logic
    test_model_router.py        # Model selection
    test_cache_manager.py       # Caching behavior
    test_checkpoint.py          # Checkpoint serialization

  integration/
    test_skill_activation.py    # Full activation flow
    test_execution_flow.py      # End-to-end execution
    test_pause_resume.py        # Session lifecycle
    test_environment_pool.py    # Environment management

  performance/
    test_latency.py             # Response time benchmarks
    test_throughput.py          # Concurrent request handling
    test_memory.py              # Memory usage under load

  edge_cases/
    test_large_context.py       # Very large inputs
    test_timeout_handling.py    # Timeout scenarios
    test_error_recovery.py      # Various failure modes
    test_concurrent_sessions.py # Multi-session behavior
```

### 9.2 Unit Test Examples

```python
# tests/unit/test_task_detection.py
import pytest
from claude_code.skills.rlm.detection import TaskDetectionEngine, ActivationReason

class TestTaskDetection:

    @pytest.fixture
    def detector(self):
        return TaskDetectionEngine(DetectionConfig(
            context_threshold=100_000,
            confidence_threshold=0.7,
        ))

    def test_large_context_triggers_activation(self, detector):
        """Contexts exceeding threshold should trigger RLM."""
        context = TaskContext(
            user_query="Summarize this document",
            items=["x" * 200_000],  # 200K chars
        )

        decision = detector.analyze(context)

        assert decision.should_activate is True
        assert decision.confidence >= 0.7
        assert ActivationReason.CONTEXT_TOO_LARGE in decision.reasons

    def test_decomposition_patterns(self, detector):
        """Queries matching decomposition patterns should activate."""
        patterns_and_expected = [
            ("Analyze all files in the src directory", True),
            ("Compare these 5 documents", True),
            ("Find all occurrences across the codebase", True),
            ("What is 2+2", False),
            ("Explain this function", False),
        ]

        for query, expected in patterns_and_expected:
            context = TaskContext(user_query=query, items=[])
            decision = detector.analyze(context)
            assert decision.should_activate == expected, f"Failed for: {query}"

    def test_explicit_trigger_overrides(self, detector):
        """Explicit /rlm trigger should always activate."""
        context = TaskContext(
            user_query="/rlm What time is it?",
            items=[],
        )

        decision = detector.analyze(context)

        assert decision.should_activate is True
        assert decision.confidence == 1.0
        assert ActivationReason.EXPLICIT_REQUEST in decision.reasons


# tests/unit/test_model_router.py
class TestModelRouter:

    @pytest.fixture
    def router(self):
        return ModelRouter(ModelRouterConfig(
            root_tier=ModelTier("root", "anthropic", "claude-opus-4-5-20251101", ...),
            workhorse_tier=ModelTier("work", "anthropic", "claude-sonnet-4-20250514", ...),
            speed_tier=ModelTier("speed", "anthropic", "claude-haiku", ...),
        ))

    def test_orchestration_uses_root(self, router):
        """Orchestration tasks should use root tier."""
        model = router.select_model(TaskType.ORCHESTRATION, context_size=50000)
        assert model.name == "root"

    def test_extraction_uses_speed(self, router):
        """Simple extraction should use speed tier."""
        model = router.select_model(TaskType.EXTRACTION, context_size=1000)
        assert model.name == "speed"

    def test_budget_constraint_downgrades(self, router):
        """Budget constraints should cause tier downgrade."""
        model = router.select_model(
            TaskType.ORCHESTRATION,
            context_size=50000,
            budget_remaining=0.01,  # Very low budget
        )
        assert model.name != "root"  # Should downgrade


# tests/unit/test_cache_manager.py
class TestCacheManager:

    @pytest.fixture
    async def cache(self):
        return RLMCacheManager(CacheConfig(
            l1_size=100,
            l2_backend="memory",
            enable_semantic=False,
        ))

    async def test_l1_cache_hit(self, cache):
        """Repeated requests should hit L1 cache."""
        prompt = "Test prompt"
        model = "claude-sonnet"

        # First call - miss
        result1 = await cache.get(prompt, model)
        assert result1 is None

        # Store response
        await cache.set(prompt, model, "Test response")

        # Second call - hit
        result2 = await cache.get(prompt, model)
        assert result2 is not None
        assert result2.value == "Test response"
        assert result2.level == "L1"

    async def test_session_scoped_cache(self, cache):
        """Session cache should be scoped to session ID."""
        prompt = "Test prompt"
        model = "claude-sonnet"

        await cache.set(prompt, model, "Response 1", session_id="session1")
        await cache.set(prompt, model, "Response 2", session_id="session2")

        # Different sessions should have different caches
        result1 = await cache.get(prompt, model, session_id="session1")
        result2 = await cache.get(prompt, model, session_id="session2")

        # Note: L1 will have most recent, but L2 should be session-scoped
        assert result1.value != result2.value or result1.level == "L1"
```

### 9.3 Integration Test Examples

```python
# tests/integration/test_execution_flow.py
import pytest
from claude_code.skills.rlm import RLMSkill, RLMSkillOptions

class TestExecutionFlow:

    @pytest.fixture
    def skill(self):
        return RLMSkill(RLMSkillOptions(
            max_iterations=5,
            environment="local",
            enable_checkpoints=True,
        ))

    @pytest.mark.asyncio
    async def test_simple_completion(self, skill):
        """Simple task should complete successfully."""
        events = []
        async for event in skill.execute("Calculate 2^10"):
            events.append(event)

        # Should have progress events
        progress_events = [e for e in events if e.type == "progress"]
        assert len(progress_events) > 0

        # Should complete
        completion = next((e for e in events if e.type == "completed"), None)
        assert completion is not None
        assert "1024" in completion.data.result

    @pytest.mark.asyncio
    async def test_multi_document_analysis(self, skill):
        """Multi-document task should decompose correctly."""
        context = TaskContext(
            user_query="Summarize these documents",
            items=[f"Document {i}: " + "content " * 1000 for i in range(5)],
        )

        events = []
        async for event in skill.execute(
            prompt=context.items,
            context=context,
        ):
            events.append(event)

        # Should have code execution events (for chunking)
        code_events = [e for e in events if e.type == "code_executed"]
        assert len(code_events) > 0

        # Should have sub-LLM calls
        iteration_events = [e for e in events if e.type == "iteration_complete"]
        subcalls = sum(e.data.subcall_count for e in iteration_events)
        assert subcalls >= 1  # At least one sub-call for documents


# tests/integration/test_pause_resume.py
class TestPauseResume:

    @pytest.mark.asyncio
    async def test_pause_creates_checkpoint(self, skill):
        """Pausing should create a checkpoint."""
        # Start execution
        session_id = None
        async for event in skill.execute("Process this large task"):
            if event.type == "progress":
                session_id = event.data.session_id
                break

        assert session_id is not None

        # Pause
        checkpoint = await skill.pause(session_id)
        assert checkpoint is not None
        assert checkpoint.iteration > 0

    @pytest.mark.asyncio
    async def test_resume_continues_from_checkpoint(self, skill):
        """Resuming should continue from checkpoint."""
        # ... start and pause as above ...

        # Resume
        resumed_events = []
        async for event in skill.resume(session_id, checkpoint.checkpoint_id):
            resumed_events.append(event)

        # Should continue from checkpoint iteration
        first_progress = next(
            (e for e in resumed_events if e.type == "progress"),
            None
        )
        assert first_progress.data.iteration >= checkpoint.iteration
```

### 9.4 Edge Case Tests

```python
# tests/edge_cases/test_error_recovery.py
class TestErrorRecovery:

    @pytest.mark.asyncio
    async def test_llm_timeout_recovery(self, skill):
        """LLM timeout should trigger retry with backoff."""
        # Mock LLM to timeout on first call
        with mock_llm_timeout(attempts=1):
            events = []
            async for event in skill.execute("Simple task"):
                events.append(event)

        # Should eventually complete
        assert any(e.type == "completed" for e in events)

    @pytest.mark.asyncio
    async def test_environment_crash_recovery(self, skill):
        """Environment crash should trigger checkpoint restore."""
        # Start task with checkpointing
        session_id = await start_task(skill, "Long running task")

        # Wait for checkpoint
        await wait_for_checkpoint(session_id)

        # Simulate environment crash
        await simulate_env_crash(session_id)

        # Should auto-recover
        status = await skill.get_status(session_id)
        assert status.state == "running"  # Recovered and continuing

    @pytest.mark.asyncio
    async def test_max_iterations_graceful_exit(self, skill):
        """Hitting max iterations should produce partial result."""
        skill.options.max_iterations = 2  # Very low

        events = []
        async for event in skill.execute("Complex task needing many iterations"):
            events.append(event)

        completion = next((e for e in events if e.type == "completed"), None)
        assert completion is not None
        # Should have some result even if not fully solved
        assert completion.data.result is not None
        assert completion.data.iterations == 2


# tests/edge_cases/test_large_context.py
class TestLargeContext:

    @pytest.mark.asyncio
    async def test_10mb_context(self, skill):
        """Should handle 10MB context gracefully."""
        large_context = "x" * (10 * 1024 * 1024)  # 10MB

        events = []
        async for event in skill.execute(
            prompt="Summarize",
            context=TaskContext(items=[large_context]),
        ):
            events.append(event)

        # Should chunk appropriately
        assert any(e.type == "completed" for e in events)

    @pytest.mark.asyncio
    async def test_many_small_files(self, skill):
        """Should handle 1000 small files."""
        files = [f"File {i}: content" for i in range(1000)]

        events = []
        async for event in skill.execute(
            prompt="Analyze all files",
            context=TaskContext(items=files),
        ):
            events.append(event)

        assert any(e.type == "completed" for e in events)
```

### 9.5 Performance Benchmarks

```python
# tests/performance/test_latency.py
import time
import statistics

class TestLatencyBenchmarks:

    @pytest.mark.benchmark
    async def test_activation_latency(self, skill):
        """Activation decision should be fast (<100ms)."""
        context = TaskContext(
            user_query="Analyze this",
            items=["x" * 1000],
        )

        latencies = []
        for _ in range(100):
            start = time.perf_counter()
            await skill.should_activate(context)
            latencies.append((time.perf_counter() - start) * 1000)

        p99 = statistics.quantiles(latencies, n=100)[98]
        assert p99 < 100, f"P99 latency {p99}ms exceeds 100ms"

    @pytest.mark.benchmark
    async def test_first_token_latency(self, skill):
        """First progress event should arrive quickly (<2s)."""
        start = time.perf_counter()
        async for event in skill.execute("Simple task"):
            if event.type == "progress":
                latency = time.perf_counter() - start
                break

        assert latency < 2.0, f"First token latency {latency}s exceeds 2s"
```

---

## 10. Risk Mitigation

### 10.1 Security Risks

| Risk | Mitigation |
|------|------------|
| Code execution escape | Use isolated environments (Docker/Modal) for untrusted inputs |
| Prompt injection in context | Sanitize context before passing to RLM |
| API key exposure | Use environment variables, never log keys |
| Resource exhaustion | Enforce CPU/memory limits per sandbox |

### 10.2 Reliability Risks

| Risk | Mitigation |
|------|------------|
| LLM API downtime | Fallback chain across providers, retry with backoff |
| Long-running task failures | Auto-checkpointing every 5 iterations |
| Environment crashes | Auto-recovery from checkpoints, environment pooling |
| Memory leaks | Resource cleanup on session end, health checks |

### 10.3 Cost Risks

| Risk | Mitigation |
|------|------------|
| Runaway token usage | Budget limits per task, tier downgrade when low |
| Unnecessary RLM activation | High confidence threshold, user confirmation |
| Redundant LLM calls | Multi-level caching, request deduplication |

---

## 11. Success Metrics

### 11.1 Adoption Metrics

- **Activation Rate**: % of large-context tasks routed to RLM
- **Completion Rate**: % of RLM tasks completing successfully
- **User Satisfaction**: NPS scores for RLM-powered tasks

### 11.2 Performance Metrics

- **Time to First Token**: <2s for 90% of tasks
- **Total Execution Time**: Within 2x of theoretical minimum
- **Cache Hit Rate**: >40% for session-scoped operations

### 11.3 Cost Metrics

- **Cost per Task**: Track and optimize over time
- **Token Efficiency**: Output quality per token spent
- **Cache Savings**: % of potential LLM calls avoided

---

## Conclusion

This integration plan provides a comprehensive blueprint for bringing RLM capabilities into Claude Code as a first-class skill. The key differentiators of this approach are:

1. **Microservices Architecture**: Containerized RLM service for isolation and scalability
2. **Intelligent Activation**: Multi-signal detection with confidence scoring
3. **Multi-Model Orchestration**: Tiered model routing for cost/quality optimization
4. **Enterprise-Grade Reliability**: Checkpointing, auto-recovery, and comprehensive monitoring
5. **Developer Experience**: Real-time progress visualization and intuitive APIs

The phased implementation approach allows for iterative delivery of value while building toward the full vision. With proper execution, this integration will enable Claude Code users to seamlessly process near-infinite contexts while maintaining the responsiveness and reliability they expect.
