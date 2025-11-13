# Spec Kit - Comprehensive Codebase Architecture Overview

**Project**: GitHub Spec Kit - An open-source toolkit for Specification-Driven Development  
**Language**: Python 3.11+  
**Main Entry Point**: `/home/user/spec-kit/src/specify_cli/__init__.py` (single-file monolithic CLI)  
**Version**: 0.0.20  

---

## 1. Overall Project Structure & Architecture

### Directory Layout

```
/home/user/spec-kit/
├── .devcontainer/              # Dev container configuration
│   └── post-create.sh          # Setup script for AI agents
├── .github/
│   ├── workflows/              # CI/CD pipelines
│   │   ├── release.yml         # Release automation
│   │   ├── lint.yml            # Markdown linting
│   │   ├── docs.yml            # Documentation build
│   │   └── scripts/            # Release helper scripts
│   └── CODEOWNERS              # Code ownership
├── docs/                       # Documentation site
│   ├── index.md               # Main documentation
│   ├── installation.md        # Installation guide
│   ├── quickstart.md          # Quick start guide
│   └── docfx.json             # DocFX configuration
├── memory/
│   └── constitution.md        # Project governance template
├── scripts/
│   ├── bash/                  # POSIX shell scripts (for Linux/macOS)
│   │   ├── check-prerequisites.sh
│   │   ├── create-new-feature.sh
│   │   ├── setup-plan.sh
│   │   ├── update-agent-context.sh
│   │   └── common.sh
│   └── powershell/            # PowerShell scripts (for Windows)
│       └── [same structure as bash]
├── src/
│   └── specify_cli/
│       └── __init__.py        # Main CLI application (1,210 lines)
├── templates/                 # Project templates
│   ├── commands/              # Slash command definitions
│   │   ├── specify.md
│   │   ├── plan.md
│   │   ├── tasks.md
│   │   ├── implement.md
│   │   ├── constitution.md
│   │   ├── clarify.md
│   │   ├── analyze.md
│   │   └── checklist.md
│   ├── spec-template.md       # Feature specification template
│   ├── plan-template.md       # Implementation plan template
│   ├── tasks-template.md      # Task breakdown template
│   ├── checklist-template.md  # Quality checklist template
│   ├── agent-file-template.md # Agent context template
│   └── vscode-settings.json   # VS Code configuration
├── media/                     # Project media (images, logos)
├── pyproject.toml             # Python package configuration
├── README.md                  # Main project documentation
├── spec-driven.md             # SDD methodology guide
├── CONTRIBUTING.md            # Contribution guidelines
└── CHANGELOG.md               # Version history
```

---

## 2. Core Modules & Their Purposes

### Primary Application: `specify_cli` Module
**Location**: `/home/user/spec-kit/src/specify_cli/__init__.py`

This is a **monolithic single-file CLI application** (1,210 lines) that serves as the project bootstrapper and initialization tool. It is NOT the main Spec-Driven Development engine; rather, it initializes projects with templates and commands.

#### Module Structure:

**A. Configuration Layer**
```python
AGENT_CONFIG = {
    "claude": {...},
    "gemini": {...},
    "copilot": {...},
    "cursor-agent": {...},
    "qwen": {...},
    "opencode": {...},
    "codex": {...},
    "windsurf": {...},
    "kilocode": {...},
    "auggie": {...},
    "codebuddy": {...},
    "roo": {...},
    "q": {...},
    "amp": {...},
}
```
Maps AI assistants to their configuration (folder paths, install URLs, CLI requirements).

**B. UI/UX Components**
- `StepTracker`: Hierarchical progress tracker with status indicators (pending, running, done, error, skipped)
- `select_with_arrows()`: Interactive arrow-key navigation for menu selection
- `get_key()`: Cross-platform keyboard input handling (using `readchar`)
- `show_banner()`: ASCII art banner display with styled text

**C. Core Commands**

**Command 1: `init`** - Project Initialization
- **Purpose**: Bootstrap a new Spec-Driven Development project
- **Flow**:
  1. Validates project name or uses current directory (--here flag)
  2. Checks for required tools (git, AI agents)
  3. Prompts AI assistant selection (interactive or via --ai flag)
  4. Selects script type (sh/ps)
  5. Downloads template from GitHub releases
  6. Extracts template with proper merging
  7. Initializes git repository (if --no-git not set)
  8. Sets executable permissions on scripts
  9. Displays next steps guide

