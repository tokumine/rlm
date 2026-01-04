# Implementation Simulation Report: Skill and Slash Command Files

**Agent:** Implementation Simulation Agent 3 of 6
**Focus:** Skill and Slash Command Implementation
**Date:** 2026-01-04

---

## Executive Summary

This report simulates the implementation of the RLM skill (`.claude/skills/rlm.md`) and slash command (`.claude/commands/rlm.md`) files. Through walkthrough testing with various user prompts, I identified **14 issues** ranging from critical guidance gaps to minor UX improvements. The master plan's proposed skill text has several problems that would lead to confusion and failed invocations.

**Key Findings:**
1. The skill text omits critical environment setup prerequisites
2. The decision framework thresholds are inconsistent
3. The slash command lacks proper argument handling syntax
4. Context file preparation examples have JSON escaping issues
5. No guidance for handling Docker not being installed

---

## 1. Step-by-Step Implementation Walkthrough

### 1.1 Creating `.claude/skills/rlm.md`

**Step 1: Directory Creation**
```bash
mkdir -p /home/user/rlm/.claude/skills
```

**Step 2: Write the Skill File**

I analyzed the master plan's proposed skill content:

```markdown
# RLM (Recursive Language Model) Skill
...
```

**Issue Discovered #1: Missing Environment Type Mapping**

The master plan skill says `--environment docker` but the actual RLM codebase uses:
```python
EnvironmentType = Literal["local", "prime", "modal"]
```

There is no "docker" environment type. The `docker_repl.py` file exists, but looking at `rlm/environments/__init__.py` would reveal what's actually registered.

Let me trace this:

**Observation:** The types.py shows `EnvironmentType = Literal["local", "prime", "modal"]` which does NOT include "docker". The master plan assumes `--environment docker` works, but this would fail with an invalid environment type error.

**Step 3: Test Basic Invocation Mentally**

If Claude Code followed the skill and ran:
```bash
python -m rlm.cli \
    --context-file /tmp/rlm_context.json \
    --output-file /tmp/rlm_results.json \
    --environment docker
```

**Result:** Error - `docker` is not a valid choice for environment.

### 1.2 Creating `.claude/commands/rlm.md`

**Step 1: Directory Creation**
```bash
mkdir -p /home/user/rlm/.claude/commands
```

**Step 2: Analyze Proposed Slash Command**

The master plan proposes:
```markdown
# RLM Analysis Command
...
$ARGUMENTS
```

**Issue Discovered #2: Unclear $ARGUMENTS Handling**

The `$ARGUMENTS` placeholder is used but:
- No examples show how arguments are passed
- No specification of what arguments are expected
- Claude Code may not know how to extract "analyze security" from `/rlm analyze security`

---

## 2. Test Scenarios with Expected Behavior

### Scenario 1: Simple Large Codebase Analysis

**User Input:**
```
Analyze my entire Python codebase for security vulnerabilities
```

**Expected Behavior (if skill is loaded):**
1. Claude Code recognizes "entire codebase" trigger phrase
2. Uses Glob to count Python files: `**/*.py`
3. Estimates total character count
4. If > 20 files or > 100K chars, suggests RLM
5. Gathers files, prepares context JSON
6. Invokes RLM CLI
7. Reads results and presents

**Actual Behavior with Current Skill:**
- **Problem #3:** The skill says "20+ files or 200K+ characters" in one place, but "20 files or > 100K chars" in the slash command. Inconsistent thresholds.
- **Problem #4:** No guidance on HOW to estimate character count efficiently without reading all files.

**Test Result:** PARTIAL PASS - Framework is correct but thresholds are inconsistent.

---

### Scenario 2: Explicit RLM Invocation

**User Input:**
```
/rlm Find all TODO comments in the codebase
```

**Expected Behavior:**
1. Slash command triggers
2. Claude gathers all files
3. Prepares context with file contents
4. Runs RLM
5. Returns findings

**Actual Behavior with Current Command:**
- **Problem #5:** The task "Find all TODO comments" is trivially doable with Grep. The skill's decision framework says to use direct processing for tasks that "require tool access (file search)". This creates conflict.
- **Problem #6:** No abort/fallback guidance if user explicitly calls `/rlm` for a task RLM shouldn't handle.

