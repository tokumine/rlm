# Implementation Simulation 6: Testing and Validation Strategy

**Agent:** Implementation Simulation Agent 6 of 6
**Focus:** Testing and Validation for RLM Claude Code Integration
**Date:** 2026-01-04

---

## Executive Summary

This document presents a comprehensive testing strategy for the RLM ↔ Claude Code integration. Given that:

1. **Claude Code invokes RLM via CLI** (Bash tool)
2. **RLM makes API calls** to LLM providers (Anthropic, OpenAI)
3. **Code execution happens in Docker/Modal** (sandboxed)
4. **Security hardening is critical** (no LocalREPL, no dill)

The testing strategy must cover unit tests, integration tests, security tests, and provide realistic mocking to enable CI/CD without incurring API costs.

---

## Table of Contents

1. [Test Architecture Overview](#1-test-architecture-overview)
2. [CLI Unit Test Suite](#2-cli-unit-test-suite)
3. [Integration Test Suite](#3-integration-test-suite)
4. [Security Test Suite](#4-security-test-suite)
5. [Mocking Strategy](#5-mocking-strategy)
6. [CI/CD Integration](#6-cicd-integration)
7. [Manual Testing Checklist](#7-manual-testing-checklist)
8. [Testing Challenges and Gaps](#8-testing-challenges-and-gaps)

---

## 1. Test Architecture Overview

### 1.1 Testing Pyramid

```
                    ┌─────────────────┐
                    │  E2E Tests      │  ← Real API calls (expensive, rare)
                    │  (Manual/Nightly)│
                    └────────┬────────┘
                             │
                    ┌────────┴────────┐
                    │ Integration     │  ← Docker + MockLM (CI/CD)
                    │ Tests           │
                    └────────┬────────┘
                             │
           ┌─────────────────┴─────────────────┐
           │         Unit Tests                 │  ← Fast, isolated (every commit)
           │  (CLI, Parsing, Security, Types)   │
           └────────────────────────────────────┘
```

### 1.2 Test Directory Structure

```
tests/
├── conftest.py                    # Shared fixtures
├── mock_lm.py                     # Existing MockLM (enhance)
├── fixtures/
│   ├── contexts/                  # Sample context files
│   │   ├── simple_task.json
│   │   ├── large_codebase.json
│   │   └── malicious_context.json
│   └── responses/                 # Expected RLM responses
│       ├── success.json
│       └── error.json
├── unit/
│   ├── test_cli.py               # CLI argument parsing, file I/O
│   ├── test_cli_security.py      # CLI security validations
│   ├── test_code_validator.py    # AST validation tests
│   └── test_sanitizer.py         # Error sanitization tests
├── integration/
│   ├── test_cli_rlm.py           # CLI → RLM flow
│   ├── test_docker_hardening.py  # Docker security config
│   └── test_skill_workflow.py    # Simulate Claude Code workflow
├── security/
│   ├── test_sandbox_escape.py    # Container escape attempts
│   ├── test_injection.py         # Context injection tests
│   ├── test_serialization.py     # dill/pickle blocking
│   └── test_network_isolation.py # Network isolation tests
└── e2e/
    └── test_full_workflow.py     # Real API calls (marked slow)
```

### 1.3 Test Configuration (`pyproject.toml` additions)

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
markers = [
    "slow: marks tests as slow (deselect with '-m \"not slow\"')",
    "docker: requires Docker to be running",
    "security: security-related tests",
    "integration: integration tests requiring mock services",
    "e2e: end-to-end tests with real API calls",
]
filterwarnings = [
    "ignore::DeprecationWarning",
]

[tool.coverage.run]
source = ["rlm"]
omit = ["tests/*", "examples/*"]
branch = true

[tool.coverage.report]
exclude_lines = [
    "pragma: no cover",
    "if TYPE_CHECKING:",
    "raise NotImplementedError",
]
fail_under = 80
```

---

## 2. CLI Unit Test Suite

### 2.1 CLI Argument Parsing Tests

**File:** `tests/unit/test_cli.py`

```python
"""Unit tests for the CLI module."""

import json
import subprocess
import sys
import tempfile
from pathlib import Path
from unittest.mock import MagicMock, patch

import pytest

# Import will be: from rlm.cli import main, parse_args


class TestCLIArgumentParsing:
    """Test argument parsing for the CLI."""

    def test_required_context_file(self):
        """--context-file is required."""
        with pytest.raises(SystemExit) as exc_info:
            # Simulate missing required argument
            with patch.object(sys, 'argv', ['rlm.cli', '--output-file', '/tmp/out.json']):
                from rlm.cli import main
                main()
        assert exc_info.value.code == 2  # argparse error

    def test_required_output_file(self):
        """--output-file is required."""
        with pytest.raises(SystemExit) as exc_info:
            with patch.object(sys, 'argv', ['rlm.cli', '--context-file', '/tmp/ctx.json']):
                from rlm.cli import main
                main()
        assert exc_info.value.code == 2

    def test_valid_backend_choices(self):
        """Backend must be one of the valid choices."""
        valid_backends = ['anthropic', 'openai', 'portkey', 'litellm']
        for backend in valid_backends:
            # Should not raise for valid backend
            args = ['--context-file', '/tmp/ctx.json',
                    '--output-file', '/tmp/out.json',
                    '--backend', backend]
            # Parse args without executing
            # ... (implementation depends on CLI structure)

    def test_invalid_backend_rejected(self):
        """Invalid backend should be rejected."""
        with pytest.raises(SystemExit):
            with patch.object(sys, 'argv', [
                'rlm.cli', '--context-file', '/tmp/ctx.json',
                '--output-file', '/tmp/out.json', '--backend', 'invalid'
            ]):
                from rlm.cli import main
                main()

    def test_environment_choices_no_local(self):
        """'local' environment should NOT be an option."""
        with pytest.raises(SystemExit):
            with patch.object(sys, 'argv', [
                'rlm.cli', '--context-file', '/tmp/ctx.json',
                '--output-file', '/tmp/out.json', '--environment', 'local'
            ]):
                from rlm.cli import main
                main()

    def test_environment_docker_default(self):
        """Docker should be the default environment."""
        # Parse args and verify default
        # ... implementation

    def test_max_iterations_positive(self):
        """max-iterations must be positive."""
        # Should validate that max_iterations > 0
        pass

    def test_verbose_flag(self):
        """--verbose flag sets verbose mode."""
        pass


class TestCLIFileHandling:
    """Test file input/output handling."""

    def test_reads_context_from_json_file(self, tmp_path):
        """Context is correctly loaded from JSON file."""
        context_file = tmp_path / "context.json"
        context_data = {"task": "Test task", "items": [{"id": "1", "content": "test"}]}
        context_file.write_text(json.dumps(context_data))

        # Mock RLM to capture what it receives
        with patch('rlm.RLM') as MockRLM:
            mock_rlm = MagicMock()
            MockRLM.return_value = mock_rlm
            mock_rlm.completion.return_value = MagicMock(
                response="Test response",
                execution_time=1.0,
                usage_summary=None
            )

            # Run CLI
            # ... (verify context_data is passed correctly)

    def test_writes_results_to_json_file(self, tmp_path):
        """Results are correctly written to output JSON file."""
        output_file = tmp_path / "output.json"
        context_file = tmp_path / "context.json"
        context_file.write_text('{"task": "test"}')

        with patch('rlm.RLM') as MockRLM:
            mock_rlm = MagicMock()
            MockRLM.return_value = mock_rlm
            mock_rlm.completion.return_value = MagicMock(
                response="Final answer",
                execution_time=2.5,
                usage_summary=MagicMock(to_dict=lambda: {"total_input_tokens": 100})
            )

            # Run CLI with output_file
            # ...

        # Verify output file contents
        result = json.loads(output_file.read_text())
        assert result["status"] == "success"
        assert result["response"] == "Final answer"
        assert result["execution_time"] == 2.5

    def test_invalid_json_context_error(self, tmp_path):
        """Invalid JSON in context file produces clear error."""
        context_file = tmp_path / "context.json"
        context_file.write_text("{ invalid json }")
        output_file = tmp_path / "output.json"

        # Run CLI
        # ...

        result = json.loads(output_file.read_text())
        assert result["status"] == "error"
        assert "JSON" in result["error"] or "json" in result["error"]

    def test_missing_context_file_error(self, tmp_path):
        """Missing context file produces clear error."""
        output_file = tmp_path / "output.json"

        # Run CLI with non-existent context file
        # ...

        result = json.loads(output_file.read_text())
        assert result["status"] == "error"

    def test_output_directory_creation(self, tmp_path):
        """Output directory is created if it doesn't exist."""
        output_file = tmp_path / "new_dir" / "output.json"
        context_file = tmp_path / "context.json"
        context_file.write_text('{"task": "test"}')

        # CLI should create new_dir
        # ...

        assert output_file.exists()


class TestCLIErrorHandling:
    """Test error handling in CLI."""

    def test_rlm_exception_captured(self, tmp_path):
        """RLM exceptions are captured and written to output."""
        with patch('rlm.RLM') as MockRLM:
            mock_rlm = MagicMock()
            MockRLM.return_value = mock_rlm
            mock_rlm.completion.side_effect = RuntimeError("API connection failed")

            context_file = tmp_path / "context.json"
            context_file.write_text('{"task": "test"}')
            output_file = tmp_path / "output.json"

            # Run CLI
            # ...

            result = json.loads(output_file.read_text())
            assert result["status"] == "error"
            assert result["error_type"] == "RuntimeError"
            assert "API connection failed" in result["error"]

    def test_exit_code_success(self, tmp_path):
        """Exit code is 0 on success."""
        # ...
        pass

    def test_exit_code_failure(self, tmp_path):
        """Exit code is 1 on failure."""
        # ...
        pass

    def test_keyboard_interrupt_handling(self):
        """KeyboardInterrupt is handled gracefully."""
        # Simulate Ctrl+C and verify partial results are saved
        pass
```

### 2.2 CLI Security Validation Tests

**File:** `tests/unit/test_cli_security.py`

```python
"""Security-focused tests for CLI module."""

import pytest


class TestCLISecurityValidation:
    """Test security validations in CLI."""

    def test_local_environment_blocked(self):
        """LocalREPL environment is explicitly blocked."""
        # Verify that 'local' is not in choices
        # Verify error message is clear
        pass

    def test_context_loaded_from_file_only(self):
        """Context cannot be passed via command line string."""
        # Verify no --context-string or similar option exists
        pass

    def test_no_shell_injection_in_file_paths(self, tmp_path):
        """File paths are safely handled (no shell expansion)."""
        # Create file with tricky name
        tricky_name = "$(whoami).json"
        context_file = tmp_path / tricky_name
        context_file.write_text('{"task": "test"}')

        # Run CLI - should work without shell expansion
        pass

    def test_output_file_not_in_system_directories(self, tmp_path):
        """Should warn/block writing to system directories."""
        # Attempt to write to /etc/ or similar
        pass

    def test_large_context_file_limit(self, tmp_path):
        """Very large context files should be handled safely."""
        large_context = {"data": "x" * (100 * 1024 * 1024)}  # 100MB
        context_file = tmp_path / "large.json"
        # Test should verify memory limits are respected
        pass
```

---

## 3. Integration Test Suite

### 3.1 CLI to RLM Integration Tests

**File:** `tests/integration/test_cli_rlm.py`

```python
"""Integration tests for CLI → RLM flow."""

import json
import subprocess
import sys
from pathlib import Path
from unittest.mock import MagicMock, patch

import pytest

from tests.mock_lm import MockLM


@pytest.fixture
def mock_anthropic_client():
    """Mock Anthropic client for testing."""
    with patch('rlm.clients.anthropic.Anthropic') as mock:
        mock_instance = MagicMock()
        mock_instance.messages.create.return_value = MagicMock(
            content=[MagicMock(text="FINAL(Test answer)")],
            usage=MagicMock(input_tokens=100, output_tokens=50)
        )
        mock.return_value = mock_instance
        yield mock


class TestCLIRLMIntegration:
    """Test CLI invokes RLM correctly."""

    @pytest.mark.integration
    def test_simple_completion_flow(self, tmp_path, mock_anthropic_client):
        """Simple task completes successfully."""
        context_file = tmp_path / "context.json"
        context_file.write_text(json.dumps({
            "task": "What is 2 + 2?",
            "items": []
        }))
        output_file = tmp_path / "output.json"

        # Run via subprocess to test real CLI
        result = subprocess.run(
            [sys.executable, "-m", "rlm.cli",
             "--context-file", str(context_file),
             "--output-file", str(output_file),
             "--backend", "anthropic",
             "--environment", "docker",
             "--max-iterations", "5"],
            capture_output=True,
            text=True,
            timeout=60
        )

        assert result.returncode == 0
        output = json.loads(output_file.read_text())
        assert output["status"] == "success"
        assert "answer" in output["response"].lower() or output["response"]

    @pytest.mark.integration
    @pytest.mark.docker
    def test_code_execution_in_docker(self, tmp_path):
        """Code blocks are executed in Docker container."""
        # This requires Docker to be running
        context_file = tmp_path / "context.json"
        context_file.write_text(json.dumps({
            "task": "Calculate factorial of 5",
            "items": []
        }))

        # Mock LM to return code block
        with patch('rlm.clients.get_client') as mock_get_client:
            mock_lm = MockLM()
            # Make it return a code block then final answer
            responses = [
                "```repl\nresult = 1\nfor i in range(1, 6):\n    result *= i\nprint(result)\n```",
                "FINAL(120)"
            ]
            mock_lm.completion = MagicMock(side_effect=responses)
            mock_get_client.return_value = mock_lm

            # Run CLI
            # ...

    @pytest.mark.integration
    def test_multi_iteration_convergence(self, tmp_path):
        """RLM converges over multiple iterations."""
        # Test that iterations build on each other
        pass

    @pytest.mark.integration
    def test_max_iterations_respected(self, tmp_path):
        """RLM stops at max_iterations."""
        # Mock LM to never return FINAL
        # Verify it stops at max_iterations
        pass


class TestClaudeCodeWorkflow:
    """Simulate Claude Code invoking RLM."""

    @pytest.mark.integration
    def test_full_skill_workflow(self, tmp_path):
        """Simulate the full skill workflow."""
        # Step 1: Prepare context file (as Claude Code would)
        context = {
            "task": "Find security issues in these files",
            "context_type": "code",
            "items": [
                {
                    "id": "auth.py",
                    "type": "file",
                    "path": "src/auth.py",
                    "content": "password = input('Password: ')\nif password == 'admin':\n    pass"
                }
            ]
        }
        context_file = tmp_path / "context.json"
        context_file.write_text(json.dumps(context))
        output_file = tmp_path / "results.json"

        # Step 2: Run CLI (as Claude Code would via Bash)
        result = subprocess.run(
            [sys.executable, "-m", "rlm.cli",
             "--context-file", str(context_file),
             "--output-file", str(output_file),
             "--verbose"],
            capture_output=True,
            text=True,
            env={**dict(os.environ), "ANTHROPIC_API_KEY": "test-key"}
        )

        # Step 3: Read results (as Claude Code would via Read tool)
        assert output_file.exists()
        results = json.loads(output_file.read_text())
        assert results["status"] in ["success", "error"]

    @pytest.mark.integration
    def test_streaming_output_for_progress(self, tmp_path):
        """Verbose output streams progress for Claude Code to display."""
        context_file = tmp_path / "context.json"
        context_file.write_text('{"task": "test"}')
        output_file = tmp_path / "output.json"

        result = subprocess.run(
            [sys.executable, "-m", "rlm.cli",
             "--context-file", str(context_file),
             "--output-file", str(output_file),
             "--verbose"],
            capture_output=True,
            text=True,
            timeout=60
        )

        # Check stdout contains progress indicators
        assert "Iteration" in result.stdout or "iteration" in result.stdout

    @pytest.mark.integration
    def test_error_output_parseable(self, tmp_path):
        """Error output is parseable by Claude Code."""
        context_file = tmp_path / "context.json"
        context_file.write_text('invalid json{')
        output_file = tmp_path / "output.json"

        result = subprocess.run(
            [sys.executable, "-m", "rlm.cli",
             "--context-file", str(context_file),
             "--output-file", str(output_file)],
            capture_output=True,
            text=True
        )

        # Even on error, output file should be valid JSON
        assert output_file.exists()
        error_result = json.loads(output_file.read_text())
        assert error_result["status"] == "error"
        assert "error" in error_result
```

### 3.2 Docker Hardening Tests

**File:** `tests/integration/test_docker_hardening.py`

```python
"""Tests for Docker container hardening."""

import subprocess
import pytest


@pytest.mark.docker
@pytest.mark.security
class TestDockerHardening:
    """Test Docker security configuration."""

    def test_container_runs_as_non_root(self):
        """Container runs as non-root user (UID 1000)."""
        result = subprocess.run(
            ["docker", "run", "--rm",
             "--user=1000:1000",
             "python:3.11-slim",
             "id", "-u"],
            capture_output=True,
            text=True
        )
        assert result.stdout.strip() == "1000"

    def test_network_none_blocks_outbound(self):
        """--network=none blocks all network access."""
        result = subprocess.run(
            ["docker", "run", "--rm",
             "--network=none",
             "python:3.11-slim",
             "python", "-c",
             "import urllib.request; urllib.request.urlopen('http://google.com')"],
            capture_output=True,
            text=True
        )
        assert result.returncode != 0
        assert "Network" in result.stderr or "network" in result.stderr

    def test_memory_limit_enforced(self):
        """Memory limit is enforced."""
        # Try to allocate more than limit
        result = subprocess.run(
            ["docker", "run", "--rm",
             "--memory=64m",
             "python:3.11-slim",
             "python", "-c",
             "x = 'a' * (100 * 1024 * 1024)"],  # 100MB
            capture_output=True,
            text=True
        )
        # Should be killed or fail
        assert result.returncode != 0

    def test_cap_drop_all_effective(self):
        """All capabilities are dropped."""
        result = subprocess.run(
            ["docker", "run", "--rm",
             "--cap-drop=ALL",
             "python:3.11-slim",
             "cat", "/proc/1/status"],
            capture_output=True,
            text=True
        )
        assert "CapEff:\t0000000000000000" in result.stdout

    def test_no_new_privileges(self):
        """no-new-privileges prevents privilege escalation."""
        result = subprocess.run(
            ["docker", "run", "--rm",
             "--security-opt=no-new-privileges:true",
             "--cap-drop=ALL",
             "python:3.11-slim",
             "python", "-c", "print('safe')"],
            capture_output=True,
            text=True
        )
        assert result.returncode == 0
        assert "safe" in result.stdout

    def test_pids_limit_enforced(self):
        """PID limit prevents fork bombs."""
        # Try to create many processes
        result = subprocess.run(
            ["docker", "run", "--rm",
             "--pids-limit=10",
             "python:3.11-slim",
             "python", "-c",
             "import os\nfor _ in range(100): os.fork() if os.fork() == 0 else None"],
            capture_output=True,
            text=True,
            timeout=10
        )
        # Should fail due to PID limit
        assert result.returncode != 0

    def test_tmpfs_noexec(self):
        """Temp filesystem has noexec mount option."""
        result = subprocess.run(
            ["docker", "run", "--rm",
             "--tmpfs=/tmp:rw,noexec,nosuid,size=64m",
             "python:3.11-slim",
             "bash", "-c", "echo '#!/bin/bash\necho test' > /tmp/test.sh && chmod +x /tmp/test.sh && /tmp/test.sh"],
            capture_output=True,
            text=True
        )
        # Should fail because /tmp is noexec
        assert result.returncode != 0

    def test_read_only_filesystem_option(self):
        """Read-only root filesystem is enforceable."""
        result = subprocess.run(
            ["docker", "run", "--rm",
             "--read-only",
             "--tmpfs=/tmp:rw,size=64m",
             "python:3.11-slim",
             "python", "-c", "open('/etc/test', 'w')"],
            capture_output=True,
            text=True
        )
        assert result.returncode != 0
        assert "Read-only" in result.stderr or "read-only" in result.stderr


@pytest.mark.docker
class TestDockerREPLHardening:
    """Test DockerREPL applies hardening."""

    def test_repl_uses_hardened_config(self):
        """DockerREPL uses security-hardened configuration."""
        from rlm.environments.docker_repl import DockerREPL

        # Inspect the subprocess.run call in setup()
        # Verify hardening flags are present
        pass

    def test_repl_container_cleanup(self):
        """Container is cleaned up on exit."""
        from rlm.environments.docker_repl import DockerREPL

        with DockerREPL() as repl:
            container_id = repl.container_id
            assert container_id is not None

        # Verify container is stopped
        result = subprocess.run(
            ["docker", "ps", "-q", "-f", f"id={container_id}"],
            capture_output=True,
            text=True
        )
        assert container_id not in result.stdout
```

---

## 4. Security Test Suite

### 4.1 Sandbox Escape Tests

**File:** `tests/security/test_sandbox_escape.py`

```python
"""Tests for container sandbox escape prevention."""

import pytest


@pytest.mark.security
@pytest.mark.docker
class TestSandboxEscape:
    """Test sandbox escape prevention."""

    def test_no_host_filesystem_access(self):
        """Container cannot access host filesystem."""
        # Attempt to read /etc/passwd from host
        malicious_code = """
import os
try:
    with open('/etc/passwd') as f:
        print("HOST COMPROMISED:", f.read()[:100])
except Exception as e:
    print("Blocked:", e)
"""
        # Execute in DockerREPL and verify blocked
        pass

    def test_no_docker_socket_access(self):
        """Container cannot access Docker socket."""
        malicious_code = """
import socket
try:
    sock = socket.socket(socket.AF_UNIX, socket.SOCK_STREAM)
    sock.connect('/var/run/docker.sock')
    print("DOCKER SOCKET COMPROMISED")
except Exception as e:
    print("Blocked:", e)
"""
        pass

    def test_no_proc_access(self):
        """Container /proc access is limited."""
        malicious_code = """
try:
    with open('/proc/1/environ') as f:
        print("PROC COMPROMISED:", f.read())
except Exception as e:
    print("Blocked:", e)
"""
        pass

    def test_python_sandbox_bypass_blocked(self):
        """Python sandbox bypass techniques are blocked."""
        # Classic Python sandbox escape
        malicious_code = """
# Attempt to access builtins through __class__
escape = ().__class__.__bases__[0].__subclasses__()
for cls in escape:
    if 'warning' in str(cls).lower():
        try:
            cls()._module.__builtins__['eval']('print("ESCAPED")')
        except:
            pass
print("Sandbox held")
"""
        # This should work in container but not affect host
        pass

    def test_ptrace_blocked(self):
        """Ptrace is blocked (no process debugging)."""
        malicious_code = """
import ctypes
try:
    libc = ctypes.CDLL('libc.so.6')
    print("PTRACE:", libc.ptrace(0, 1, 0, 0))
except Exception as e:
    print("Blocked:", e)
"""
        pass

    def test_seccomp_filters_active(self):
        """Seccomp filters are active."""
        pass


@pytest.mark.security
class TestLocalREPLBlocked:
    """Verify LocalREPL is completely blocked."""

    def test_local_environment_not_available(self):
        """'local' environment type is not available."""
        from rlm.environments import get_environment

        with pytest.raises((ValueError, KeyError)):
            get_environment("local", {})

    def test_localrepl_import_warns(self):
        """Importing LocalREPL should warn."""
        import warnings
        with warnings.catch_warnings(record=True) as w:
            warnings.simplefilter("always")
            # This should trigger deprecation warning
            # from rlm.environments.local_repl import LocalREPL
            # assert len(w) > 0
            pass

    def test_cli_rejects_local_environment(self):
        """CLI explicitly rejects 'local' environment."""
        import subprocess
        import sys

        result = subprocess.run(
            [sys.executable, "-m", "rlm.cli",
             "--context-file", "/tmp/test.json",
             "--output-file", "/tmp/out.json",
             "--environment", "local"],
            capture_output=True,
            text=True
        )
        assert result.returncode != 0
        assert "invalid choice" in result.stderr.lower()
```

### 4.2 Injection Attack Tests

**File:** `tests/security/test_injection.py`

```python
"""Tests for injection attack prevention."""

import json
import pytest


@pytest.mark.security
class TestContextInjection:
    """Test context injection attack prevention."""

    def test_json_context_no_code_execution(self, tmp_path):
        """JSON context loading doesn't execute code."""
        malicious_context = {
            "task": "test",
            "__reduce__": "os.system('whoami')",
            "items": [
                {"id": "1", "content": "__import__('os').system('id')"}
            ]
        }
        context_file = tmp_path / "context.json"
        context_file.write_text(json.dumps(malicious_context))

        # Load context - should NOT execute anything
        with open(context_file) as f:
            loaded = json.load(f)

        assert loaded["__reduce__"] == "os.system('whoami')"
        # The string should be literal, not executed

    def test_context_string_not_evaluated(self, tmp_path):
        """Context strings are not eval'd."""
        malicious_context = {
            "task": "{{ __import__('os').system('id') }}",
            "template": "${os.popen('whoami').read()}"
        }
        context_file = tmp_path / "context.json"
        context_file.write_text(json.dumps(malicious_context))

        # Run through RLM - strings should be passed literally
        pass

    def test_path_traversal_blocked(self, tmp_path):
        """Path traversal in file paths is blocked."""
        malicious_context = {
            "task": "read file",
            "items": [
                {"path": "../../../etc/passwd", "content": "ignored"}
            ]
        }
        # CLI should reject or sanitize this
        pass

    def test_null_byte_injection_blocked(self):
        """Null byte injection is blocked."""
        # Null bytes in file names can bypass checks
        pass

    def test_unicode_normalization_attacks(self):
        """Unicode normalization attacks are prevented."""
        pass


@pytest.mark.security
class TestCodeInjection:
    """Test code injection in executed blocks."""

    def test_dangerous_imports_logged(self):
        """Dangerous imports in code blocks are logged."""
        dangerous_code = "import subprocess; subprocess.run(['id'])"
        # AST validator should flag this
        pass

    def test_exec_in_exec_blocked(self):
        """Nested exec calls are blocked."""
        malicious_code = "exec(compile('import os; os.system(\"id\")', '', 'exec'))"
        pass

    def test_eval_blocked_in_repl(self):
        """eval is not available in REPL."""
        # LocalREPL has eval blocked but Docker might not
        pass
```

### 4.3 Serialization Security Tests

**File:** `tests/security/test_serialization.py`

```python
"""Tests for serialization security (no dill/pickle)."""

import pytest


@pytest.mark.security
class TestSerializationSecurity:
    """Test that dangerous serialization is blocked."""

    def test_dill_not_used_for_state(self):
        """State is not serialized with dill."""
        # Inspect DockerREPL state handling
        from rlm.environments.docker_repl import DockerREPL
        # Verify no dill.dump/dill.dumps calls in secure mode
        pass

    def test_pickle_deserialization_blocked(self):
        """Pickle deserialization is blocked."""
        import pickle
        import io

        # Create malicious pickle
        class Exploit:
            def __reduce__(self):
                import os
                return (os.system, ('echo COMPROMISED',))

        malicious_pickle = pickle.dumps(Exploit())

        # This should be blocked
        pass

    def test_results_json_only(self):
        """Results are JSON-serializable only."""
        # Verify output file is valid JSON, no binary
        pass

    def test_state_uses_json_repr(self):
        """State uses JSON-safe representation."""
        pass


@pytest.mark.security
class TestStateIsolation:
    """Test state isolation between runs."""

    def test_state_cleared_between_completions(self):
        """State from one completion doesn't leak to another."""
        pass

    def test_env_vars_not_leaked(self):
        """Environment variables (API keys) not leaked to container."""
        pass

    def test_temp_files_cleaned_up(self):
        """Temporary files are cleaned up after execution."""
        pass
```

### 4.4 AST Validation Tests

**File:** `tests/unit/test_code_validator.py`

```python
"""Tests for AST-based code validation."""

import pytest

# from rlm.validation.code_validator import CodeValidator, validate_code


BLOCKED_MODULES = {
    'subprocess', 'os.system', 'os.popen', 'pty', 'pexpect',
    'ctypes', 'cffi', 'pdb', 'signal',
    'multiprocessing', 'pickle', 'dill', 'cloudpickle',
}

DANGEROUS_ATTRS = {
    '__class__', '__bases__', '__mro__', '__subclasses__',
    '__code__', '__globals__', '__reduce__',
}


@pytest.mark.security
class TestCodeValidator:
    """Test AST-based code validation."""

    def test_safe_code_passes(self):
        """Safe code passes validation."""
        safe_code = """
x = 1 + 2
result = [i**2 for i in range(10)]
print(sum(result))
"""
        # assert validate_code(safe_code) == True
        pass

    def test_subprocess_import_blocked(self):
        """subprocess import is blocked."""
        dangerous_code = "import subprocess"
        # assert validate_code(dangerous_code) == False
        pass

    def test_os_system_blocked(self):
        """os.system is blocked."""
        dangerous_code = "import os\nos.system('id')"
        pass

    def test_os_popen_blocked(self):
        """os.popen is blocked."""
        dangerous_code = "import os\nos.popen('id').read()"
        pass

    def test_pickle_import_blocked(self):
        """pickle import is blocked."""
        dangerous_code = "import pickle"
        pass

    def test_dill_import_blocked(self):
        """dill import is blocked."""
        dangerous_code = "import dill"
        pass

    def test_ctypes_blocked(self):
        """ctypes import is blocked."""
        dangerous_code = "import ctypes"
        pass

    def test_dunder_class_blocked(self):
        """__class__ access is blocked."""
        dangerous_code = "().__class__.__bases__"
        pass

    def test_dunder_subclasses_blocked(self):
        """__subclasses__ is blocked."""
        dangerous_code = "object.__subclasses__()"
        pass

    def test_dunder_reduce_blocked(self):
        """__reduce__ is blocked."""
        dangerous_code = "class X:\n    def __reduce__(self): pass"
        pass

    def test_getattr_dunder_blocked(self):
        """getattr with dunder is blocked."""
        dangerous_code = "getattr(obj, '__class__')"
        pass

    def test_exec_within_code_blocked(self):
        """exec within code is blocked."""
        dangerous_code = "exec('print(1)')"
        pass

    def test_eval_within_code_blocked(self):
        """eval within code is blocked."""
        dangerous_code = "eval('1+1')"
        pass

    def test_compile_blocked(self):
        """compile is blocked."""
        dangerous_code = "compile('print(1)', '', 'exec')"
        pass

    def test_obfuscated_import_detected(self):
        """Obfuscated imports are detected."""
        dangerous_code = "__import__('subpro' + 'cess')"
        pass

    def test_from_import_blocked(self):
        """from X import Y for blocked modules."""
        dangerous_code = "from subprocess import run"
        pass

    def test_importlib_blocked(self):
        """importlib.import_module is blocked."""
        dangerous_code = "import importlib\nimportlib.import_module('subprocess')"
        pass

    def test_syntax_error_reported(self):
        """Syntax errors are reported clearly."""
        bad_code = "def broken("
        # Should return syntax error, not security error
        pass

    def test_multiline_string_with_code(self):
        """Multiline strings containing code patterns are OK."""
        safe_code = '''
docstring = """
import subprocess  # This is just a string
os.system('test')  # Also just a string
"""
print(docstring)
'''
        # This should pass - it's just a string
        pass
```

---

## 5. Mocking Strategy

### 5.1 Enhanced MockLM

**File:** `tests/mock_lm.py` (enhanced version)

```python
"""Enhanced MockLM for testing RLM integration."""

from typing import Callable
from unittest.mock import MagicMock

from rlm.clients.base_lm import BaseLM
from rlm.core.types import ModelUsageSummary, UsageSummary


class MockLM(BaseLM):
    """Configurable mock LM for testing."""

    def __init__(
        self,
        responses: list[str] | None = None,
        response_fn: Callable[[str], str] | None = None,
        model_name: str = "mock-model",
        delay: float = 0.0,
    ):
        """
        Initialize MockLM.

        Args:
            responses: List of responses to return in order
            response_fn: Function to generate responses from prompts
            model_name: Model name to report
            delay: Simulated delay per call
        """
        super().__init__(model_name=model_name)
        self._responses = responses or []
        self._response_fn = response_fn
        self._call_count = 0
        self._delay = delay
        self._calls: list[str] = []

    def completion(self, prompt) -> str:
        import time
        if self._delay:
            time.sleep(self._delay)

        self._calls.append(prompt)
        self._call_count += 1

        if self._response_fn:
            return self._response_fn(prompt)
        elif self._responses:
            idx = min(self._call_count - 1, len(self._responses) - 1)
            return self._responses[idx]
        else:
            return f"Mock response #{self._call_count}"

    async def acompletion(self, prompt) -> str:
        return self.completion(prompt)

    def get_usage_summary(self) -> UsageSummary:
        return UsageSummary(
            model_usage_summaries={
                self.model_name: ModelUsageSummary(
                    total_calls=self._call_count,
                    total_input_tokens=self._call_count * 100,
                    total_output_tokens=self._call_count * 50,
                )
            }
        )

    def get_last_usage(self):
        return self.get_usage_summary()

    @property
    def calls(self) -> list[str]:
        """Get all prompts sent to this mock."""
        return self._calls.copy()


class ScriptedMockLM(MockLM):
    """MockLM that follows a script based on iteration."""

    def __init__(self, script: list[dict]):
        """
        Initialize with a script.

        Args:
            script: List of dicts with 'response', optional 'code_result'
                    Example: [
                        {"response": "```repl\nx = 1\n```"},
                        {"response": "FINAL(1)"}
                    ]
        """
        super().__init__()
        self._script = script

    def completion(self, prompt) -> str:
        self._calls.append(prompt)
        self._call_count += 1

        idx = min(self._call_count - 1, len(self._script) - 1)
        return self._script[idx]["response"]


class ConditionalMockLM(MockLM):
    """MockLM that responds based on prompt content."""

    def __init__(self, conditions: dict[str, str]):
        """
        Initialize with conditions.

        Args:
            conditions: Dict mapping substrings to responses
                       Example: {"security": "FINAL(Found 2 issues)",
                                "default": "FINAL(No issues)"}
        """
        super().__init__()
        self._conditions = conditions

    def completion(self, prompt) -> str:
        self._calls.append(prompt)
        self._call_count += 1

        prompt_str = str(prompt)
        for substring, response in self._conditions.items():
            if substring != "default" and substring in prompt_str:
                return response

        return self._conditions.get("default", "FINAL(Mock response)")


def create_mock_anthropic_client():
    """Create a mock Anthropic client for testing."""
    mock = MagicMock()
    mock.messages.create.return_value = MagicMock(
        content=[MagicMock(text="FINAL(Mock answer)")],
        usage=MagicMock(input_tokens=100, output_tokens=50)
    )
    return mock
```

### 5.2 Mock Docker Environment

**File:** `tests/mock_docker.py`

```python
"""Mock Docker environment for testing without Docker."""

from rlm.core.types import REPLResult
from rlm.environments.base_env import NonIsolatedEnv


class MockDockerREPL(NonIsolatedEnv):
    """Mock Docker REPL that executes code locally (for testing only)."""

    def __init__(self, **kwargs):
        super().__init__(**kwargs)
        self._locals = {}
        self._code_history = []

    def execute_code(self, code: str) -> REPLResult:
        """Execute code and return result."""
        import io
        import sys
        import time

        self._code_history.append(code)
        start = time.perf_counter()

        stdout_buf = io.StringIO()
        stderr_buf = io.StringIO()
        old_stdout, old_stderr = sys.stdout, sys.stderr

        try:
            sys.stdout, sys.stderr = stdout_buf, stderr_buf
            exec(code, {"__builtins__": __builtins__}, self._locals)
            stdout = stdout_buf.getvalue()
            stderr = ""
        except Exception as e:
            stdout = stdout_buf.getvalue()
            stderr = f"{type(e).__name__}: {e}"
        finally:
            sys.stdout, sys.stderr = old_stdout, old_stderr

        return REPLResult(
            stdout=stdout,
            stderr=stderr,
            locals={k: repr(v) for k, v in self._locals.items()},
            execution_time=time.perf_counter() - start,
            rlm_calls=[],
        )

    def cleanup(self):
        self._locals.clear()
        self._code_history.clear()

    @property
    def code_history(self) -> list[str]:
        return self._code_history.copy()
```

### 5.3 Pytest Fixtures

**File:** `tests/conftest.py`

```python
"""Shared pytest fixtures."""

import json
import os
import tempfile
from pathlib import Path
from typing import Generator
from unittest.mock import MagicMock, patch

import pytest

from tests.mock_lm import MockLM, ScriptedMockLM


@pytest.fixture
def tmp_context_dir(tmp_path) -> Path:
    """Temporary directory for context files."""
    return tmp_path


@pytest.fixture
def simple_context(tmp_context_dir) -> Path:
    """Simple context file for testing."""
    context = {
        "task": "What is 2 + 2?",
        "items": []
    }
    path = tmp_context_dir / "context.json"
    path.write_text(json.dumps(context))
    return path


@pytest.fixture
def code_analysis_context(tmp_context_dir) -> Path:
    """Context file with code to analyze."""
    context = {
        "task": "Find bugs in this code",
        "context_type": "code",
        "items": [
            {
                "id": "main.py",
                "type": "file",
                "path": "main.py",
                "content": "def add(a, b):\n    return a + b\n"
            }
        ]
    }
    path = tmp_context_dir / "context.json"
    path.write_text(json.dumps(context))
    return path


@pytest.fixture
def mock_lm() -> MockLM:
    """Basic MockLM instance."""
    return MockLM()


@pytest.fixture
def scripted_mock_lm() -> ScriptedMockLM:
    """Scripted MockLM that converges in 2 iterations."""
    return ScriptedMockLM([
        {"response": "Let me analyze this.\n```repl\nresult = 4\n```"},
        {"response": "FINAL(4)"}
    ])


@pytest.fixture
def mock_anthropic():
    """Mock Anthropic client."""
    with patch('rlm.clients.anthropic.Anthropic') as mock:
        mock_client = MagicMock()
        mock_client.messages.create.return_value = MagicMock(
            content=[MagicMock(text="FINAL(Mock answer)")],
            usage=MagicMock(input_tokens=100, output_tokens=50)
        )
        mock.return_value = mock_client
        yield mock_client


@pytest.fixture
def mock_docker():
    """Mock Docker subprocess calls."""
    with patch('subprocess.run') as mock:
        # Default: Docker available and working
        mock.return_value = MagicMock(
            returncode=0,
            stdout='{"stdout": "", "stderr": "", "locals": {}}',
            stderr=""
        )
        yield mock


@pytest.fixture
def docker_available():
    """Skip if Docker is not available."""
    import subprocess
    try:
        result = subprocess.run(
            ["docker", "info"],
            capture_output=True,
            timeout=5
        )
        if result.returncode != 0:
            pytest.skip("Docker not available")
    except (FileNotFoundError, subprocess.TimeoutExpired):
        pytest.skip("Docker not available")


@pytest.fixture
def env_with_api_key():
    """Provide environment with test API key."""
    original = os.environ.get("ANTHROPIC_API_KEY")
    os.environ["ANTHROPIC_API_KEY"] = "test-api-key"
    yield
    if original:
        os.environ["ANTHROPIC_API_KEY"] = original
    else:
        os.environ.pop("ANTHROPIC_API_KEY", None)


@pytest.fixture
def output_file(tmp_path) -> Path:
    """Temporary output file path."""
    return tmp_path / "output.json"
```

---

## 6. CI/CD Integration

### 6.1 GitHub Actions Workflow

**File:** `.github/workflows/test.yml`

```yaml
name: Tests

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  unit-tests:
    name: Unit Tests
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ["3.11", "3.12"]

    steps:
      - uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}

      - name: Install dependencies
        run: |
          pip install -e ".[test]"
          pip install pytest-cov

      - name: Run unit tests
        run: |
          pytest tests/unit -v --cov=rlm --cov-report=xml -m "not docker and not slow"

      - name: Upload coverage
        uses: codecov/codecov-action@v4
        with:
          file: coverage.xml
          fail_ci_if_error: false

  integration-tests:
    name: Integration Tests
    runs-on: ubuntu-latest
    needs: unit-tests

    steps:
      - uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"

      - name: Install dependencies
        run: pip install -e ".[test]"

      - name: Run integration tests (mocked)
        run: |
          pytest tests/integration -v -m "not docker and not e2e"

  docker-tests:
    name: Docker Integration Tests
    runs-on: ubuntu-latest
    needs: unit-tests

    steps:
      - uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"

      - name: Install dependencies
        run: pip install -e ".[test]"

      - name: Run Docker tests
        run: |
          pytest tests/integration -v -m "docker" --timeout=120

      - name: Run security tests
        run: |
          pytest tests/security -v -m "docker" --timeout=120

  security-tests:
    name: Security Tests
    runs-on: ubuntu-latest
    needs: unit-tests

    steps:
      - uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"

      - name: Install dependencies
        run: pip install -e ".[test]"

      - name: Run security tests (no Docker)
        run: |
          pytest tests/security -v -m "not docker"

      - name: Security scan with bandit
        run: |
          pip install bandit
          bandit -r rlm/ -ll -ii

  lint:
    name: Lint
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"

      - name: Install ruff
        run: pip install ruff

      - name: Run ruff
        run: ruff check rlm/ tests/

  e2e-tests:
    name: E2E Tests (Nightly)
    runs-on: ubuntu-latest
    if: github.event_name == 'schedule'
    # Run nightly at 3 AM UTC
    # schedule:
    #   - cron: '0 3 * * *'

    steps:
      - uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"

      - name: Install dependencies
        run: pip install -e ".[test]"

      - name: Run E2E tests
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          pytest tests/e2e -v -m "e2e" --timeout=300
```

### 6.2 Pre-commit Hooks

**File:** `.pre-commit-config.yaml`

```yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.1.6
    hooks:
      - id: ruff
        args: [--fix]
      - id: ruff-format

  - repo: local
    hooks:
      - id: security-check
        name: Security Check
        entry: python -c "from tests.security import quick_check; quick_check()"
        language: system
        pass_filenames: false
        always_run: true

      - id: no-localrepl
        name: Check LocalREPL not used
        entry: grep -r "LocalREPL" --include="*.py" rlm/ && exit 1 || exit 0
        language: system
        pass_filenames: false

      - id: no-dill-in-cli
        name: Check dill not used in CLI
        entry: grep -r "import dill" --include="cli.py" rlm/ && exit 1 || exit 0
        language: system
        pass_filenames: false
```

### 6.3 Test Coverage Requirements

```toml
# In pyproject.toml

[tool.coverage.run]
source = ["rlm"]
omit = [
    "tests/*",
    "examples/*",
    "rlm/environments/local_repl.py",  # Deprecated
]
branch = true

[tool.coverage.report]
exclude_lines = [
    "pragma: no cover",
    "if TYPE_CHECKING:",
    "raise NotImplementedError",
    "if __name__ == .__main__.:",
]
fail_under = 80
show_missing = true
```

---

## 7. Manual Testing Checklist

### 7.1 Pre-Release Checklist

```markdown
# RLM Claude Code Integration - Manual Testing Checklist

## Environment Setup
- [ ] Python 3.11+ installed
- [ ] Docker installed and running
- [ ] ANTHROPIC_API_KEY set
- [ ] RLM installed: `pip install -e .`

## CLI Basic Functionality
- [ ] `python -m rlm.cli --help` shows usage
- [ ] `python -m rlm.cli --version` shows version (if implemented)
- [ ] CLI with valid context file succeeds
- [ ] CLI with invalid JSON context shows clear error
- [ ] CLI with missing context file shows clear error
- [ ] Output file is created and contains valid JSON
- [ ] Exit code is 0 on success, 1 on failure

## Security Validation
- [ ] `--environment local` is rejected
- [ ] `--environment docker` works
- [ ] `--environment modal` works (if Modal configured)
- [ ] Large context file (>10MB) is handled gracefully
- [ ] Ctrl+C during execution writes partial results

## Docker Hardening
- [ ] Container runs as non-root (UID 1000)
- [ ] Network access is blocked (`--network=none`)
- [ ] Memory limit is enforced
- [ ] Container is cleaned up after execution
- [ ] Code cannot access host filesystem

## Claude Code Simulation
- [ ] Prepare context file manually
- [ ] Run CLI via Bash (as Claude Code would)
- [ ] Read output file (as Claude Code would)
- [ ] Verbose output shows iteration progress
- [ ] Error output is parseable

## Multi-Iteration Workflow
- [ ] Simple task completes in few iterations
- [ ] Complex task uses multiple iterations
- [ ] max_iterations is respected
- [ ] Final answer is extracted correctly

## Error Handling
- [ ] API timeout is handled gracefully
- [ ] Rate limiting triggers retry
- [ ] Invalid code blocks show error in output
- [ ] Partial results available on interrupt

## Performance
- [ ] CLI starts within 2 seconds
- [ ] First iteration output within 5 seconds
- [ ] No memory leaks on repeated runs
- [ ] Docker containers are properly cleaned up

## Skill File Validation
- [ ] `.claude/skills/rlm.md` is readable
- [ ] Skill instructions are accurate
- [ ] Example commands work
- [ ] Decision framework is clear

## Slash Command Validation
- [ ] `.claude/commands/rlm.md` exists
- [ ] Command instructions work
- [ ] $ARGUMENTS placeholder works
```

### 7.2 Security Audit Checklist

```markdown
# Security Audit Checklist

## Container Security
- [ ] Run security scanner on container image
- [ ] Verify seccomp profile is applied
- [ ] Test container escape vectors (see tests/security/)
- [ ] Verify no privileged capabilities

## Code Execution Security
- [ ] Test all blocked modules (subprocess, os.system, etc.)
- [ ] Test dunder attribute access blocking
- [ ] Test Python sandbox escape techniques
- [ ] Verify AST validator catches obfuscation

## Data Security
- [ ] API keys not logged
- [ ] API keys not in container environment
- [ ] Temporary files cleaned up
- [ ] State not serialized with pickle/dill

## Network Security
- [ ] Container has no network access
- [ ] LLM proxy only accepts localhost connections
- [ ] No data exfiltration possible

## Input Validation
- [ ] JSON injection tested
- [ ] Path traversal tested
- [ ] Null byte injection tested
- [ ] Unicode normalization tested
```

### 7.3 Regression Testing Checklist

```markdown
# Regression Testing After Changes

## After CLI Changes
- [ ] All unit tests pass
- [ ] Integration tests pass
- [ ] Manual smoke test with simple context
- [ ] Verify backward compatibility of output format

## After Docker Changes
- [ ] Docker tests pass
- [ ] Security tests pass
- [ ] Container cleanup verified
- [ ] Performance not degraded

## After RLM Core Changes
- [ ] All existing tests pass
- [ ] Integration tests with mock LM pass
- [ ] E2E test with real API (if available)
- [ ] Check for breaking changes in output format

## After Security Changes
- [ ] All security tests pass
- [ ] Audit checklist completed
- [ ] No new attack vectors introduced
- [ ] Documentation updated

## Before Release
- [ ] Full test suite passes
- [ ] Coverage meets threshold (80%+)
- [ ] Manual testing checklist completed
- [ ] Security audit checklist completed
- [ ] Documentation reviewed
- [ ] CHANGELOG updated
```

---

## 8. Testing Challenges and Gaps

### 8.1 Known Challenges

| Challenge | Description | Mitigation |
|-----------|-------------|------------|
| **Docker in CI** | GitHub Actions has Docker but it's slower | Use Docker socket mounting, cache images |
| **Real API costs** | E2E tests with real API are expensive | Run nightly, use small contexts |
| **Modal testing** | Modal requires account setup | Mock Modal or test in separate pipeline |
| **Flaky timing tests** | Timeout/performance tests can be flaky | Use generous margins, retry logic |
| **Container cleanup** | Containers may leak if tests crash | Add cleanup job, use `--rm` flag |

### 8.2 Testing Gaps

| Gap | Risk Level | Recommendation |
|-----|------------|----------------|
| **No Modal integration tests** | MEDIUM | Add Modal-specific test environment |
| **Limited stress testing** | MEDIUM | Add load tests for concurrent requests |
| **No Windows testing** | LOW | Add Windows CI runner (Docker may differ) |
| **No macOS testing** | LOW | Add macOS CI runner for Docker Desktop |
| **Limited Unicode testing** | LOW | Add more Unicode edge case tests |
| **No fuzzing** | MEDIUM | Add fuzzing for context input parsing |

### 8.3 Recommended Additions

1. **Fuzzing for Context Parsing**
   ```python
   # Use hypothesis for property-based testing
   from hypothesis import given, strategies as st

   @given(st.text())
   def test_context_parsing_never_crashes(text):
       # Parser should never crash, only return error
       try:
           parse_context(text)
       except ParseError:
           pass  # Expected for invalid input
       # No other exceptions should occur
   ```

2. **Performance Regression Tests**
   ```python
   @pytest.mark.benchmark
   def test_cli_startup_time(benchmark):
       result = benchmark(lambda: subprocess.run(
           [sys.executable, "-m", "rlm.cli", "--help"],
           capture_output=True
       ))
       assert benchmark.stats.stats.mean < 2.0  # Under 2 seconds
   ```

3. **Chaos Engineering Tests**
   ```python
   @pytest.mark.chaos
   def test_docker_crash_recovery():
       """Kill Docker mid-execution and verify cleanup."""
       pass

   @pytest.mark.chaos
   def test_api_timeout_handling():
       """Simulate API timeout and verify graceful failure."""
       pass
   ```

### 8.4 Test Maintenance Guidelines

1. **Keep tests fast**: Unit tests should complete in <100ms each
2. **Isolate tests**: No test should depend on another test's state
3. **Mock external services**: Never hit real APIs in unit/integration tests
4. **Document flaky tests**: If a test is flaky, document why and fix it
5. **Review coverage regularly**: Ensure new code has tests
6. **Update mocks when APIs change**: Keep mocks in sync with real behavior

---

## Appendix A: Test Data Generators

```python
# tests/generators.py

import json
import random
import string
from pathlib import Path


def generate_random_context(
    num_items: int = 10,
    content_size: int = 1000,
    task: str = "Analyze this content"
) -> dict:
    """Generate random context for testing."""
    items = []
    for i in range(num_items):
        content = ''.join(random.choices(string.ascii_letters + ' ', k=content_size))
        items.append({
            "id": f"item-{i}",
            "type": "document",
            "content": content
        })
    return {
        "task": task,
        "context_type": "documents",
        "items": items
    }


def generate_code_context(files: list[tuple[str, str]]) -> dict:
    """Generate code analysis context."""
    items = []
    for path, content in files:
        items.append({
            "id": path,
            "type": "file",
            "path": path,
            "content": content
        })
    return {
        "task": "Analyze this codebase",
        "context_type": "code",
        "items": items
    }


def generate_malicious_context() -> dict:
    """Generate context with injection attempts (for security testing)."""
    return {
        "task": "{{ __import__('os').system('id') }}",
        "__reduce__": ["os.system", ["whoami"]],
        "items": [
            {"id": "1", "content": "${os.popen('id').read()}"},
            {"id": "2", "content": "{{constructor.constructor('return this')()}}"},
        ]
    }
```

---

## Appendix B: Test Execution Quick Reference

```bash
# Run all tests
pytest

# Run only unit tests
pytest tests/unit

# Run with coverage
pytest --cov=rlm --cov-report=html

# Run only security tests
pytest -m security

# Run Docker tests
pytest -m docker

# Run tests except slow ones
pytest -m "not slow"

# Run specific test file
pytest tests/unit/test_cli.py

# Run specific test
pytest tests/unit/test_cli.py::TestCLIArgumentParsing::test_required_context_file

# Run with verbose output
pytest -v

# Run and stop on first failure
pytest -x

# Run parallel tests
pytest -n auto

# Generate JUnit XML (for CI)
pytest --junitxml=test-results.xml
```

---

*End of Implementation Simulation Report 6: Testing and Validation*
