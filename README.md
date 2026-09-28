# POC: Docker Agent, local-first

A small, verified proof-of-concept that runs [Docker Agent](https://docs.docker.com/ai/docker-agent/)
entirely on a local model through **Docker Model Runner**: no API keys, no per-token cost,
and no prompts leaving the machine. It is the companion material for the msbiro.net article
on Docker Agent as an integrated developer solution.

The point of this repository is narrow and practical: show that an AI agent, and even a small
team of agents, can be described as **declarative, versionable YAML** and run locally. Every
example here was executed on a MacBook (Apple Silicon) before being committed; see
[`NOTES.md`](./NOTES.md) for the exact commands, timings, and observed output.

## Why this matters for a team

An `agent.yaml` is a reviewable artifact. It diffs cleanly, lives next to the code it works
on, and goes through the same pull-request process as everything else. Changing a model,
tightening a security reviewer's instructions, or adding a tool is a one-line change a
colleague can read and approve. That is the difference between "someone's local script" and a
shared capability a dev or devsecops team can own.

## Prerequisites

- **Docker Desktop** with **Docker Model Runner** enabled (Settings > AI).
- The `docker agent` CLI. Verify with `docker agent version`.

  > Tested against **Docker Desktop 4.92.0**, **Docker Engine 29.8.0**, and **Docker Agent
  > v1.140.0**. An earlier pass used v1.98.0. The project moves fast; check
  > `docker agent version` and re-read [`NOTES.md`](./NOTES.md) if the commands behave
  > differently than documented here.
- At least one local model pulled, for example:

  ```bash
  docker model pull ai/qwen3
  docker model ls
  ```

- Confirm Model Runner is up:

  ```bash
  docker model status
  docker agent models   # should show a dmr/... model as default
  ```

No cloud API key is required. When no cloud credentials are configured, `docker agent`
auto-selects a locally pulled Docker Model Runner model.

Check what it resolved, and confirm the environment, at any time:

```bash
docker agent doctor
```

## Examples

| File | What it shows |
| --- | --- |
| [`examples/01-single-agent.yaml`](./examples/01-single-agent.yaml) | A single local coding assistant with `filesystem`, `shell`, and `think` tools. |
| [`examples/02-multi-agent-team.yaml`](./examples/02-multi-agent-team.yaml) | A dev/devsecops team: a `lead` delegates to a `developer` and a `security_reviewer`. |
| [`examples/03-feature-showcase.yaml`](./examples/03-feature-showcase.yaml) | Local model + persistent `memory` + a containerized MCP tool (DuckDuckGo web search). |

### 1. Single agent

```bash
# Interactive TUI
docker agent run examples/01-single-agent.yaml

# One-shot, non-interactive
docker agent run --exec examples/01-single-agent.yaml \
  "List the files here and tell me in one sentence what this folder is for."
```

Expected: the agent calls the filesystem tool, lists `.gitignore`, `NOTES.md`, and
`examples/`, and summarizes the folder. On a small local model expect roughly a minute of
latency; that is the model, not the tooling.

### 2. Multi-agent dev/devsecops team

```bash
docker agent run --exec examples/02-multi-agent-team.yaml \
  "Write a Python function that reads a file whose path comes from user input and returns its text. Get it security-reviewed before you finalize."
```

Expected: the `lead` delegates the code to the `developer`, sends it to the
`security_reviewer`, which flags a **path traversal** vulnerability, and the `lead` returns a
hardened version with a short security summary. The whole delegation chain runs on the local
model, so allow several minutes.

> DMR runs default to `--max-iterations 20`. Keep tasks scoped, or raise the limit with
> `--max-iterations` for longer workflows.

### 3. Feature showcase: memory + containerized MCP tool

```bash
docker agent run --exec examples/03-feature-showcase.yaml \
  "Use web search to find the official website of the CNCF, then store the URL in memory. Report the URL."
```

Expected: the `docker:duckduckgo` MCP server runs as a container (Docker Desktop pulls it),
returns `https://www.cncf.io/`, and the `memory` tool persists it to a local SQLite store at
`examples/memory.db` (git-ignored). This example needs network access to pull the MCP image
and run the search.

## Useful flags

| Flag | Effect |
| --- | --- |
| `--exec` | Run without the interactive TUI (one-shot / scriptable). |
| `--safety <mode>` | Tool approval mode: `strict`, `balanced` (default), `restricted`, `autonomous`. See below. |
| `--yolo` | Shorthand for `--safety autonomous`. Approve everything. |
| `--json` | Emit a newline-delimited event stream (token deltas, tool calls, usage). |
| `--model provider/model` | Override the model at run time, e.g. `--model dmr/ai/qwen3`. |
| `--dry-run` | Initialize and validate the config without executing. |
| `--otel` | Enable OpenTelemetry tracing. Global flag, works on every subcommand. |
| `--sandbox` | Run inside a Docker sandbox. **Currently broken with local models, see below.** |

## Security notes

**Tool approval defaults to `balanced`, not `strict`.** This matters more than it sounds.
Under the default, a non-interactive `--exec` run does **not** stop and ask before using
tools. An agent with `shell` access will run commands unattended. Verified on v1.140.0: a
`--exec` run with a `filesystem` agent completed with the tool call auto-approved, while
the same command with `--safety strict` hung forever in a non-TTY shell waiting on a prompt
nobody could answer.

For unattended or shared use, pass the mode explicitly:

| Mode | Behaviour | Use for |
| --- | --- | --- |
| `strict` | Ask for every tool call | Interactive work where a human is present to approve. Blocks forever without a TTY. |
| `balanced` | Auto-approve safe calls (default) | Interactive work. Not a boundary. |
| `restricted` | Auto-approve safe calls, deny the rest | Unattended/CI runs. The right choice for `--exec` in automation. |
| `autonomous` | Approve everything (`--yolo`) | Trusted, isolated runs only. |

Other notes:

- Keep secrets out of YAML. Use environment variables or `--env-from-file`; `.env` and local
  databases are git-ignored (see [`.gitignore`](./.gitignore)).
- Local models keep data on the machine, which is the main reason this POC is built around
  Docker Model Runner rather than a cloud provider.
- **`--sandbox` does not currently work with a local model** on Docker Desktop 4.92.0 /
  Docker Agent v1.140.0. The run exits 1 with no error message. Root cause is a quoting bug
  in the sandbox re-exec path (`--model` arrives as `[dmr/ai/qwen3`, so the provider parser
  reads `[dmr` as the provider name), compounded by Model Runner being unreachable from
  inside the sandbox. Full analysis in [`NOTES.md`](./NOTES.md), Test 7. Use sandboxing with
  a remote model, or run local models unsandboxed.

## Evaluations

[`evals/`](./evals) holds a recorded session for the security-review scenario, scored on
whether the reviewer still catches a path-traversal bug. It is the check behind the claim
that a prompt change can be caught mechanically rather than by reading a diff.

```bash
docker agent eval examples/02-multi-agent-team.yaml ./evals \
  --judge-model dmr/ai/qwen3 \
  -e MODEL_RUNNER_HOST=http://host.docker.internal:12434
```

Expected: `1/1 passed`, relevance `4/4`, cost `$0`.

Two flags matter here:

- `--judge-model dmr/ai/qwen3` scores relevance with the local model. The default judge is
  a paid Anthropic model, which would break the no-API-key promise of this POC.
- `-e MODEL_RUNNER_HOST=http://host.docker.internal:12434` points the eval container at the
  Model Runner on the host. Without it the container reports
  `model ai/qwen3 is not pulled in Docker Model Runner`. Set the **host and port only**,
  with no `/engines/v1` suffix; the CLI appends the path itself and you get a 404 on
  `/engines/v1/engines/v1/chat/completions`.

### Using the baseline as a regression gate

`evals/baseline/` holds a committed passing run. Comparing against it turns the eval into
a gate that blocks a bad prompt change:

```bash
docker agent eval examples/02-multi-agent-team.yaml ./evals \
  --judge-model dmr/ai/qwen3 \
  -e MODEL_RUNNER_HOST=http://host.docker.internal:12434 \
  --baseline evals/baseline/warm-mesa-431.json
```

Verified behaviour: with the reviewer instructed to always reply that code is safe, the run
reports `relevance 0.750 (-0.250)`, marks the eval `pass → fail`, prints
`Regression against baseline`, and **exits 1**. With the original instruction it passes and
exits 0. Useful in CI, or as a pre-commit check before changing reviewer instructions.

Each eval run takes roughly 4 to 9 minutes on an 8B local model, so treat it as a deliberate
check rather than something to run on every save. Regenerate the baseline when a change is
an intended improvement:

```bash
docker agent eval examples/02-multi-agent-team.yaml ./evals \
  --judge-model dmr/ai/qwen3 \
  -e MODEL_RUNNER_HOST=http://host.docker.internal:12434
cp evals/results/<run-name>.json evals/baseline/<run-name>.json
```

## Reproducing

Everything here is reproducible from the commands in [`NOTES.md`](./NOTES.md). Validate all
example configs at once:

```bash
for f in examples/*.yaml; do
  printf '%s: ' "$f"
  docker agent run --dry-run "$f" >/dev/null 2>&1 && echo OK || echo FAIL
done
```

This is exactly what CI runs on every push and pull request, pinned to Docker Agent
v1.145.0 so an upstream breaking change cannot fail an unrelated PR. The evaluation suite
is intentionally excluded from CI because it needs a reachable model; see
[Evaluations](#evaluations) to run it locally.

## License

[Apache License 2.0](./LICENSE), matching upstream Docker Agent. Reuse these definitions
freely, including adapting them for a team agent catalogue.
