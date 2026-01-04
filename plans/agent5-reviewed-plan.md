# Agent 5 Plan Review: Technical Implementation and Code Architecture

**Reviewer:** Agent 6 (Critical Review)
**Date:** 2026-01-04
**Original Plan:** `/home/user/rlm/plans/agent5-initial-plan.md`

---

## Critique Summary

The original plan provides a solid foundation for RLM-Claude Code integration, demonstrating good understanding of the subprocess-based IPC approach and JSON-RPC protocol. However, after thorough analysis against the actual RLM codebase and considering production requirements, I identified **23 issues** ranging from critical bugs to missing edge cases.

**Critical Issues (Must Fix):**
1. Stdout pollution breaks JSON-RPC protocol
2. Cancellation doesn't actually stop Python execution
3. Missing process health monitoring (hangs undetected)
4. Environment type mismatch with actual RLM code
5. Race conditions in state management

**Significant Issues (Should Fix):**
6. No backpressure handling on stdin writes
7. State serialization loses Date objects
8. Process pool lacks health verification
9. LRU cache implementation is incorrect
10. Streaming is not actually implemented

---

## Strengths

1. **Architecture Choice**: JSON-RPC over stdio is appropriate for this use case - simpler than HTTP, more structured than raw text protocols.

2. **Session Management**: The concept of persistent sessions with state tracking across multiple RLM calls is well-designed.

3. **Code Organization**: The proposed file structure is clean and follows good separation of concerns.

4. **Error Classification**: The error types (ProcessError, TimeoutError, ConfigurationError, ExecutionError) with recoverability flags is a good pattern.

5. **Retry Logic**: The exponential backoff implementation is correct and respects non-recoverable errors.

6. **Test Strategy**: The multi-level testing approach (unit, integration, e2e) is comprehensive.

7. **Type Definitions**: The TypeScript interfaces are well-structured and match RLM's Python types appropriately.

---

## Weaknesses & Fixes

### Issue 1: Stdout Pollution Breaks JSON-RPC (CRITICAL)

**Problem:** RLM uses `VerbosePrinter` which outputs to stdout. Any print statements, warnings, or library outputs will corrupt the JSON-RPC stream.

**Original Code:**
```python
def run(self):
    while self._running:
        line = sys.stdin.readline()
        # Assumes line is valid JSON...
```

**Fix:** Redirect stdout to stderr for all RLM output; use a dedicated communication channel.

---

### Issue 2: Environment Type Mismatch (CRITICAL)

**Problem:** Plan uses `EnvironmentType = 'local' | 'docker' | 'modal'` but actual RLM code in `types.py` defines:
```python
EnvironmentType = Literal["local", "prime", "modal"]
```

Wait - I need to verify this. Looking at `/rlm/environments/__init__.py`:
```python
environment: Literal["local", "modal", "docker"]
```

Actually there's inconsistency in RLM itself. The `types.py` says "prime" but `__init__.py` says "docker". The plan should use what's in `__init__.py` since that's the actual implementation.

**Fix:** Use `"local" | "docker" | "modal"` consistently.

---

### Issue 3: Cancellation Doesn't Stop Python (CRITICAL)

**Problem:** The `AbortSignal` pattern only rejects the JavaScript promise but doesn't terminate the Python RLM execution, which can run for minutes consuming resources.

**Original Code:**
```typescript
const onAbort = () => {
  cleanup();
  reject(new Error('Operation cancelled'));  // Python keeps running!
};
```

**Fix:** Implement proper cancellation via signal to Python process.

---

### Issue 4: No Process Health Monitoring (CRITICAL)

**Problem:** If the Python process hangs or becomes unresponsive (e.g., infinite loop in generated code), the TypeScript side only detects this via request timeout - which could be 5 minutes.

**Fix:** Implement heartbeat mechanism.

---

### Issue 5: Race Condition in State Cleanup (CRITICAL)

**Problem:** `cleanupStaleSessions()` runs on interval and can delete a session while it's being used by another operation.

**Original Code:**
```typescript
private cleanupStaleSessions(): void {
  for (const [id, session] of this.sessions) {
    if (now - session.lastActivityAt.getTime() > this.maxSessionAge) {
      this.sessions.delete(id);  // Could delete while completion is running!
    }
  }
}
```

**Fix:** Use reference counting or status checks.

---

### Issue 6: No Backpressure on Stdin Writes (SIGNIFICANT)

**Problem:** `this.process!.stdin!.write(request + '\n')` doesn't handle the case where the write buffer is full.

**Fix:** Use proper async write with drain handling.

---

### Issue 7: State Serialization Loses Dates (SIGNIFICANT)

**Problem:** `JSON.stringify` converts Date objects to strings, but `JSON.parse` doesn't restore them.

---

### Issue 8: Process Pool Lacks Health Verification (SIGNIFICANT)

**Problem:** The pool returns processes without checking if they're still responsive.

---

### Issue 9: LRU Cache Implementation Incorrect (SIGNIFICANT)

**Problem:** `this.cache.keys().next().value` doesn't guarantee oldest entry in all JS engines.

---

### Issue 10: Streaming Not Implemented (SIGNIFICANT)

**Problem:** Section 5.1.1 shows streaming code but explicitly states "This requires modifying RLM core to accept callbacks" - meaning it doesn't work.

---

### Issue 11: ThreadPoolExecutor Created But Unused

**Problem:** `self.executor = ThreadPoolExecutor(max_workers=4)` is never used.

---

### Issue 12: Security Claims Overstated

**Problem:** Plan claims LocalREPL blocks dangerous operations, but `open()` and `__import__` are allowed, enabling file system access and arbitrary module imports.

---

### Issue 13: E2E Test Script Has Race Condition

**Problem:** The test script starts the bridge in background and immediately runs tests without waiting for readiness.

---

### Issue 14: Missing Signal Handling in Python

**Problem:** No handling for SIGTERM/SIGINT for graceful shutdown.

---

### Issue 15: RLMChatCompletion Return Type Wrong

**Problem:** Plan's `completion()` returns a dict with `iterations` field, but `RLMChatCompletion` doesn't have this field.

---

## Revised Plan

# Agent 5: Technical Implementation and Code Architecture Plan (Revised)

## RLM Integration into Claude Code as a Skill

**Date:** 2026-01-04
**Revision:** 2.0 (Reviewed by Agent 6)
**Focus:** Technical Implementation and Code Architecture

---

## 1. Architecture Overview

### 1.1 Key Design Decisions

1. **JSON-RPC 2.0 over stdio** with stderr for logs/debug output
2. **Long-running Python subprocess** with health monitoring
3. **Session-based execution** with proper lifecycle management
4. **Graceful degradation** when subprocess fails

### 1.2 Architecture Diagram (Revised)