**Command 2: `check`** - Tool Verification
- **Purpose**: Verify installation of required and optional tools
- **Implementation**: Checks git, all AI agents, VS Code variants

#### Key Functions:

| Function | Purpose | Lines |
|----------|---------|-------|
| `download_template_from_github()` | Fetch latest release from GitHub API | ~110 |
| `download_and_extract_template()` | Extract and merge template files | ~150 |
| `init_git_repo()` | Initialize git with initial commit | ~35 |
| `merge_json_files()` | Deep merge JSON files (VS Code settings) | ~40 |
| `check_tool()` | Verify tool installation with special Claude handling | ~20 |
| `ensure_executable_scripts()` | Set execute permissions on .sh scripts | ~40 |
| `handle_vscode_settings()` | Merge VS Code settings | ~25 |

---

## 3. Key Technologies & Frameworks

### Direct Dependencies (pyproject.toml)
```
- typer (0.12+)          # CLI framework
- rich                   # Terminal UI/styling
- httpx[socks]          # HTTP client with SOCKS support
- platformdirs          # Cross-platform directory handling
- readchar              # Cross-platform keyboard input
- truststore (>=0.10.4) # SSL certificate management
```

### Standard Library
- `pathlib` - Path handling
- `subprocess` - Shell command execution
- `zipfile` - Template extraction
- `json` - Configuration and metadata handling
- `tempfile` - Temporary directory handling
- `os` - OS-level operations
- `shutil` - File operations
- `ssl` - SSL context management

### Build System
- **Package Manager**: `uv` (Python)
- **Build Backend**: `hatchling`
- **Installation Method**: `uv tool install` (standalone CLI tool)

---

## 4. Component Interactions & Data Flow

### Initialization Workflow (High-Level)

```
User Command
    |
    v
Banner Display
    |
    v
Argument Parsing (Typer)
    |
    v
Project Path Validation
    |
    v
Tool Verification (git, AI agent)
    |
    v
AI Assistant Selection
    ├─ Interactive (arrow keys) if no --ai flag
    └─ Direct if --ai specified
    |
    v
Script Type Selection
    ├─ Interactive if TTY
    └─ Platform default (ps on Windows, sh on Unix)
    |
    v
GitHub API Call
    ├─ Fetch latest release metadata
    ├─ Find matching template asset
    └─ Retrieve asset URL & metadata
    |
    v
Template Download (with progress bar)
    ├─ Stream download with progress tracking
    └─ Verify file integrity
    |
    v
Template Extraction
    ├─ Extract to temp location (if --here)
    ├─ Flatten nested directory structure
    ├─ Merge with existing files
    └─ Special handling for .vscode/settings.json (deep merge)
    |
    v
Script Permission Setup
    └─ Set +x on .sh files (Unix only)
    |
    v
Git Initialization
    ├─ `git init`
    ├─ `git add .`
    └─ `git commit -m "Initial commit from Specify template"`
    |
    v
Display Next Steps
    └─ Show available slash commands and workflow
```

### File Download & Extraction Flow

```
HTTP Client (httpx)
    |
    v
GitHub API (api.github.com/repos/github/spec-kit/releases/latest)
    ├─ Authenticated if GH_TOKEN/GITHUB_TOKEN env vars set
    └─ SSL/TLS with truststore validation
    |
    v
Asset Matching
    └─ Pattern: spec-kit-template-{agent}-{script_type}.zip
    |
    v
Streaming Download
    ├─ 8192 byte chunks
    ├─ Progress tracking (if no tracker provided)
    └─ File size validation (Content-Length header)
    |
    v
ZIP Extraction (zipfile)
    ├─ To project directory OR
    ├─ To temp directory (if merging into existing)
    └─ Directory flattening if single nested dir
    |
    v
File Merging Strategy
    ├─ Directories: Recursive merge if exists
    ├─ JSON files (.vscode/settings.json): Deep merge
    └─ Other files: Copy with overwrite
    |
    v
Cleanup
    └─ Delete downloaded ZIP file
```

---

## 5. Main Application Flow

### Entry Point: `main()` function (line 1205)

```python
def main():
    app()  # Typer CLI app invocation
```

### Typer CLI Structure

