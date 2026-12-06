# Frequently Asked Questions

## How is Tracedown different from Langfuse, LangSmith, or Arize Phoenix?

Those tools mainly help you collect and inspect traces. Tracedown is a root-cause layer that works alongside your tracing tool rather than replacing it: it names the step that caused a failed run, shows evidence you can check, and replays the run with a fix. In the comparison it is also the only tool that both publishes its accuracy and works without an LLM, and it is Apache-2.0 with every feature free.

See the [comparison](https://github.com/nbn07/agent-tracedown#comparison) for more details.

## How is it different from AgentDebugX?

AgentDebugX is the closest project: both investigate agent failures and support replay, and both publish their accuracy. Tracedown starts with rule-based analysis, so it can run without an LLM and gives the same answer every time. Scored the same way on Who&When (agent and step both right, all 184 runs), Tracedown reaches 36.4% with a Claude Sonnet 5.5 judge and 31.5% with Claude Haiku 5.5; AgentDebugX with Qwen 3.5 9B reaches 28.8%. The models differ, so this compares setups, not methods.

See the [comparison](https://github.com/nbn07/agent-tracedown#comparison) and [how Tracedown decides](HOW-IT-DECIDES.md).

## Does Tracedown need an LLM? What leaves my machine in judge mode?

No. The default rule-based analysis works without an LLM: eleven detectors, no model, so it is fast, free and gives the same answer every time. If you turn on the optional judge with `TDN_JUDGE`, it is asked only when a run failed and the best rule finding scores below 0.8, and it reads a short transcript of the run plus the rule findings. In rules-only mode nothing leaves your machine, and you can point the judge at an OpenAI-compatible server such as vLLM or Ollama to keep judge calls local too.

See [how Tracedown decides](HOW-IT-DECIDES.md#5-the-judge-optional) and [configuration](CONFIGURATION.md).

## Why is the first guess often wrong, and what does the score mean?

Because agent failures are hard: on the Who&When benchmark, rules alone name the right step first in 21.4% (algorithm-generated) and 19.0% (hand-crafted) of runs, so the first guess is wrong more often than it is right — treat it as the first place to look and check the evidence. Every finding gets a score, but scores only put the suspects in order; they are not the chance of being right, which is why Tracedown does not print them (they stay in the API as `confidence` for ranking).

See [how findings are ranked](HOW-IT-DECIDES.md#4-rank) and [how often it is right](HOW-IT-DECIDES.md#how-often-it-is-right).

## Can I replay runs I imported from Langfuse?

No. Imported runs get the full diagnosis, but replay re-runs your agent's own code from the blamed step, so it needs a run recorded with the Tracedown Python or TypeScript SDK.

See [what imported runs can and cannot do](importing.md#what-imported-runs-can-and-cannot-do).

## Why does pip say "no matching distribution"?

You are probably on an older Python. Tracedown needs Python 3.10 or newer, and on an older interpreter pip finds no matching version — the built-in `python3` on a Mac is 3.9, for example. Install a newer Python, or let [uv](https://docs.astral.sh/uv/) fetch one:

```bash
uvx --python 3.12 --from agent-tracedown-server tracedown up
```

See the [quick start guide](quickstart.md).

## Why do I get "attempt to write a readonly database"?

The database is in a folder a sync client watches. Sync clients such as OneDrive, iCloud, Dropbox and Google Drive lock the file, so writes fail. Keep the database outside synced folders — the default `~/.tracedown/tracedown.db` is safe — or pick another path with `tracedown up --db <path>`.

See the [quick start guide](quickstart.md).

## Is there a paid version?

No. Tracedown is Apache-2.0 with every feature free: the SDKs, the server, the root-cause engine, the web app and the enterprise features (SSO, roles, audit log, scale-out storage). There is no paid edition.

See the [license section](https://github.com/nbn07/agent-tracedown#license).

## Can Tracedown write the fix for me?

Not yet. It suggests what to change and replays each suggestion three times, labelling it works, does not work or blocked, but writing the code change is up to you; a fix that works in the replay is a strong hint, not a guarantee.

See [replay](HOW-IT-DECIDES.md#replay) and [suggested fixes](HOW-IT-DECIDES.md#suggested-fixes).

## Which frameworks does it work with?

One line each for 13 frameworks — LangChain and LangGraph, OpenAI Agents, Claude Agent SDK, CrewAI, Pydantic AI, Google ADK, the Vercel AI SDK and more — and each adapter is tested in CI against the real library. No framework? Use the dependency-free SDK directly, or import runs from Langfuse, Arize Phoenix or any OpenTelemetry exporter with no code changes.

See [integrations](integrations.md) and [importing runs](importing.md).
