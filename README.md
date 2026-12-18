<h1 align="center" style="border-bottom: none">
  <div>
    <a href="https://www.comet.com/site/products/opik/?from=llm&utm_source=opik&utm_medium=github&utm_content=header_img&utm_campaign=opik">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/comet-ml/opik/refs/heads/main/apps/opik-documentation/documentation/static/img/logo-dark-mode.svg">
        <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/comet-ml/opik/refs/heads/main/apps/opik-documentation/documentation/static/img/opik-logo.svg">
        <img alt="Comet Opik logo" src="https://raw.githubusercontent.com/comet-ml/opik/refs/heads/main/apps/opik-documentation/documentation/static/img/opik-logo.svg" width="200" />
      </picture>
    </a>
    <br />
    Opik Skills
  </div>
</h1>

<p align="center">
  Official Opik skill pack for coding agents. Install it with one command to give your agent<br/>
  practical guidance for tracing, evaluating, configuring, and debugging LLM applications with
  <a href="https://github.com/comet-ml/opik">Opik</a>.
</p>

<div align="center">

[![License](https://img.shields.io/github/license/comet-ml/opik-skills)](./LICENSE)

</div>

> **This repository is generated.** The skills are authored in
> [comet-ml/opik-mcp](https://github.com/comet-ml/opik-mcp) under `plugins/opik/skills/`
> and published here automatically. Edits made here are overwritten by the next sync —
> please open your pull request against `opik-mcp` instead.

[Opik](https://github.com/comet-ml/opik) is the open-source LLM observability and evaluation platform, built by [Comet](https://www.comet.com). These agent skills teach coding agents to instrument applications with Opik.

## Install

```bash
npx skills add comet-ml/opik-skills -g --all
```

This works across ~40 coding agents, including Claude Code, Cursor, Codex, and GitHub Copilot.

Using the [Opik MCP server](https://www.comet.com/docs/opik/mcp-server) as well? One command installs
this skill pack together with the server for Claude Code, Cursor, VS Code Copilot, Codex and opencode,
and needs no Opik SDK:

```bash
uvx opik@latest mcp configure
```

## Skills in this pack

| Skill | What it does |
| --- | --- |
| [`opik`](./skills/opik/SKILL.md) | Reference for the Opik SDK — tracing, span types, framework integrations, threads, and the prompt library (Python, TypeScript, REST). Use for "what span types exist", "how do I flush", "track_openai", "add OpikTracer", "version a prompt". To instrument a repo end to end, use the `opik-instrument` skill. |
| [`opik-annotate`](./skills/opik-annotate/SKILL.md) | Set up human review in Opik — create an annotation queue for a project's traces or threads and give it a custom annotator view, an HTML page that shows annotators each item the way they need to judge it (the email beside the reply, the conversation as chat bubbles) instead of raw JSON. Writes through the Opik MCP when connected, the Opik SDK otherwise. Returns the queue, its link, and what annotators will see. Use for "build a custom annotator view", "set up an annotation queue", "make the review queue show the email and the reply side by side", "change what annotators see", "remove the custom view". Not for automatic scoring (use online-eval) or for finding which traces to review (use diagnose). |
| [`opik-build-dashboards`](./skills/opik-build-dashboards/SKILL.md) | Build and change Opik dashboards — a project's dashboard or the workspace's — with sections and the built-in widgets (trace, thread and span metrics over time, stat cards, markdown notes, experiment score charts and leaderboards), placed on the dashboard grid. Writes through the Opik MCP when connected, the Opik SDK otherwise. Returns the dashboard's link and what changed. Use for "make a dashboard for this project", "add a cost chart to my dashboard", "put latency and errors side by side", "add an experiment leaderboard", "reorganise this dashboard into sections", "remove this widget". Not for a one-off question about a project's numbers or why one moved (use diagnose or explain), or for comparing two runs (use compare); custom HTML charts are built with Ollie in Opik. |
| [`opik-compare`](./skills/opik-compare/SKILL.md) | Run a candidate against the baseline over an Opik test suite and read the numbers back — which cases broke, which got fixed, the per-metric deltas, worst rows, and whether the two runs are comparable — with the Opik compare-view link. Runs via the SDK; reads results via the MCP when connected. Does not issue a ship/no-ship verdict. Use for "did my fix work", "compare against the baseline", "run the regression suite", "why did quality drop", "which cases regressed", "compare these two experiments". Not for the ship/hold decision itself (use verify), live production triage (use diagnose), building an evaluation from scratch (use evaluate), or capturing a single case (use test). |
| [`opik-diagnose`](./skills/opik-diagnose/SKILL.md) | Surface the Opik traces worth a developer's attention, ranked by signal — Diagnostics issues first, then errors, failed tool calls, latency, regressions, and low online-eval scores. With the Opik MCP connected it lists the project's agent_insights_issue entities, offers to turn Diagnostics on when the project has it switched off, then fills the gaps with list (filters, sort, a time window); without the MCP it reads the same via the SDK (agent_insights and search_traces), so it works with no MCP. Returns a ranked shortlist, each item ready to hand to the explain skill. Use for "what is broken in production", "which traces need attention", "find failing or slow traces", "which tool calls are failing", "triage my agent". Not for offline experiment results (use evaluate or compare) and not for root-causing one trace (use explain). |
| [`opik-evaluate`](./skills/opik-evaluate/SKILL.md) | Build an LLM evaluation and run it against the app, returning an Opik experiment with scores and its link. Picks a test suite with judge assertions or a dataset with metrics, sources cases from traces or synthetic data, scores heuristics-first then one-failure-mode judges, runs client-side via the SDK or server-side for prompt-only targets, and reads the scores back. Covers RAG evaluation, error analysis, writing and validating LLM judges against human labels, and auditing an existing eval pipeline. Use for "evaluate my agent", "measure quality", "build an eval", "write an LLM judge for hallucinations", "audit our evaluation pipeline", "how good is my RAG", "set up evals for this". Not for before/after on an existing suite (use compare), one regression case (use test), scoring production traffic (use online-eval), or the ship/hold decision (use verify). |
| [`opik-explain`](./skills/opik-explain/SKILL.md) | Root-cause a specific Opik trace, or a pattern across traces, and return a grounded explanation. Uses the hosted Opik MCP when it is connected, and falls back to SDK scripting otherwise. Returns the root cause, the evidence spans as clickable Opik UI links, and one suggested next step. Use for "why did this trace fail", "explain this trace", "debug this trace", "why is my agent slow or wrong". Not for adding tracing to an app (use the instrument skill) or for changing code. |
| [`opik-instrument`](./skills/opik-instrument/SKILL.md) | Add Opik tracing to an existing app and verify a real trace lands. Installs the Opik package, detects the language and LLM framework, adds the minimum tracing, runs a safe representative path, confirms a trace in Opik, and returns the trace link. Use for "instrument my code", "add opik tracing", "add observability", "trace my agent". Not for building a new app from scratch, or a review-only pass with no code changes. |
| [`opik-online-eval`](./skills/opik-online-eval/SKILL.md) | Take a judge live on production traffic — create an Opik online evaluation rule (LLM-as-judge or Python metric) on a project with sampling, filters, variable mapping, and a cost cap, then confirm new traces are being scored. Works over the SDK's REST client; reads rules and score names via the MCP when connected. Returns the rule, the score name it emits, and how to watch it. Use for "score production traces", "monitor hallucinations in prod", "take this judge live", "set up an online evaluation rule", "alert me when quality drops". Not for offline experiments (use evaluate or compare) or for finding what is already broken (use diagnose). |
| [`opik-optimize`](./skills/opik-optimize/SKILL.md) | Improve a prompt with the Opik Agent Optimizer — resolve the prompt, a dataset, and a metric, pick the algorithm, run a bounded optimization, check the gain on held-out data, and save the winner as a new prompt version with the optimization run link. Runs via the opik-optimizer package; reads prompts and datasets via the MCP when connected. Use for "optimize this prompt", "improve my system prompt", "make the agent answer better", "tune the prompt against my dataset", "run the prompt optimizer". Not for measuring quality once (use evaluate), before/after on a suite (use compare), or hand-editing a prompt without data. |
| [`opik-price`](./skills/opik-price/SKILL.md) | Upload an organization's own model prices to Opik's Cost center from a price sheet in any format (Excel, CSV, PDF, an email or a pasted rate card), so Opik estimates span costs at the prices the organization really pays (negotiated discounts, fine-tuned or self-hosted models) instead of public list prices, including custom rates for usage besides tokens (web searches, images, video seconds). Maps the sheet's columns, converts units exactly, previews what will change (updates, new models, errors, skipped rows), saves only after the user confirms, then reads the prices back. Uses its bundled script against the Opik REST API, because the Opik MCP has no price tools yet. Use for "upload our model prices", "import this rate card into Opik", "set our negotiated price for gpt-4o", "add a price for our fine-tuned model", "add our web search price", "Opik's costs are wrong, here are our real prices". Not for adding tracing (use instrument) or for explaining one trace's cost (use explain). |
| [`opik-test`](./skills/opik-test/SKILL.md) | Turn a failing Opik trace (or a described failure) into a repeatable regression check — a test-suite item with the trace's input and one or two binary assertions — so a fix can be verified by the compare skill. Works over the SDK; uses the MCP write tool when connected. Returns the suite, the item, and the assertion. Use for "turn this into a test", "add a regression case for this trace", "make sure this doesn't happen again", "capture this failure", "add this to the test suite". Not for running the suite (use compare), building an evaluation from scratch (use evaluate), or explaining why the trace failed (use explain). |
| [`opik-verify`](./skills/opik-verify/SKILL.md) | Decide ship or hold for a candidate from the compare skill's numbers, against an explicit release policy — regressions, pass rate, safety-tagged cases, subgroup consistency, latency and cost budgets, flakiness, evidence size, and whether the judge is validated. Reads two experiments on an Opik test suite via the SDK (or the MCP when connected) and returns a verdict with every criterion shown pass/fail. Use for "is this safe to ship", "can I merge this", "go/no-go on this change", "gate this release", "should I roll this out". Not for producing the numbers (use compare), building an evaluation (use evaluate), or deploying anything. |

## One-time Opik setup

Before using them, authenticate Opik once in the environment where your agent will work:

- Python: run `opik configure`
- TypeScript: run `npx opik-ts configure`

Those commands save your Opik configuration locally, including the API key and connection details the agent will use while wiring up instrumentation.

For setup details, see the [Opik documentation](https://www.comet.com/docs/opik/).

## Example prompts

Once installed, you can ask your agent things like:

- "Add Opik tracing to this FastAPI app."
- "Instrument this TypeScript OpenAI app with Opik."
- "Help me connect this local agent to Opik with `opik connect`."
- "Create a Test Suite for this chatbot."
- "Add `thread_id` support so Opik groups each conversation correctly."

## Repository structure

```text
opik-skills/
├── skills/
│   ├── opik/
│   ├── opik-annotate/
│   ├── opik-build-dashboards/
│   ├── opik-compare/
│   ├── opik-diagnose/
│   ├── opik-evaluate/
│   ├── opik-explain/
│   ├── opik-instrument/
│   ├── opik-online-eval/
│   ├── opik-optimize/
│   ├── opik-price/
│   ├── opik-test/
│   └── opik-verify/
├── README.md
├── index.json
└── LICENSE
```

## Opik for Claude Code

This repo is part of a set of tools for observing Claude Code and other coding agents with [Opik](https://github.com/comet-ml/opik):

- [opik-claude-code-plugin](https://github.com/comet-ml/opik-claude-code-plugin): log Claude Code sessions as Opik traces, with skills and agents included
- [ccsync](https://github.com/comet-ml/ccsync): export Claude Code conversation history to Opik
- [cost-intelligence-proxy](https://github.com/comet-ml/cost-intelligence-proxy): meter Claude Code token spend and cost per call
- [opik-skills](https://github.com/comet-ml/opik-skills): agent skills for instrumenting your code with Opik **(this repo)**

## Learn more

- [Opik repository](https://github.com/comet-ml/opik)
- [Opik documentation](https://www.comet.com/docs/opik/)

## License

[Apache-2.0](./LICENSE)
