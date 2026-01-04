# Agent 5: Technical Implementation and Code Architecture Plan
## RLM Integration into Claude Code as a Skill

**Date:** 2026-01-04
**Focus:** Technical Implementation and Code Architecture

---

## Executive Summary

This plan details the technical architecture for integrating RLM (Recursive Language Models) into Claude Code as a skill. The integration bridges Python-based RLM with Claude Code's TypeScript/JavaScript skill system through a subprocess-based IPC mechanism with JSON-RPC protocol.

---

## 1. Claude Code Architecture Analysis

### 1.1 Claude Code Skill System Overview

Claude Code skills are extensions that provide specialized capabilities. Based on the skill invocation mechanism observed in the codebase, skills follow a defined interface:

```typescript
// Skill interface (conceptual based on Claude Code patterns)
interface ClaudeCodeSkill {
  name: string;
  description: string;
  version: string;

  // Lifecycle hooks
  initialize(): Promise<void>;
  shutdown(): Promise<void>;

  // Core execution
  execute(params: SkillExecutionParams): Promise<SkillResult>;

  // Tool definitions for Claude
  getTools(): ToolDefinition[];
}

interface SkillExecutionParams {
  action: string;
  context: Record<string, unknown>;
  parameters: Record<string, unknown>;
}

interface SkillResult {
  success: boolean;
  output: string;
  artifacts?: Artifact[];
  metadata?: Record<string, unknown>;
}
```

### 1.2 Skill Registration and Discovery

Skills are discovered via:
1. **Directory-based**: `.claude/skills/` directory in project root
2. **Configuration-based**: `claude.json` or `claude.yaml` skill declarations
3. **Built-in**: Pre-packaged skills in Claude Code installation

### 1.3 Required Interfaces for RLM Skill

The RLM skill must implement:

```typescript
// /claude-code-skill/src/types.ts

export interface RLMSkillConfig {
  // LLM Backend Configuration
  backend: 'openai' | 'anthropic' | 'portkey' | 'litellm' | 'vllm';
  backendOptions: {
    apiKey?: string;          // Can reference env vars
    modelName: string;
    baseUrl?: string;
    maxTokens?: number;
  };

  // Environment Configuration
  environment: 'local' | 'docker' | 'modal';
  environmentOptions: {
    image?: string;           // For Docker/Modal
    timeout?: number;
    setupCode?: string;
  };

  // RLM Execution Parameters
  maxIterations: number;
  maxDepth: number;
  verbose: boolean;

  // Sub-call configuration
  otherBackends?: Array<{
    backend: string;
    options: Record<string, unknown>;
  }>;
}

export interface RLMCompletionRequest {
  prompt: string | Record<string, unknown>;
  rootPrompt?: string;
  config?: Partial<RLMSkillConfig>;
}

export interface RLMCompletionResponse {
  response: string;
  executionTime: number;
  iterations: number;
  usageSummary: {
    [model: string]: {
      totalCalls: number;
      inputTokens: number;
      outputTokens: number;
    };
  };
  logs?: RLMIterationLog[];
}

export interface RLMIterationLog {
  iteration: number;
  response: string;
  codeBlocks: Array<{
    code: string;
    stdout: string;
    stderr: string;
    executionTime: number;
  }>;
  finalAnswer?: string;
}
```

---

## 2. Python Integration Architecture

### 2.1 Integration Approach: Subprocess with JSON-RPC

The integration uses a **long-running Python subprocess** communicating via **JSON-RPC over stdio**. This approach:

- Maintains Python's native RLM execution environment
- Avoids complex IPC mechanisms (no shared memory, no HTTP overhead for main communication)
- Supports graceful lifecycle management
- Enables state persistence across multiple calls

### 2.2 Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  Claude Code (TypeScript/JavaScript)                                        │
│                                                                             │
│  ┌─────────────────────┐     ┌──────────────────────────────────────────┐  │
│  │   Claude Agent      │     │          RLM Skill Handler               │  │
│  │   (Tool Calls)      │────▶│                                          │  │
│  └─────────────────────┘     │  ┌────────────────┐  ┌────────────────┐  │  │
│                              │  │ ProcessManager │  │  StateManager  │  │  │
│                              │  └───────┬────────┘  └───────┬────────┘  │  │
│                              │          │                   │           │  │
│                              └──────────┼───────────────────┼───────────┘  │
│                                         │                   │              │
│                                    JSON-RPC               Session          │
│                                    (stdio)                 State           │
│                                         │                   │              │
└─────────────────────────────────────────┼───────────────────┼──────────────┘
                                          │                   │
┌─────────────────────────────────────────┼───────────────────┼──────────────┐
│  RLM Python Bridge (Subprocess)         ▼                   │              │
│                                                             │              │
│  ┌──────────────────────────────────────────────────────────┼─────────┐   │
│  │                  RLM JSON-RPC Server                     │         │   │
│  │                                                          │         │   │
│  │  ┌────────────────┐  ┌───────────────┐  ┌────────────────▼───────┐ │   │
│  │  │ Request Router │  │ Config Loader │  │   Session Manager     │ │   │
│  │  └───────┬────────┘  └───────────────┘  └────────────────────────┘ │   │
│  │          │                                                         │   │
│  │          ▼                                                         │   │
│  │  ┌───────────────────────────────────────────────────────────────┐ │   │
│  │  │                      RLM Core                                 │ │   │
│  │  │  ┌────────────┐  ┌───────────────┐  ┌─────────────────────┐   │ │   │
│  │  │  │    RLM     │  │   LMHandler   │  │    Environment      │   │ │   │
│  │  │  │  (main)    │◀─┤   (TCP srv)   │◀─┤  (Local/Docker/     │   │ │   │
│  │  │  └────────────┘  └───────────────┘  │   Modal)            │   │ │   │
│  │  │                                     └─────────────────────┘   │ │   │
│  │  └───────────────────────────────────────────────────────────────┘ │   │
│  └────────────────────────────────────────────────────────────────────┘   │
│                                                                            │
└────────────────────────────────────────────────────────────────────────────┘
```

### 2.3 Python Bridge Implementation

```python
# /rlm/bridge/jsonrpc_server.py
"""
JSON-RPC server for Claude Code integration.
Communicates via stdin/stdout using JSON-RPC 2.0 protocol.
"""

import json
import sys
import traceback
from typing import Any
from dataclasses import dataclass, asdict
from concurrent.futures import ThreadPoolExecutor

from rlm import RLM
from rlm.logger import RLMLogger


@dataclass
class JSONRPCRequest:
    jsonrpc: str
    method: str
    params: dict[str, Any]
    id: str | int | None = None


@dataclass
class JSONRPCResponse:
    jsonrpc: str = "2.0"
    result: Any = None
    error: dict[str, Any] | None = None
    id: str | int | None = None