```
specify [COMMAND] [OPTIONS] [ARGUMENTS]

Commands:
  init                    Initialize new Specify project
  check                   Check installed tools

Global Options:
  --help, -h             Show help message
```

### Interactive Flows

**User selects AI assistant** (if no --ai flag):
```
Console output: Menu panel with arrow key controls
User input: ↑/↓ to navigate, Enter to select, Esc to cancel
Live update: Rich Live display auto-refreshes on key press
Output: Selected agent key (string)
```

**User selects script type** (if TTY and no --script flag):
```
Options: "sh" or "ps"
Default: "ps" on Windows, "sh" on Unix
Interactive: Arrow-key selection (same mechanism as AI assistant)
```

---

## 6. Configuration & Build Setup

### Package Configuration: `pyproject.toml`
```toml
[project]
name = "specify-cli"
version = "0.0.20"
requires-python = ">=3.11"

[project.scripts]
specify = "specify_cli:main"

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[tool.hatch.build.targets.wheel]
packages = ["src/specify_cli"]
```

**Key Points**:
- Single entry point: `specify` command
- Hatchling build backend
- Python 3.11+ requirement
- Single module source in `src/specify_cli`

### Build & Release Workflow

**GitHub Actions Pipelines**:

1. **`lint.yml`** - Markdown linting
   - Trigger: Push to main, all PRs
   - Tool: `markdownlint-cli2`
   - Target: All `.md` files

2. **`release.yml`** - Automated release creation
   - Trigger: Push to main (templates/scripts changes)
   - Steps:
     1. Detect version bump from latest tag
     2. Create template packages for all agent/script combinations
     3. Generate release notes
     4. Create GitHub Release
     5. Update pyproject.toml version
   - Output: Multiple `.zip` files for each agent/script variant

3. **`docs.yml`** - Documentation site generation
   - Tool: DocFX
   - Output: GitHub Pages site

### Template Release Process

**Script**: `.github/workflows/scripts/create-release-packages.sh`

Generates template variants:
```
For each agent in: claude, gemini, copilot, cursor-agent, qwen, opencode, 
                   windsurf, codex, amp
  For each script type in: sh, ps
    Create: spec-kit-template-{agent}-{script_type}.zip
      Contains:
      - .specify/scripts/ (bash or powershell scripts)
      - .specify/templates/ (command templates)
      - .specify/memory/ (constitution template)
      - .{agent}/ (agent-specific files like CLAUDE.md)
      - Other project files
```

**Command Template Transformation**:
1. Read `.md` template from `templates/commands/`
2. Extract YAML frontmatter (description, script commands)
3. Replace placeholders:
   - `{SCRIPT}` → actual script command
   - `{AGENT_SCRIPT}` → agent-specific script command
   - `{ARGS}` → argument format
   - `__AGENT__` → agent name
   - Path prefixes → `.specify/` prefix
4. Generate format-specific output:
   - `.md` for GitHub
   - `.toml` for Claude Code
   - `.prompt.md` for other agents

---

## 7. Testing Infrastructure

### Test Coverage

**No traditional unit tests found in the codebase.** Testing strategy:
- Integration testing via actual template downloads and extraction
- Manual testing through CI/CD pipeline execution
- Markdown linting (markdownlint-cli2) ensures template consistency

### CI/CD Testing Approach

**Integration tests (implicit in workflows)**:
1. Template creation test: Can templates be created for all agent/script combos?
2. Release test: Can artifacts be generated and uploaded to GitHub?
3. Installation test: Can projects be initialized with generated templates?

**Quality gates**:
- Markdown linting passes
- Release artifact generation succeeds
- GitHub Release creation succeeds

---

## 8. Notable Architectural Patterns & Design Decisions

### A. Single-File Monolithic Design

**Pattern**: Monolithic vs. Modular
- **Why**: Easier distribution as standalone CLI tool
- **Benefit**: Single `uv tool install` command, no dependency tree complexity
- **Trade-off**: 1,210 lines in single file (manageable, clear intent)

### B. Progressive Disclosure UI

**Pattern**: Interactive CLI with fallback defaults
- **Implementation**:
  - AI agent selection: Interactive menu if no --ai flag
  - Script type: Platform default + interactive option if TTY
  - Tool checks: Show what's available with visual indicators
- **Benefit**: Accessible for both scripted and interactive usage

### C. Template-as-Artifact