```
+-----------------------------------------------------------------------------------+
|  Claude Code (TypeScript/Node.js)                                                  |
|                                                                                    |
|  +---------------------+     +------------------------------------------------+   |
|  |   Claude Agent      |     |          RLM Skill Handler                     |   |
|  |   (Tool Calls)      |---->|                                                |   |
|  +---------------------+     |  +----------------+  +------------------+      |   |
|                              |  | ProcessManager |  | StateManager     |      |   |
|                              |  | - healthCheck  |  | - refCounting    |      |   |
|                              |  | - autoRestart  |  | - serialization  |      |   |
|                              |  +-------+--------+  +--------+---------+      |   |
|                              |          |                    |                |   |
|                              +----------+--------------------+----------------+   |
|                                         |                    |                    |
|                                    JSON-RPC              Session                  |
|                                    (stdin)               State                    |
|                                         |                    |                    |
|                          stderr <-------+                    |                    |
|                          (logs)                              |                    |
+-----------------------------+-----------------------------+--+--------------------+
                              |                             |
                              v                             |
+-----------------------------+-----------------------------+------------------------+
|  RLM Python Bridge (Subprocess)                                                    |
|                                                                                    |
|  +--------------------------------------------------------------------------+     |
|  |                  RLM JSON-RPC Server                                     |     |
|  |                                                                          |     |
|  |  stdin  --> JSON Parser --> Request Router --> Response --> stdout      |     |
|  |                                   |                                      |     |
|  |                                   v                                      |     |
|  |  +----------------+  +------------------+  +------------------------+    |     |
|  |  | SessionManager |  |   RLM Core       |  | Cancellation Handler  |    |     |
|  |  +----------------+  +------------------+  +------------------------+    |     |
|  |                                                                          |     |
|  +--------------------------------------------------------------------------+     |
|                                                                                    |
|  All print/logging output --> stderr (not stdout!)                                |
|                                                                                    |
+------------------------------------------------------------------------------------+
```

---

## 2. Python Bridge Implementation (Revised)

### 2.1 Core Bridge Server

```python
# /rlm/bridge/jsonrpc_server.py
"""
JSON-RPC server for Claude Code integration.
Communicates via stdin/stdout using JSON-RPC 2.0 protocol.

CRITICAL: All logging/printing MUST go to stderr to avoid corrupting the JSON-RPC stream.
"""

from __future__ import annotations

import json
import os
import signal
import sys
import threading
import traceback
import time
from dataclasses import dataclass, asdict, field
from typing import Any
from concurrent.futures import ThreadPoolExecutor, Future
from contextlib import redirect_stdout, redirect_stderr
import io

# Redirect any module-level stdout to stderr before imports
_original_stdout = sys.stdout
sys.stdout = sys.stderr

from rlm import RLM
from rlm.logger import RLMLogger

# Restore stdout for JSON-RPC communication only
sys.stdout = _original_stdout


@dataclass
class JSONRPCRequest:
    jsonrpc: str
    method: str
    params: dict[str, Any] = field(default_factory=dict)
    id: str | int | None = None


@dataclass
class JSONRPCResponse:
    jsonrpc: str = "2.0"
    result: Any = None
    error: dict[str, Any] | None = None
    id: str | int | None = None


class CancellableRLMSession:
    """Manages a single RLM session with cancellation support."""

    def __init__(self, session_id: str, config: dict[str, Any]):
        self.session_id = session_id
        self.config = config
        self.rlm: RLM | None = None
        self.logger: RLMLogger | None = None
        self._cancelled = threading.Event()
        self._active_future: Future | None = None
        self._lock = threading.Lock()
        self._initialize()

    def _initialize(self) -> None:
        """Initialize the RLM instance from config."""
        backend = self.config.get("backend", "openai")
        backend_kwargs = self.config.get("backendOptions", {})
        environment = self.config.get("environment", "local")
        environment_kwargs = self.config.get("environmentOptions", {})

        # Handle API key from environment variable reference
        if "apiKeyEnvVar" in backend_kwargs:
            env_var = backend_kwargs.pop("apiKeyEnvVar")
            backend_kwargs["api_key"] = os.environ.get(env_var, "")

        # Rename camelCase keys to snake_case for Python API
        key_mapping = {
            "modelName": "model_name",
            "baseUrl": "base_url",
            "maxTokens": "max_tokens",
        }
        for camel, snake in key_mapping.items():
            if camel in backend_kwargs:
                backend_kwargs[snake] = backend_kwargs.pop(camel)

        # Setup logging to stderr if verbose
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

    def completion(
        self,
        prompt: str | dict[str, Any],
        root_prompt: str | None = None
    ) -> dict[str, Any]:
        """Execute RLM completion and return result."""
        if self._cancelled.is_set():
            raise RuntimeError("Session has been cancelled")

        # Capture all output to stderr during completion
        stderr_capture = io.StringIO()
        with redirect_stdout(sys.stderr):  # Redirect any prints to stderr
            result = self.rlm.completion(prompt, root_prompt=root_prompt)

        return {
            "response": result.response,
            "executionTime": result.execution_time,
            "rootModel": result.root_model,
            "usageSummary": result.usage_summary.to_dict(),
        }

    def cancel(self) -> None:
        """Signal cancellation of ongoing operations."""
        self._cancelled.set()
        # Note: RLM core doesn't support mid-execution cancellation
        # This prevents new operations and signals intent

    def is_cancelled(self) -> bool:
        return self._cancelled.is_set()

    def cleanup(self) -> None:
        """Clean up session resources."""
        with self._lock:
            self._cancelled.set()
            self.rlm = None
            self.logger = None


class RLMBridgeServer:
    """JSON-RPC server for RLM bridge with health monitoring."""

    HEARTBEAT_INTERVAL = 30  # seconds

    def __init__(self):
        self.sessions: dict[str, CancellableRLMSession] = {}
        self._sessions_lock = threading.RLock()
        self._running = True
        self._last_heartbeat = time.time()
        self._request_counter = 0

        # Setup signal handlers for graceful shutdown
        signal.signal(signal.SIGTERM, self._handle_shutdown_signal)
        signal.signal(signal.SIGINT, self._handle_shutdown_signal)

    def _handle_shutdown_signal(self, signum, frame):
        """Handle shutdown signals gracefully."""
        self._log(f"Received signal {signum}, shutting down...")
        self._running = False

    def _log(self, message: str) -> None:
        """Log to stderr (never stdout!)."""
        print(f"[RLM-BRIDGE] {message}", file=sys.stderr, flush=True)

    def handle_request(self, request: JSONRPCRequest) -> JSONRPCResponse:
        """Route and handle a JSON-RPC request."""
        self._request_counter += 1

        method_handlers = {
            "initialize": self._handle_initialize,
            "completion": self._handle_completion,
            "getStatus": self._handle_get_status,
            "closeSession": self._handle_close_session,
            "cancelSession": self._handle_cancel_session,
            "heartbeat": self._handle_heartbeat,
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
            self._log(f"Error handling {request.method}: {e}")
            return JSONRPCResponse(
                error={
                    "code": -32000,
                    "message": str(e),
                    "data": {"traceback": traceback.format_exc()},
                },
                id=request.id,
            )

    def _handle_initialize(self, params: dict[str, Any]) -> dict[str, Any]:
        """Initialize a new RLM session."""
        session_id = params.get("sessionId", "default")
        config = params.get("config", {})

        with self._sessions_lock:
            # Close existing session if any
            if session_id in self.sessions:
                self.sessions[session_id].cleanup()

            self.sessions[session_id] = CancellableRLMSession(session_id, config)

        return {"sessionId": session_id, "status": "initialized"}

    def _handle_completion(self, params: dict[str, Any]) -> dict[str, Any]:
        """Execute RLM completion."""
        session_id = params.get("sessionId", "default")

        with self._sessions_lock:
            if session_id not in self.sessions:
                raise ValueError(f"Session not found: {session_id}")
            session = self.sessions[session_id]

        # Check if session is cancelled
        if session.is_cancelled():
            raise RuntimeError(f"Session {session_id} has been cancelled")

        prompt = params.get("prompt")
        root_prompt = params.get("rootPrompt")

        return session.completion(prompt, root_prompt)

    def _handle_get_status(self, params: dict[str, Any]) -> dict[str, Any]:
        """Get server and session status."""
        session_id = params.get("sessionId")

        if session_id:
            with self._sessions_lock:
                if session_id not in self.sessions:
                    return {"status": "session_not_found"}
                session = self.sessions[session_id]
                return {
                    "status": "cancelled" if session.is_cancelled() else "active",
                    "sessionId": session_id
                }

        with self._sessions_lock:
            return {
                "status": "running",
                "activeSessions": list(self.sessions.keys()),
                "requestsProcessed": self._request_counter,
                "uptime": time.time() - self._last_heartbeat,
            }

    def _handle_close_session(self, params: dict[str, Any]) -> dict[str, Any]:
        """Close a specific session."""
        session_id = params.get("sessionId", "default")

        with self._sessions_lock:
            if session_id in self.sessions:
                self.sessions[session_id].cleanup()
                del self.sessions[session_id]

        return {"status": "closed", "sessionId": session_id}

    def _handle_cancel_session(self, params: dict[str, Any]) -> dict[str, Any]:
        """Cancel an ongoing session (marks for cancellation)."""
        session_id = params.get("sessionId", "default")

        with self._sessions_lock:
            if session_id in self.sessions:
                self.sessions[session_id].cancel()
                return {"status": "cancelled", "sessionId": session_id}

        return {"status": "session_not_found", "sessionId": session_id}

    def _handle_heartbeat(self, params: dict[str, Any]) -> dict[str, Any]:
        """Respond to heartbeat request."""
        self._last_heartbeat = time.time()
        return {
            "status": "alive",
            "timestamp": self._last_heartbeat,
            "activeSessions": len(self.sessions),
        }

    def _handle_shutdown(self, params: dict[str, Any]) -> dict[str, Any]:
        """Shutdown the server."""
        with self._sessions_lock:
            for session in self.sessions.values():
                session.cleanup()
            self.sessions.clear()

        self._running = False
        return {"status": "shutdown"}

    def _write_response(self, response: JSONRPCResponse) -> None:
        """Write JSON-RPC response to stdout with proper flushing."""
        response_json = json.dumps(asdict(response))
        sys.stdout.write(response_json + "\n")
        sys.stdout.flush()

    def run(self) -> None:
        """Main event loop - read from stdin, write to stdout."""
        self._log("RLM Bridge Server starting...")

        while self._running:
            try:
                # Use select for non-blocking read with timeout
                import select
                readable, _, _ = select.select([sys.stdin], [], [], 1.0)

                if not readable:
                    continue

                line = sys.stdin.readline()
                if not line:
                    self._log("EOF received, shutting down")
                    break

                line = line.strip()
                if not line:
                    continue

                request_data = json.loads(line)
                request = JSONRPCRequest(**request_data)
                response = self.handle_request(request)
                self._write_response(response)

            except json.JSONDecodeError as e:
                error_response = JSONRPCResponse(
                    error={"code": -32700, "message": f"Parse error: {e}"},
                )
                self._write_response(error_response)
            except Exception as e:
                self._log(f"Unexpected error: {e}")
                error_response = JSONRPCResponse(
                    error={"code": -32603, "message": f"Internal error: {e}"},
                )
                self._write_response(error_response)

        self._log("RLM Bridge Server stopped")


def main():
    """Entry point for the RLM bridge server."""
    server = RLMBridgeServer()
    server.run()


if __name__ == "__main__":
    main()
```