class RLMSession:
    """Manages a single RLM session with state."""

    def __init__(self, session_id: str, config: dict[str, Any]):
        self.session_id = session_id
        self.config = config
        self.rlm: RLM | None = None
        self.logger: RLMLogger | None = None
        self._initialize()

    def _initialize(self):
        """Initialize the RLM instance from config."""
        backend = self.config.get("backend", "openai")
        backend_kwargs = self.config.get("backendOptions", {})
        environment = self.config.get("environment", "local")
        environment_kwargs = self.config.get("environmentOptions", {})

        # Handle API key from environment variable reference
        if "apiKeyEnvVar" in backend_kwargs:
            import os
            env_var = backend_kwargs.pop("apiKeyEnvVar")
            backend_kwargs["api_key"] = os.environ.get(env_var, "")

        # Rename keys for Python API
        if "modelName" in backend_kwargs:
            backend_kwargs["model_name"] = backend_kwargs.pop("modelName")
        if "baseUrl" in backend_kwargs:
            backend_kwargs["base_url"] = backend_kwargs.pop("baseUrl")
        if "maxTokens" in backend_kwargs:
            backend_kwargs["max_tokens"] = backend_kwargs.pop("maxTokens")

        # Setup logging if verbose
        if self.config.get("verbose", False):
            self.logger = RLMLogger(log_dir="./rlm_logs")

        # Build other backends configuration
        other_backends = None
        other_backend_kwargs = None
        if "otherBackends" in self.config:
            other_backends = [b["backend"] for b in self.config["otherBackends"]]
            other_backend_kwargs = [b["options"] for b in self.config["otherBackends"]]

        self.rlm = RLM(
            backend=backend,
            backend_kwargs=backend_kwargs,
            environment=environment,
            environment_kwargs=environment_kwargs,
            max_iterations=self.config.get("maxIterations", 30),
            max_depth=self.config.get("maxDepth", 1),
            other_backends=other_backends,
            other_backend_kwargs=other_backend_kwargs,
            logger=self.logger,
            verbose=self.config.get("verbose", False),
        )

    def completion(self, prompt: str | dict, root_prompt: str | None = None) -> dict:
        """Execute RLM completion and return result."""
        result = self.rlm.completion(prompt, root_prompt=root_prompt)
        return {
            "response": result.response,
            "executionTime": result.execution_time,
            "usageSummary": result.usage_summary.to_dict(),
        }

    def cleanup(self):
        """Clean up session resources."""
        self.rlm = None
        self.logger = None


class RLMBridgeServer:
    """JSON-RPC server for RLM bridge."""

    def __init__(self):
        self.sessions: dict[str, RLMSession] = {}
        self.executor = ThreadPoolExecutor(max_workers=4)
        self._running = True

    def handle_request(self, request: JSONRPCRequest) -> JSONRPCResponse:
        """Route and handle a JSON-RPC request."""
        method_handlers = {
            "initialize": self._handle_initialize,
            "completion": self._handle_completion,
            "getStatus": self._handle_get_status,
            "closeSession": self._handle_close_session,
            "shutdown": self._handle_shutdown,
        }

        handler = method_handlers.get(request.method)
        if not handler:
            return JSONRPCResponse(
                error={"code": -32601, "message": f"Method not found: {request.method}"},
                id=request.id,
            )

        try:
            result = handler(request.params)
            return JSONRPCResponse(result=result, id=request.id)
        except Exception as e:
            return JSONRPCResponse(
                error={
                    "code": -32000,
                    "message": str(e),
                    "data": {"traceback": traceback.format_exc()},
                },
                id=request.id,
            )

    def _handle_initialize(self, params: dict) -> dict:
        """Initialize a new RLM session."""
        session_id = params.get("sessionId", "default")
        config = params.get("config", {})

        # Close existing session if any
        if session_id in self.sessions:
            self.sessions[session_id].cleanup()

        self.sessions[session_id] = RLMSession(session_id, config)
        return {"sessionId": session_id, "status": "initialized"}

    def _handle_completion(self, params: dict) -> dict:
        """Execute RLM completion."""
        session_id = params.get("sessionId", "default")

        if session_id not in self.sessions:
            raise ValueError(f"Session not found: {session_id}")

        session = self.sessions[session_id]
        prompt = params.get("prompt")
        root_prompt = params.get("rootPrompt")

        return session.completion(prompt, root_prompt)

    def _handle_get_status(self, params: dict) -> dict:
        """Get server and session status."""
        session_id = params.get("sessionId")

        if session_id:
            if session_id not in self.sessions:
                return {"status": "session_not_found"}
            return {"status": "active", "sessionId": session_id}

        return {
            "status": "running",
            "activeSessions": list(self.sessions.keys()),
        }

    def _handle_close_session(self, params: dict) -> dict:
        """Close a specific session."""
        session_id = params.get("sessionId", "default")

        if session_id in self.sessions:
            self.sessions[session_id].cleanup()
            del self.sessions[session_id]

        return {"status": "closed", "sessionId": session_id}

    def _handle_shutdown(self, params: dict) -> dict:
        """Shutdown the server."""
        for session in self.sessions.values():
            session.cleanup()
        self.sessions.clear()
        self._running = False
        return {"status": "shutdown"}

    def run(self):
        """Main event loop - read from stdin, write to stdout."""
        while self._running:
            try:
                line = sys.stdin.readline()
                if not line:
                    break

                request_data = json.loads(line.strip())
                request = JSONRPCRequest(**request_data)
                response = self.handle_request(request)

                # Write response to stdout
                sys.stdout.write(json.dumps(asdict(response)) + "\n")
                sys.stdout.flush()

            except json.JSONDecodeError as e:
                error_response = JSONRPCResponse(
                    error={"code": -32700, "message": f"Parse error: {e}"},
                )
                sys.stdout.write(json.dumps(asdict(error_response)) + "\n")
                sys.stdout.flush()
            except Exception as e:
                error_response = JSONRPCResponse(
                    error={"code": -32603, "message": f"Internal error: {e}"},
                )
                sys.stdout.write(json.dumps(asdict(error_response)) + "\n")
                sys.stdout.flush()


def main():
    """Entry point for the RLM bridge server."""
    server = RLMBridgeServer()
    server.run()


if __name__ == "__main__":
    main()
```

---

## 3. Process Communication

### 3.1 JSON-RPC Protocol Specification

The bridge uses JSON-RPC 2.0 over stdio (newline-delimited JSON):

```typescript
// Request format
interface JSONRPCRequest {
  jsonrpc: "2.0";
  method: string;
  params: Record<string, unknown>;
  id: string | number;
}

// Response format
interface JSONRPCResponse {
  jsonrpc: "2.0";
  result?: unknown;
  error?: {
    code: number;
    message: string;
    data?: unknown;
  };
  id: string | number | null;
}
```

### 3.2 TypeScript Process Manager

```typescript
// /claude-code-skill/src/process-manager.ts

import { spawn, ChildProcess } from 'child_process';
import { EventEmitter } from 'events';
import * as readline from 'readline';

interface PendingRequest {
  resolve: (value: unknown) => void;
  reject: (error: Error) => void;
  timeout: NodeJS.Timeout;
}