**Pattern**: Release templates as distributable assets
- **How**: GitHub releases contain multiple template `.zip` files
- **Why**: Different agents/environments need different configurations
- **Generator**: Bash script transforms templates to agent-specific formats

### D. Git-First Workflow Integration

**Pattern**: Initialize git repository as final step
- **Automatic**: Unless --no-git flag
- **Initial commit**: "Initial commit from Specify template"
- **Benefit**: Projects immediately ready for CI/CD and version control

### E. Cross-Platform Support

**Pattern**: Agent and script variant selection
- **Windows**: PowerShell scripts by default, .ps extension
- **Unix/macOS**: POSIX shell scripts by default, .sh extension
- **Runtime**: Detect via `os.name` (nt vs others) and `sys.platform`

### F. SSL/TLS Management

**Pattern**: Truststore-based certificate validation
```python
import truststore
ssl_context = truststore.SSLContext(ssl.PROTOCOL_TLS_CLIENT)
client = httpx.Client(verify=ssl_context)
```
- **Benefit**: Respects system certificate store, handles corporate proxies
- **Option**: `--skip-tls` flag for development/testing (not recommended)

### G. Merge Strategy for Templates

**Pattern**: Smart merging when initializing in existing directory
- **Strategy**:
  - Directories: Recursive merge
  - `.vscode/settings.json`: Deep merge (preserve existing settings)
  - Other files: Overwrite with template
- **Use Case**: Add Spec Kit to existing projects without losing configuration

### H. Agent Tool Verification

**Pattern**: Special handling for Claude local installation
```python
CLAUDE_LOCAL_PATH = Path.home() / ".claude" / "local" / "claude"
# Prioritize this path over system PATH
```
- **Why**: Claude's `migrate-installer` command moves executable to non-PATH location
- **Benefit**: Detects migrated installations that `shutil.which()` would miss

### I. Step Tracking & Live UI

**Pattern**: Live progress tracking with hierarchical status
- **Implementation**: `StepTracker` class with `Rich.Live` display
- **Status states**: pending, running, done, error, skipped
- **Visual indicators**:
  - `[green]●[/green]` = done
  - `[cyan]○[/cyan]` = running
  - `[green dim]○[/green dim]` = pending
  - `[red]●[/red]` = error
  - `[yellow]○[/yellow]` = skipped
- **Benefit**: User sees progress without verbose output

---

## 9. External Systems & Integrations

### GitHub API Integration

**Endpoint**: `GET /repos/github/spec-kit/releases/latest`
```python
headers = {"Authorization": f"Bearer {token}"} if token else {}
response = client.get(
    "https://api.github.com/repos/github/spec-kit/releases/latest",
    timeout=30,
    follow_redirects=True,
    headers=_github_auth_headers(github_token),
)
```

**Authentication**:
- `--github-token` CLI flag (takes precedence)
- `GH_TOKEN` environment variable
- `GITHUB_TOKEN` environment variable
- Anonymous if none provided

**Rate Limiting**: Default 60 req/hour for anonymous, 5,000 for authenticated

### Agent System Integration

**Integration Points**:
1. **Slash Commands**: Templates contain `.md` files defining commands
   - Stored in `.{agent}/` directory
   - Formatted for agent's specific syntax (TOML for Claude, `.md` for others)
   - Execute scripts via `scripts/` directory

2. **Development Guidelines**: `CLAUDE.md` auto-generated
   - Updated from all feature plans in a project
   - Lists active technologies, project structure, commands
   - Regenerated with each feature plan update

### Operating System Integration

**Path Handling**: 
- `platformdirs` for cross-platform directories
- `Path` from `pathlib` for abstraction

**Shell Script Execution**:
- Bash on Linux/macOS
- PowerShell on Windows
- Fallback to detect via environment