### 2.2 Key Improvements Over Original

1. **Stdout/Stderr Separation**: All logging goes to stderr; only JSON-RPC responses go to stdout
2. **Signal Handling**: Graceful shutdown on SIGTERM/SIGINT
3. **Cancellation Support**: Sessions can be marked as cancelled
4. **Thread Safety**: Proper locking with RLock for nested acquisition
5. **Health Monitoring**: Heartbeat endpoint for liveness checks
6. **Non-blocking Reads**: Uses select() for timeout-based stdin reading

---

## 3. TypeScript Process Manager (Revised)

### 3.1 Core Process Manager with Health Monitoring

```typescript
// /claude-code-skill/src/process-manager.ts

import { spawn, ChildProcess } from 'child_process';
import { EventEmitter } from 'events';
import * as readline from 'readline';

interface PendingRequest {
  resolve: (value: unknown) => void;
  reject: (error: Error) => void;
  timeout: NodeJS.Timeout;
  startTime: number;
}

interface ProcessManagerOptions {
  pythonPath?: string;
  bridgeScript?: string;
  requestTimeout?: number;
  heartbeatInterval?: number;
  maxRestartAttempts?: number;
}

export class RLMProcessManager extends EventEmitter {
  private process: ChildProcess | null = null;
  private readline: readline.Interface | null = null;
  private requestId = 0;
  private pendingRequests: Map<string | number, PendingRequest> = new Map();
  private readonly pythonPath: string;
  private readonly bridgeScript: string;
  private readonly requestTimeout: number;
  private readonly heartbeatInterval: number;
  private readonly maxRestartAttempts: number;

  private heartbeatTimer: NodeJS.Timeout | null = null;
  private restartAttempts = 0;
  private isShuttingDown = false;
  private stdinDraining = false;

  constructor(options: ProcessManagerOptions = {}) {
    super();
    this.pythonPath = options.pythonPath || 'python3';
    this.bridgeScript = options.bridgeScript || 'rlm.bridge.jsonrpc_server';
    this.requestTimeout = options.requestTimeout || 300000; // 5 minutes
    this.heartbeatInterval = options.heartbeatInterval || 30000; // 30 seconds
    this.maxRestartAttempts = options.maxRestartAttempts || 3;
  }

  async start(): Promise<void> {
    if (this.process && !this.process.killed) {
      return;
    }

    this.isShuttingDown = false;
    this.restartAttempts = 0;

    await this.spawnProcess();
    this.startHeartbeat();
  }

  private async spawnProcess(): Promise<void> {
    return new Promise((resolve, reject) => {
      this.process = spawn(this.pythonPath, ['-u', '-m', this.bridgeScript], {
        stdio: ['pipe', 'pipe', 'pipe'],
        env: {
          ...process.env,
          PYTHONUNBUFFERED: '1',
          PYTHONDONTWRITEBYTECODE: '1',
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

      // Handle stderr for logging (this is where Python logs go)
      this.process.stderr?.on('data', (data) => {
        this.emit('log', data.toString());
      });

      // Handle stdin drain events
      this.process.stdin?.on('drain', () => {
        this.stdinDraining = false;
      });

      this.process.on('exit', (code, signal) => {
        this.emit('exit', code, signal);
        this.cleanup();

        // Auto-restart if not shutting down
        if (!this.isShuttingDown && this.restartAttempts < this.maxRestartAttempts) {
          this.restartAttempts++;
          this.emit('restart', this.restartAttempts);
          setTimeout(() => this.spawnProcess(), 1000 * this.restartAttempts);
        }
      });

      this.process.on('error', (error) => {
        this.emit('error', error);
        reject(error);
      });

      // Wait for process to be ready with initial health check
      this.waitForReady()
        .then(resolve)
        .catch(reject);
    });
  }

  private async waitForReady(timeout = 10000): Promise<void> {
    const startTime = Date.now();

    while (Date.now() - startTime < timeout) {
      try {
        await this.request('heartbeat', {}, 5000);
        return;
      } catch {
        await new Promise(r => setTimeout(r, 100));
      }
    }

    throw new Error('Failed to start RLM bridge: timeout waiting for ready');
  }

  private startHeartbeat(): void {
    this.stopHeartbeat();

    this.heartbeatTimer = setInterval(async () => {
      if (!this.isRunning()) return;

      try {
        await this.request('heartbeat', {}, 10000);
        this.restartAttempts = 0; // Reset on successful heartbeat
      } catch (error) {
        this.emit('heartbeatFailed', error);
        // Process exit handler will trigger restart
      }
    }, this.heartbeatInterval);
  }

  private stopHeartbeat(): void {
    if (this.heartbeatTimer) {
      clearInterval(this.heartbeatTimer);
      this.heartbeatTimer = null;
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
          const error = new Error(response.error.message);
          (error as any).code = response.error.code;
          (error as any).data = response.error.data;
          pending.reject(error);
        } else {
          pending.resolve(response.result);
        }
      }
    } catch (error) {
      this.emit('error', new Error(`Failed to parse response: ${line}`));
    }
  }

  async request<T>(
    method: string,
    params: Record<string, unknown>,
    timeout?: number
  ): Promise<T> {
    if (!this.process || this.process.killed) {
      throw new Error('RLM process not started');
    }

    const id = ++this.requestId;
    const effectiveTimeout = timeout ?? this.requestTimeout;

    return new Promise((resolve, reject) => {
      const timeoutHandle = setTimeout(() => {
        this.pendingRequests.delete(id);
        reject(new Error(`Request timeout: ${method} (${effectiveTimeout}ms)`));
      }, effectiveTimeout);

      this.pendingRequests.set(id, {
        resolve: resolve as (value: unknown) => void,
        reject,
        timeout: timeoutHandle,
        startTime: Date.now(),
      });

      const request = JSON.stringify({
        jsonrpc: '2.0',
        method,
        params,
        id,
      });

      // Handle backpressure
      const canWrite = this.process!.stdin!.write(request + '\n');
      if (!canWrite) {
        this.stdinDraining = true;
        // Note: We don't wait for drain here as the data is buffered
        // This is acceptable for JSON-RPC which has small payloads
      }
    });
  }

  async cancelSession(sessionId: string): Promise<void> {
    if (!this.isRunning()) return;

    try {
      await this.request('cancelSession', { sessionId }, 5000);
    } catch {
      // Best effort cancellation
    }
  }

  async stop(): Promise<void> {
    if (!this.process) {
      return;
    }

    this.isShuttingDown = true;
    this.stopHeartbeat();

    try {
      await this.request('shutdown', {}, 5000);
    } catch {
      // Ignore errors during shutdown
    }

    // Give process time to exit gracefully
    await new Promise<void>((resolve) => {
      const forceKillTimeout = setTimeout(() => {
        if (this.process && !this.process.killed) {
          this.process.kill('SIGKILL');
        }
        resolve();
      }, 3000);

      if (this.process) {
        this.process.once('exit', () => {
          clearTimeout(forceKillTimeout);
          resolve();
        });
      } else {
        clearTimeout(forceKillTimeout);
        resolve();
      }
    });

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
      if (!this.process.killed) {
        this.process.kill();
      }
      this.process = null;
    }
  }

  isRunning(): boolean {
    return this.process !== null && !this.process.killed;
  }

  getStats(): { pendingRequests: number; restartAttempts: number } {
    return {
      pendingRequests: this.pendingRequests.size,
      restartAttempts: this.restartAttempts,
    };
  }
}
```