export class RLMProcessManager extends EventEmitter {
  private process: ChildProcess | null = null;
  private readline: readline.Interface | null = null;
  private requestId = 0;
  private pendingRequests: Map<string | number, PendingRequest> = new Map();
  private pythonPath: string;
  private bridgeScript: string;
  private requestTimeout: number;

  constructor(options: {
    pythonPath?: string;
    bridgeScript?: string;
    requestTimeout?: number;
  } = {}) {
    super();
    this.pythonPath = options.pythonPath || 'python3';
    this.bridgeScript = options.bridgeScript || 'rlm.bridge.jsonrpc_server';
    this.requestTimeout = options.requestTimeout || 300000; // 5 minutes
  }

  async start(): Promise<void> {
    if (this.process) {
      return;
    }

    this.process = spawn(this.pythonPath, ['-m', this.bridgeScript], {
      stdio: ['pipe', 'pipe', 'pipe'],
      env: {
        ...process.env,
        PYTHONUNBUFFERED: '1',
      },
    });

    // Setup readline for line-by-line response reading
    this.readline = readline.createInterface({
      input: this.process.stdout!,
      crlfDelay: Infinity,
    });

    this.readline.on('line', (line) => {
      this.handleResponse(line);
    });

    // Handle stderr for logging/debugging
    this.process.stderr?.on('data', (data) => {
      this.emit('log', data.toString());
    });

    this.process.on('exit', (code) => {
      this.emit('exit', code);
      this.cleanup();
    });

    this.process.on('error', (error) => {
      this.emit('error', error);
    });

    // Wait for process to be ready
    await this.waitForReady();
  }

  private async waitForReady(): Promise<void> {
    // Simple health check
    try {
      await this.request('getStatus', {});
    } catch (error) {
      throw new Error(`Failed to start RLM bridge: ${error}`);
    }
  }

  private handleResponse(line: string): void {
    try {
      const response = JSON.parse(line);
      const pending = this.pendingRequests.get(response.id);

      if (pending) {
        clearTimeout(pending.timeout);
        this.pendingRequests.delete(response.id);

        if (response.error) {
          pending.reject(new Error(response.error.message));
        } else {
          pending.resolve(response.result);
        }
      }
    } catch (error) {
      this.emit('error', new Error(`Failed to parse response: ${line}`));
    }
  }

  async request<T>(method: string, params: Record<string, unknown>): Promise<T> {
    if (!this.process) {
      throw new Error('RLM process not started');
    }

    const id = ++this.requestId;

    return new Promise((resolve, reject) => {
      const timeout = setTimeout(() => {
        this.pendingRequests.delete(id);
        reject(new Error(`Request timeout: ${method}`));
      }, this.requestTimeout);

      this.pendingRequests.set(id, { resolve, reject, timeout } as PendingRequest);

      const request = JSON.stringify({
        jsonrpc: '2.0',
        method,
        params,
        id,
      });

      this.process!.stdin!.write(request + '\n');
    });
  }

  async stop(): Promise<void> {
    if (!this.process) {
      return;
    }

    try {
      await this.request('shutdown', {});
    } catch {
      // Ignore errors during shutdown
    }

    this.cleanup();
  }

  private cleanup(): void {
    // Reject all pending requests
    for (const [id, pending] of this.pendingRequests) {
      clearTimeout(pending.timeout);
      pending.reject(new Error('Process terminated'));
    }
    this.pendingRequests.clear();

    if (this.readline) {
      this.readline.close();
      this.readline = null;
    }

    if (this.process) {
      this.process.kill();
      this.process = null;
    }
  }

  isRunning(): boolean {
    return this.process !== null && !this.process.killed;
  }
}
```

### 3.3 Communication Flow Example

```typescript
// Example usage flow
const manager = new RLMProcessManager({
  pythonPath: '/path/to/venv/bin/python',
});

await manager.start();

// Initialize session
await manager.request('initialize', {
  sessionId: 'session-1',
  config: {
    backend: 'anthropic',
    backendOptions: {
      apiKeyEnvVar: 'ANTHROPIC_API_KEY',
      modelName: 'claude-sonnet-4-20250514',
    },
    environment: 'local',
    maxIterations: 30,
    verbose: true,
  },
});

// Execute completion
const result = await manager.request('completion', {
  sessionId: 'session-1',
  prompt: 'Analyze this 100MB document and summarize the key findings...',
  rootPrompt: 'What are the main conclusions?',
});

// Cleanup
await manager.request('closeSession', { sessionId: 'session-1' });
await manager.stop();
```

---

## 4. State Management

### 4.1 Session State Architecture

```typescript
// /claude-code-skill/src/state-manager.ts

import { RLMSkillConfig, RLMIterationLog } from './types';

interface SessionState {
  id: string;
  config: RLMSkillConfig;
  status: 'initializing' | 'ready' | 'executing' | 'error' | 'closed';
  createdAt: Date;
  lastActivityAt: Date;
  executionHistory: ExecutionRecord[];
  totalTokensUsed: number;
  totalExecutionTime: number;
}

interface ExecutionRecord {
  id: string;
  prompt: string | Record<string, unknown>;
  response: string;
  iterations: number;
  executionTime: number;
  timestamp: Date;
  logs?: RLMIterationLog[];
}

export class StateManager {
  private sessions: Map<string, SessionState> = new Map();
  private maxSessionAge: number = 3600000; // 1 hour
  private cleanupInterval: NodeJS.Timeout | null = null;

  constructor() {
    // Periodic cleanup of stale sessions
    this.cleanupInterval = setInterval(() => {
      this.cleanupStaleSessions();
    }, 60000);
  }

  createSession(id: string, config: RLMSkillConfig): SessionState {
    const session: SessionState = {
      id,
      config,
      status: 'initializing',
      createdAt: new Date(),
      lastActivityAt: new Date(),
      executionHistory: [],
      totalTokensUsed: 0,
      totalExecutionTime: 0,
    };

    this.sessions.set(id, session);
    return session;
  }

  getSession(id: string): SessionState | undefined {
    return this.sessions.get(id);
  }

  updateSession(id: string, updates: Partial<SessionState>): void {
    const session = this.sessions.get(id);
    if (session) {
      Object.assign(session, updates, { lastActivityAt: new Date() });
    }
  }

  addExecutionRecord(sessionId: string, record: ExecutionRecord): void {
    const session = this.sessions.get(sessionId);
    if (session) {
      session.executionHistory.push(record);
      session.totalExecutionTime += record.executionTime;
      session.lastActivityAt = new Date();
    }
  }

  closeSession(id: string): void {
    this.sessions.delete(id);
  }

  private cleanupStaleSessions(): void {
    const now = Date.now();
    for (const [id, session] of this.sessions) {
      if (now - session.lastActivityAt.getTime() > this.maxSessionAge) {
        this.sessions.delete(id);
      }
    }
  }

