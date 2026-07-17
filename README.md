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
- The `docker agent` CLI. Verify with `docker agent version` (tested on `v1.98.0`).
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
| `--yolo` | Auto-approve every tool call. Without it, tools prompt for confirmation. |
| `--json` | Emit a newline-delimited event stream (token deltas, tool calls, usage). |
| `--model provider/model` | Override the model at run time, e.g. `--model dmr/ai/qwen3`. |
| `--dry-run` | Initialize and validate the config without executing. |
| `--sandbox` | Run the agent inside a Docker sandbox for stronger isolation. |

## Security notes

- Tool confirmation is on by default; `--yolo` is only used above because `--exec` is
  non-interactive. In shared/team use, prefer the confirming default or `--sandbox`.
- Keep secrets out of YAML. Use environment variables or `--env-from-file`; `.env` and local
  databases are git-ignored (see [`.gitignore`](./.gitignore)).
- Local models keep data on the machine, which is the main reason this POC is built around
  Docker Model Runner rather than a cloud provider.

## Reproducing

Everything here is reproducible from the commands in [`NOTES.md`](./NOTES.md). Validate all
example configs at once:

```bash
for f in examples/*.yaml; do
  printf '%s: ' "$f"
  docker agent run --dry-run "$f" >/dev/null 2>&1 && echo OK || echo FAIL
done
```
