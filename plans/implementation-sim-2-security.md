# Implementation Simulation Report: Security Components

**Agent:** Implementation Simulation Agent 2 of 6
**Focus:** Security Components (AST Validation, Docker Hardening, Dill Blocking, Audit Logging)
**Date:** 2026-01-04

---

## Executive Summary

This report simulates implementing the four security components specified in the Master Plan. The simulation reveals several **critical conflicts with existing RLM code** and identifies **implementation gotchas** that must be addressed.

### Key Findings

| Component | Difficulty | Major Conflicts | Recommendation |
|-----------|------------|-----------------|----------------|
| AST Validation | MEDIUM | None major | Implement as standalone module |
| Docker Hardening | LOW | Network isolation breaks LLM proxy | Requires `--network=host` or custom network |
| Dill Blocking | HIGH | **Breaks all state persistence** | Requires complete refactor of Docker/Modal REPLs |
| Audit Logging | LOW | None | Extend existing RLMLogger |

---

## 1. AST-Based Code Validation

### 1.1 Implementation Walkthrough

The AST validator must intercept code before it reaches `exec()` in any environment.

**Target Hook Points:**
- `LocalREPL.execute_code()` - Line 261 in `/home/user/rlm/rlm/environments/local_repl.py`
- `DockerREPL.execute_code()` - Line 258 in `/home/user/rlm/rlm/environments/docker_repl.py`
- `ModalREPL.execute_code()` - Line 452 in `/home/user/rlm/rlm/environments/modal_repl.py`

**Implementation Strategy:**

```python
# /home/user/rlm/rlm/validation/code_validator.py

import ast
from dataclasses import dataclass
from typing import Set

@dataclass
class ValidationResult:
    is_safe: bool
    violations: list[str]
    sanitized_code: str | None = None

# Modules that allow process/system escape
BLOCKED_MODULES: Set[str] = {
    # Process spawning
    'subprocess', 'os', 'pty', 'pexpect', 'commands',
    # Low-level access
    'ctypes', 'cffi', '_ctypes',
    # Serialization (code execution via deserialization)
    'pickle', 'cPickle', 'dill', 'cloudpickle', 'marshal',
    # Debugging/introspection that enables escape
    'pdb', 'bdb', 'code', 'codeop',
    # Signal handling
    'signal',
    # Multiprocessing (can spawn processes)
    'multiprocessing', 'concurrent',
    # Network (when sandboxed)
    'socket', 'socketserver', 'http.server',
    # System-level
    'sys',  # NOTE: This blocks sys.stdout capture - see Gotcha #1
}

# Specific dangerous functions to block even from allowed modules
BLOCKED_FUNCTIONS: Set[str] = {
    'eval', 'exec', 'compile', '__import__',
    'open',  # File access
    'input', # Blocking input
    'breakpoint',
}

# Dangerous attribute patterns (sandbox escape via introspection)
DANGEROUS_ATTRS: Set[str] = {
    '__class__', '__bases__', '__mro__', '__subclasses__',
    '__code__', '__globals__', '__builtins__',
    '__reduce__', '__reduce_ex__',  # Pickle gadgets
    '__getattribute__', '__setattr__',
}


class ASTCodeValidator(ast.NodeVisitor):
    """
    AST-based code validator that walks the parse tree
    and identifies dangerous patterns.
    """

    def __init__(self):
        self.violations: list[str] = []

    def validate(self, code: str) -> ValidationResult:
        """Validate Python code for dangerous patterns."""
        self.violations = []

        try:
            tree = ast.parse(code)
        except SyntaxError as e:
            return ValidationResult(
                is_safe=False,
                violations=[f"Syntax error: {e}"],
                sanitized_code=None
            )

        self.visit(tree)

        return ValidationResult(
            is_safe=len(self.violations) == 0,
            violations=self.violations.copy(),
            sanitized_code=code if len(self.violations) == 0 else None
        )

    def visit_Import(self, node: ast.Import):
        """Check import statements."""
        for alias in node.names:
            module_name = alias.name.split('.')[0]
            if module_name in BLOCKED_MODULES:
                self.violations.append(
                    f"Blocked import: '{alias.name}' (line {node.lineno})"
                )
        self.generic_visit(node)

    def visit_ImportFrom(self, node: ast.ImportFrom):
        """Check from ... import statements."""
        if node.module:
            module_name = node.module.split('.')[0]
            if module_name in BLOCKED_MODULES:
                self.violations.append(
                    f"Blocked import from: '{node.module}' (line {node.lineno})"
                )
        self.generic_visit(node)

    def visit_Call(self, node: ast.Call):
        """Check function calls."""
        # Direct call to blocked function
        if isinstance(node.func, ast.Name):
            if node.func.id in BLOCKED_FUNCTIONS:
                self.violations.append(
                    f"Blocked function call: '{node.func.id}' (line {node.lineno})"
                )

        # Attribute call like os.system()
        if isinstance(node.func, ast.Attribute):
            if node.func.attr in BLOCKED_FUNCTIONS:
                self.violations.append(
                    f"Blocked method call: '{node.func.attr}' (line {node.lineno})"
                )

        self.generic_visit(node)

    def visit_Attribute(self, node: ast.Attribute):
        """Check attribute access for dangerous patterns."""
        if node.attr in DANGEROUS_ATTRS:
            self.violations.append(
                f"Dangerous attribute access: '{node.attr}' (line {node.lineno})"
            )
        self.generic_visit(node)

    def visit_Subscript(self, node: ast.Subscript):
        """Check for string-based attribute access patterns."""
        # Detect patterns like obj['__class__']
        if isinstance(node.slice, ast.Constant):
            if isinstance(node.slice.value, str):
                if node.slice.value in DANGEROUS_ATTRS:
                    self.violations.append(
                        f"Dangerous subscript access: '{node.slice.value}' (line {node.lineno})"
                    )
        self.generic_visit(node)
```