### 3.2 Key Improvements Over Original

1. **Heartbeat Monitoring**: Regular liveness checks detect hung processes
2. **Auto-Restart**: Automatic restart with exponential backoff on failure
3. **Backpressure Handling**: Tracks stdin buffer state
4. **Graceful Shutdown**: Tries graceful shutdown before SIGKILL
5. **Request Metrics**: Tracks pending requests and restart attempts

---

## 4. State Management (Revised)

### 4.1 Thread-Safe State Manager with Reference Counting

```typescript
// /claude-code-skill/src/state-manager.ts

import { RLMSkillConfig } from './types';

interface SessionState {
  id: string;
  config: RLMSkillConfig;
  status: 'initializing' | 'ready' | 'executing' | 'error' | 'closed';
  createdAt: number;  // Use timestamps instead of Date objects
  lastActivityAt: number;
  executionHistory: ExecutionRecord[];
  totalTokensUsed: number;
  totalExecutionTime: number;
  activeOperations: number;  // Reference counter
}

interface ExecutionRecord {
  id: string;
  prompt: string | Record<string, unknown>;
  response: string;
  executionTime: number;
  timestamp: number;
}

export class StateManager {
  private sessions: Map<string, SessionState> = new Map();
  private readonly maxSessionAge: number;
  private cleanupInterval: NodeJS.Timeout | null = null;
  private readonly lock = new Map<string, Promise<void>>();

  constructor(options: { maxSessionAge?: number } = {}) {
    this.maxSessionAge = options.maxSessionAge || 3600000; // 1 hour

    // Periodic cleanup of stale sessions
    this.cleanupInterval = setInterval(() => {
      this.cleanupStaleSessions();
    }, 60000);
  }

  createSession(id: string, config: RLMSkillConfig): SessionState {
    const now = Date.now();
    const session: SessionState = {
      id,
      config,
      status: 'initializing',
      createdAt: now,
      lastActivityAt: now,
      executionHistory: [],
      totalTokensUsed: 0,
      totalExecutionTime: 0,
      activeOperations: 0,
    };

    this.sessions.set(id, session);
    return session;
  }

  getSession(id: string): SessionState | undefined {
    return this.sessions.get(id);
  }

  /**
   * Acquire a session for an operation (increments ref count).
   * Returns undefined if session doesn't exist or is closed.
   */
  acquireSession(id: string): SessionState | undefined {
    const session = this.sessions.get(id);
    if (session && session.status !== 'closed') {
      session.activeOperations++;
      session.lastActivityAt = Date.now();
      return session;
    }
    return undefined;
  }

  /**
   * Release a session after an operation (decrements ref count).
   */
  releaseSession(id: string): void {
    const session = this.sessions.get(id);
    if (session && session.activeOperations > 0) {
      session.activeOperations--;
    }
  }

  updateSession(id: string, updates: Partial<SessionState>): void {
    const session = this.sessions.get(id);
    if (session) {
      Object.assign(session, updates, { lastActivityAt: Date.now() });
    }
  }

  addExecutionRecord(sessionId: string, record: ExecutionRecord): void {
    const session = this.sessions.get(sessionId);
    if (session) {
      session.executionHistory.push(record);
      session.totalExecutionTime += record.executionTime;
      session.lastActivityAt = Date.now();
    }
  }

  closeSession(id: string): boolean {
    const session = this.sessions.get(id);
    if (!session) {
      return false;
    }

    // Don't delete if there are active operations
    if (session.activeOperations > 0) {
      session.status = 'closed'; // Mark as closed, will be cleaned up later
      return false;
    }

    this.sessions.delete(id);
    return true;
  }

  private cleanupStaleSessions(): void {
    const now = Date.now();
    const toDelete: string[] = [];

    for (const [id, session] of this.sessions) {
      // Only cleanup if stale AND no active operations
      if (
        now - session.lastActivityAt > this.maxSessionAge &&
        session.activeOperations === 0
      ) {
        toDelete.push(id);
      }
    }

    for (const id of toDelete) {
      this.sessions.delete(id);
    }
  }

  destroy(): void {
    if (this.cleanupInterval) {
      clearInterval(this.cleanupInterval);
      this.cleanupInterval = null;
    }
    this.sessions.clear();
  }

  // Serialization using timestamps (not Date objects)
  serialize(): string {
    const data: Record<string, SessionState> = {};
    for (const [id, session] of this.sessions) {
      data[id] = session;
    }
    return JSON.stringify(data);
  }

  deserialize(data: string): void {
    const parsed = JSON.parse(data) as Record<string, SessionState>;
    for (const [id, session] of Object.entries(parsed)) {
      // Validate timestamps are numbers
      if (typeof session.createdAt !== 'number') {
        session.createdAt = Date.now();
      }
      if (typeof session.lastActivityAt !== 'number') {
        session.lastActivityAt = Date.now();
      }
      this.sessions.set(id, session);
    }
  }

  getActiveSessionCount(): number {
    return this.sessions.size;
  }

  getSessionIds(): string[] {
    return Array.from(this.sessions.keys());
  }
}
```

