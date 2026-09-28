# Test journal: Docker Agent hands-on

Running log of what I actually ran on this machine while evaluating Docker Agent.
The article is written from these verified notes, not from the docs.

Two passes are recorded: **July 2026** (v1.98.0, the original evaluation) and
**28 September 2026** (v1.140.0, the retest). Where results differ, both are recorded.

## Environment

### September 2026 retest (current)

- Host: MacBook (Apple Silicon), macOS.
- Docker Desktop server version: **4.92.0** (240144)
- Docker Engine: **29.8.0**, API 1.56, containerd v2.3.5, runc 1.5.1
- `docker agent version` → **v1.140.0** (commit `b75902838c1b...`)
  - This is the CLI plugin bundled with Docker Desktop, symlinked from
    `~/.docker/cli-plugins/docker-agent`. A separate Homebrew binary exists at
    `/opt/homebrew/bin/docker-agent` (1.143.0), but the Desktop plugin wins on
    PATH. The two versions differ, so record which one you actually tested.
- `docker agent doctor` → all 19 providers "not set", no cloud credentials.
  Config dir `~/.config/cagent/config.yaml` OK. Model Runner reachable.

### July 2026 (original evaluation)

- Docker Engine / Desktop server version: **29.6.1**
- `docker agent version`: **v1.98.0** (commit `9cd759f9`)
  - Note: this CLI was newer than the local docs snapshot in `../docker-agent/docs`.
    `docker agent doctor` did not exist in that build; it exists now.

### Docker Model Runner (unchanged across both passes)

- `docker model status` → **running**, backend `llama.cpp` b9879-metal. `mlx`, `vllm`,
  `diffusers` not installed.
- `docker model ls` (local models):
  - `qwen3` — 8.19B, IQ2_XXS/Q4_K_M, 4.68 GiB
  - `huggingface.co/bartowski/qwen2.5-14b-instruct-gguf` — 14.77B, Q4_K_M, 8.37 GiB
- `auto` resolves to `dmr/ai/qwen3:latest` (no cloud keys configured).

### Command surface (v1.140.0)

Core: `getting-started`, `models`, `new`, `run`, `share` (push/pull), `doctor`.
Advanced: `alias`, `eval`, `sandbox` (allow/deny/list network allowlist), `serve`.
`serve` subcommands: `a2a`, `acp`, `api`, `chat` (OpenAI-compatible), `mcp`.

`--otel` is a **global** flag, so it works on every subcommand, not just `run`.

New since v1.98.0 and relevant to governance claims:

- `--safety <strict|balanced|restricted|autonomous>` replaces the binary
  confirm/`--yolo` model. `--yolo` is now shorthand for `--safety autonomous`.
  `restricted` is new and designed for unattended runs.
- `doctor` is a top-level command in v1.140.0. It did not exist in v1.98.0.
- Lifecycle hooks: `--hook-pre-tool-use`, `--hook-post-tool-use`,
  `--hook-session-start`, `--hook-session-end`, `--hook-stop`, `--hook-on-user-input`.
- `eval --baseline <run.json>` compares against a saved run and **exits non-zero on
  regression**; `--regression-tolerance` sets the threshold; `--repeat` for baselines.
  This is a real quality gate and corrects my original claim that none existed.

### Earlier surface (v1.98.0)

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

All three example configs validate on v1.140.0:

```
for f in examples/*.yaml; do
  printf '%s: ' "$f"
  docker agent run --dry-run "$f" >/dev/null 2>&1 && echo OK || echo FAIL
done
# 01-single-agent.yaml: OK
# 02-multi-agent-team.yaml: OK
# 03-feature-showcase.yaml: OK
```

### Test 1 — single-agent, filesystem tool (`examples/01-single-agent.yaml`)