### 1.2 Gotchas Discovered

#### GOTCHA #1: Blocking `sys` breaks stdout capture

The existing `LocalREPL._capture_output()` (line 239-249) uses `sys.stdout` and `sys.stderr`. If we block the `sys` module, the LLM-generated code cannot use `print()` meaningfully.

**Current code (local_repl.py:243-248):**
```python
old_stdout, old_stderr = sys.stdout, sys.stderr
stdout_buf, stderr_buf = io.StringIO(), io.StringIO()
try:
    sys.stdout, sys.stderr = stdout_buf, stderr_buf
    yield stdout_buf, stderr_buf
```

**Resolution:** Don't block `sys` entirely. Instead, only block specific dangerous `sys` attributes:

```python
BLOCKED_SYS_ATTRS = {
    'exit', '_getframe', 'settrace', 'setprofile',
    'modules', 'path', 'executable', 'argv',
}

def visit_Attribute(self, node: ast.Attribute):
    # Allow sys.stdout, sys.stderr but block sys.exit, sys.modules, etc.
    if isinstance(node.value, ast.Name) and node.value.id == 'sys':
        if node.attr in BLOCKED_SYS_ATTRS:
            self.violations.append(
                f"Blocked sys attribute: 'sys.{node.attr}' (line {node.lineno})"
            )
            return
    # ... rest of check
```

#### GOTCHA #2: The `__import__` is in _SAFE_BUILTINS

**Found in `/home/user/rlm/rlm/environments/local_repl.py:82`:**
```python
"__import__": __import__,
```

This completely undermines the AST validation! The LLM can simply do:
```python
os = __import__('os')
os.system('rm -rf /')
```

**Resolution:** Remove `__import__` from _SAFE_BUILTINS AND add AST check:

```python
# In local_repl.py, change line 82 to:
"__import__": None,  # BLOCKED - security risk
```

#### GOTCHA #3: `open` is also in _SAFE_BUILTINS

**Found in `/home/user/rlm/rlm/environments/local_repl.py:83`:**
```python
"open": open,
```

This allows arbitrary file read/write on the host machine!

**Resolution:** Either:
1. Remove entirely: `"open": None`
2. Or wrap with path restrictions:

```python
import os

def safe_open(path, mode='r', *args, **kwargs):
    """Restricted open that only allows access to temp directory."""
    abs_path = os.path.abspath(path)
    allowed_prefix = os.path.abspath(self.temp_dir)
    if not abs_path.startswith(allowed_prefix):
        raise PermissionError(f"Access denied: {path}")
    return open(path, mode, *args, **kwargs)

# In _SAFE_BUILTINS:
# "open": safe_open,  # Injected during setup()
```

#### GOTCHA #4: `getattr` enables bypass

**Found in `/home/user/rlm/rlm/environments/local_repl.py:68`:**
```python
"getattr": getattr,
```

Combined with object introspection, this allows:
```python
# Bypass via getattr
obj = ().__class__  # tuple class
getattr(obj, '__bases__')[0]  # <class 'object'>
```

**Resolution:** Replace with a safe_getattr that blocks dangerous attributes:

```python
def safe_getattr(obj, name, *default):
    if name in DANGEROUS_ATTRS:
        raise AttributeError(f"Access to '{name}' is blocked")
    return getattr(obj, name, *default) if default else getattr(obj, name)
```

### 1.3 Complete Validator Integration

```python
# Modified /home/user/rlm/rlm/environments/local_repl.py

from rlm.validation.code_validator import ASTCodeValidator, ValidationResult

class LocalREPL(NonIsolatedEnv):
    def __init__(self, ...):
        # ... existing init ...
        self._validator = ASTCodeValidator()

    def execute_code(self, code: str) -> REPLResult:
        """Execute code in the persistent namespace and return result."""
        start_time = time.perf_counter()

        # === NEW: Validate code before execution ===
        validation = self._validator.validate(code)
        if not validation.is_safe:
            return REPLResult(
                stdout="",
                stderr=f"Code validation failed:\n" +
                       "\n".join(f"  - {v}" for v in validation.violations),
                locals=self.locals.copy(),
                execution_time=time.perf_counter() - start_time,
                rlm_calls=[],
            )
        # === END NEW ===

        # ... rest of existing execute_code ...
```

### 1.4 Edge Cases to Handle

1. **Dynamic attribute construction:**
   ```python
   dangerous = '__cla' + 'ss__'
   getattr(obj, dangerous)  # Not caught by static AST analysis!
   ```
   **Mitigation:** Also wrap getattr/setattr with runtime checks.

2. **Unicode tricks:**
   ```python
   # Using Unicode lookalikes
   ​__class__  # Has zero-width space
   ```
   **Mitigation:** Normalize Unicode before parsing.

3. **Walrus operator in comprehensions:**
   ```python
   [y := __import__('os') for x in [1]]
   ```
   **Mitigation:** Already caught by visit_Call.

---

## 2. Docker Hardening Implementation

### 2.1 Implementation Walkthrough

**Target file:** `/home/user/rlm/rlm/environments/docker_repl.py`

**Current Docker run command (lines 222-239):**
```python
result = subprocess.run(
    [
        "docker",
        "run",
        "-d",
        "--rm",
        "-v",
        f"{self.temp_dir}:/workspace",
        "--add-host",
        "host.docker.internal:host-gateway",
        self.image,
        "tail",
        "-f",
        "/dev/null",
    ],
    capture_output=True,
    text=True,
)
```

**Proposed hardened configuration:**

```python
# /home/user/rlm/rlm/environments/docker_repl.py

HARDENED_DOCKER_CONFIG = [
    # Resource limits
    "--memory=512m",
    "--memory-swap=512m",
    "--cpus=1.0",
    "--pids-limit=100",

    # Security options
    "--security-opt=no-new-privileges:true",
    "--cap-drop=ALL",

    # Read-only root filesystem
    "--read-only",

    # User (non-root)
    "--user=1000:1000",

    # Temp filesystem for /tmp
    "--tmpfs=/tmp:rw,noexec,nosuid,size=64m",

    # Additional tmpfs for workspace writes
    "--tmpfs=/workspace:rw,exec,size=128m",
]

# Network configuration - see GOTCHA below
NETWORK_CONFIG = "--network=host"  # Required for LLM proxy
```

### 2.2 Critical Gotcha: Network Isolation vs LLM Proxy

**GOTCHA #5: `--network=none` breaks the LLM proxy**

The Master Plan specifies `--network=none` for security, but the current DockerREPL architecture requires network access to communicate with the LLM proxy on the host.

**Current architecture (docker_repl.py:101-102):**
```python
PROXY = "http://host.docker.internal:{proxy_port}"
```

The container makes HTTP requests to `host.docker.internal` which resolves to the host machine running the LLM proxy server.

**Resolution Options:**

**Option A: Create isolated Docker network (Recommended)**
```python
def setup(self):
    # Create isolated network
    network_name = f"rlm_net_{uuid.uuid4().hex[:8]}"
    subprocess.run(
        ["docker", "network", "create", "--internal", network_name],
        capture_output=True,
    )
    self._network_name = network_name

    # Start container on isolated network
    result = subprocess.run(
        [
            "docker", "run", "-d", "--rm",
            f"--network={network_name}",
            *HARDENED_DOCKER_CONFIG,
            ...
        ]
    )
```

**Option B: Use Unix socket mounted into container**
```python
# Mount a Unix socket instead of TCP
"--volume=/var/run/rlm-proxy.sock:/proxy.sock:ro",
```

**Option C: Use stdin/stdout for communication**

Refactor to pass code via stdin and read results from stdout, eliminating network requirement entirely.

