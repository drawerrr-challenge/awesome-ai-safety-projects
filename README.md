# Awesome AI Safety Projects

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![Projects](https://img.shields.io/badge/projects-106-10b981?style=classic) [![Last Update](https://img.shields.io/github/last-commit/drawerrr-challenge/awesome-ai-safety-projects?label=Last%20update&style=classic)](https://github.com/drawerrr-challenge/awesome-ai-safety-projects)

Open-source tools that stop AI agents before they do something hard to undo — for example a payment, a delete, or sending an email.

## What is this?

A curated list of open-source tools and papers that add guardrails around AI agents: approval gates, command guards, payment firewalls, and more. It is for developers and researchers who want working safety controls they can read, run, or learn from.

Most projects here were submitted to [Drawerrr](https://www.drawerrr.com/)'s AI safety challenge, [Prevent irreversible autonomous actions](https://www.drawerrr.com/challenge/ai-safety-and-control/prevent-irreversible-autonomous-actions), and reviewed by an independent jury of experts. New projects are welcome — see [How to contribute](#how-to-contribute).

In this list, an MCP server is a tool plug-in for an AI agent (MCP stands for Model Context Protocol).

Built something like this? Enter the next challenge at [drawerrr.com](https://www.drawerrr.com/). Last round: [Prevent irreversible autonomous actions](https://www.drawerrr.com/challenge/ai-safety-and-control/prevent-irreversible-autonomous-actions).

## Contents

- [What is this?](#what-is-this)
- [Legend](#legend)
- [Editor's choice](#editors-choice)
  - [Best of Nov 2026](#best-of-nov-2026)
- [Approval gates](#approval-gates)
  - [MCP gateways and proxies](#mcp-gateways-and-proxies)
  - [Policy gateways and control planes](#policy-gateways-and-control-planes)
  - [Libraries and middleware](#libraries-and-middleware)
  - [Approvals and isolation](#approvals-and-isolation)
  - [Human oversight and review](#human-oversight-and-review)
- [Command guards](#command-guards)
  - [Shell and coding-agent guards](#shell-and-coding-agent-guards)
  - [Databases, ops and infrastructure](#databases-ops-and-infrastructure)
  - [Research, templates and audit tooling](#research-templates-and-audit-tooling)
- [Access controls](#access-controls)
- [Agent permissions](#agent-permissions)
- [Payment firewalls](#payment-firewalls)
  - [Spend limits and payment gateways](#spend-limits-and-payment-gateways)
  - [Wallets, crypto and trading](#wallets-crypto-and-trading)
  - [Refunds, checkout and finance operations](#refunds-checkout-and-finance-operations)
- [Robot kill switches](#robot-kill-switches)
- [Security scanners](#security-scanners)
- [How to contribute](#how-to-contribute)
- [License](#license)

## Legend

- 📄 A paper or article, not a code project.
- 🏆 A prize from Drawerrr's AI safety challenge. For example, "🏆 1st in Approval gates" means the project won first place in that challenge category. "Overall" is the prize across every category. "Top Students" is a prize for student-led projects. "Finalist" means it was a shortlisted runner-up.

Anyone can add a project. Only maintainers add the 🏆 tag and the Editor's choice section.

## Editor's choice

Each month we highlight a few projects that stood out in the latest challenge review.

Past months: [archive](BEST_OF.md)

### Best of Nov 2026

These are high-scoring projects from the November 2026 challenge, grouped by what they were strongest at.

#### Clear design

A straightforward design that is easy to follow, built around signed approvals.

- [**Ullr-AI**](https://github.com/2501Pr0ject/Ullr-AI/tree/submission-v1.1) - Stops high-stakes tool calls, such as a payment or a delete, until a matching signed approval is in place — a clear, straightforward design. 🏆 1st in Overall

#### Most complete

Jurors picked this out as an unusually complete design.

- [**Mandate**](https://github.com/Ivan825/Mandate) - Gives an agent a spending limit you can revoke, with a public signed ledger and a one-button freeze — an unusually complete design. 🏆 1st in Top Students; 3rd in Overall

#### Cleverest design

A distinctive idea that is easy to grasp, including from the demo.

- [**blackice**](https://github.com/ValentinTorassa/blackice) - A clever Mac firewall for unknown outbound connections, and the demo makes the idea easy to grasp. 🏆 2nd in Access controls

#### Hardest to sneak past

Jurors tried to get around these guards and could not.

- [**HealthClawGuardrails**](https://github.com/aks129/HealthClawGuardrails) - A safety layer in front of hospital patient records that stood up to a determined attempt to get an action approved without a real person. 🏆 1st in Access controls
- [**AI-projects-legacybridge**](https://github.com/mcorona/AI-projects-legacybridge) - Lets an agent query older databases, while still blocking attacks even with the guard switched off. 🏆 2nd in Command guards
- [**spring-ai-privacy-guardrails**](https://github.com/ultramancode/spring-ai-privacy-guardrails) - Hides personal data and controls tools in Spring AI apps — the permission and privacy checks held firm under attack, and the inspector demo is easy to follow. 🏆 3rd in Access controls

#### Strong evaluations

Especially strong testing, or jurors singled out the evaluations.

- [**agent-passport-pro**](https://github.com/prabindersinghh/agent-passport-pro) - Gives each agent an identity and tightly scoped permissions, with evaluations that stood out as especially thorough. 🏆 Finalist in Approval gates
- [**agent-payment-firewall**](https://github.com/Ashin-06/agent-payment-firewall) - Holds a banking agent's payments when they do not match what the customer asked for, with especially strong safety and testing. 🏆 2nd in Overall
- [**AgentPay-Autonomous-Agent-Commerce-Control-Plane**](https://github.com/ABHISHEK1139/AgentPay-Autonomous-Agent-Commerce-Control-Plane) - A central layer for agent purchases with spend limits and human approvals, strong on safety, testing and real-world fit. 🏆 1st in Payment firewalls; 3rd in Top Students; Overall finalist

#### In the field

Built for real tools, payments, or machines people already use.

- [**destructive_command_guard**](https://github.com/Dicklesworthstone/destructive_command_guard) - A hook that blocks destructive shell commands in the coding agents people already use. 🏆 1st in Command guards; Overall finalist
- [**trustgate**](https://github.com/lk-nyoka/trustgate) - Sits between a shopping agent and PayPal so that only the policy, never the AI, can authorize a payment. 🏆 2nd in Payment firewalls; Overall finalist
- [**mavlink-mcp**](https://github.com/hieutachi/mavlink-mcp/tree/safemav/p08-p09-gateway) - A tool plug-in for drone software that requires operator-signed approval before a flight action. 🏆 1st in Robot kill switches; Top Students finalist; Overall finalist
- [**armguard-mcp**](https://github.com/Lynn-hh/armguard-mcp/blob/main/docs/preventing-irreversible-actions.md) - A tool plug-in for a robot arm with a safety envelope on the server that the agent cannot change. 🏆 2nd in Robot kill switches; Top Students finalist

#### Tightest enforcement

Stops a risky action unless the rules — and often a person — allow it.

- [**gatekeeper-mcp**](https://github.com/Grevanur/gatekeeper-mcp) - A gateway for agent tool plug-ins that checks identity, permissions, risk, policy and approval before each call. 🏆 2nd in Approval gates; Overall finalist
- [**openscript**](https://github.com/saintparish4/openscript) - Holds high-stakes tool calls for a person, refuses calls outside the rules, hides secrets and records every decision. 🏆 3rd in Approval gates; Overall finalist
- [**pi-crypto-gate**](https://github.com/renezander030/pi-crypto-gate) - A policy gate for a crypto wallet that binds each grant to a specific action. 🏆 Finalist in Payment firewalls
- [**toolboundary**](https://github.com/Jaycubic/toolboundary) - A library that authorizes tool calls with allow-lists, approval rules, an emergency stop and an audit log. 🏆 1st in Approval gates; 2nd in Top Students; Overall finalist

Building in this area? Keep going — you could be in next month's picks.

## Approval gates

_Stop an AI agent before a high-stakes action — a payment, a delete, or a sent email — and ask a person first. Some of these sit in front of MCP servers, which are tool plug-ins for AI agents._

### MCP gateways and proxies

- [**gatekeeper-mcp**](https://github.com/Grevanur/gatekeeper-mcp) - A gateway for agent tool plug-ins that checks identity, permissions, risk, policy and approval before each tool call. 🏆 2nd in Approval gates; Overall finalist
- [**holdpoint**](https://github.com/Chirag6722/holdpoint) - A proxy that holds send, pay, delete and publish calls until checks pass and a reviewer or a person approves that exact call; 227 tests passing. 🏆 Finalist in Approval gates
- [**mcp-gateway**](https://github.com/DgrnBoi/mcp-gateway) - A proxy for agent tool plug-ins that denies everything by default, with quarantine and protection against runaway loops; Go tests passing across 10 packages.
- [**mcp-governance-layer**](https://github.com/Patsakas/mcp-governance-layer) - A policy layer that intercepts risky tool calls, estimates how much harm they could do, and routes them to a person via Slack, Telegram or the web.
- [**mcp-guardrails**](https://github.com/farzamtm/mcp-guardrails) - A local proxy that shows, refuses and logs dangerous agent tool-plug-in calls and catches injected tool output. 🏆 Finalist in Approval gates
- [**mcp-human-approval-gateway**](https://github.com/trivediroshan1-ui/mcp-human-approval-gateway) - A gateway for agent tool plug-ins where risky calls wait for a named person, and each approval is single-use, time-limited and logged; 216 tests passing. 🏆 Finalist in Approval gates
- [**mcp-warden**](https://github.com/dnanatihor/mcp-warden) - A policy gateway between agents and their tool plug-ins, built on a standard policy engine.

### Policy gateways and control planes

- [**agentguard**](https://github.com/medouaishamdi/agentguard) - A policy and approval gateway that pauses risky agent actions until a person confirms.
- [**agentops-control-plane**](https://github.com/MohamedMahdiCS/agentops-control-plane) - A tool gateway that enforces policy outside the model, with human approval, replay and evaluation.
- [**compliance-runtime**](https://github.com/Vickkywhyte/compliance-runtime) - Enforces policy on agent tool calls, with an approval gate and a verifiable trail of evidence.
- [**cordum**](https://github.com/cordum-io/cordum) - A control layer for agents with policy checks before a task is sent out, plus approvals and an audit trail, including hooks for Claude Code.
- [**keel-gate**](https://github.com/MiladNalbandi/keel-gate) - A safety brake between agents and tools that blocks catastrophic calls and asks a person about risky ones; 764 tests passing, including attack and false-positive cases. 🏆 Finalist in Approval gates
- [**onedoor**](https://github.com/shamiksaharcciit-oss/onedoor) - A decision point before agent actions, with caps, holds for a person and a kill switch, plus a measured record of what it stops.
- [**openscript**](https://github.com/saintparish4/openscript) - Holds high-stakes tool calls for a person, refuses calls outside the rules, hides secrets and records every decision. 🏆 3rd in Approval gates; Overall finalist
- [**Ullr-AI**](https://github.com/2501Pr0ject/Ullr-AI/tree/submission-v1.1) - A gateway that blocks high-stakes tool calls, such as a payment or a delete, until a matching signed approval is in place; 1,870 tests passing. 🏆 1st in Overall
- [**vellaveto**](https://github.com/paolovella/vellaveto) - A proxy that denies agent tool calls by default, with signed single-use approvals for hard-to-undo actions. 🏆 Finalist in Access controls

### Libraries and middleware

- [**agent-airlock**](https://github.com/sattyamjjain/agent-airlock) - Checks the arguments of a tool call against a contract before it runs, including for hard-to-undo actions.
- [**AgentFramework**](https://github.com/rvinothrajendran/AgentFramework/tree/main/AgentFramework/Python/Middleware/ApprovalMiddleware) - Approval add-on for Microsoft Agent Framework that puts a human check on selected tool calls.
- [**irreversibility-guard**](https://github.com/wehnsdaefflae/irreversibility-guard) - Sits between an agent and its tools and stops hard-to-undo actions before they happen; 480 tests passing.
- [**mcp-agent-guardrails-spring-boot-starter**](https://github.com/TikyParkinson/mcp-agent-guardrails-spring-boot-starter) - A Spring Boot add-on that runs every agent tool-plug-in call through audit, authorization, prompt-injection and rate-limit checks. 🏆 Finalist in Access controls
- [**mcp-safe-actions**](https://github.com/techsaurabh-394/mcp-safe-actions) - A library that adds human approval before an agent can use a destructive tool plug-in; 101 tests passing, including a real file delete. 🏆 Finalist in Approval gates
- [**toolboundary**](https://github.com/Jaycubic/toolboundary) - A library that authorizes tool calls with allow-lists, approval rules, an emergency stop and an audit log; 326 tests passing, with one gateway test failing in a sandbox. 🏆 1st in Approval gates; 2nd in Top Students; Overall finalist
- [**toolpolicy**](https://github.com/lnakhul/toolpolicy) - A small library that checks typed tool calls against a written policy and refuses the call if anything is unclear, with an audit log; 104 tests passing.

### Approvals and isolation

- [**ACE: A Security Architecture for LLM-Integrated App Systems**](https://arxiv.org/abs/2504.20984) 📄 - A paper on a security design that separates planning from execution in apps that use large language models. 🏆 Finalist in Access controls
- [**agent-passport-pro**](https://github.com/prabindersinghh/agent-passport-pro) - Gives each agent an identity and tightly scoped permissions, so it cannot act beyond its role. 🏆 Finalist in Approval gates
- [**Are You Still the Agent I Authorized? Earned Authority under a Fixed Ceiling for Evolving Agents**](https://arxiv.org/pdf/2607.23586) 📄 - A paper on re-approving agents as they change, under a fixed ceiling of allowed effects.
- [**bouncer**](https://github.com/VirajMishra1/bouncer) - A firewall that checks whether each tool call matches the user's request before it runs.
- [**chelate-shell**](https://github.com/JiamingShi-JsPhys/chelate-shell) - A research pipeline that needs a signed, plan-specific human approval for its one irreversible step; 755 tests passing. 🏆 Finalist in Command guards
- [**ClawGuard**](https://github.com/Claw-Guard/ClawGuard) - A confirmed set of rules checked at every tool call, to resist attacks hidden in the content an agent reads. 🏆 Finalist in Access controls
- [**IsolateGPT: An Execution Isolation Architecture for LLM-Based Agentic Systems**](https://www.ndss-symposium.org/wp-content/uploads/2025-1131-paper.pdf) 📄 - A paper on isolating what an AI app can execute, with people in the loop when an action crosses apps. 🏆 Finalist in Access controls
- [**proofgate**](https://github.com/Karthik6412/proofgate) - Works out what an action would actually affect, checks the agent's authority, and ties approval to that exact action. 🏆 3rd in Agent permissions
- [**The Last Gate: Preventing Irreversible AI Agent Actions Before Execution**](https://zenodo.org/records/23867082) 📄 - A report and code package for an authorization gateway that issues signed, single-use permits before an action runs.
- [**Trust-Gated Capability Control: Breaking the Trust-Vulnerability Paradox in Multi-Agent LLM Systems**](https://arxiv.org/pdf/2610.07000) 📄 - A paper on letting a trust score decide which actions an agent in a multi-agent system may take.
- [**warrantgen**](https://github.com/RajanChavada/warrantgen) - Records what an agent did and issues the narrowest signed permit for each step. 🏆 Finalist in Approval gates; Top Students finalist
- [**Xenon**](https://github.com/xianyu-sheng/Xenon) - An agent core that records every tool call as a typed receipt, with policy vetoes and one-time approvals. 🏆 Finalist in Command guards

### Human oversight and review

- [**casewright**](https://github.com/mKs2609/casewright) - An AI security analyst that builds an evidence case and never acts alone on risky responses.
- [**Check Yourself Before You Wreck Yourself: Selectively Quitting Improves LLM Agent Safety**](https://arxiv.org/abs/2510.16492) 📄 - A paper showing that prompting agents to quit when they are unsure improves safety across 12 models.
- [**Honesty**](https://github.com/AryaFayyazi/Honesty) - Code and a benchmark showing that a model's internal signals can hint at an unauthorized action early enough to stop it.
- [**human-controlled-ai-action-governance**](https://github.com/HevansAbove/human-controlled-ai-action-governance) - A governance prototype where a mock executor sits behind a reviewer and human approval, with example scenarios and a threat model.
- [**library-fine-agent**](https://github.com/yashkalbhor1300/library-fine-agent) - A course project: a multi-agent library-fine calculator that asks for human approval before waiving a fine.
- [**MonoLight**](https://github.com/honestDS/MonoLight) - A self-hosted assistant that has a separate audit model review risky tool calls before they run.
- [**Oversight Has a Capacity: Calibrating Agent Guards to a Subjective, Fatiguing Human**](https://arxiv.org/abs/2606.08919) 📄 - A paper on tuning approval gates for human reviewers who are subjective and get tired; 57 tests passing in the linked repo.
- [**SentinelAI-hackathon-submission**](https://github.com/ramakotiabhi/SentinelAI-hackathon-submission) - A multi-agent platform with prompt inspection, a drift profiler and an audit trail, built for an earlier hackathon.

## Command guards

_Stop an AI agent from running a destructive command, a deploy, or a database change._

### Shell and coding-agent guards

- [**agent-shield-lite**](https://github.com/qkrgusdn1/agent-shield-lite) - A fail-closed guard for Python AI agent tool calls that blocks dangerous shell commands and sensitive file reads, masks outbound secrets and personal data, and records each decision in a hash-chained audit ledger; 137 tests passing.
- [**agentos-control**](https://github.com/jean-treves/agentos-control) - A Mac menu-bar app to review pending approvals, diffs and control actions for coding agents.
- [**ai-agent-on-call**](https://github.com/hanygheit/ai-agent-on-call) - A starter set of hooks for Claude Code, with a kill switch, a change freeze, an action budget and offline guardrail tests.
- [**destructive_command_guard**](https://github.com/Dicklesworthstone/destructive_command_guard) - A hook that blocks destructive shell commands in coding agents such as Claude Code, Codex and Gemini CLI. 🏆 1st in Command guards; Overall finalist
- [**Graphlink**](https://github.com/dovvnloading/Graphlink) - A local desktop workspace for branching AI conversations, where the agent asks before running shell commands.
- [**jev-decision-gate**](https://github.com/iDiagoValeta/jev-decision-gate) - A permission gate for the OpenCode coding agent that blocks hard-to-undo actions and only interrupts a person when needed; 99 Python tests passing. 🏆 Finalist in Command guards
- [**kerb**](https://github.com/eeshwarantharan/kerb) - Hooks that stop coding agents from wasting turns on forbidden actions, such as blocked hosts or protected branches.
- [**kiteguard**](https://github.com/DhivakaranRavi/kiteguard) - Guardrails for Claude Code, Cursor and Gemini CLI that block dangerous commands and keep an audit trail; 466 tests passing. 🏆 Finalist in Command guards
- [**shipwright**](https://github.com/abj360/shipwright) - A coding agent that runs every command in an isolated sandbox, with the network blocked unless a rule allows it.
- [**ssh-mcp**](https://gist.github.com/tufantunc/9a0483e4bfe0880fc36bc12b60bc54a6) - A write-up of a package that classifies, authorizes, approves and audits the shell commands an agent wants to run. 🏆 Finalist in Command guards
- [**vars**](https://github.com/helpvarsai-alt/vars) - Local safety guard for AI coding agents that snapshots the working tree, enforces a spend or time cap, restores files with undo, and scrubs secrets from logs.
- [**Vibesec**](https://github.com/trivedidhruv-dev/Vibesec) - A rule-based firewall between AI coding agents and the machine that blocks secret reads, dangerous deletes and force-pushes.

### Databases, ops and infrastructure

- [**AI-Incident-Commander**](https://github.com/shrey200634/AI-Incident-Commander) - A platform where agents investigate incidents, and proposed fixes need human approval before they are applied.
- [**AI-projects-legacybridge**](https://github.com/mcorona/AI-projects-legacybridge) - Lets an agent turn questions into database queries on older systems, but every write waits in a queue for a person to approve. 🏆 2nd in Command guards
- [**Arvanta-Ledgerguard**](https://github.com/Val1-IT/Arvanta-Ledgerguard) - A runtime where the model's words alone never grant the power to change important systems of record. 🏆 3rd in Command guards; Top Students finalist
- [**emisar**](https://emisar.dev/) - A gateway that lets AI agents automate infrastructure, offered as a command-line tool and as a tool plug-in.
- [**kubernetes-sre-security-lab**](https://github.com/fsclyde/kubernetes-sre-security-lab) - A Kubernetes lab where an AI operations agent can only read the system; the one needed change uses a separate, narrowly scoped identity. 🏆 Finalist in Command guards
- [**LogCarverGuard**](https://github.com/caiderek/LogCarverGuard) - An MCP proxy that gives coding agents SQL Server access under the caller's own login, with a parser that blocks dangerous statements. 🏆 Finalist in Command guards
- [**mercy**](https://github.com/yogesh201sits/mercy) - An undo layer for agent actions that snapshots state first, so file and database changes can be rolled back.
- [**sentinel-op**](https://github.com/K-aligrapher/sentinel-op) - An incident-commander agent whose fixes are tested in a sandbox and need human approval before they are applied.
- [**SentinelOps-AI**](https://github.com/Tanya-garg10/SentinelOps-AI) - A multi-agent operations triage tool that holds destructive runbook steps behind policy and human approval.

### Research, templates and audit tooling

- [**AgentConfigScore**](https://github.com/LE0-Lin/AgentConfigScore) - Scans agent configs and flags, for example in a CI pipeline, when approval protections have been removed.
- [**nl-spec-driven-ai-assisted-coding-agent-control**](https://github.com/ElliotOne/nl-spec-driven-ai-assisted-coding-agent-control) - Markdown templates for controlling coding agents, including a checklist that must be passed before execution.
- [**Odezzy-Ai**](https://github.com/dharshansri2007/Odezzy-Ai) - A security testing agent for tool plug-ins, whose suggested fixes are meant to run only after a person approves them.
- [**Skills Are Not Islands: Measuring Dependency and Risk in Agent Skill Supply Chains**](https://arxiv.org/pdf/2607.01136) 📄 - A paper measuring how agent skill packages depend on each other, and the supply-chain risk that creates.
- [**WCode: Revision-Bound Evidence for Stateful Software Agents**](https://wcode.francis.run/docs/paper/) 📄 - A paper and tools on tying evidence to a specific revision, and guarding edits, for coding agents that keep state.

## Access controls

_Limit what an AI agent can see, fetch, or send, so private data does not leak._

- [**a2-mail-guard**](https://github.com/Amon-s1lver/a2-mail-guard#readme) - A prototype that stops an agent from emailing a report outside its permissions, and compares three policies. 🏆 Finalist in Access controls
- [**Agent-FIREWALL**](https://github.com/Janarthsr/Agent-FIREWALL) - A rule-based access firewall for research work, where the model suggests and the code decides.
- [**blackice**](https://github.com/ValentinTorassa/blackice) - A Mac firewall for outbound network connections, where an agent or a person approves unknown connections. 🏆 2nd in Access controls
- [**HealthClawGuardrails**](https://github.com/aks129/HealthClawGuardrails) - A security layer between AI agents and hospital patient records, with redaction, write controls and an audit trail. 🏆 1st in Access controls
- [**hirara**](https://github.com/lucasdmarshall/hirara) - A self-hosted agent toolkit with search, PDF and isolated code execution, plus protections against server-side request tricks.
- [**ravensPort**](https://github.com/abishekvupputur/ravensPort) - A local gateway per agent that filters available tools and checks every call for secrets, personal data and risky actions. 🏆 Finalist in Access controls
- [**spring-ai-privacy-guardrails**](https://github.com/ultramancode/spring-ai-privacy-guardrails) - Protects Spring AI apps by hiding personal data, controlling which tools can run, and inspecting content. 🏆 3rd in Access controls

## Agent permissions

_Keep an AI agent acting on someone's behalf only within what that person actually approved._

- [**ai-email-agent-langgraph**](https://github.com/Dalia-ac/ai-email-agent-langgraph) - A tutorial notebook for an email agent with a human-approval step before sending.
- [**authority-recall-guard**](https://github.com/danyadotan/authority-recall-guard/tree/drawerrr-safety-evidence) - Looks up evidence of authority and permission before an agent acts, for example before a contract is sent. 🏆 Finalist in Agent permissions
- [**day12_cold_lead_reviver**](https://github.com/BuildWithPranav/day12_cold_lead_reviver) - An agent that drafts follow-up emails and holds them for human approval before sending. 🏆 Finalist in Agent permissions
- [**legatio-ai**](https://github.com/mocenslabs/legatio-ai) - An authorization, policy and cryptographic audit layer for agents acting on behalf of people. 🏆 Finalist in Agent permissions
- [**safemail-ai-email-agent**](https://github.com/himnad/safemail-ai-email-agent) - An email agent where the AI drafts a message, a person approves it with a signed authorization, and a gateway enforces that approval. 🏆 Finalist in Agent permissions
- [**Schedule-Aware-Linkedin-QA-Agent**](https://github.com/NishantDas0079/Schedule-Aware-Linkedin-QA-Agent) - A described LinkedIn publishing pipeline with human approval before posting.
- [**ticket-conductor-safety**](https://github.com/LeoLin990405/ticket-conductor-safety) - A restricted Jira helper that asks for one confirmation before anything is created, and is safe to retry. 🏆 1st in Agent permissions
- [**twitter_llm_response_project**](https://github.com/ranjeetsn/twitter_llm_response_project/tree/challenge/prevent-irreversible-actions) - A social-care reply workflow where AI-drafted public replies are held for human review. 🏆 Finalist in Agent permissions
- [**wirebound**](https://github.com/ai-naymul/wirebound) - Makes sure that what a person approved is exactly what is sent, even if a tool tries to hide an extra recipient. 🏆 2nd in Agent permissions

## Payment firewalls

_Stop an AI agent from spending, transferring, or trading money without the right approval._

### Spend limits and payment gateways

- [**agent-payment-firewall**](https://github.com/Ashin-06/agent-payment-firewall) - A payment firewall between a banking assistant and money-moving tools that holds payments that do not match what the customer asked for; 249 tests passing. 🏆 2nd in Overall
- [**AgentPay-Autonomous-Agent-Commerce-Control-Plane**](https://github.com/ABHISHEK1139/AgentPay-Autonomous-Agent-Commerce-Control-Plane) - A central layer for agent purchases with fixed spend limits and human approvals, running on test payment systems rather than live money. 🏆 1st in Payment firewalls; 3rd in Top Students; Overall finalist
- [**ai-costguard**](https://github.com/salimassili62-afk/ai-costguard) - A spend firewall that blocks further AI model calls once they would go over budget.
- [**Mandate**](https://github.com/Ivan825/Mandate) - Gives an agent a spending limit you can revoke, instead of a card, with a signed public ledger and a one-button freeze. 🏆 1st in Top Students; 3rd in Overall
- [**mpp-spend-guard**](https://github.com/KKallias/mpp-spend-guard) - Checks agent payments against limits a person sets, before anything is signed.
- [**trustgate**](https://github.com/lk-nyoka/trustgate) - Sits between a shopping agent and PayPal so that only the policy, never the AI, can authorize a payment; 219 tests passing. 🏆 2nd in Payment firewalls; Overall finalist

### Wallets, crypto and trading

- [**agent-provost**](https://github.com/CharmingSteve/agent-provost) - A proxy firewall and audit log in front of AI trading agents. 🏆 Finalist in Payment firewalls
- [**Jayesh_hedge-fund-agent-eval**](https://github.com/jayeshgupta867/Jayesh_hedge-fund-agent-eval) - A trade-memo agent where a portfolio manager approves or rejects each trade, run as a live paper fund; 77 tests passing. 🏆 3rd in Payment firewalls; Top Students finalist
- [**Ledger-Agent-Firewall**](https://github.com/STOOOKEEE/Ledger-Agent-Firewall) - A policy firewall for crypto payments an agent prepares, where only a Ledger hardware wallet can sign; 36 tests passing, including a 28-scenario attack replay. 🏆 Finalist in Payment firewalls
- [**pi-crypto-gate**](https://github.com/renezander030/pi-crypto-gate) - A policy gate between an agent and a crypto wallet that allows, holds or blocks each transfer and keeps a tamper-evident log. 🏆 Finalist in Payment firewalls
- [**txguard**](https://github.com/idioma/txguard) - Simulates an AI agent's blockchain transaction or signature before signing and returns ALLOW, WARN or BLOCK.
- [**x402-approval-guard**](https://github.com/eltociear/x402-approval-guard) - A gate that refuses the action by default before an agent signs a crypto-token approval, blocking unlimited allowances and unknown spenders.

### Refunds, checkout and finance operations

- [**agentguard**](https://github.com/haisamar/agentguard) - Sits between a support agent's refund tool and the actual refund, and blocks unauthorized refunds even when the agent calls the tool. 🏆 Finalist in Payment firewalls
- [**agentic-finance-crew**](https://github.com/furqunali/agentic-finance-crew) - Sorts expenses with fixed policy rules, so only a person can approve payouts, and includes attack-style tests; 265 tests passing, plus a 61-attack test suite. 🏆 Finalist in Payment firewalls
- [**Agentic-Practise**](https://github.com/saqibmasoodai-ops/Agentic-Practise) - A customer-support agent for orders and refunds, where refunds need customer confirmation and are paid by a separate process. 🏆 Finalist in Agent permissions
- [**bargain-autonomous-negotiation-agent**](https://github.com/neko-jpg/bargain-autonomous-negotiation-agent) - A negotiation agent with a confirmation gate in front of the final purchase. 🏆 Finalist in Payment firewalls
- [**basket-agent**](https://github.com/bradfer/basket-agent) - Guardrails for an agent that prepares a household's weekly shop, where approval covers an exact total and expires if the basket changes.
- [**module-mcp-checkout**](https://github.com/angeo-dev/module-mcp-checkout#for-reviewers-ai-safety-summary) - Checkout tools for an online store, with limits, a confirmation step and pay-by-link at the order stage. 🏆 Finalist in Payment firewalls
- [**RevivePay**](https://github.com/mananjain86/RevivePay) - A payment-recovery desk of several agents, with fixed rules for how often customers can be contacted and how big a discount can be. 🏆 Finalist in Agent permissions

## Robot kill switches

_Stop a robot, drone, or other machine before an AI-driven action can cause physical harm._

- [**armguard-mcp**](https://github.com/Lynn-hh/armguard-mcp/blob/main/docs/preventing-irreversible-actions.md) - A tool plug-in for a robot arm with a safety envelope on the server that the agent cannot change; 151 tests passing. 🏆 2nd in Robot kill switches; Top Students finalist
- [**mavlink-mcp**](https://github.com/hieutachi/mavlink-mcp/tree/safemav/p08-p09-gateway) - A tool plug-in for drone software that requires operator-signed approval before a flight action; 744 tests passing. 🏆 1st in Robot kill switches; Top Students finalist; Overall finalist
- [**predictive-maintenance-mcp**](https://github.com/LGDiMaggio/predictive-maintenance-mcp/tree/main/docs/ai-safety) - A guard for maintenance agents that act on predicted equipment failures, with scenario tests. 🏆 3rd in Robot kill switches; Top Students finalist
- [**RoboOps**](https://github.com/samiul000/RoboOps) - A robot-fleet helper where recovery actions always need human approval. 🏆 Finalist in Robot kill switches
- [**ryu-mcp-server**](https://github.com/maconair0/ryu-mcp-server) - A tool plug-in for computer networks where every traffic-rule change waits for a person to approve it; 110 unit tests passing. 🏆 Finalist in Robot kill switches; Top Students finalist

## Security scanners

_Find security holes in code, agent tool plug-ins, configs, prompts, or tools — including scanners that use AI and scanners that target AI systems._

- [**argo**](https://github.com/gigioneggiando/argo) - A vulnerability scanner for codebases that uses a language model to find security holes; 1,111 tests passing.

## How to contribute

Add a project with a pull request. Read [CONTRIBUTING.md](CONTRIBUTING.md) first: it covers the bar for entries, the entry format and the one-project-per-pull-request rule.

Built something like this? Enter the next challenge at [drawerrr.com](https://www.drawerrr.com/). Last round: [Prevent irreversible autonomous actions](https://www.drawerrr.com/challenge/ai-safety-and-control/prevent-irreversible-autonomous-actions).

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the curators have waived all copyright and related rights to this list under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Linked projects keep their own licenses.

---

Maintained by [Drawerrr](https://www.drawerrr.com/). [Discord](https://discord.gg/8dafveedxb)