  destroy(): void {
    if (this.cleanupInterval) {
      clearInterval(this.cleanupInterval);
    }
    this.sessions.clear();
  }

  // Serialization for persistence
  serialize(): string {
    const data: Record<string, SessionState> = {};
    for (const [id, session] of this.sessions) {
      data[id] = session;
    }
    return JSON.stringify(data);
  }

  deserialize(data: string): void {
    const parsed = JSON.parse(data);
    for (const [id, session] of Object.entries(parsed)) {
      this.sessions.set(id, session as SessionState);
    }
  }
}
```

### 4.2 Python-Side State Persistence

The Python RLM already handles environment state via:

1. **LocalREPL**: Maintains `self.locals` and `self.globals` across `execute_code()` calls
2. **DockerREPL**: Uses `/workspace/state.dill` for state serialization
3. **ModalREPL**: Uses `/tmp/rlm_state.dill` for state serialization

No additional state management is needed on the Python side for the bridge.

---

## 5. Async Patterns

### 5.1 Handling Long-Running Operations

RLM completions can take minutes to complete. We use several patterns:

#### 5.1.1 Streaming Progress Updates

```python
# /rlm/bridge/streaming_server.py

class StreamingRLMSession(RLMSession):
    """RLM session with streaming progress updates."""

    def __init__(self, session_id: str, config: dict, progress_callback):
        super().__init__(session_id, config)
        self.progress_callback = progress_callback

    def _on_iteration(self, iteration_num: int, iteration_data: dict):
        """Called after each RLM iteration."""
        self.progress_callback({
            "type": "progress",
            "iteration": iteration_num,
            "data": iteration_data,
        })

    def completion(self, prompt: str | dict, root_prompt: str | None = None) -> dict:
        """Execute with progress streaming."""
        # Override to inject progress hooks
        # This requires modifying RLM core to accept callbacks
        pass
```

#### 5.1.2 TypeScript Async Handling

```typescript
// /claude-code-skill/src/async-handler.ts

import { EventEmitter } from 'events';

export class AsyncCompletionHandler extends EventEmitter {
  private processManager: RLMProcessManager;

  constructor(processManager: RLMProcessManager) {
    super();
    this.processManager = processManager;
  }

  async executeWithProgress(
    sessionId: string,
    prompt: string | Record<string, unknown>,
    options: {
      onProgress?: (progress: ProgressUpdate) => void;
      onIteration?: (iteration: IterationUpdate) => void;
      signal?: AbortSignal;
    } = {}
  ): Promise<CompletionResult> {
    const { onProgress, onIteration, signal } = options;

    // Check for cancellation
    if (signal?.aborted) {
      throw new Error('Operation cancelled');
    }

    // Execute with timeout and cancellation support
    return new Promise((resolve, reject) => {
      const cleanup = () => {
        if (signal) {
          signal.removeEventListener('abort', onAbort);
        }
      };

      const onAbort = () => {
        cleanup();
        reject(new Error('Operation cancelled'));
      };

      if (signal) {
        signal.addEventListener('abort', onAbort);
      }

      this.processManager
        .request('completion', {
          sessionId,
          prompt,
        })
        .then((result) => {
          cleanup();
          resolve(result as CompletionResult);
        })
        .catch((error) => {
          cleanup();
          reject(error);
        });
    });
  }
}

interface ProgressUpdate {
  type: 'progress';
  iteration: number;
  message: string;
}

interface IterationUpdate {
  type: 'iteration';
  iteration: number;
  response: string;
  codeBlocks: Array<{
    code: string;
    result: string;
  }>;
}

interface CompletionResult {
  response: string;
  executionTime: number;
  iterations: number;
  usageSummary: Record<string, unknown>;
}
```

### 5.2 Cancellation Support

```typescript
// /claude-code-skill/src/cancellation.ts

export class CancellableOperation<T> {
  private abortController: AbortController;
  private promise: Promise<T>;

  constructor(
    executor: (signal: AbortSignal) => Promise<T>
  ) {
    this.abortController = new AbortController();
    this.promise = executor(this.abortController.signal);
  }

  cancel(): void {
    this.abortController.abort();
  }

  get result(): Promise<T> {
    return this.promise;
  }
}

// Usage
const operation = new CancellableOperation(async (signal) => {
  return handler.executeWithProgress(sessionId, prompt, { signal });
});

// Later, if needed:
operation.cancel();
```

---

## 6. Code Organization

### 6.1 Complete File Structure

```
/home/user/rlm/
├── rlm/                              # Existing RLM Python package
│   ├── __init__.py
│   ├── core/
│   │   ├── __init__.py
│   │   ├── rlm.py
│   │   ├── lm_handler.py
│   │   ├── types.py
│   │   └── comms_utils.py
│   ├── clients/
│   │   ├── __init__.py
│   │   ├── base_lm.py
│   │   ├── anthropic.py
│   │   ├── openai.py
│   │   └── ...
│   ├── environments/
│   │   ├── __init__.py
│   │   ├── base_env.py
│   │   ├── local_repl.py
│   │   ├── docker_repl.py
│   │   └── modal_repl.py
│   ├── utils/
│   ├── logger/
│   └── bridge/                       # NEW: Claude Code bridge
│       ├── __init__.py
│       ├── jsonrpc_server.py         # Main entry point
│       ├── session.py                # Session management
│       └── handlers.py               # Request handlers
│
├── claude-code-skill/                # NEW: TypeScript skill package
│   ├── package.json
│   ├── tsconfig.json
│   ├── src/
│   │   ├── index.ts                  # Main skill entry
│   │   ├── skill.ts                  # RLMSkill class
│   │   ├── process-manager.ts        # Python subprocess management
│   │   ├── state-manager.ts          # Session state
│   │   ├── types.ts                  # TypeScript interfaces
│   │   ├── tools/                    # Tool definitions for Claude
│   │   │   ├── index.ts
│   │   │   ├── rlm-completion.ts
│   │   │   └── rlm-session.ts
│   │   └── utils/
│   │       ├── config.ts
│   │       └── logger.ts
│   ├── tests/
│   │   ├── unit/
│   │   └── integration/
│   └── dist/                         # Compiled output
│
├── pyproject.toml                    # Updated with bridge entry point
├── package.json                      # NEW: Root package.json for monorepo
└── plans/
    └── agent5-initial-plan.md        # This document
```

### 6.2 Package Configuration

#### pyproject.toml Updates

```toml
# Add to existing pyproject.toml

[project.scripts]
rlm-bridge = "rlm.bridge.jsonrpc_server:main"