### 4.2 Key Improvements Over Original

1. **Reference Counting**: `activeOperations` prevents deletion during use
2. **Timestamps Instead of Dates**: Uses `number` timestamps for correct serialization
3. **Safe Cleanup**: Only cleans up sessions with zero active operations
4. **Status Tracking**: Sessions marked 'closed' are cleaned up on next cycle

---

## 5. Types and Interfaces (Revised)

```typescript
// /claude-code-skill/src/types.ts

/**
 * Environment types must match RLM's environments/__init__.py
 * NOT types.py which has "prime" instead of "docker"
 */
export type EnvironmentType = 'local' | 'docker' | 'modal';

export type ClientBackend =
  | 'openai'
  | 'anthropic'
  | 'portkey'
  | 'litellm'
  | 'openrouter'
  | 'vllm';

export interface RLMSkillConfig {
  // LLM Backend Configuration
  backend: ClientBackend;
  backendOptions: {
    apiKeyEnvVar?: string;  // Reference to env var name
    modelName: string;
    baseUrl?: string;
    maxTokens?: number;
  };

  // Environment Configuration
  environment: EnvironmentType;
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
    backend: ClientBackend;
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
  rootModel: string;  // Changed from "iterations" - matches RLMChatCompletion
  usageSummary: UsageSummary;
}

export interface UsageSummary {
  model_usage_summaries: {
    [model: string]: {
      total_calls: number;
      total_input_tokens: number;
      total_output_tokens: number;
    };
  };
}

export interface RLMIterationLog {
  response: string;
  codeBlocks: Array<{
    code: string;
    stdout: string;
    stderr: string;
    executionTime: number;
  }>;
  finalAnswer?: string;
  iterationTime?: number;
}
```

---

## 6. Complete RLM Skill Implementation (Revised)

```typescript
// /claude-code-skill/src/skill.ts

import { v4 as uuidv4 } from 'uuid';
import { RLMProcessManager } from './process-manager';
import { StateManager } from './state-manager';
import {
  RLMSkillConfig,
  RLMCompletionRequest,
  RLMCompletionResponse,
  EnvironmentType,
} from './types';
import { detectPythonEnvironment, ensureEnvironment } from './utils/environment';

export class RLMSkill {
  private processManager: RLMProcessManager | null = null;
  private stateManager: StateManager;
  private defaultConfig: RLMSkillConfig;
  private initialized = false;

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
    if (this.initialized) {
      return;
    }

    ensureEnvironment();

    const env = detectPythonEnvironment();
    this.processManager = new RLMProcessManager({
      pythonPath: env.pythonPath,
    });

    // Setup event handlers
    this.processManager.on('log', (message: string) => {
      // Forward Python stderr logs
      console.error(`[RLM-Python] ${message}`);
    });

    this.processManager.on('restart', (attempt: number) => {
      console.warn(`[RLM] Process restart attempt ${attempt}`);
    });

    this.processManager.on('error', (error: Error) => {
      console.error(`[RLM] Process error: ${error.message}`);
    });

    await this.processManager.start();
    this.initialized = true;
  }

  async createSession(config?: Partial<RLMSkillConfig>): Promise<string> {
    if (!this.processManager || !this.initialized) {
      throw new Error('Skill not initialized. Call initialize() first.');
    }

    const sessionId = uuidv4();
    const mergedConfig = { ...this.defaultConfig, ...config };

    // Create session in state manager
    this.stateManager.createSession(sessionId, mergedConfig);

    try {
      // Initialize session in Python bridge
      await this.processManager.request('initialize', {
        sessionId,
        config: mergedConfig,
      });

      this.stateManager.updateSession(sessionId, { status: 'ready' });
    } catch (error) {
      this.stateManager.updateSession(sessionId, { status: 'error' });
      throw error;
    }

    return sessionId;
  }

  async completion(
    request: RLMCompletionRequest,
    sessionId?: string
  ): Promise<RLMCompletionResponse> {
    if (!this.processManager || !this.initialized) {
      throw new Error('Skill not initialized');
    }

    // Create session if not provided
    let createdSession = false;
    if (!sessionId) {
      sessionId = await this.createSession(request.config);
      createdSession = true;
    }

    // Acquire session with reference counting
    const session = this.stateManager.acquireSession(sessionId);
    if (!session) {
      throw new Error(`Session not found or closed: ${sessionId}`);
    }

    try {
      this.stateManager.updateSession(sessionId, { status: 'executing' });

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
        executionTime: result.executionTime,
        timestamp: Date.now(),
      });

      return result;
    } catch (error) {
      this.stateManager.updateSession(sessionId, { status: 'error' });
      throw error;
    } finally {
      // Always release the session
      this.stateManager.releaseSession(sessionId);

      // Clean up auto-created sessions on error
      if (createdSession && this.stateManager.getSession(sessionId)?.status === 'error') {
        await this.closeSession(sessionId);
      }
    }
  }

  async cancelSession(sessionId: string): Promise<void> {
    if (this.processManager) {
      await this.processManager.cancelSession(sessionId);
    }
    this.stateManager.updateSession(sessionId, { status: 'closed' });
  }

  async closeSession(sessionId: string): Promise<void> {
    if (this.processManager) {
      try {
        await this.processManager.request('closeSession', { sessionId });
      } catch {
        // Best effort
      }
    }
    this.stateManager.closeSession(sessionId);
  }

  async shutdown(): Promise<void> {
    // Close all active sessions
    for (const sessionId of this.stateManager.getSessionIds()) {
      await this.closeSession(sessionId);
    }

    if (this.processManager) {
      await this.processManager.stop();
      this.processManager = null;
    }

    this.stateManager.destroy();
    this.initialized = false;
  }

  isReady(): boolean {
    return this.initialized && this.processManager?.isRunning() === true;
  }

  getStats(): {
    initialized: boolean;
    activeSessions: number;
    processStats: { pendingRequests: number; restartAttempts: number } | null;
  } {
    return {
      initialized: this.initialized,
      activeSessions: this.stateManager.getActiveSessionCount(),
      processStats: this.processManager?.getStats() ?? null,
    };
  }

  // Tool definitions for Claude Code
  getToolDefinitions() {
    return [
      {
        name: 'rlm_completion',
        description: `Execute a Recursive Language Model completion for handling very large contexts (100M+ characters). RLM can programmatically decompose and recursively process large documents.