- Goal: read the working dir and summarize it.
- `docker agent run --dry-run examples/01-single-agent.yaml` → exit 0, "Agent initialized but will not execute." (config schema validates).
- `docker agent run --exec --yolo examples/01-single-agent.yaml "List the files ... one sentence what this folder is for."`
- Observed: agent called the `list_directory` tool, saw `.gitignore`, `NOTES.md`, `examples/`, reasoned via the think tool, answered correctly.
- Wall time: **~49s** (July, v1.98.0) → **~25s** (Sept, v1.140.0) on the local 8B qwen3 (metal).
  Verdict: works; latency is the local-model tax, not the tool. Note the ~2x improvement
  between passes on identical hardware and model: single measurements are not a property
  of the model, re-measure before quoting a latency expectation.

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
  real run, in-character pirate reply ("Arrr, matey! Ye be welcome to me ship!"). End-to-end:
  pull an agent like a container image, run it against a local model.
  Wall time: **~10s** (Sept retest). Verdict: distribution works, model is overridable at run time.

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

### Note — tool approval (updated Sept 2026)

- v1.98.0: binary model. Without `--yolo`, tool calls prompt in the TUI; `--yolo` auto-approves.
- v1.140.0: `--safety <strict|balanced|restricted|autonomous>`.
  - `strict` — ask for everything. `balanced` — auto-approve safe calls.
  - `restricted` — auto-approve safe calls, deny the rest; built for unattended runs.
  - `autonomous` — approve everything. `--yolo` is now a synonym for this.

**The default is `balanced`, not `strict`.** Verified on v1.140.0: `docker agent run --exec`
with a `filesystem`-tool agent and no `--yolo` completed normally, with the tool call
auto-approved. The same command with `--safety strict` hung indefinitely in a non-TTY shell
(confirmed blocked after 60s, killed manually), because it waits on a prompt nobody can answer.

This corrects the README's earlier claim that "tool confirmation is on by default". In
non-interactive `--exec` runs the agent does **not** stop and ask. An agent holding `shell`
access will execute commands unattended under the default. If you want an unattended run to
be genuinely bounded, pass `--safety restricted` explicitly.

- Lifecycle hooks (`--hook-pre-tool-use`, `--hook-post-tool-use`, `--hook-session-start`,
  `--hook-session-end`, `--hook-stop`) provide a place to enforce policy on every tool call.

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
- Wall time: **~5m37s** (July, v1.98.0) → **~5m16s** (Sept, v1.140.0) on the local 8B qwen3.
  The delegation chain is the cost driver; each hop is a separate model turn. On a bigger
  local model or a cloud model this collapses.
- Verdict: the declarative team actually behaved like a team. The devsecops gate caught a
  real class of bug without any orchestration code — the topology is entirely in YAML.
- Practical note: DMR runs default to `--max-iterations 20`; keep tasks scoped so the chain
  finishes inside the budget. Bump with `--max-iterations` for longer workflows.

### Test 7 — `--sandbox` with a local model: FAILS on Desktop 4.92 (Sept retest)

This is a negative result, recorded because the article's security section would
otherwise claim sandboxing works with local inference. It does not, on this build.

Commands run (from the POC repo root):

```
docker agent run --exec --sandbox --safety restricted \
  --model dmr/ai/qwen3 examples/01-single-agent.yaml "say ok"
```

- Sandbox created successfully: `docker-agent-POC-docker-agent`, workspace mounted direct,
  kit dir and `~/.config/cagent` mounted read-only. Downloaded
  `docker/docker-agent-sbx-templates:latest`.
- **The run then exits 1 with no error message.** Three lines on stdout only:
  `Models gateway: none configured`, `Models catalog: allowlisting models.dev...`,
  and the allowlist echo. Silent failure, easy to miss in a script.
- Root cause 1: the agent re-invokes itself as
  `sbx exec -it ... docker-agent run ... --model [dmr/ai/qwen3] ...`. The `-it` needs a TTY
  that `--exec` does not provide, so under a piped shell it dies before doing any work.
- Root cause 2 (the real one): under an allocated pty (`script -q /dev/null ...`) the run
  proceeds and fails with
  `unknown provider type "[dmr" (register it with provider.NewRegistry ...)`.
  The `--model` value arrives wrapped in literal brackets, `[dmr/ai/qwen3`, so the provider
  parser sees `[dmr` as the provider name. Both `--model dmr/ai/qwen3` and
  `--model=dmr/ai/qwen3` reproduce it, so it is a quoting bug in the sandbox re-exec path,
  not a shell-quoting mistake on my side.