**Test Result:** FAIL - Claude would be confused about whether to honor `/rlm` or suggest Grep.

---

### Scenario 3: JSON Content with Special Characters

**User Input:**
```
Analyze all my JavaScript files that handle user input
```

**Expected Behavior:**
1. Claude gathers JS files
2. Prepares context JSON
3. Files may contain backticks, quotes, escape sequences

**Actual Behavior with Current Skill:**

The skill suggests:
```bash
cat > /tmp/rlm_context.json << 'EOF'
{
  "task": "...",
  "files": [
    {"path": "src/auth.py", "content": "...file contents..."}
  ]
}
EOF
```

- **Problem #7:** If file contents contain `EOF` literally, the heredoc breaks.
- **Problem #8:** If file contents contain unescaped newlines or special JSON characters, the JSON will be malformed.
- **Problem #9:** No guidance to use the Write tool instead of heredoc for safer file creation.

**Test Result:** FAIL - High likelihood of JSON syntax errors.

---

### Scenario 4: Docker Not Installed

**User Input:**
```
Review the entire codebase for performance issues
```

**System State:** Docker is not installed on the machine.

**Expected Behavior:**
1. Claude prepares context
2. Runs RLM with `--environment docker`
3. RLM fails with Docker error
4. Claude should gracefully handle this

**Actual Behavior:**
- **Problem #10:** The skill doesn't mention checking if Docker is available.
- **Problem #11:** No fallback to Modal is mentioned in the skill (Modal can run without local Docker).
- **Problem #12:** No error recovery guidance.

**Test Result:** FAIL - Claude would present a cryptic Docker error to user.

---

### Scenario 5: Ambiguous Request Size

**User Input:**
```
Look at my API handlers and check for proper error handling
```

**System State:** 15 Python files, 80K characters total.

**Expected Behavior:**
1. Claude assesses: 15 files < 20 threshold
2. 80K chars < 100K threshold
3. Uses direct processing

**Actual Behavior:**
- This is an edge case. The request is substantial but below thresholds.
- **Problem #13:** No guidance for borderline cases. Should Claude ask the user?
- The skill says "Suggest RLM to the user when" but doesn't say when NOT to suggest.

**Test Result:** AMBIGUOUS - Claude may make inconsistent decisions.

---

### Scenario 6: RLM CLI Doesn't Exist Yet

**User Input:**
```
/rlm Analyze all configuration files
```

**System State:** The `rlm/cli.py` file hasn't been created yet (Phase 1 not implemented).

**Expected Behavior:**
1. Command triggers
2. Claude tries to run `python -m rlm.cli`
3. ModuleNotFoundError

**Actual Behavior:**
- **Problem #14:** No skill text explains what to do if the CLI isn't installed.
- No version checking or prerequisite validation.

**Test Result:** FAIL - Confusing error with no recovery path.

---

### Scenario 7: Interactive Refinement Needed

**User Input:**
```
Refactor the authentication module to use async/await
```

**Expected Behavior:**
1. Claude recognizes this needs interactive refinement
2. Uses direct processing per decision framework
3. Makes changes iteratively

**Actual Behavior:**
- The skill correctly identifies this as a direct processing case.
- "Interactive refinement is needed" matches this scenario.

**Test Result:** PASS - Decision framework handles this correctly.

---

### Scenario 8: Cost Estimation Request

**User Input:**
```
How much would it cost to analyze my 500 file codebase with RLM?
```

**Expected Behavior:**
1. Claude estimates files and tokens
2. Calculates approximate API cost
3. Presents estimate before running

**Actual Behavior:**
- The skill mentions "Cost: Large contexts may incur significant API costs - estimate before running"
- But no formula or method is provided
- **No explicit cost estimation guidance**

**Test Result:** PARTIAL PASS - Mentioned but not actionable.

---

## 3. Issues Discovered (Comprehensive List)

### Critical Issues

| # | Issue | Impact | Location |
|---|-------|--------|----------|
| 1 | Environment type mismatch (`docker` not in EnvironmentType) | CLI invocation fails | Skill |
| 7 | Heredoc `EOF` collision in file contents | JSON corruption | Skill |
| 8 | Unescaped JSON special characters | JSON syntax error | Skill |
| 10 | No Docker availability check | Confusing errors | Skill |

