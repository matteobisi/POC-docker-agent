# Test journal: Docker Agent hands-on

Running log of what I actually ran on this machine while evaluating Docker Agent.
The article is written from these verified notes, not from the docs.

## Environment

- Host: MacBook (Apple Silicon), macOS.
- Docker Engine / Desktop server version: **29.6.1**
- `docker agent version`: **v1.98.0** (commit `9cd759f9`)
  - Note: this CLI is newer than the local docs snapshot in `../docker-agent/docs`.
    Some doc commands (e.g. `docker agent doctor`) do not exist in this build;
    the real command surface is captured below.
- `docker-agent` binary: `/opt/homebrew/bin/docker-agent` (Homebrew).

### Docker Model Runner

- `docker model status` → **running**, backend `llama.cpp` (metal). `mlx`, `vllm`,
  `diffusers` not installed.
- `docker model ls` (local models):
  - `qwen3` — 8.19B, IQ2_XXS/Q4_K_M, ~4.68 GiB
  - `huggingface.co/bartowski/qwen2.5-14b-instruct-gguf` — 14.77B, Q4_K_M, ~8.37 GiB
- `docker agent models` → default model `dmr/ai/qwen3:latest` (no cloud keys configured,
  so `auto` resolves to the local DMR model).

### Command surface (v1.98.0)

Core: `getting-started`, `models`, `new`, `run`, `share` (push/pull).
Advanced: `alias`, `eval`, `sandbox` (allow/deny/list network allowlist), `serve`.
`serve` subcommands: `a2a`, `acp`, `api`, `chat` (OpenAI-compatible), `mcp`.

Notable `run` flags:
- `--exec` non-interactive, `--yolo` auto-approve tools, `--json` JSON output.
- `--sandbox` / `--sbx` run the agent inside a Docker sandbox (integrates with the
  `sbx` CLI I covered in the Docker Sandboxes article).
- `-w/--worktree`, `--worktree-pr` git isolation, `--session` resume.
- `--model provider/model` override, `--dry-run` init without executing.
- Config/data dirs live under `~/.config/cagent`, `~/.cagent`, cache under
  `~/Library/Caches/cagent` (the project's internal name is still `cagent`).

---

## Tests

<!-- Each test below records: goal, exact command, observed result, verdict. -->

### Test 1 — single-agent, filesystem tool (`examples/01-single-agent.yaml`)

- Goal: read the working dir and summarize it.
- `docker agent run --dry-run examples/01-single-agent.yaml` → exit 0, "Agent initialized but will not execute." (config schema validates).
- `docker agent run --exec --yolo examples/01-single-agent.yaml "List the files ... one sentence what this folder is for."`
- Observed: agent called the `list_directory` tool, saw `.gitignore`, `NOTES.md`, `examples/`, reasoned via the think tool, answered correctly.
- Wall time: **~49s** on the local 8B qwen3 (metal). Verdict: works; latency is the local-model tax, not the tool.

### Test 2 — single-agent, shell tool + JSON output

- `docker agent run --exec --yolo --json examples/01-single-agent.yaml "Run 'uname -sm' ... report exactly what it prints."`
- Observed: agent invoked the shell tool, `uname -sm` → returned `Darwin arm64`, agent reported macOS on Apple Silicon (ARM64). Correct.
- `--json` emits a newline-delimited event stream: `agent_choice` token deltas, `message_added`, `token_usage`, `stream_stopped`.
- `token_usage` shows `"cost":0` and `"Model":"dmr/ai/qwen3"` — confirms local inference, zero token cost. Note the large `cached_input_tokens` (prompt caching working locally).
- Verdict: shell + filesystem + think toolsets all functional against a local DMR model, no API key, no network egress.

### Test 3 — `docker agent new` scaffolding

- `docker agent new --model dmr/ai/qwen3 "a commit message writer..."` in a non-TTY shell →
  `bubbletea: error opening TTY`. The generator is an interactive TUI; it needs a real
  terminal. Works when run normally in a terminal, not in a piped/CI shell. Documented, not
  scripted here.

### Test 4 — OCI distribution (`share` / registry run)

- `docker agent run --dry-run --model dmr/ai/qwen3 agentcatalog/pirate` → pulled the agent
  from the OCI registry and initialized. Exit 0.
- `docker agent run --exec --yolo --model dmr/ai/qwen3 agentcatalog/pirate "Say hello..."` →
  real run, in-character pirate reply. End-to-end: pull an agent like a container image, run
  it against a local model. Verdict: distribution works, model is overridable at run time.

### Test 5 — containerized MCP tool + persistent memory (`examples/03-feature-showcase.yaml`)

- `--dry-run` validates the `type: mcp / ref: docker:duckduckgo` toolset.
- Real run: "find the official CNCF website ... store the URL in memory."
  - The `docker:duckduckgo` MCP server ran as a container; `search` returned
    `https://www.cncf.io/` (real web result).
  - The `memory` tool called `add_memory` → "Memory added successfully with ID: ...".
  - A SQLite store was created at `examples/memory.db` (memory `path:` resolves relative to
    the config file's directory), and it is git-ignored. Verified with
    `git status --ignored` → `!! examples/memory.db`.
- Verdict: a local model orchestrated a containerized third-party tool and a persistent
  store, with no manual tool-server install and no API key. This is the integrated
  Agent + Desktop + Model Runner story in one run.

### Note — tool confirmation

- Without `--yolo`, tool calls prompt for confirmation in the TUI (security-first default).
  `--yolo` auto-approves; used above only because `--exec` is non-interactive. In real team
  use, the default (confirm) is the safe posture; `--yolo` is for trusted/sandboxed runs.

### Test 6 — multi-agent dev/devsecops team (`examples/02-multi-agent-team.yaml`)

- Topology: `lead` delegates (`transfer_task`) to `developer`, then to `security_reviewer`.
- `--dry-run` validates the three-agent config.
- Real task: "Write a Python function that reads a file whose path comes from user input...
  Get it security-reviewed before you finalize."
- Observed flow:
  1. `lead` transferred the coding task to `developer`, which wrote a `read_file_content`
     function with basic error handling but **no path validation**.
  2. `lead` transferred the code to `security_reviewer`, which flagged a **path traversal**
     vulnerability (e.g. `../../etc/passwd`) with severity and a concrete fix.
  3. `lead` synthesized the final answer: a hardened version using
     `os.path.abspath`/`normpath` confined to a base directory, plus a security summary.
- Wall time: **~5m37s** on the local 8B qwen3. The delegation chain is the cost driver;
  each hop is a separate model turn. On a bigger local model or a cloud model this collapses.
- Verdict: the declarative team actually behaved like a team. The devsecops gate caught a
  real class of bug without any orchestration code — the topology is entirely in YAML.
- Practical note: DMR runs default to `--max-iterations 20`; keep tasks scoped so the chain
  finishes inside the budget. Bump with `--max-iterations` for longer workflows.