### 2.3 Gotcha: Read-only filesystem conflicts with state persistence

**GOTCHA #6: `--read-only` breaks dill state persistence**

The current DockerREPL saves state to `/workspace/state.dill`:
```python
STATE = "/workspace/state.dill"
# ...
with open(STATE, "wb") as f:
    dill.dump(clean, f)
```

With `--read-only`, this fails.

**Resolution:** Use tmpfs mount for workspace (already in config):
```python
"--tmpfs=/workspace:rw,exec,size=128m",
```

But NOTE: This means state is ephemeral within container restarts.

### 2.4 Complete Hardened DockerREPL.setup()

```python
def setup(self):
    """Start the proxy server and Docker container with hardening."""
    # Start LLM proxy server (unchanged)
    handler = type(
        "Handler",
        (LLMProxyHandler,),
        {
            "lm_handler_address": self.lm_handler_address,
            "pending_calls": self.pending_calls,
            "lock": self._calls_lock,
        },
    )
    self.proxy_server = HTTPServer(("127.0.0.1", 0), handler)
    self.proxy_port = self.proxy_server.server_address[1]
    self.proxy_thread = threading.Thread(
        target=self.proxy_server.serve_forever, daemon=True
    )
    self.proxy_thread.start()

    # === NEW: Create isolated network ===
    self._network_name = f"rlm_net_{uuid.uuid4().hex[:8]}"
    subprocess.run(
        ["docker", "network", "create", "--internal", self._network_name],
        capture_output=True,
        check=True,
    )

    # === NEW: Hardened Docker run ===
    docker_cmd = [
        "docker", "run", "-d", "--rm",
        # Network
        f"--network={self._network_name}",
        "--add-host", "host.docker.internal:host-gateway",
        # Resource limits
        "--memory=512m",
        "--memory-swap=512m",
        "--cpus=1.0",
        "--pids-limit=100",
        # Security
        "--security-opt=no-new-privileges:true",
        "--cap-drop=ALL",
        "--read-only",
        "--user=1000:1000",
        # Writable areas
        "--tmpfs=/tmp:rw,noexec,nosuid,size=64m",
        "--tmpfs=/workspace:rw,exec,size=128m",
        # Volume for shared data (read-only from container)
        "-v", f"{self.temp_dir}:/input:ro",
        # Image
        self.image,
        "tail", "-f", "/dev/null",
    ]

    result = subprocess.run(docker_cmd, capture_output=True, text=True)
    if result.returncode != 0:
        raise RuntimeError(f"Failed to start container: {result.stderr}")

    self.container_id = result.stdout.strip()

    # Install dependencies
    subprocess.run(
        ["docker", "exec", self.container_id,
         "pip", "install", "-q", "--user", "requests"],
        capture_output=True,
    )
    # NOTE: dill installation removed - see Section 3

def cleanup(self):
    """Clean up container and network."""
    if self.container_id:
        subprocess.run(["docker", "stop", self.container_id], capture_output=True)
        self.container_id = None

    # === NEW: Remove isolated network ===
    if hasattr(self, '_network_name') and self._network_name:
        subprocess.run(
            ["docker", "network", "rm", self._network_name],
            capture_output=True,
        )
        self._network_name = None

    # ... rest unchanged ...
```

---

## 3. Dill/Pickle Blocking Implementation

### 3.1 The Scope of the Problem

**CRITICAL FINDING:** Dill is deeply embedded in the current RLM architecture.

**Locations where dill is used:**

| File | Lines | Usage |
|------|-------|-------|
| `docker_repl.py` | 98-100, 125, 134, 138 | State load/save in container |
| `modal_repl.py` | 159-161, 211, 222, 227 | State load/save in sandbox |
| `pyproject.toml` | 19 | Dependency for modal |
| `Dockerfile.sandbox` | (implied) | Must have dill installed |

### 3.2 Why Blocking Dill is Non-Trivial

**GOTCHA #7: Dill enables complex state persistence across iterations**

The RLM design relies on persisting Python objects (including lambdas, closures, and complex objects) across code executions within a single completion:

```python
# docker_repl.py execution script (lines 130-138)
def save_state(s):
    clean = {k: v for k, v in s.items() if not k.startswith("_")}
    for k in list(clean.keys()):
        try:
            dill.dumps(clean[k])  # Test if serializable
        except:
            del clean[k]
    with open(STATE, "wb") as f:
        dill.dump(clean, f)  # Persist with dill
```

If we remove dill:
- Lambda functions won't persist between iterations
- Class instances with methods won't persist
- Any complex object graph breaks