### High Impact Issues

| # | Issue | Impact | Location |
|---|-------|--------|----------|
| 3 | Inconsistent thresholds (200K vs 100K) | Unpredictable decisions | Skill + Command |
| 5 | Conflict between explicit `/rlm` and decision framework | User confusion | Command |
| 9 | Should use Write tool not heredoc | Unreliable execution | Skill |
| 14 | No CLI prerequisite check | Silent failures | Skill + Command |

### Medium Impact Issues

| # | Issue | Impact | Location |
|---|-------|--------|----------|
| 2 | Unclear $ARGUMENTS handling | Command parsing issues | Command |
| 4 | No efficient size estimation method | Slow assessment | Skill |
| 6 | No abort/fallback for misuse | Poor UX | Command |
| 11 | No Modal fallback mentioned | Reduced flexibility | Skill |
| 12 | No error recovery guidance | User frustration | Skill |
| 13 | No borderline case guidance | Inconsistent behavior | Skill |

---

## 4. Improved/Corrected Skill and Command Text

### 4.1 Improved Skill File (`.claude/skills/rlm.md`)

```markdown
# RLM (Recursive Language Model) Skill

This skill enables handling of large-context tasks that exceed normal context limits
through recursive decomposition and processing.

## Prerequisites

Before using RLM, verify:

1. **RLM CLI installed:** Test with `python -c "from rlm import RLM; print('OK')"`
2. **Docker running (for local):** Test with `docker info > /dev/null 2>&1 && echo "OK"`
3. **API key set:** Verify `echo $ANTHROPIC_API_KEY | head -c 10`

If Docker is not available, use `--environment modal` instead.

## When to Consider Using RLM

**Use RLM when ALL of these apply:**
- Context exceeds 100K characters OR involves 20+ files
- Task is analytical (not requiring file writes/edits)
- User wants comprehensive, exhaustive analysis
- Direct Claude Code processing hit context limits

**Signal phrases that suggest RLM:**
- "entire codebase", "all files", "comprehensive analysis"
- "every module", "full audit", "complete review"

**Do NOT use RLM when:**
- Task requires file editing (use direct Edit tool)
- Task is simple search (use Grep/Glob)
- Interactive refinement is needed
- Task involves web research (use WebSearch)
- Context is under 50K characters AND fewer than 15 files

## How to Use RLM

### Step 1: Assess Scope

```bash
# Count files
find . -name "*.py" -type f | wc -l