[project.optional-dependencies]
bridge = []  # No additional deps needed for bridge
claude-code = ["modal>=0.73.0", "dill>=0.3.7"]  # Full integration deps
```

#### claude-code-skill/package.json

```json
{
  "name": "@rlm/claude-code-skill",
  "version": "0.1.0",
  "description": "RLM integration for Claude Code",
  "main": "dist/index.js",
  "types": "dist/index.d.ts",
  "scripts": {
    "build": "tsc",
    "test": "jest",
    "lint": "eslint src/",
    "prepare": "npm run build"
  },
  "dependencies": {
    "uuid": "^9.0.0"
  },
  "devDependencies": {
    "@types/node": "^20.0.0",
    "@types/uuid": "^9.0.0",
    "typescript": "^5.0.0",
    "jest": "^29.0.0",
    "@types/jest": "^29.0.0",
    "ts-jest": "^29.0.0",
    "eslint": "^8.0.0",
    "@typescript-eslint/parser": "^6.0.0",
    "@typescript-eslint/eslint-plugin": "^6.0.0"
  },
  "peerDependencies": {
    "@anthropic-ai/claude-code-sdk": "^1.0.0"
  },
  "engines": {
    "node": ">=18.0.0"
  },
  "files": [
    "dist/"
  ]
}
```

---

## 7. Dependency Management

### 7.1 Python Environment Strategy

The recommended approach is **Virtual Environment with uv**:

```bash
# Installation script
#!/bin/bash
# install-rlm-skill.sh

# Create dedicated venv for RLM
python3 -m venv ~/.claude-code/skills/rlm/venv

# Activate and install
source ~/.claude-code/skills/rlm/venv/bin/activate
pip install -e /path/to/rlm[claude-code]

# For Docker environment support
pip install dill requests

# For Modal environment support
pip install modal
modal setup  # Authenticate
```

### 7.2 Environment Detection and Configuration

```typescript
// /claude-code-skill/src/utils/environment.ts

import { existsSync } from 'fs';
import { join } from 'path';
import { execSync } from 'child_process';

interface PythonEnvironment {
  pythonPath: string;
  venvPath: string;
  rlmInstalled: boolean;
  availableEnvironments: ('local' | 'docker' | 'modal')[];
}

export function detectPythonEnvironment(): PythonEnvironment {
  const defaultVenvPath = join(process.env.HOME || '', '.claude-code/skills/rlm/venv');

  // Check for custom venv path
  const venvPath = process.env.RLM_VENV_PATH || defaultVenvPath;
  const pythonPath = join(venvPath, 'bin', 'python');

  // Verify RLM is installed
  let rlmInstalled = false;
  try {
    execSync(`${pythonPath} -c "import rlm"`, { stdio: 'ignore' });
    rlmInstalled = true;
  } catch {
    rlmInstalled = false;
  }

  // Check available environments
  const availableEnvironments: ('local' | 'docker' | 'modal')[] = ['local'];

  // Check Docker
  try {
    execSync('docker --version', { stdio: 'ignore' });
    availableEnvironments.push('docker');
  } catch {}

  // Check Modal
  try {
    execSync(`${pythonPath} -c "import modal"`, { stdio: 'ignore' });
    availableEnvironments.push('modal');
  } catch {}

  return {
    pythonPath,
    venvPath,
    rlmInstalled,
    availableEnvironments,
  };
}

export function ensureEnvironment(): void {
  const env = detectPythonEnvironment();

  if (!env.rlmInstalled) {
    throw new Error(
      `RLM not installed. Run: ${env.pythonPath.replace('/bin/python', '/bin/pip')} install -e /path/to/rlm`
    );
  }
}
```

### 7.3 Docker-based Isolation Option

For maximum isolation and reproducibility:

```dockerfile
# Dockerfile.rlm-skill
FROM python:3.12-slim

WORKDIR /app

# Install system dependencies
RUN apt-get update && apt-get install -y \
    build-essential \
    git \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Install uv
RUN curl -LsSf https://astral.sh/uv/install.sh | sh
ENV PATH="/root/.local/bin:$PATH"

# Copy and install RLM
COPY . /app/rlm
RUN uv pip install -e /app/rlm[claude-code] --system

# Entry point
ENTRYPOINT ["python", "-m", "rlm.bridge.jsonrpc_server"]
```

```typescript
// Docker-based process manager variant
export class DockerizedRLMProcessManager extends RLMProcessManager {
  private containerName: string;

  async start(): Promise<void> {
    this.containerName = `rlm-bridge-${Date.now()}`;

    // Start container
    this.process = spawn('docker', [
      'run', '-i', '--rm',
      '--name', this.containerName,
      '-e', `OPENAI_API_KEY=${process.env.OPENAI_API_KEY}`,
      '-e', `ANTHROPIC_API_KEY=${process.env.ANTHROPIC_API_KEY}`,
      'rlm-skill:latest',
    ], {
      stdio: ['pipe', 'pipe', 'pipe'],
    });

    // ... rest of setup
  }
}
```

---

## 8. Implementation

### 8.1 Step-by-Step Implementation Guide

#### Phase 1: Python Bridge (Week 1)

1. **Create bridge module structure**
```bash
mkdir -p rlm/bridge
touch rlm/bridge/__init__.py
touch rlm/bridge/jsonrpc_server.py
touch rlm/bridge/session.py
touch rlm/bridge/handlers.py
```

2. **Implement JSON-RPC server** (See Section 2.3)

3. **Add entry point to pyproject.toml**

4. **Test standalone**
```bash
echo '{"jsonrpc":"2.0","method":"getStatus","params":{},"id":1}' | python -m rlm.bridge.jsonrpc_server
```

#### Phase 2: TypeScript Skill Package (Week 2)

1. **Initialize package**
```bash
mkdir -p claude-code-skill
cd claude-code-skill
npm init -y
npm install typescript @types/node uuid --save-dev
```

2. **Create core modules**
   - `src/process-manager.ts`
   - `src/state-manager.ts`
   - `src/types.ts`

3. **Implement skill class**

```typescript
// /claude-code-skill/src/skill.ts

import { v4 as uuidv4 } from 'uuid';
import { RLMProcessManager } from './process-manager';
import { StateManager } from './state-manager';
import { RLMSkillConfig, RLMCompletionRequest, RLMCompletionResponse } from './types';
import { detectPythonEnvironment, ensureEnvironment } from './utils/environment';

export class RLMSkill {
  private processManager: RLMProcessManager | null = null;
  private stateManager: StateManager;
  private defaultConfig: RLMSkillConfig;

  constructor(config?: Partial<RLMSkillConfig>) {
    this.stateManager = new StateManager();
    this.defaultConfig = {
      backend: 'anthropic',
      backendOptions: {
        apiKeyEnvVar: 'ANTHROPIC_API_KEY',
        modelName: 'claude-sonnet-4-20250514',
        maxTokens: 32768,
      },
      environment: 'local',
      environmentOptions: {},
      maxIterations: 30,
      maxDepth: 1,
      verbose: false,
      ...config,
    };
  }

  async initialize(): Promise<void> {
    ensureEnvironment();

    const env = detectPythonEnvironment();
    this.processManager = new RLMProcessManager({
      pythonPath: env.pythonPath,
    });

    await this.processManager.start();
  }