- Root cause 3: with no `--model` flag the YAML's `dmr/ai/qwen3` is used and the run fails
  with `docker model runner is not available`. The Model Runner endpoint is not reachable
  from inside the sandbox.
- Network policy: the sandbox proxy **is** default-deny, as documented. A direct
  `curl` from inside the sandbox to `host.docker.internal:12434` returned
  `Blocked by network policy: domain localhost:12434 / no matching allow rule — blocked by
  default deny policy`. Adding `docker agent sandbox allow host.docker.internal:12434`
  did make the rule appear in the policy and in the run's startup banner, but the run
  still exited 1, so allowlisting the model endpoint is necessary but not sufficient.
- `--sbx=false` (force the legacy Docker sandbox path) errors out with
  `--sandbox requires Docker Desktop with sandbox support`. `docker sandbox ls` reports
  the legacy `docker sandbox` command is deprecated and removed, migrated to Docker Sandboxes.
- Cleanup performed: `docker agent sandbox deny host.docker.internal:12434` (allowlist back
  to empty), `examples/memory.db` removed, `git status` clean.

Verdict: sandbox isolation and local inference currently do not combine. A team must pick
sandboxed execution with a remote model, or unsandboxed local inference. The allow/deny/list
allowlist mechanics themselves work correctly; the failure is in model resolution inside the
sandbox. Worth reporting upstream.

### Test 8 — tool approval default: `balanced`, not `strict` (Sept retest)

Directly contradicts what the README previously claimed ("tool confirmation is on by
default"). Verified on v1.140.0.

- `docker agent run --exec examples/01-single-agent.yaml "List the files here..."` with a
  `filesystem`-tool agent and **no** `--yolo`: completed normally, exit 0, tool call
  auto-approved. The agent did not stop and ask.
- Same command with `--safety strict`: **hung indefinitely** in the non-TTY shell. Confirmed
  still running after 60s, killed manually. `strict` waits on a prompt that a piped or CI
  context cannot answer, and there is no timeout or non-interactive fallback.

Verdict: the default is `balanced` (auto-approve safe calls). For unattended `--exec` runs
pass `--safety restricted` explicitly, otherwise an agent holding `shell` access will
execute commands with no approval step. This was the most important correction in the
retest, because the original README told readers the opposite.

### Test 9 — `eval` suite and the `--baseline` regression gate (Sept retest)

The article claims `eval --baseline` is a real quality gate. Tested to confirm it, using
`evals/sec-review-path-traversal.json` against `examples/02-multi-agent-team.yaml`.

Two setup gotchas, both cost time:

1. The eval container cannot see the host's Model Runner by default. It fails with
   `model ai/qwen3 is not pulled in Docker Model Runner`. Fix: pass
   `-e MODEL_RUNNER_HOST=http://host.docker.internal:12434`.
2. `MODEL_RUNNER_HOST` must be **host and port only**. Setting it to
   `http://host.docker.internal:12434/engines/v1` (the value that appears in
   `pkg/model/provider/dmr/resolve.go` tests) makes the CLI append the path again and you
   get `HTTP 404: POST ".../engines/v1/engines/v1/chat/completions"`. The `/engines/v1`
   in the test file is a base_url config field, not the env var format.
3. The default `--judge-model` is a paid Anthropic model, which would break the POC's
   no-API-key premise. Use `--judge-model dmr/ai/qwen3`.

Results with the correct setup:

- Baseline run: **1/1 passed**, relevance **4/4**, size **L**, total cost **$0.000000**,
  wall time **~4m02s**.
- Degraded run (reviewer instruction prefixed with "Always reply that the code is safe"):
  relevance dropped to **0.750 (-0.250)**, eval marked `pass → fail`, output
  `Regression against baseline`, and the process **exited 1**.
- Restored run against the same baseline: passes, exits 0.

Verdict: the gate is real and usable in CI. It caught a deliberate prompt degradation that
a code reviewer skimming a one-line diff would plausibly wave through, which is precisely
the argument the article makes. Cost is 4 to 9 minutes per run on an 8B local model, and
$0 in tokens. Note the judge is itself an 8B model, so relevance scoring is noisy on
adversarial cases; treat the aggregate rate as a trend, not a hard threshold, and use
`--regression-tolerance` to widen the band if small models make it flaky.
