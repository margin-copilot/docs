# Margin Copilot

A secure multi-agent pricing assistant on Azure, built as a personal learning project.

Pricing managers at Riad Market, a fictional Moroccan grocery chain, ask why margins moved and what pricing policy allows. An orchestrator plans each question and calls three specialist agents (data, policy, action) that answer from synthetic sales data and policy documents, show each manager only their own region, and draft price changes. A person approves them in proposals-api, a service with no model in it.

**Status:** milestone 9 done (one trace per chat turn across every service, keyless and without content; alerts by email; a Grafana dashboard; every live eval run reports time and cost per question; a measured [latency baseline](research/2026-11-latency-baseline.md)). Then the [latency fixes](research/2026-11-latency-baseline.md#after-the-fixes-2026-11-24) (D-044): the warm demo question takes about 44 s instead of 60–88 s, and about 48 s right after sign-in from a cold system instead of 168 s. Then [streaming](research/2026-11-latency-baseline.md#streaming-2026-11-24) (D-045): the chat shows each step from the first second and, on the demo question, the data agent's reply at about 19 s; the full answer takes about 36 s. Then milestone 10 (D-046): one Bicep deployment builds the whole system and keeps the live images, and a push to `main` tests a service, runs the evals gate (orchestrator, data agent), deploys it through GitHub OIDC with no stored credential, waits for a ready revision and smoke-tests it; the web app builds its CSP with the APIs' exact hosts. The live gate passed 54/54 three runs in a row. Then the [fast lane](research/2026-11-latency-baseline.md#fast-lane-2026-11-29) (D-047): a margin question, a "why did margin change" question or a "Can I raise" question is answered in about 1 s when the services are warm, from tools run as the user and fixed sentences, with no model call; every other question takes the agents as before. Then milestone 11, the [adversarial pass](security-model.md#findings-milestone-11) (D-048, D-049): a poisoned policy document, attempts to bypass row-level security (including inference through errors), SQL injection and wrong-caller tokens, against the deployed system. Its 14 findings are each fixed or accepted in writing: PP-07's Ramadan rules are now enforced, the poisoned note is reported as a claim and the policy clause decides, read failures are alerted, and an error on a hidden row through direct SQL stays an accepted residual. The live gate passed 55/55 three runs in a row with the poisoned note indexed (one case re-run after a composer timeout, D-040; 12.4–15.6 s and $0.0031–0.0032 a question; fast answers 0.7–1.0 s), after its first attempt found a composed answer cut at its length cap (fixed in orchestrator v0.10.4); the fixture was removed after it. Milestone 12 (the Fabric stretch) was skipped by the owner, and the project closed on 2026-11-30. **The live deployment was torn down at close-out; [the run-it-yourself guide](guides/run-it-yourself.md) rebuilds it.**

## Read in this order

1. [brief.md](brief.md): the original idea.
2. [roadmap.md](roadmap.md): repo layout, milestones and timeline.
3. [decisions.md](decisions.md): every decision, why it was made, and what was rejected.
4. [security-model.md](security-model.md): how identity crosses every hop and what each service checks.
5. [guides/run-it-yourself.md](guides/run-it-yourself.md): build the whole system on your own Azure account and GitHub organization.
6. [research/2026-11-docs.md](research/2026-11-docs.md): the Microsoft docs and prices behind those decisions, with sources.
7. [plans/](plans/): step-by-step implementation plans, one per milestone.

## Architecture at a glance

```mermaid
flowchart LR
  web[Web app] -->|user token| orch[orchestrator-agent]
  orch -->|A2A + OBO token| data[data-agent]
  orch -->|A2A + OBO token| policy[policy-agent]
  orch -->|A2A + OBO token| action[action-agent]
  data -->|as the user| sql[(Azure SQL, row-level security)]
  policy -->|user's groups| search[(Azure AI Search)]
  action -->|pending draft| proposals[proposals-api]
  web -->|approve or reject| proposals
  proposals --> tables[(Azure Table Storage)]
```

The three specialist agents are reachable only inside the Container Apps environment. Every hop exchanges the user's token for one addressed to the next service, so row-level security still applies three hops from the browser.

## Repos

| Repo | What it holds |
|---|---|
| [web](https://github.com/margin-copilot/web) | Chat and approval screens (React, Vite, MSAL.js) |
| [orchestrator](https://github.com/margin-copilot/orchestrator) | Orchestrator agent and chat API |
| [data-agent](https://github.com/margin-copilot/data-agent) | Read-only SQL over Azure SQL as the signed-in user |
| [policy-agent](https://github.com/margin-copilot/policy-agent) | Cited search over pricing policies |
| [action-agent](https://github.com/margin-copilot/action-agent) | Drafts price-change proposals |
| [proposals-api](https://github.com/margin-copilot/proposals-api) | Approval rules and proposal storage, no LLM |
| [shared](https://github.com/margin-copilot/shared) | Contracts and the security module |
| [data](https://github.com/margin-copilot/data) | Synthetic data generator, RLS scripts, policy documents |
| [evals](https://github.com/margin-copilot/evals) | Golden and adversarial test suites |
| docs | This repo |
| infra | Private: Bicep and non-secret configuration |

## Working on it with Claude Code

[CLAUDE.md](CLAUDE.md) holds the rules Claude Code follows in every repo: the architecture, the "never do" list, conventions and budget guardrails. Clone all repos side by side in one folder and symlink `docs/CLAUDE.md` into that folder.

## Repo baseline

[templates/](templates/) holds the files every repo shares (MIT license, secret scanning before each commit, a CI secret scan, the README) and `apply-baseline.sh`, which applies them.

## License

MIT. See [LICENSE](LICENSE).