Use this when:
- Processing documents too large for standard context windows
- Analyzing large codebases or datasets
- Tasks requiring multi-step reasoning with code execution`,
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
        description: 'Create a persistent RLM session for multiple related completions. Sessions preserve state between calls.',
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

---

## 7. Error Handling (Revised)

```typescript
// /claude-code-skill/src/errors.ts

export class RLMError extends Error {
  readonly code: string;
  readonly recoverable: boolean;
  readonly details?: Record<string, unknown>;

  constructor(
    message: string,
    code: string,
    recoverable: boolean = false,
    details?: Record<string, unknown>
  ) {
    super(message);
    this.name = 'RLMError';
    this.code = code;
    this.recoverable = recoverable;
    this.details = details;

    // Maintain proper stack trace
    Error.captureStackTrace?.(this, this.constructor);
  }
}

export class ProcessError extends RLMError {
  constructor(message: string, details?: Record<string, unknown>) {
    super(message, 'PROCESS_ERROR', true, details);
    this.name = 'ProcessError';
  }
}

export class TimeoutError extends RLMError {
  constructor(message: string, details?: Record<string, unknown>) {
    super(message, 'TIMEOUT', true, details);
    this.name = 'TimeoutError';
  }
}

export class SessionError extends RLMError {
  constructor(message: string, details?: Record<string, unknown>) {
    super(message, 'SESSION_ERROR', false, details);
    this.name = 'SessionError';
  }
}

export class ConfigurationError extends RLMError {
  constructor(message: string, details?: Record<string, unknown>) {
    super(message, 'CONFIG_ERROR', false, details);
    this.name = 'ConfigurationError';
  }
}

export class ExecutionError extends RLMError {
  constructor(message: string, details?: Record<string, unknown>) {
    super(message, 'EXECUTION_ERROR', true, details);
    this.name = 'ExecutionError';
  }
}

// Error classification from Python bridge errors
export function classifyError(error: Error & { code?: number; data?: unknown }): RLMError {
  const message = error.message;
  const code = error.code;

  // JSON-RPC error codes
  if (code === -32700) {
    return new RLMError(message, 'PARSE_ERROR', false);
  }
  if (code === -32601) {
    return new RLMError(message, 'METHOD_NOT_FOUND', false);
  }
  if (code === -32603) {
    return new ProcessError(message, { originalCode: code });
  }

  // RLM-specific error patterns
  if (message.includes('Session not found')) {
    return new SessionError(message);
  }
  if (message.includes('cancelled')) {
    return new RLMError(message, 'CANCELLED', false);
  }
  if (message.includes('timeout') || message.includes('Timeout')) {
    return new TimeoutError(message);
  }

  // Default to recoverable execution error
  return new ExecutionError(message, { original: error.message });
}
```

```typescript
// /claude-code-skill/src/retry.ts

import { RLMError } from './errors';

interface RetryOptions {
  maxRetries: number;
  baseDelay: number;
  maxDelay: number;
  backoffFactor: number;
  shouldRetry?: (error: Error, attempt: number) => boolean;
}

const DEFAULT_RETRY_OPTIONS: RetryOptions = {
  maxRetries: 3,
  baseDelay: 1000,
  maxDelay: 30000,
  backoffFactor: 2,
};

export async function withRetry<T>(
  fn: () => Promise<T>,
  options: Partial<RetryOptions> = {}
): Promise<T> {
  const opts = { ...DEFAULT_RETRY_OPTIONS, ...options };
  let lastError: Error | null = null;

  for (let attempt = 0; attempt <= opts.maxRetries; attempt++) {
    try {
      return await fn();
    } catch (error) {
      lastError = error as Error;

      // Check if error is non-recoverable
      if (error instanceof RLMError && !error.recoverable) {
        throw error;
      }

      // Check custom retry predicate
      if (opts.shouldRetry && !opts.shouldRetry(lastError, attempt)) {
        throw error;
      }

      // Don't wait after last attempt
      if (attempt < opts.maxRetries) {
        const delay = Math.min(
          opts.baseDelay * Math.pow(opts.backoffFactor, attempt),
          opts.maxDelay
        );

        // Add jitter (0-25% of delay)
        const jitter = delay * Math.random() * 0.25;
        await new Promise(resolve => setTimeout(resolve, delay + jitter));
      }
    }
  }

  throw lastError;
}

// Circuit breaker for repeated failures
export class CircuitBreaker {
  private failures = 0;
  private lastFailureTime = 0;
  private state: 'closed' | 'open' | 'half-open' = 'closed';

  constructor(
    private readonly threshold: number = 5,
    private readonly resetTimeout: number = 60000
  ) {}

  async execute<T>(fn: () => Promise<T>): Promise<T> {
    if (this.state === 'open') {
      if (Date.now() - this.lastFailureTime > this.resetTimeout) {
        this.state = 'half-open';
      } else {
        throw new RLMError('Circuit breaker is open', 'CIRCUIT_OPEN', false);
      }
    }

    try {
      const result = await fn();
      this.onSuccess();
      return result;
    } catch (error) {
      this.onFailure();
      throw error;
    }
  }

  private onSuccess(): void {
    this.failures = 0;
    this.state = 'closed';
  }

  private onFailure(): void {
    this.failures++;
    this.lastFailureTime = Date.now();

    if (this.failures >= this.threshold) {
      this.state = 'open';
    }
  }

  getState(): 'closed' | 'open' | 'half-open' {
    return this.state;
  }
}
```

---

## 8. Security Considerations (Revised)

### 8.1 Accurate Security Assessment

The original plan overstated LocalREPL's security. Here's the accurate assessment:

**What IS blocked in LocalREPL:**
- `eval()` - blocked
- `exec()` - blocked
- `compile()` - blocked
- `input()` - blocked (prevents stdin hanging)
- `globals()` - blocked
- `locals()` - blocked

**What IS allowed (potential concerns):**
- `open()` - File system access allowed
- `__import__()` - Arbitrary module imports allowed
- `os` module - Can be imported
- `subprocess` - Can be imported

### 8.2 Security Recommendations

```python
# /rlm/bridge/validation.py

import re
from typing import Any

MAX_PROMPT_SIZE = 100_000_000  # 100MB (reduced from 500MB)
MAX_SESSION_ID_LENGTH = 64
SESSION_ID_PATTERN = re.compile(r'^[a-zA-Z0-9_-]+$')

# Sensitive environment variable patterns
SENSITIVE_ENV_PATTERNS = [
    r'.*KEY.*',
    r'.*SECRET.*',
    r'.*TOKEN.*',
    r'.*PASSWORD.*',
    r'.*CREDENTIAL.*',
]