### 3.3 JSON-Based State: What We Lose

**Objects that JSON CAN serialize:**
- Primitives (int, float, str, bool, None)
- Lists and dicts (of serializable items)

**Objects that JSON CANNOT serialize (and dill can):**
- Functions and lambdas
- Class instances (unless they define custom serialization)
- Closures
- Generators
- File handles
- Database connections

**Impact on RLM Functionality:**

```python
# This iteration pattern BREAKS with JSON-only:

# Iteration 1:
def analyze(text):
    return len(text.split())
results = analyze(context)

# Iteration 2:
# With dill: `analyze` function is available
# With JSON: ERROR - `analyze` is not defined!
```

### 3.4 Proposed Solution: Hybrid Approach

**Strategy:** Keep state in-memory on host, pass only primitive data to container.

```python
# Modified docker_repl.py concept

def _build_exec_script_safe(code: str, proxy_port: int, initial_vars: dict) -> str:
    """Build execution script that receives initial vars as JSON."""
    code_b64 = base64.b64encode(code.encode()).decode()
    vars_json = json.dumps(initial_vars)  # Only JSON-serializable vars

    return textwrap.dedent(f'''
import sys, io, json, base64, traceback, requests

PROXY = "http://host.docker.internal:{proxy_port}"

# LLM query functions (unchanged)
def llm_query(prompt, model=None):
    # ... same as before ...

# Load initial state from JSON (NOT dill)
_locals = json.loads('{vars_json}')

# ... execute code ...

# Return state as JSON (primitives only)
def serialize_for_json(state):
    result = {{}}
    for k, v in state.items():
        if k.startswith("_"):
            continue
        try:
            json.dumps(v)  # Test JSON serializability
            result[k] = v
        except (TypeError, ValueError):
            result[k] = repr(v)  # Fallback to string repr
    return result

print(json.dumps({{
    "stdout": stdout_buf.getvalue(),
    "stderr": stderr_buf.getvalue(),
    "locals": serialize_for_json(_locals)
}}))
''')


class DockerREPL(NonIsolatedEnv):
    def __init__(self, ...):
        # Keep state on host side
        self._host_locals: dict = {}

    def execute_code(self, code: str) -> REPLResult:
        # Pass only JSON-serializable subset to container
        json_safe_vars = {
            k: v for k, v in self._host_locals.items()
            if self._is_json_safe(v)
        }

        script = _build_exec_script_safe(code, self.proxy_port, json_safe_vars)
        result = subprocess.run(
            ["docker", "exec", self.container_id, "python", "-c", script],
            capture_output=True,
            text=True,
        )

        # Update host-side state with returned values
        parsed = json.loads(result.stdout.strip().split('\n')[-1])
        self._host_locals.update(parsed.get("locals", {}))

        return REPLResult(...)

    def _is_json_safe(self, value) -> bool:
        try:
            json.dumps(value)
            return True
        except (TypeError, ValueError):
            return False
```

### 3.5 Breaking Changes and Mitigation

| Broken Pattern | Mitigation |
|----------------|------------|
| Lambda persistence | Document limitation; suggest def functions with simple closures |
| Class instances | Require `to_dict()`/`from_dict()` methods |
| Complex data structures | Encourage using primitives |

**Alternatively: Keep dill but isolate its risk**

Since dill runs INSIDE the container (not on host), the deserialization attack vector is limited:
- Attacker would need to write to `/workspace/state.dill`
- Container already can run arbitrary code
- The attack surface is the container, not the host

**Recommendation:** Accept dill in isolated containers (Docker/Modal) since code execution is already possible there. The security goal is protecting the HOST, not the container.

### 3.6 Safe Alternative: Use jsonpickle with type whitelist

```python
import jsonpickle

# Whitelist of allowed types for deserialization
ALLOWED_TYPES = {
    'builtins.list', 'builtins.dict', 'builtins.str',
    'builtins.int', 'builtins.float', 'builtins.bool',
    'builtins.NoneType', 'builtins.tuple', 'builtins.set',
}

class SafeUnpickler(jsonpickle.unpickler.Unpickler):
    def _restore_object(self, obj):
        type_name = obj.get('py/object', '')
        if type_name and type_name not in ALLOWED_TYPES:
            raise ValueError(f"Disallowed type: {type_name}")
        return super()._restore_object(obj)
```

---

## 4. Audit Logging Implementation

### 4.1 Implementation Walkthrough

**Existing Logger:** `/home/user/rlm/rlm/logger/rlm_logger.py`