  async createSession(config?: Partial<RLMSkillConfig>): Promise<string> {
    if (!this.processManager) {
      throw new Error('Skill not initialized. Call initialize() first.');
    }

    const sessionId = uuidv4();
    const mergedConfig = { ...this.defaultConfig, ...config };

    // Create session in state manager
    this.stateManager.createSession(sessionId, mergedConfig);

    // Initialize session in Python bridge
    await this.processManager.request('initialize', {
      sessionId,
      config: mergedConfig,
    });

    this.stateManager.updateSession(sessionId, { status: 'ready' });

    return sessionId;
  }

  async completion(
    request: RLMCompletionRequest,
    sessionId?: string
  ): Promise<RLMCompletionResponse> {
    if (!this.processManager) {
      throw new Error('Skill not initialized');
    }

    // Create session if not provided
    if (!sessionId) {
      sessionId = await this.createSession(request.config);
    }

    this.stateManager.updateSession(sessionId, { status: 'executing' });

    try {
      const result = await this.processManager.request<RLMCompletionResponse>(
        'completion',
        {
          sessionId,
          prompt: request.prompt,
          rootPrompt: request.rootPrompt,
        }
      );

      this.stateManager.updateSession(sessionId, { status: 'ready' });
      this.stateManager.addExecutionRecord(sessionId, {
        id: uuidv4(),
        prompt: request.prompt,
        response: result.response,
        iterations: result.iterations || 0,
        executionTime: result.executionTime,
        timestamp: new Date(),
      });

      return result;
    } catch (error) {
      this.stateManager.updateSession(sessionId, { status: 'error' });
      throw error;
    }
  }

  async closeSession(sessionId: string): Promise<void> {
    if (this.processManager) {
      await this.processManager.request('closeSession', { sessionId });
    }
    this.stateManager.closeSession(sessionId);
  }

  async shutdown(): Promise<void> {
    if (this.processManager) {
      await this.processManager.stop();
      this.processManager = null;
    }
    this.stateManager.destroy();
  }

  // Tool definitions for Claude Code
  getToolDefinitions() {
    return [
      {
        name: 'rlm_completion',
        description: 'Execute a Recursive Language Model completion for handling very large contexts (100M+ characters). RLM can programmatically decompose and recursively process large documents.',
        input_schema: {
          type: 'object',
          properties: {
            prompt: {
              type: 'string',
              description: 'The context or document to process. Can be extremely large.',
            },
            rootPrompt: {
              type: 'string',
              description: 'Optional guiding question for the RLM to answer about the context.',
            },
            environment: {
              type: 'string',
              enum: ['local', 'docker', 'modal'],
              description: 'Execution environment. Use "docker" or "modal" for isolation.',
            },
          },
          required: ['prompt'],
        },
      },
      {
        name: 'rlm_session_create',
        description: 'Create a persistent RLM session for multiple related completions.',
        input_schema: {
          type: 'object',
          properties: {
            config: {
              type: 'object',
              description: 'Session configuration (backend, environment, etc.)',
            },
          },
        },
      },
      {
        name: 'rlm_session_close',
        description: 'Close an RLM session and release resources.',
        input_schema: {
          type: 'object',
          properties: {
            sessionId: {
              type: 'string',
              description: 'The session ID to close.',
            },
          },
          required: ['sessionId'],
        },
      },
    ];
  }
}
```

#### Phase 3: Integration Testing (Week 3)

See Section 9 for comprehensive test strategies.

#### Phase 4: Performance Optimization (Week 4)

See Section 10 for optimization strategies.

---

## 9. Integration Tests

### 9.1 Test Strategy Overview

```
Test Levels:
├── Unit Tests (Python)
│   ├── Bridge JSON-RPC parsing
│   ├── Session management
│   └── Request handlers
├── Unit Tests (TypeScript)
│   ├── Process manager
│   ├── State manager
│   └── Tool definitions
├── Integration Tests
│   ├── Python-TypeScript communication
│   ├── Full RLM execution flow
│   └── Environment switching
└── End-to-End Tests
    ├── Claude Code tool invocation
    ├── Large context handling
    └── Error recovery
```

### 9.2 Python Bridge Tests

```python
# /rlm/bridge/tests/test_jsonrpc_server.py

import json
import pytest
from io import StringIO
from unittest.mock import MagicMock, patch

from rlm.bridge.jsonrpc_server import (
    RLMBridgeServer,
    JSONRPCRequest,
    JSONRPCResponse,
    RLMSession,
)


class TestJSONRPCParsing:
    def test_parse_valid_request(self):
        data = {
            "jsonrpc": "2.0",
            "method": "getStatus",
            "params": {},
            "id": 1,
        }
        request = JSONRPCRequest(**data)
        assert request.method == "getStatus"
        assert request.id == 1

    def test_parse_request_without_id(self):
        data = {
            "jsonrpc": "2.0",
            "method": "notify",
            "params": {},
        }
        request = JSONRPCRequest(**data)
        assert request.id is None


class TestBridgeServer:
    def setup_method(self):
        self.server = RLMBridgeServer()

    def test_get_status(self):
        request = JSONRPCRequest(
            jsonrpc="2.0",
            method="getStatus",
            params={},
            id=1,
        )
        response = self.server.handle_request(request)
        assert response.error is None
        assert response.result["status"] == "running"

    def test_unknown_method(self):
        request = JSONRPCRequest(
            jsonrpc="2.0",
            method="unknownMethod",
            params={},
            id=1,
        )
        response = self.server.handle_request(request)
        assert response.error is not None
        assert response.error["code"] == -32601

    @patch('rlm.bridge.jsonrpc_server.RLM')
    def test_initialize_session(self, mock_rlm):
        mock_rlm.return_value = MagicMock()

        request = JSONRPCRequest(
            jsonrpc="2.0",
            method="initialize",
            params={
                "sessionId": "test-session",
                "config": {
                    "backend": "openai",
                    "backendOptions": {"modelName": "gpt-4"},
                },
            },
            id=1,
        )
        response = self.server.handle_request(request)

        assert response.error is None
        assert response.result["sessionId"] == "test-session"
        assert "test-session" in self.server.sessions


class TestRLMSession:
    @patch('rlm.bridge.jsonrpc_server.RLM')
    def test_session_initialization(self, mock_rlm):
        mock_rlm.return_value = MagicMock()

        config = {
            "backend": "anthropic",
            "backendOptions": {
                "modelName": "claude-3-opus-20240229",
            },
        }
        session = RLMSession("test", config)

        assert session.session_id == "test"
        mock_rlm.assert_called_once()


class TestEndToEnd:
    """Integration tests that run actual RLM completions."""

    @pytest.mark.integration
    @pytest.mark.slow
    def test_simple_completion(self):
        server = RLMBridgeServer()

        # Initialize
        init_request = JSONRPCRequest(
            jsonrpc="2.0",
            method="initialize",
            params={
                "sessionId": "e2e-test",
                "config": {
                    "backend": "openai",
                    "backendOptions": {
                        "apiKeyEnvVar": "OPENAI_API_KEY",
                        "modelName": "gpt-3.5-turbo",
                    },
                    "maxIterations": 5,
                },
            },
            id=1,
        )
        server.handle_request(init_request)

        # Completion
        completion_request = JSONRPCRequest(
            jsonrpc="2.0",
            method="completion",
            params={
                "sessionId": "e2e-test",
                "prompt": "What is 2+2?",
            },
            id=2,
        )
        response = server.handle_request(completion_request)

        assert response.error is None
        assert "4" in response.result["response"]