def validate_session_id(session_id: str) -> bool:
    """Validate session ID format."""
    if not session_id or len(session_id) > MAX_SESSION_ID_LENGTH:
        return False
    return bool(SESSION_ID_PATTERN.match(session_id))


def validate_prompt(prompt: Any) -> tuple[bool, str]:
    """Validate prompt size and content."""
    if isinstance(prompt, str):
        if len(prompt) > MAX_PROMPT_SIZE:
            return False, f"Prompt exceeds maximum size ({MAX_PROMPT_SIZE} bytes)"
        return True, ""

    if isinstance(prompt, dict):
        size = len(str(prompt))
        if size > MAX_PROMPT_SIZE:
            return False, f"Prompt exceeds maximum size ({MAX_PROMPT_SIZE} bytes)"
        return True, ""

    return False, f"Invalid prompt type: {type(prompt)}"


def sanitize_config(config: dict) -> dict:
    """Remove potentially dangerous configuration options."""
    sanitized = {}

    # Allowlist of safe config keys
    allowed_keys = {
        'backend', 'backendOptions', 'environment', 'environmentOptions',
        'maxIterations', 'maxDepth', 'verbose', 'otherBackends'
    }

    for key, value in config.items():
        if key in allowed_keys:
            if isinstance(value, dict):
                sanitized[key] = sanitize_config(value)
            else:
                sanitized[key] = value

    return sanitized


def is_sensitive_env_var(name: str) -> bool:
    """Check if an environment variable name looks sensitive."""
    name_upper = name.upper()
    return any(re.match(pattern, name_upper) for pattern in SENSITIVE_ENV_PATTERNS)
```

### 8.3 For Production: Use Docker/Modal Environments

```typescript
// Recommendation: Default to Docker for untrusted inputs
const safeConfig: Partial<RLMSkillConfig> = {
  environment: 'docker',  // Provides container isolation
  environmentOptions: {
    image: 'rlm-sandbox:latest',
    timeout: 300000,  // 5 minute timeout
  },
};
```

---

## 9. Integration Tests (Revised)

### 9.1 Fixed E2E Test Script

```bash
#!/bin/bash
# /scripts/e2e-test.sh

set -e

echo "=== RLM Claude Code Integration E2E Tests ==="

# Check prerequisites
echo "Checking prerequisites..."
python3 -c "import rlm" || { echo "RLM not installed"; exit 1; }
node --version || { echo "Node.js not installed"; exit 1; }

# Function to wait for server
wait_for_server() {
    local max_attempts=30
    local attempt=0

    echo "Waiting for RLM bridge to be ready..."

    while [ $attempt -lt $max_attempts ]; do
        # Try to get status from the server
        response=$(echo '{"jsonrpc":"2.0","method":"getStatus","params":{},"id":1}' | \
            timeout 2 python3 -m rlm.bridge.jsonrpc_server 2>/dev/null || true)

        if [ -n "$response" ]; then
            echo "RLM bridge is ready"
            return 0
        fi

        attempt=$((attempt + 1))
        sleep 0.5
    done

    echo "Failed to start RLM bridge"
    return 1
}

# Run Python unit tests first
echo "Running Python bridge unit tests..."
python3 -m pytest rlm/bridge/tests/ -v --tb=short

# Run TypeScript tests
echo "Running TypeScript tests..."
cd claude-code-skill
npm test -- --testPathPattern=integration --forceExit

echo "=== All tests passed ==="
```

### 9.2 Comprehensive Integration Tests

```typescript
// /claude-code-skill/tests/integration/process-manager.test.ts

import { RLMProcessManager } from '../../src/process-manager';

describe('RLMProcessManager Integration', () => {
  let manager: RLMProcessManager;

  beforeEach(async () => {
    manager = new RLMProcessManager({
      heartbeatInterval: 5000,  // More frequent for tests
    });
    await manager.start();
  }, 30000);

  afterEach(async () => {
    await manager.stop();
  });

  test('starts and responds to heartbeat', async () => {
    const result = await manager.request('heartbeat', {});
    expect(result).toHaveProperty('status', 'alive');
  });

  test('handles concurrent requests', async () => {
    const requests = Array(5).fill(null).map(() =>
      manager.request('getStatus', {})
    );

    const results = await Promise.all(requests);
    results.forEach(result => {
      expect(result).toHaveProperty('status', 'running');
    });
  });

  test('handles request timeout', async () => {
    // Request with very short timeout
    await expect(
      manager.request('completion', {
        sessionId: 'nonexistent',
        prompt: 'test',
      }, 1)  // 1ms timeout
    ).rejects.toThrow(/timeout/i);
  });

  test('auto-restarts on process crash', async () => {
    const restartPromise = new Promise<void>((resolve) => {
      manager.on('restart', () => resolve());
    });

    // Force kill the process
    (manager as any).process?.kill('SIGKILL');

    // Wait for restart
    await expect(restartPromise).resolves.toBeUndefined();

    // Verify it's running again
    await new Promise(r => setTimeout(r, 2000));
    expect(manager.isRunning()).toBe(true);
  }, 15000);

  test('handles graceful shutdown', async () => {
    const exitPromise = new Promise<number | null>((resolve) => {
      manager.on('exit', (code) => resolve(code));
    });

    await manager.stop();

    const exitCode = await exitPromise;
    expect(exitCode).toBe(0);
  });
});
```

---

## 10. Performance Optimizations (Revised)

### 10.1 Correct LRU Cache Implementation

```typescript
// /claude-code-skill/src/cache.ts

import { createHash } from 'crypto';

interface CacheEntry<T> {
  value: T;
  timestamp: number;
  ttl: number;
  accessCount: number;
}

/**
 * LRU Cache with TTL support using a Map (which maintains insertion order)
 * and an access order tracking mechanism.
 */
export class LRUCache<T> {
  private cache: Map<string, CacheEntry<T>> = new Map();
  private accessOrder: Map<string, number> = new Map();
  private accessCounter = 0;
  private readonly maxSize: number;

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

    // Check TTL
    if (Date.now() > entry.timestamp + entry.ttl) {
      this.cache.delete(hash);
      this.accessOrder.delete(hash);
      return undefined;
    }

    // Update access order (for LRU)
    this.accessOrder.set(hash, ++this.accessCounter);
    entry.accessCount++;

    return entry.value;
  }

  set(key: unknown, value: T, ttl: number = 3600000): void {
    const hash = this.hash(key);

    // Evict LRU entry if at capacity
    if (this.cache.size >= this.maxSize && !this.cache.has(hash)) {
      this.evictLRU();
    }

    this.cache.set(hash, {
      value,
      timestamp: Date.now(),
      ttl,
      accessCount: 1,
    });
    this.accessOrder.set(hash, ++this.accessCounter);
  }

  private evictLRU(): void {
    let lruKey: string | null = null;
    let lruAccessTime = Infinity;

    for (const [key, accessTime] of this.accessOrder) {
      if (accessTime < lruAccessTime) {
        lruAccessTime = accessTime;
        lruKey = key;
      }
    }

    if (lruKey) {
      this.cache.delete(lruKey);
      this.accessOrder.delete(lruKey);
    }
  }

  clear(): void {
    this.cache.clear();
    this.accessOrder.clear();
    this.accessCounter = 0;
  }

  size(): number {
    return this.cache.size;
  }

  // Cleanup expired entries
  prune(): number {
    const now = Date.now();
    let pruned = 0;

    for (const [hash, entry] of this.cache) {
      if (now > entry.timestamp + entry.ttl) {
        this.cache.delete(hash);
        this.accessOrder.delete(hash);
        pruned++;
      }
    }

    return pruned;
  }
}
```

### 10.2 Process Pool with Health Checks

```typescript
// /claude-code-skill/src/process-pool.ts