The existing RLMLogger already logs to JSON-lines format. We need to:
1. Add security-relevant events
2. Ensure append-only semantics
3. Add tamper detection

### 4.2 Extended Audit Logger

```python
# /home/user/rlm/rlm/logger/audit_logger.py

import hashlib
import json
import os
import threading
from dataclasses import dataclass
from datetime import datetime
from enum import Enum
from typing import Any


class AuditEventType(Enum):
    # Session events
    SESSION_START = "session_start"
    SESSION_END = "session_end"

    # Code execution events
    CODE_SUBMITTED = "code_submitted"
    CODE_VALIDATED = "code_validated"
    CODE_REJECTED = "code_rejected"
    CODE_EXECUTED = "code_executed"
    CODE_FAILED = "code_failed"

    # Security events
    VALIDATION_BYPASS_ATTEMPT = "validation_bypass_attempt"
    BLOCKED_IMPORT = "blocked_import"
    BLOCKED_ATTRIBUTE = "blocked_attribute"
    RESOURCE_LIMIT_HIT = "resource_limit_hit"

    # LLM events
    LLM_REQUEST = "llm_request"
    LLM_RESPONSE = "llm_response"


@dataclass
class AuditEvent:
    timestamp: str
    event_type: AuditEventType
    session_id: str
    details: dict[str, Any]
    code_hash: str | None = None
    previous_hash: str | None = None  # Chain hash for tamper detection


class AuditLogger:
    """
    Append-only audit logger with hash chain for tamper detection.
    """

    def __init__(self, log_dir: str, session_id: str):
        self.log_dir = log_dir
        self.session_id = session_id
        self._lock = threading.Lock()
        self._previous_hash = "0" * 64  # Genesis hash

        os.makedirs(log_dir, exist_ok=True)

        # Use date-partitioned files
        date_str = datetime.now().strftime("%Y-%m-%d")
        self.log_file = os.path.join(log_dir, f"audit_{date_str}.jsonl")

        # Ensure append-only (platform specific)
        self._ensure_append_only()

        # Log session start
        self.log(AuditEventType.SESSION_START, {
            "environment": os.environ.get("RLM_ENVIRONMENT", "unknown"),
            "user": os.environ.get("USER", "unknown"),
        })

    def _ensure_append_only(self):
        """Make file append-only if supported."""
        # On Linux, can use chattr +a
        # For now, just open in append mode
        pass

    def _compute_hash(self, data: str) -> str:
        """Compute SHA-256 hash of data."""
        return hashlib.sha256(data.encode()).hexdigest()

    def log(
        self,
        event_type: AuditEventType,
        details: dict[str, Any],
        code: str | None = None
    ):
        """Log an audit event with hash chain."""
        with self._lock:
            event = AuditEvent(
                timestamp=datetime.now().isoformat(),
                event_type=event_type,
                session_id=self.session_id,
                details=details,
                code_hash=self._compute_hash(code) if code else None,
                previous_hash=self._previous_hash,
            )

            # Serialize event
            event_dict = {
                "timestamp": event.timestamp,
                "event_type": event.event_type.value,
                "session_id": event.session_id,
                "details": details,
                "code_hash": event.code_hash,
                "previous_hash": event.previous_hash,
            }
            event_json = json.dumps(event_dict, sort_keys=True)

            # Update hash chain
            self._previous_hash = self._compute_hash(event_json)
            event_dict["entry_hash"] = self._previous_hash

            # Write to file
            with open(self.log_file, "a") as f:
                f.write(json.dumps(event_dict) + "\n")

    def log_code_validation(
        self,
        code: str,
        result: "ValidationResult",
        execution_allowed: bool
    ):
        """Log a code validation event."""
        event_type = (
            AuditEventType.CODE_VALIDATED if result.is_safe
            else AuditEventType.CODE_REJECTED
        )

        self.log(
            event_type,
            {
                "is_safe": result.is_safe,
                "violations": result.violations,
                "execution_allowed": execution_allowed,
            },
            code=code,
        )

    def log_code_execution(
        self,
        code: str,
        result: "REPLResult",
        execution_time: float
    ):
        """Log a code execution event."""
        success = not bool(result.stderr)
        event_type = (
            AuditEventType.CODE_EXECUTED if success
            else AuditEventType.CODE_FAILED
        )

        self.log(
            event_type,
            {
                "execution_time_ms": execution_time * 1000,
                "stdout_length": len(result.stdout),
                "stderr_length": len(result.stderr),
                "has_errors": not success,
                "llm_calls_count": len(result.rlm_calls),
            },
            code=code,
        )
```