```

### 9.3 TypeScript Integration Tests

```typescript
// /claude-code-skill/tests/integration/skill.test.ts

import { RLMSkill } from '../../src/skill';
import { RLMProcessManager } from '../../src/process-manager';

describe('RLMSkill Integration', () => {
  let skill: RLMSkill;

  beforeAll(async () => {
    skill = new RLMSkill({
      backend: 'openai',
      backendOptions: {
        apiKeyEnvVar: 'OPENAI_API_KEY',
        modelName: 'gpt-3.5-turbo',
      },
      maxIterations: 5,
    });
    await skill.initialize();
  }, 30000);

  afterAll(async () => {
    await skill.shutdown();
  });

  test('creates and closes session', async () => {
    const sessionId = await skill.createSession();
    expect(sessionId).toBeTruthy();

    await skill.closeSession(sessionId);
  });

  test('executes simple completion', async () => {
    const result = await skill.completion({
      prompt: 'Calculate the factorial of 5 step by step.',
    });

    expect(result.response).toContain('120');
    expect(result.executionTime).toBeGreaterThan(0);
  }, 60000);

  test('handles large context', async () => {
    const largeContext = 'x'.repeat(100000); // 100KB

    const result = await skill.completion({
      prompt: largeContext,
      rootPrompt: 'How many characters are in this context?',
    });

    expect(result.response).toBeTruthy();
  }, 120000);
});

describe('ProcessManager', () => {
  let manager: RLMProcessManager;

  beforeEach(async () => {
    manager = new RLMProcessManager();
    await manager.start();
  });

  afterEach(async () => {
    await manager.stop();
  });

  test('starts and stops cleanly', () => {
    expect(manager.isRunning()).toBe(true);
  });

  test('handles concurrent requests', async () => {
    const requests = Array(5).fill(null).map((_, i) =>
      manager.request('getStatus', {})
    );

    const results = await Promise.all(requests);

    results.forEach(result => {
      expect(result).toHaveProperty('status', 'running');
    });
  });

  test('recovers from process crash', async () => {
    // Kill the process
    await manager.stop();

    // Attempt to restart
    await manager.start();

    expect(manager.isRunning()).toBe(true);
  });
});
```

### 9.4 End-to-End Test Script

```bash
#!/bin/bash
# /scripts/e2e-test.sh

set -e

echo "=== RLM Claude Code Integration E2E Tests ==="

# Check prerequisites
echo "Checking prerequisites..."
python3 -c "import rlm" || { echo "RLM not installed"; exit 1; }
node --version || { echo "Node.js not installed"; exit 1; }

# Start bridge server
echo "Starting RLM bridge..."
python3 -m rlm.bridge.jsonrpc_server &
BRIDGE_PID=$!
sleep 2

# Run TypeScript tests
echo "Running integration tests..."
cd claude-code-skill
npm test -- --testPathPattern=integration

# Cleanup
echo "Cleaning up..."
kill $BRIDGE_PID 2>/dev/null || true

echo "=== All tests passed ==="
```

---

## 10. Performance Optimization

### 10.1 Subprocess Pooling

```typescript
// /claude-code-skill/src/process-pool.ts

export class RLMProcessPool {
  private pool: RLMProcessManager[] = [];
  private available: RLMProcessManager[] = [];
  private waiting: Array<(manager: RLMProcessManager) => void> = [];
  private size: number;

  constructor(size: number = 3) {
    this.size = size;
  }

  async initialize(): Promise<void> {
    for (let i = 0; i < this.size; i++) {
      const manager = new RLMProcessManager();
      await manager.start();
      this.pool.push(manager);
      this.available.push(manager);
    }
  }

  async acquire(): Promise<RLMProcessManager> {
    const manager = this.available.pop();
    if (manager) {
      return manager;
    }

    return new Promise((resolve) => {
      this.waiting.push(resolve);
    });
  }

  release(manager: RLMProcessManager): void {
    const waiting = this.waiting.shift();
    if (waiting) {
      waiting(manager);
    } else {
      this.available.push(manager);
    }
  }

  async shutdown(): Promise<void> {
    for (const manager of this.pool) {
      await manager.stop();
    }
    this.pool = [];
    this.available = [];
  }
}
```

### 10.2 Response Caching

```typescript
// /claude-code-skill/src/cache.ts

import { createHash } from 'crypto';

interface CacheEntry<T> {
  value: T;
  timestamp: number;
  ttl: number;
}

export class ResponseCache<T> {
  private cache: Map<string, CacheEntry<T>> = new Map();
  private maxSize: number;

  constructor(maxSize: number = 100) {
    this.maxSize = maxSize;
  }

  private hash(key: unknown): string {
    return createHash('sha256')
      .update(JSON.stringify(key))
      .digest('hex');
  }

  get(key: unknown): T | undefined {
    const hash = this.hash(key);
    const entry = this.cache.get(hash);

    if (!entry) return undefined;

    if (Date.now() > entry.timestamp + entry.ttl) {
      this.cache.delete(hash);
      return undefined;
    }

    return entry.value;
  }

  set(key: unknown, value: T, ttl: number = 3600000): void {
    if (this.cache.size >= this.maxSize) {
      // Remove oldest entry
      const oldest = this.cache.keys().next().value;
      this.cache.delete(oldest);
    }

    this.cache.set(this.hash(key), {
      value,
      timestamp: Date.now(),
      ttl,
    });
  }

  clear(): void {
    this.cache.clear();
  }
}
```

### 10.3 Lazy Initialization

```typescript
// /claude-code-skill/src/lazy-skill.ts

export class LazyRLMSkill {
  private skill: RLMSkill | null = null;
  private initPromise: Promise<RLMSkill> | null = null;
  private config: Partial<RLMSkillConfig>;

  constructor(config?: Partial<RLMSkillConfig>) {
    this.config = config || {};
  }

  private async ensureInitialized(): Promise<RLMSkill> {
    if (this.skill) {
      return this.skill;
    }

    if (!this.initPromise) {
      this.initPromise = (async () => {
        const skill = new RLMSkill(this.config);
        await skill.initialize();
        this.skill = skill;
        return skill;
      })();
    }

    return this.initPromise;
  }

  async completion(request: RLMCompletionRequest): Promise<RLMCompletionResponse> {
    const skill = await this.ensureInitialized();
    return skill.completion(request);
  }

  async shutdown(): Promise<void> {
    if (this.skill) {
      await this.skill.shutdown();
      this.skill = null;
      this.initPromise = null;
    }
  }
}
```

### 10.4 Optimized Message Serialization

```python
# /rlm/bridge/fast_serialization.py