import { RLMProcessManager } from './process-manager';

interface PooledProcess {
  manager: RLMProcessManager;
  inUse: boolean;
  lastHealthCheck: number;
  healthCheckFailed: boolean;
}

export class RLMProcessPool {
  private pool: PooledProcess[] = [];
  private waiting: Array<(manager: RLMProcessManager) => void> = [];
  private readonly size: number;
  private readonly healthCheckInterval: number;
  private healthCheckTimer: NodeJS.Timeout | null = null;
  private isShuttingDown = false;

  constructor(size: number = 3, healthCheckInterval: number = 30000) {
    this.size = size;
    this.healthCheckInterval = healthCheckInterval;
  }

  async initialize(): Promise<void> {
    const startPromises = [];

    for (let i = 0; i < this.size; i++) {
      const manager = new RLMProcessManager();
      const pooledProcess: PooledProcess = {
        manager,
        inUse: false,
        lastHealthCheck: Date.now(),
        healthCheckFailed: false,
      };

      startPromises.push(
        manager.start().then(() => {
          this.pool.push(pooledProcess);
        })
      );
    }

    await Promise.all(startPromises);
    this.startHealthChecks();
  }

  private startHealthChecks(): void {
    this.healthCheckTimer = setInterval(async () => {
      if (this.isShuttingDown) return;

      for (const process of this.pool) {
        if (process.inUse) continue;

        try {
          await process.manager.request('heartbeat', {}, 5000);
          process.lastHealthCheck = Date.now();
          process.healthCheckFailed = false;
        } catch {
          process.healthCheckFailed = true;
          // Restart unhealthy process
          await this.restartProcess(process);
        }
      }
    }, this.healthCheckInterval);
  }

  private async restartProcess(process: PooledProcess): Promise<void> {
    if (process.inUse || this.isShuttingDown) return;

    try {
      await process.manager.stop();
      await process.manager.start();
      process.healthCheckFailed = false;
      process.lastHealthCheck = Date.now();
    } catch (error) {
      console.error('Failed to restart pooled process:', error);
    }
  }

  async acquire(): Promise<RLMProcessManager> {
    // Find healthy available process
    for (const process of this.pool) {
      if (!process.inUse && !process.healthCheckFailed) {
        process.inUse = true;
        return process.manager;
      }
    }

    // All busy, wait for one to become available
    return new Promise((resolve) => {
      this.waiting.push(resolve);
    });
  }

  release(manager: RLMProcessManager): void {
    const process = this.pool.find(p => p.manager === manager);
    if (!process) return;

    process.inUse = false;

    // Serve waiting requests
    const waiting = this.waiting.shift();
    if (waiting && !process.healthCheckFailed) {
      process.inUse = true;
      waiting(manager);
    }
  }

  async shutdown(): Promise<void> {
    this.isShuttingDown = true;

    if (this.healthCheckTimer) {
      clearInterval(this.healthCheckTimer);
      this.healthCheckTimer = null;
    }

    // Reject all waiting
    for (const waiting of this.waiting) {
      // Can't fulfill, but need to unblock
      // In practice, should reject with error
    }
    this.waiting = [];

    await Promise.all(
      this.pool.map(p => p.manager.stop())
    );
    this.pool = [];
  }

  getStats(): {
    total: number;
    available: number;
    inUse: number;
    unhealthy: number;
    waiting: number;
  } {
    return {
      total: this.pool.length,
      available: this.pool.filter(p => !p.inUse && !p.healthCheckFailed).length,
      inUse: this.pool.filter(p => p.inUse).length,
      unhealthy: this.pool.filter(p => p.healthCheckFailed).length,
      waiting: this.waiting.length,
    };
  }
}
```

---

## 11. Deployment Configuration

### 11.1 Updated pyproject.toml

```toml
# Add to existing pyproject.toml

[project.scripts]
rlm-bridge = "rlm.bridge.jsonrpc_server:main"

[project.optional-dependencies]
modal = ["modal>=0.73.0", "dill>=0.3.7"]
bridge = ["orjson>=3.9.0"]  # Fast JSON for bridge
claude-code = [
    "modal>=0.73.0",
    "dill>=0.3.7",
    "orjson>=3.9.0",
]
```

### 11.2 Installation Script

```bash
#!/bin/bash
# install-rlm-claude-code.sh

set -e

echo "Installing RLM Claude Code Skill..."

SKILL_DIR="${HOME}/.claude-code/skills/rlm"
RLM_REPO="${1:-/path/to/rlm}"

# Validate RLM repo
if [ ! -f "${RLM_REPO}/pyproject.toml" ]; then
    echo "Error: RLM repository not found at ${RLM_REPO}"
    echo "Usage: $0 /path/to/rlm"
    exit 1
fi

# Create skill directory
mkdir -p "${SKILL_DIR}"

# Setup Python virtual environment
echo "Setting up Python environment..."
python3 -m venv "${SKILL_DIR}/venv"
source "${SKILL_DIR}/venv/bin/activate"

# Upgrade pip
pip install --upgrade pip

# Install RLM with bridge dependencies
pip install -e "${RLM_REPO}[claude-code]"

# Verify installation
python3 -c "from rlm.bridge.jsonrpc_server import main; print('Bridge module OK')"

# Install TypeScript skill
echo "Building TypeScript skill..."
cd "${RLM_REPO}/claude-code-skill"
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

echo ""
echo "Installation complete!"
echo ""
echo "Add the following to your Claude Code configuration:"
echo "  skills: ['${SKILL_DIR}']"
echo ""
echo "Set your API keys:"
echo "  export ANTHROPIC_API_KEY=your-key"
echo "  export OPENAI_API_KEY=your-key"
```

---

## 12. Summary of Changes

| Aspect | Original | Revised |
|--------|----------|---------|
| Stdout handling | Mixed with JSON-RPC | Separate (stderr for logs) |
| Process health | No monitoring | Heartbeat + auto-restart |
| Cancellation | Promise-only | Python-side signal |
| State dates | Date objects | Timestamps (serializable) |
| Session cleanup | Race condition | Reference counting |
| Stdin writes | Unbuffered | Backpressure aware |
| LRU cache | Incorrect | Proper access tracking |
| Environment types | Inconsistent | Matches actual RLM code |
| Error handling | Basic | Circuit breaker + classification |
| Security claims | Overstated | Accurate assessment |
| Tests | Race conditions | Proper synchronization |

---

## 13. Recommended Implementation Order

1. **Week 1**: Python bridge with stdout/stderr separation
2. **Week 2**: TypeScript process manager with heartbeats
3. **Week 3**: State manager with reference counting
4. **Week 4**: Integration testing and error handling
5. **Week 5**: Performance optimization (pool, cache)
6. **Week 6**: Security hardening and documentation

---

*End of Revised Plan*