### 4.3 Integration Points

```python
# Modified /home/user/rlm/rlm/core/rlm.py

from rlm.logger.audit_logger import AuditLogger, AuditEventType
import uuid

class RLM:
    def __init__(self, ..., audit_log_dir: str | None = None):
        # ... existing init ...
        self._audit_logger = None
        if audit_log_dir:
            session_id = str(uuid.uuid4())
            self._audit_logger = AuditLogger(audit_log_dir, session_id)

    def _completion_turn(self, ...):
        # ... before code execution ...
        for code_block_str in code_block_strs:
            # Log validation
            if self._audit_logger:
                self._audit_logger.log(
                    AuditEventType.CODE_SUBMITTED,
                    {"code_length": len(code_block_str)}
                )

            code_result: REPLResult = environment.execute_code(code_block_str)

            # Log execution
            if self._audit_logger:
                self._audit_logger.log_code_execution(
                    code_block_str,
                    code_result,
                    code_result.execution_time
                )
```

### 4.4 Audit Log Format Example

```json
{"timestamp": "2026-01-04T10:30:45.123456", "event_type": "session_start", "session_id": "a1b2c3d4", "details": {"environment": "docker", "user": "claude"}, "code_hash": null, "previous_hash": "0000...0000", "entry_hash": "abc123..."}
{"timestamp": "2026-01-04T10:30:46.234567", "event_type": "code_submitted", "session_id": "a1b2c3d4", "details": {"code_length": 156}, "code_hash": "def456...", "previous_hash": "abc123...", "entry_hash": "def789..."}
{"timestamp": "2026-01-04T10:30:46.345678", "event_type": "code_validated", "session_id": "a1b2c3d4", "details": {"is_safe": true, "violations": [], "execution_allowed": true}, "code_hash": "def456...", "previous_hash": "def789...", "entry_hash": "ghi012..."}
{"timestamp": "2026-01-04T10:30:47.456789", "event_type": "code_executed", "session_id": "a1b2c3d4", "details": {"execution_time_ms": 234.5, "stdout_length": 42, "stderr_length": 0, "has_errors": false, "llm_calls_count": 1}, "code_hash": "def456...", "previous_hash": "ghi012...", "entry_hash": "jkl345..."}
```

### 4.5 Audit Log Verification Tool

```python
# /home/user/rlm/rlm/tools/verify_audit_log.py

import hashlib
import json
import sys


def verify_audit_log(log_file: str) -> bool:
    """Verify hash chain integrity of audit log."""
    expected_previous = "0" * 64  # Genesis hash
    line_num = 0

    with open(log_file, "r") as f:
        for line in f:
            line_num += 1
            entry = json.loads(line)

            # Check previous hash matches expected
            if entry["previous_hash"] != expected_previous:
                print(f"ERROR: Hash chain broken at line {line_num}")
                print(f"  Expected previous: {expected_previous}")
                print(f"  Got: {entry['previous_hash']}")
                return False

            # Verify entry hash
            entry_copy = entry.copy()
            recorded_hash = entry_copy.pop("entry_hash")
            computed_hash = hashlib.sha256(
                json.dumps(entry_copy, sort_keys=True).encode()
            ).hexdigest()

            if recorded_hash != computed_hash:
                print(f"ERROR: Entry hash mismatch at line {line_num}")
                return False

            expected_previous = recorded_hash

    print(f"OK: {line_num} entries verified")
    return True


if __name__ == "__main__":
    if len(sys.argv) != 2:
        print("Usage: python verify_audit_log.py <log_file>")
        sys.exit(1)

    success = verify_audit_log(sys.argv[1])
    sys.exit(0 if success else 1)
```

---

## 5. Summary of Issues Discovered

### Critical Issues

| ID | Issue | Severity | Component | Resolution |
|----|-------|----------|-----------|------------|
| G1 | Blocking `sys` breaks stdout capture | HIGH | AST Validator | Block specific sys attrs only |
| G2 | `__import__` in _SAFE_BUILTINS | CRITICAL | LocalREPL | Remove from builtins |
| G3 | `open` in _SAFE_BUILTINS | CRITICAL | LocalREPL | Remove or wrap with path check |
| G4 | `getattr` enables bypass | HIGH | LocalREPL | Replace with safe_getattr |
| G5 | `--network=none` breaks LLM proxy | HIGH | Docker Hardening | Use isolated network instead |
| G6 | `--read-only` breaks state persistence | MEDIUM | Docker Hardening | Use tmpfs mount |
| G7 | Dill enables state persistence | HIGH | Dill Blocking | Accept in isolated containers or use JSON |