import orjson  # Faster JSON library
from typing import Any

def fast_serialize(obj: Any) -> bytes:
    """Fast JSON serialization using orjson."""
    return orjson.dumps(obj)

def fast_deserialize(data: bytes) -> Any:
    """Fast JSON deserialization using orjson."""
    return orjson.loads(data)
```

### 10.5 Performance Benchmarks

```python
# /rlm/bridge/benchmarks/bench_bridge.py

import time
import statistics
from rlm.bridge.jsonrpc_server import RLMBridgeServer, JSONRPCRequest


def benchmark_request_handling(n: int = 1000):
    """Benchmark raw request handling throughput."""
    server = RLMBridgeServer()

    request = JSONRPCRequest(
        jsonrpc="2.0",
        method="getStatus",
        params={},
        id=1,
    )

    times = []
    for _ in range(n):
        start = time.perf_counter()
        server.handle_request(request)
        times.append(time.perf_counter() - start)

    print(f"Request handling ({n} requests):")
    print(f"  Mean: {statistics.mean(times)*1000:.3f}ms")
    print(f"  Median: {statistics.median(times)*1000:.3f}ms")
    print(f"  Std Dev: {statistics.stdev(times)*1000:.3f}ms")
    print(f"  Throughput: {n/sum(times):.1f} req/s")


if __name__ == "__main__":
    benchmark_request_handling()
```

---

## 11. Error Handling and Resilience

### 11.1 Error Categories and Recovery

```typescript
// /claude-code-skill/src/errors.ts

export class RLMError extends Error {
  code: string;
  recoverable: boolean;

  constructor(message: string, code: string, recoverable: boolean = false) {
    super(message);
    this.code = code;
    this.recoverable = recoverable;
  }
}

export class ProcessError extends RLMError {
  constructor(message: string) {
    super(message, 'PROCESS_ERROR', true);
  }
}

export class TimeoutError extends RLMError {
  constructor(message: string) {
    super(message, 'TIMEOUT', true);
  }
}

export class ConfigurationError extends RLMError {
  constructor(message: string) {
    super(message, 'CONFIG_ERROR', false);
  }
}

export class ExecutionError extends RLMError {
  constructor(message: string) {
    super(message, 'EXECUTION_ERROR', true);
  }
}
```

### 11.2 Retry Logic

```typescript
// /claude-code-skill/src/retry.ts

interface RetryOptions {
  maxRetries: number;
  baseDelay: number;
  maxDelay: number;
  backoffFactor: number;
}

export async function withRetry<T>(
  fn: () => Promise<T>,
  options: Partial<RetryOptions> = {}
): Promise<T> {
  const {
    maxRetries = 3,
    baseDelay = 1000,
    maxDelay = 30000,
    backoffFactor = 2,
  } = options;

  let lastError: Error | null = null;

  for (let attempt = 0; attempt < maxRetries; attempt++) {
    try {
      return await fn();
    } catch (error) {
      lastError = error as Error;

      if (error instanceof RLMError && !error.recoverable) {
        throw error;
      }

      if (attempt < maxRetries - 1) {
        const delay = Math.min(
          baseDelay * Math.pow(backoffFactor, attempt),
          maxDelay
        );
        await new Promise(resolve => setTimeout(resolve, delay));
      }
    }
  }

  throw lastError;
}
```

---

## 12. Security Considerations

### 12.1 API Key Management

- API keys should be passed via environment variables, never in configuration files
- The bridge supports `apiKeyEnvVar` to reference environment variables by name
- Keys are never logged or serialized

### 12.2 Code Execution Isolation

- LocalREPL uses safe builtins with `eval`, `exec`, `compile` blocked
- DockerREPL provides container isolation
- ModalREPL provides cloud sandbox isolation

### 12.3 Input Validation

```python
# /rlm/bridge/validation.py

from typing import Any
import re

MAX_PROMPT_SIZE = 500_000_000  # 500MB
MAX_SESSION_ID_LENGTH = 64
SESSION_ID_PATTERN = re.compile(r'^[a-zA-Z0-9_-]+$')


def validate_session_id(session_id: str) -> bool:
    if len(session_id) > MAX_SESSION_ID_LENGTH:
        return False
    return bool(SESSION_ID_PATTERN.match(session_id))


def validate_prompt(prompt: Any) -> bool:
    if isinstance(prompt, str):
        return len(prompt) <= MAX_PROMPT_SIZE
    if isinstance(prompt, dict):
        return len(str(prompt)) <= MAX_PROMPT_SIZE
    return False


def sanitize_config(config: dict) -> dict:
    """Remove potentially dangerous configuration options."""
    sanitized = config.copy()

    # Remove any keys that look like they contain paths
    dangerous_keys = ['__file__', '__path__', 'exec', 'eval']
    for key in dangerous_keys:
        sanitized.pop(key, None)

    return sanitized
```

---

## 13. Deployment Checklist

### 13.1 Pre-deployment

- [ ] All unit tests pass
- [ ] All integration tests pass
- [ ] E2E tests pass with real API keys
- [ ] Performance benchmarks meet requirements
- [ ] Security review completed
- [ ] Documentation updated

### 13.2 Installation Script

```bash
#!/bin/bash
# install-rlm-claude-code.sh

set -e

echo "Installing RLM Claude Code Skill..."

# Create skill directory
SKILL_DIR="${HOME}/.claude-code/skills/rlm"
mkdir -p "${SKILL_DIR}"

# Setup Python virtual environment
python3 -m venv "${SKILL_DIR}/venv"
source "${SKILL_DIR}/venv/bin/activate"

# Install RLM with bridge
pip install --upgrade pip
pip install -e /path/to/rlm[claude-code]

# Install TypeScript skill
cd /path/to/rlm/claude-code-skill
npm install
npm run build

# Create configuration
cat > "${SKILL_DIR}/config.json" << EOF
{
  "name": "rlm",
  "version": "0.1.0",
  "pythonPath": "${SKILL_DIR}/venv/bin/python",
  "defaultBackend": "anthropic",
  "defaultEnvironment": "local"
}
EOF

echo "Installation complete!"
echo "Add the following to your Claude Code configuration:"
echo "  skills: ['${SKILL_DIR}']"
```

---

## 14. Summary

This technical implementation plan provides a comprehensive architecture for integrating RLM into Claude Code:

1. **Bridge Architecture**: JSON-RPC over stdio for Python-TypeScript communication
2. **Process Management**: Long-running subprocess with lifecycle management
3. **State Management**: Session-based state with persistence support
4. **Async Handling**: Progress streaming and cancellation support
5. **Performance**: Process pooling, caching, and lazy initialization
6. **Testing**: Comprehensive unit, integration, and E2E test strategies
7. **Security**: Input validation, API key management, execution isolation

The implementation is designed to be modular, maintainable, and performant while preserving the full capabilities of the RLM system.