# Estimate size (rough)
find . -name "*.py" -type f -exec wc -c {} + | tail -1
```

If under thresholds, use direct processing. If borderline, ask the user.

### Step 2: Prepare Context File

**IMPORTANT:** Use the Write tool to create the JSON file. Do NOT use heredocs
as they fail with special characters in file contents.

Context file structure:
```json
{
  "task": "Clear description of analysis goal",
  "context_type": "code",
  "items": [
    {
      "id": "file-001",
      "path": "src/auth.py",
      "content": "...escaped file contents..."
    }
  ]
}
```

To gather files safely:
1. Use Glob to list files: `**/*.py`
2. Use Read to get each file's contents
3. Build the JSON structure in memory
4. Use Write tool to save to `/tmp/rlm_context_TIMESTAMP.json`

### Step 3: Invoke RLM

```bash
python -m rlm.cli \
    --context-file /tmp/rlm_context.json \
    --output-file /tmp/rlm_results.json \
    --backend anthropic \
    --model claude-sonnet-4-20250514 \
    --environment modal \
    --max-iterations 30 \
    --verbose
```

**Environment options:**
- `modal` - Cloud execution (recommended, no local Docker needed)
- `local` - Local execution (requires specific setup)

**Note:** The master plan mentions `docker` but verify the actual environment
types supported by checking `rlm/core/types.py`.

### Step 4: Handle Results

1. Check exit code: `echo $?`
2. Read results: Use Read tool on `/tmp/rlm_results.json`
3. Parse the JSON response structure:
   - `status`: "success" | "partial" | "error"
   - `response`: The aggregated answer
   - `execution_time`: Seconds elapsed
   - `usage`: Token counts

### Step 5: Present to User

Format the results with:
- Summary of findings
- Categorized details (Critical/High/Medium/Low)
- File locations with line numbers
- Execution statistics and cost estimate

## Error Handling

| Error | Cause | Recovery |
|-------|-------|----------|
| `ModuleNotFoundError: rlm.cli` | CLI not installed | Run `pip install -e .` in rlm directory |
| `docker: command not found` | Docker not installed | Switch to `--environment modal` |
| `Container failed to start` | Docker daemon not running | Run `docker info` to diagnose |
| `ANTHROPIC_API_KEY not set` | Missing API key | Set environment variable |
| `Max iterations reached` | Task too complex | Increase `--max-iterations` or reduce scope |

## Cost Estimation

Before running RLM on large contexts:

1. Count total characters in context
2. Estimate iterations (typically 5-15 for analysis tasks)
3. Rough formula: `(input_chars / 4) * iterations * $0.000003` for input tokens
4. Warn user if estimated cost exceeds $1.00

## Example Workflow

```
User: "Analyze all Python files in my project for security issues"

You:
1. Run: find . -name "*.py" | wc -l  -> 45 files
2. Run: find . -name "*.py" -exec wc -c {} + | tail -1  -> 180,000 characters
3. Determine: 45 files > 20 threshold, 180K > 100K threshold -> Use RLM
4. Inform user: "This analysis involves 45 files (~180K chars). I'll use RLM
   for comprehensive analysis. Estimated time: 3-5 minutes. Proceed?"
5. If confirmed, gather files with Read tool
6. Create context JSON with Write tool
7. Run RLM CLI
8. Present structured results
```
```

### 4.2 Improved Slash Command (`.claude/commands/rlm.md`)

```markdown
# RLM Analysis Command

Invoke RLM for comprehensive analysis of large contexts.

## Usage

```
/rlm <analysis description>
```

**Examples:**
- `/rlm Find security vulnerabilities in all Python files`
- `/rlm Review the codebase for performance issues`
- `/rlm Analyze dependencies for version conflicts`

## Argument Handling

The text after `/rlm` becomes the analysis task. Parse `$ARGUMENTS` as the
task description and use it as the "task" field in the context file.

## Workflow

### 1. Validate Prerequisites

Before proceeding, verify RLM is available:

```bash
python -c "from rlm import RLM; print('RLM available')" 2>/dev/null || echo "RLM not found"
```

If RLM is not found, inform the user and provide installation instructions.

### 2. Assess Scope

Scan the workspace:

```bash
# Count relevant files
find . -name "*.py" -o -name "*.js" -o -name "*.ts" | wc -l

# Get total size
find . -name "*.py" -o -name "*.js" -o -name "*.ts" -exec wc -c {} + | tail -1
```

**Decision matrix:**
| Files | Characters | Action |
|-------|------------|--------|
| < 15 | < 50K | Suggest direct processing instead |
| 15-50 | 50K-200K | Proceed with RLM |
| > 50 | > 200K | Proceed with RLM, warn about time/cost |

### 3. Handle Inappropriate Requests

If the request is better suited for direct tools, inform the user:

```
"This task can be done more efficiently with direct tools.
For example, to find TODO comments, I can use Grep directly.
Would you like me to proceed with the simpler approach, or
do you specifically need RLM's recursive analysis?"
```

Tasks to redirect:
- Simple text search -> Grep
- File listing -> Glob
- Single file analysis -> Direct Read
- Code editing -> Edit tool
- Web research -> WebSearch

### 4. Prepare and Execute

If RLM is appropriate:

1. **Gather context:** Use Glob to list target files, Read to get contents
2. **Create context file:** Use Write tool (not heredoc) to create JSON:
   ```
   /tmp/rlm_context_<timestamp>.json
   ```
3. **Run RLM:**
   ```bash
   python -m rlm.cli \
       --context-file /tmp/rlm_context_<timestamp>.json \
       --output-file /tmp/rlm_results_<timestamp>.json \
       --environment modal \
       --verbose 2>&1
   ```
4. **Stream progress:** The `--verbose` flag outputs progress to stderr

### 5. Present Results

Structure the output:

```
================================================================================
                           RLM ANALYSIS COMPLETE
================================================================================

TASK: $ARGUMENTS

SUMMARY
-------
Files analyzed: X
Time elapsed: Xm Xs
Iterations: X

FINDINGS
--------
[Categorized findings from response]

DETAILS
-------
[Expandable details with file paths and line numbers]

================================================================================
Full results: /tmp/rlm_results_<timestamp>.json
================================================================================
```

### 6. Error Recovery

If RLM fails:

1. **Check the error type** in the output file
2. **Common fixes:**
   - Environment error: Try `--environment local` or `--environment modal`
   - Timeout: Reduce scope or increase `--max-iterations`
   - API error: Check rate limits, retry with backoff
3. **Offer alternatives:** "Would you like me to analyze a subset of files directly?"

## Notes

- Always confirm with user before analyzing > 100 files
- Default timeout is 10 minutes; warn user for larger analyses
- Results are saved to `/tmp/` and will be lost on reboot
```

---

## 5. Additional Recommendations

### 5.1 Add a Verification Script

Create `/home/user/rlm/.claude/commands/rlm-check.md`:

```markdown
# RLM Environment Check

Run this to verify RLM is properly set up.

## Checks to Perform

1. **Python RLM module:**
   ```bash
   python -c "from rlm import RLM; print('OK: RLM module')"
   ```

2. **CLI entry point:**
   ```bash
   python -m rlm.cli --help 2>/dev/null && echo "OK: CLI" || echo "MISSING: CLI"
   ```

3. **Docker (for local environment):**
   ```bash
   docker info > /dev/null 2>&1 && echo "OK: Docker" || echo "WARNING: Docker not available"
   ```

4. **API key:**
   ```bash
   [ -n "$ANTHROPIC_API_KEY" ] && echo "OK: API key set" || echo "MISSING: ANTHROPIC_API_KEY"
   ```

5. **Modal (for cloud environment):**
   ```bash
   python -c "import modal; print('OK: Modal')" 2>/dev/null || echo "WARNING: Modal not installed"
   ```

Report any missing components to the user with installation instructions.
```

### 5.2 Environment Type Investigation

The master plan assumes `docker` is a valid environment type, but `types.py` shows:
```python
EnvironmentType = Literal["local", "prime", "modal"]
```

**Action Required:** Before implementation, verify which environment type maps to DockerREPL. It appears the mapping may be in `rlm/environments/__init__.py`. If `docker` is not exposed, either:
1. Add it to the type definition and `__init__.py`
2. Update all documentation to use the correct type name

### 5.3 Skill Loading Behavior

Claude Code skills are passive guidance, not auto-loading modules. The skill file only provides instructions when Claude Code reads it. Users should be informed:

1. The skill doesn't automatically activate
2. Claude Code consults the skill when relevant tasks arise
3. Users can reference the skill with `/rlm` or natural language

---

## 6. Summary of Changes from Master Plan

| Component | Master Plan | Improved Version |
|-----------|-------------|------------------|
| Skill thresholds | 200K chars | Consistent 100K chars |
| Context creation | Heredoc | Write tool |
| Environment type | `docker` | Verify actual type, use `modal` as safe default |
| Prerequisites | None | Explicit checks before use |
| Error handling | Minimal | Comprehensive table |
| Cost estimation | Mentioned | Formula provided |
| Decision framework | Vague "when to use" | Clear decision matrix |
| Argument handling | `$ARGUMENTS` unexplained | Explicit parsing guidance |

---

## 7. Conclusion

The master plan's skill and command files provide a reasonable starting point but have several issues that would cause failures or confusion in practice. The improved versions address:

1. **Technical correctness:** Environment type mapping, JSON safety
2. **User experience:** Clear thresholds, error recovery, cost awareness
3. **Robustness:** Prerequisite checks, fallback options
4. **Completeness:** Edge cases, borderline decisions, inappropriate request handling

The simulation reveals that implementing these files requires careful attention to the actual RLM codebase (especially environment types) and Claude Code's tool capabilities (using Write instead of heredocs).

---

*End of Implementation Simulation Report*