**Permissions**:
- Unix: Set executable bit on `.sh` files (0o755 or with read bits)
- Windows: No-op (PowerShell doesn't require)

---

## 10. Data Structures & Key Objects

### StepTracker Class

```python
class StepTracker:
    steps: list[dict]  # {key, label, status, detail}
    status_order: dict # Order for sorting
    
    Methods:
    - add(key, label) → pending
    - start(key, detail?) → running
    - complete(key, detail?) → done
    - error(key, detail?) → error
    - skip(key, detail?) → skipped
    - render() → Rich Tree
```

### Agent Configuration

```python
AGENT_CONFIG[agent_key] = {
    "name": "Display Name",
    "folder": ".agent-folder/",
    "install_url": "https://...",
    "requires_cli": bool,
}
```

### Template Metadata

```python
metadata = {
    "filename": str,
    "size": int,
    "release": str,  # tag_name
    "asset_url": str,
}
```

---

## 11. Error Handling & Edge Cases

### Error Scenarios Handled

1. **Missing required tools**:
   - `git` not found → Skip git initialization (warn user)
   - AI agent CLI not found → Error with install link (unless --ignore-agent-tools)

2. **Network failures**:
   - GitHub API unreachable → Caught, displayed in panel, exit(1)
   - Download interrupted → Caught, temp file cleaned up, exit(1)

3. **File system conflicts**:
   - Directory exists (non --here) → Error panel, exit(1)
   - Template merge conflicts → Handled per file type
   - Permission denied → Tracked and reported, non-fatal

4. **Invalid input**:
   - Unknown AI agent → Error with list of valid agents
   - Invalid script type → Error with valid options
   - Missing feature description → Error message

5. **Git failures**:
   - `git init` fails → Caught, error logged, project continues
   - Already a repo → Detected, skip initialization
   - Credential issues → Subprocess error propagated

### Resilience Features

- **Cleanup on failure**: `project_path` removed if not `--here`
- **Transient UI**: `Live` display cleared after completion
- **Logging**: Debug mode with `--debug` flag
- **User confirmation**: Warns before merging into non-empty directory

---

## 12. Key Data Flow Examples

### Example 1: Basic Project Initialization

```
specify init my-project --ai claude --script sh
    ↓
validate arguments
    ↓
check if my-project exists (fails if yes)
    ↓
create StepTracker
    ↓
download_template_from_github("claude", script_type="sh")
    → GitHub API call
    → Find spec-kit-template-claude-sh.zip
    → Stream download with progress
    → Return (zip_path, metadata)
    ↓
download_and_extract_template()
    → Create my-project/
    → Extract ZIP to my-project/
    → Flatten if nested
    ↓
ensure_executable_scripts()
    → chmod +x on .specify/scripts/*.sh
    ↓
init_git_repo()
    → git init
    → git add .
    → git commit -m "Initial commit from Specify template"
    ↓
Display success panel + next steps
```

### Example 2: Interactive Template Merging

```
specify init . --ai copilot --here
    ↓
detect current dir is not empty (warn user)
    ↓
prompt "Do you want to continue?"
    ↓
download_and_extract_template(..., is_current_dir=True)
    → Extract to temp directory
    → For each file in temp:
       - If directory exists:
          - Merge recursively
          - Special case: .vscode/settings.json → deep merge JSON
       - Else: Copy normally
    → Delete temp directory
    ↓
Project files merged with preserved settings
```

---

## 13. Performance Characteristics

### Timing Breakdown (Typical)

- **AI agent selection**: <1 second (interactive)
- **Script type selection**: <1 second (interactive)
- **GitHub API call**: 1-3 seconds
- **Download**: Varies by speed (50MB template ~10-30 seconds)
- **Extraction**: ~2-5 seconds
- **Git initialization**: ~2-5 seconds
- **Total**: ~20-50 seconds for typical usage

### Resource Usage

- **Memory**: <50 MB (streaming download prevents buffering entire file)
- **Disk**: Temporary space = downloaded file size + extraction overhead
- **Network**: HTTPS with proper connection pooling and streaming

### Scalability

- Single-threaded design (suitable for CLI tool)
- No parallel operations needed
- Synchronous subprocess execution (blocking but appropriate)

---

## 14. Security Considerations

### 1. SSL/TLS Validation

```python
ssl_context = truststore.SSLContext(ssl.PROTOCOL_TLS_CLIENT)
client = httpx.Client(verify=ssl_context)
```
- Uses system certificate store via `truststore`
- Prevents MITM attacks
- Respects corporate proxy certificates

### 2. GitHub Token Handling

```python
def _github_token(cli_token: str | None = None) -> str | None:
    return ((cli_token or os.getenv("GH_TOKEN") 
            or os.getenv("GITHUB_TOKEN") or "").strip()) or None
```
- No token logging
- Strips whitespace to handle environment variable issues
- Token only sent in Authorization header

### 3. File Operations

- No arbitrary code execution (templates are data, not executable)
- ZIP extraction validated (no path traversal exploitation expected with Python zipfile)
- Permissions set explicitly (not inherited from ZIP metadata)

### 4. Agent Configuration Security

**Note in code**:
> "Some agents may store credentials, auth tokens, or other identifying 
> and private artifacts in the agent folder within your project.
> Consider adding {agent_folder} to .gitignore to prevent 
> accidental credential leakage."

---

## 15. Development Workflow for Contributors

### Prerequisites

```bash
# Install UV (Python package manager)
uv tool install uv

# Install specify-cli from source
uv tool install --from /home/user/spec-kit specify-cli
```

### Testing Changes

```bash
# Local testing
python -m specify_cli init test-project --ai claude

# With local installation
uv pip install -e .
specify init test-project --ai claude
```

### Linting & Quality

```bash
# Markdown linting (automated in CI)
markdownlint-cli2 **/*.md

# Version update (automated in release)
# Manual: Edit pyproject.toml version field
```

---

## 16. Deployment & Distribution

### Installation Methods

**1. Persistent installation** (recommended):
```bash
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git
```

**2. One-time usage**:
```bash
uvx --from git+https://github.com/github/spec-kit.git specify init PROJECT_NAME
```

**3. Local development**:
```bash
uv tool install --from /local/path specify-cli
```

### Release Artifacts

Generated by `.github/workflows/scripts/create-release-packages.sh`:
```
spec-kit-template-claude-sh.zip
spec-kit-template-claude-ps.zip
spec-kit-template-gemini-sh.zip
spec-kit-template-gemini-ps.zip
[...14 more combinations...]
```

Each archive contains:
- `.specify/scripts/` (agent-specific shell scripts)
- `.specify/templates/` (command templates)
- `.specify/memory/` (constitution template)
- `.{agent}/` (agent-specific context like CLAUDE.md)
- `.github/` (GitHub Actions templates)
- `.vscode/` (VS Code settings)
- `pyproject.toml`, `package.json`, etc. (project files)

---

## 17. Key Architectural Insights

### 1. Bootstrap vs. Runtime

**This CLI is a BOOTSTRAP tool, not the SDD engine**:
- ✅ Creates project structure
- ✅ Initializes git repository
- ✅ Downloads templates
- ✅ Sets up agent integration

**The actual SDD execution happens via slash commands** (after bootstrap):
- `/speckit.constitution` - Define project principles
- `/speckit.specify` - Create feature specifications
- `/speckit.plan` - Generate implementation plans
- `/speckit.tasks` - Create task breakdowns
- `/speckit.implement` - Execute implementation

### 2. Template-Driven Architecture

All complexity is encoded in **templates**, not in the CLI:
- `spec-template.md` - Defines what a feature spec must contain
- `plan-template.md` - Defines what an implementation plan needs
- `command templates` - Define how each slash command should behave
- AI agents fill these templates with AI-generated content

**CLI simply**:
1. Distributes these templates
2. Ensures project structure exists
3. Initializes version control

### 3. AI-First Design Philosophy

```
Traditional: Code → Documentation
SDD: Specification → Implementation Plan → Code
Spec Kit: Provides templates + tools → AI fills templates
```

The CLI enables the workflow but the **specification templates** are the real innovation.

### 4. Multi-Agent Abstraction

Rather than vendor lock-in, Spec Kit abstracts away agent differences:
- Each agent has its own folder (`.claude/`, `.gemini/`, etc.)
- Commands customized per agent (YAML frontmatter with agent_scripts)
- Same workflow works for Claude, Gemini, Copilot, etc.

---

## Summary

Spec Kit is a **specification-driven development toolkit** with two main components:

1. **`specify-cli`** (this codebase): Project initialization and template distribution
   - Single-file Python CLI (~1,200 lines)
   - Downloads templates from GitHub releases
   - Sets up project structure and git repos
   - Supports 14+ AI agents
   - Cross-platform (Windows, macOS, Linux)

2. **Specification Templates** (distributed as ZIPs):
   - Feature specification template
   - Implementation plan template
   - Task breakdown template
   - Slash command definitions (specify, plan, tasks, implement, etc.)
   - Agent-specific context files

The architecture prioritizes **simplicity** (single-file CLI), **extensibility** (template-based), and **portability** (works with any AI agent that supports slash commands).