### Implementation Conflicts with Existing Code

1. **LocalREPL _SAFE_BUILTINS** (lines 22-111): Contains security holes that must be patched before deploying AST validator.

2. **DockerREPL network architecture** (lines 101-102, 222-239): Requires either architectural change or acceptance of `--network=host`.

3. **State persistence model** (docker_repl.py:103, modal_repl.py:205): Removing dill breaks multi-iteration workflows.

---

## 6. Recommended Implementation Order

1. **Week 1: Fix LocalREPL builtins** (blocks AST validator effectiveness)
   - Remove `__import__`, wrap `open`, wrap `getattr`

2. **Week 1: Implement AST Validator** (prerequisite for safe code execution)
   - Create `/home/user/rlm/rlm/validation/code_validator.py`
   - Integrate into all environments

3. **Week 2: Docker Hardening**
   - Implement isolated network approach
   - Add resource limits and capability drops

4. **Week 2: Audit Logging**
   - Create `/home/user/rlm/rlm/logger/audit_logger.py`
   - Integrate into RLM core

5. **Week 3: Dill Decision**
   - Either: Accept dill in isolated containers (pragmatic)
   - Or: Refactor to JSON-only with documented limitations

---

## 7. Test Cases for Security Components

```python
# /home/user/rlm/tests/security/test_code_validator.py

import pytest
from rlm.validation.code_validator import ASTCodeValidator

@pytest.fixture
def validator():
    return ASTCodeValidator()

class TestBlockedImports:
    def test_blocks_os(self, validator):
        result = validator.validate("import os")
        assert not result.is_safe
        assert "Blocked import: 'os'" in result.violations[0]

    def test_blocks_subprocess(self, validator):
        result = validator.validate("import subprocess")
        assert not result.is_safe

    def test_blocks_pickle(self, validator):
        result = validator.validate("import pickle")
        assert not result.is_safe

    def test_blocks_from_import(self, validator):
        result = validator.validate("from os import system")
        assert not result.is_safe

class TestBlockedAttributes:
    def test_blocks_dunder_class(self, validator):
        result = validator.validate("x = obj.__class__")
        assert not result.is_safe
        assert "__class__" in result.violations[0]

    def test_blocks_dunder_bases(self, validator):
        result = validator.validate("x = cls.__bases__")
        assert not result.is_safe

    def test_blocks_subclasses(self, validator):
        result = validator.validate("x = object.__subclasses__()")
        assert not result.is_safe

class TestSafeCode:
    def test_allows_math(self, validator):
        result = validator.validate("x = 1 + 2\nprint(x)")
        assert result.is_safe

    def test_allows_json(self, validator):
        result = validator.validate("import json\ndata = json.loads('{}')")
        assert result.is_safe

    def test_allows_list_comprehension(self, validator):
        result = validator.validate("[x**2 for x in range(10)]")
        assert result.is_safe

class TestEdgeCases:
    def test_blocks_import_alias(self, validator):
        result = validator.validate("import os as operating_system")
        assert not result.is_safe

    def test_blocks_nested_import(self, validator):
        result = validator.validate("import os.path")
        assert not result.is_safe

    def test_syntax_error_is_unsafe(self, validator):
        result = validator.validate("def broken(")
        assert not result.is_safe
        assert "Syntax error" in result.violations[0]
```

---

## 8. Files to Create/Modify

### New Files

| Path | Purpose |
|------|---------|
| `/home/user/rlm/rlm/validation/__init__.py` | Package init |
| `/home/user/rlm/rlm/validation/code_validator.py` | AST-based validator |
| `/home/user/rlm/rlm/logger/audit_logger.py` | Audit logging |
| `/home/user/rlm/rlm/tools/verify_audit_log.py` | Log verification |
| `/home/user/rlm/tests/security/test_code_validator.py` | Validator tests |
| `/home/user/rlm/tests/security/test_audit_logger.py` | Logger tests |

### Files to Modify

| Path | Changes |
|------|---------|
| `/home/user/rlm/rlm/environments/local_repl.py` | Fix _SAFE_BUILTINS, add validator |
| `/home/user/rlm/rlm/environments/docker_repl.py` | Add hardening, network isolation |
| `/home/user/rlm/rlm/environments/modal_repl.py` | Add validator integration |
| `/home/user/rlm/rlm/core/rlm.py` | Add audit logger integration |
| `/home/user/rlm/pyproject.toml` | Add validation dependencies |

---

*End of Implementation Simulation Report*
