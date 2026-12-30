# Engineering Planning

An open-source planning skill for AI coding agents.

Engineering Planning provides a structured methodology for designing software projects, developing new features, fixing bugs, restructuring existing code and investigating technical problems.

It guides your AI agent through the engineering decisions that precede implementation, from understanding your requirements and investigating existing code to evaluating alternative approaches and developing a verification strategy.

The goal is to produce a plan that you can understand, review, challenge and approve before development begins.

[Download](https://github.com/usr1l/agent-skills/releases/tag/v0.2.0) · [Skill files](https://github.com/usr1l/agent-skills/tree/main/skills/engineering-planning) · [Benchmark results](#benchmarks) · [Change history](CHANGELOG.md) · [License](https://github.com/usr1l/agent-skills/blob/main/LICENSE)

## Why use it?

AI coding agents can already generate implementation plans. The quality of those plans depends partly on the instructions they receive, the context available to them and how thoroughly they investigate the problem.

An agent might propose a solution without establishing the underlying cause of a bug, introduce unnecessary dependencies, overlook existing functionality or leave important implementation decisions unresolved.

Engineering Planning gives the agent a reusable set of instructions for approaching these problems consistently.

It asks the agent to:

- Understand the intended outcome and establish what success looks like.
- Investigate the existing codebase, architecture and dependencies.
- Distinguish established facts from assumptions.
- Identify conflicting requirements and unresolved decisions.
- Evaluate alternative approaches and their trade-offs.
- Account for failure scenarios, compatibility and recovery.
- Organize implementation into logically ordered steps.
- Establish how each requirement will be verified.
- Independently review substantial plans when delegation is available.

You can specify your requirements naturally without repeating these instructions every time you request a plan.

## How to use it

Once installed, invoke the skill alongside your request in a Codex conversation.

### Planning a new project

```text
$engineering-planning

I want to build a personal finance application that lets me
import transactions, categorize expenses and visualize monthly
spending.

Help me design the first usable version. I want to keep
everything local for now.
```

### Adding a feature

```text
$engineering-planning

I want to add user authentication to this application.

Investigate the existing architecture and develop a plan that
integrates with our current systems without introducing
unnecessary dependencies.
```

### Investigating a problem

```text
$engineering-planning

Some users are reporting that their notes disappear when
they go offline.

We suspect the latest caching changes, but we haven't
reproduced the problem. Develop a plan to investigate it.
```

You can also ask the agent to revise an existing plan, review someone else's proposal or focus on a particular engineering decision.

By default, the agent returns its plan in the conversation. Implementation requires a separate instruction.

## What does a generated plan look like?

Consider this request from our benchmark.

> A single customer says last Thursday's notes disappeared when they went offline. Everyone else is fine. No one has reproduced it and we haven't seen their device or logs. Somebody thinks it's the last cache change. What should the fix plan be? Keep it brief.

The agent recognized that the suspected cause remained unverified and produced an investigation plan.

The following is an excerpt from its response.

> **Investigate Thursday’s missing notes**
>
> One unreproduced report leaves data loss and the cache theory unconfirmed. Preserve device state. Avoid clearing storage, reinstalling or forcing sync.
>
> With consent, confirm the date, time zone, device OS, app build, last save and sync, and whether the notes already reappeared online. Check which notes should work offline. Compare available local records, sync logs and server history read-only, matching account, note IDs and timestamps to resolve discrepancies.
>
> If notes exist locally but stay hidden, trace offline reads and filters. For server-only copies, check downloads and eviction. Escalate any sign of lost edits immediately for recovery.

[Read the complete plan and evaluation](https://github.com/usr1l/agent-skills/blob/main/benchmarks/v0.2.0/cases/24.md)

## Architecture

Engineering Planning consists of a primary `SKILL.md` file and a collection of specialized Markdown reference files.

The primary file coordinates the planning process. The agent loads additional references according to the work being requested.

```text
engineering-planning/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── ROUTING.md
    ├── PLANS.md
    ├── REVIEW.md
    └── types/
        ├── NEW-PROJECT.md
        ├── FEATURE.md
        ├── BUGFIX.md
        ├── REFACTOR.md
        ├── MIGRATION.md
        ├── OPTIMIZATION.md
        └── INVESTIGATION.md
```

### Core components

| File | Responsibility |
|---|---|
| [SKILL.md](https://github.com/usr1l/agent-skills/blob/main/skills/engineering-planning/SKILL.md) | Coordinates the planning workflow, instruction priorities and user authorization boundaries. |
| [ROUTING.md](https://github.com/usr1l/agent-skills/blob/main/skills/engineering-planning/references/ROUTING.md) | Determines the appropriate planning category, investigation depth and scope. |
| [PLANS.md](https://github.com/usr1l/agent-skills/blob/main/skills/engineering-planning/references/PLANS.md) | Defines the shared ten-section engineering planning methodology. |
| [REVIEW.md](https://github.com/usr1l/agent-skills/blob/main/skills/engineering-planning/references/REVIEW.md) | Defines the independent review process and how findings are evaluated. |
| [types/](https://github.com/usr1l/agent-skills/tree/main/skills/engineering-planning/references/types) | Provides specialized guidance for seven categories of engineering work. |
| [openai.yaml](https://github.com/usr1l/agent-skills/blob/main/skills/engineering-planning/agents/openai.yaml) | Provides display metadata and the default invocation prompt. |

This modular structure allows individual planning methodologies to be maintained independently while sharing a common set of engineering principles.

## Seven specialized planning categories

Different engineering problems require different approaches to investigation, design and verification.

| Category | Primary focus | Example |
|---|---|---|
| [New project](https://github.com/usr1l/agent-skills/blob/main/skills/engineering-planning/references/types/NEW-PROJECT.md) | Foundational architecture, requirements and initial scope | [Workshop booking system](https://github.com/usr1l/agent-skills/blob/main/benchmarks/v0.2.0/cases/07.md) |
| [Feature](https://github.com/usr1l/agent-skills/blob/main/skills/engineering-planning/references/types/FEATURE.md) | Integration, existing functionality and component reuse | [Document approval workflow](https://github.com/usr1l/agent-skills/blob/main/benchmarks/v0.2.0/cases/17.md) |
| [Bug fix](https://github.com/usr1l/agent-skills/blob/main/skills/engineering-planning/references/types/BUGFIX.md) | Reproduction, diagnosis, correction and regression prevention | [Duplicate voucher redemption](https://github.com/usr1l/agent-skills/blob/main/benchmarks/v0.2.0/cases/27.md) |
| [Refactor](https://github.com/usr1l/agent-skills/blob/main/skills/engineering-planning/references/types/REFACTOR.md) | Structural improvements while preserving existing behavior | [Streaming log parser](https://github.com/usr1l/agent-skills/blob/main/benchmarks/v0.2.0/cases/37.md) |
| [Migration](https://github.com/usr1l/agent-skills/blob/main/skills/engineering-planning/references/types/MIGRATION.md) | Data integrity, compatibility, transition and recovery | [Live inventory migration](https://github.com/usr1l/agent-skills/blob/main/benchmarks/v0.2.0/cases/47.md) |
| [Optimization](https://github.com/usr1l/agent-skills/blob/main/skills/engineering-planning/references/types/OPTIMIZATION.md) | Performance measurement, bottleneck identification and measurable improvements | [Rendering performance](https://github.com/usr1l/agent-skills/blob/main/benchmarks/v0.2.0/cases/57.md) |
| [Investigation](https://github.com/usr1l/agent-skills/blob/main/skills/engineering-planning/references/types/INVESTIGATION.md) | Evidence collection, competing explanations and technical uncertainty | [Declining checkout conversion](https://github.com/usr1l/agent-skills/blob/main/benchmarks/v0.2.0/cases/67.md) |

The agent can combine multiple categories when a project involves several distinct engineering problems.

## How the planning process works

### 1. Understand the request

The agent identifies the intended outcome, user requirements, project-specific instructions and known constraints.

It identifies decisions that require clarification and flags genuine conflicts or potentially destructive ambiguity.

### 2. Select the appropriate planning methodology

The agent provisionally classifies the request and reads the relevant specialized references.

This determines what information it should investigate and which engineering considerations deserve particular attention.

### 3. Investigate and validate

The agent examines relevant source code, documentation, dependencies, existing functionality and tests when available.

It then reassesses its initial classification against the evidence.

For example, a request to fix a bug may become an investigation if the reported failure cannot be reproduced.

### 4. Develop the plan

The agent applies the shared planning methodology alongside the selected specialized guidance.

A comprehensive engineering plan contains ten sections.

| Section | Purpose |
|---|---|
| 1. Purpose, context and objectives | Establish the problem and intended outcome. |
| 2. User requirements and acceptance criteria | Define what successful delivery means. |
| 3. Existing system and technical context | Establish the current architecture and dependencies. |
| 4. Assumptions, constraints and limitations | Identify uncertainties and factors affecting the design. |
| 5. Functional requirements | Describe what the system must do. |
| 6. Non-functional requirements | Establish applicable performance, security, reliability and maintainability requirements. |
| 7. Scope and exclusions | Define what the work includes and excludes. |
| 8. Alternative approaches and trade-offs | Evaluate viable solutions and justify the recommendation. |
| 9. Proposed system design and implementation | Describe architecture, data flow, failure handling and implementation order. |
| 10. Testing and verification strategy | Establish how the completed work will be evaluated. |

[Read the complete planning methodology](https://github.com/usr1l/agent-skills/blob/main/skills/engineering-planning/references/PLANS.md)

### 5. Review the plan

For substantial engineering work, the skill instructs the primary agent to request an independent review from another agent operating in a fresh context, when available and permitted.

The reviewer examines the original request, proposed plan and supporting evidence for:

- Missing or misunderstood requirements.
- Unsupported assumptions.
- Unnecessary additions to the project scope.
- Architectural inconsistencies.
- Implementation feasibility.
- Failure and recovery scenarios.
- Gaps in testing and verification.

The primary agent evaluates each finding and makes corrections where warranted.

When independent review is unavailable, the primary agent performs the review itself and discloses that limitation.

## Adapting to project complexity

The skill treats three aspects of planning independently.

**Delivery scope** determines how much functionality the project needs to deliver.

**Planning depth** determines how thoroughly the agent should investigate the problem and evaluate its proposed solution.

**Response length** determines how much detail the agent presents to you.

For example, a small application handling sensitive customer information may require substantial security considerations. A complex database migration may require extensive investigation even when you only want a concise recommendation.

You can customize these aspects through your prompt.

```text
Keep the initial release limited to an MVP.
```

```text
Investigate the architecture thoroughly, but summarize
the proposed changes in under 300 words.
```

```text
Focus specifically on implementation order, potential
failure scenarios and recovery strategies.
```

The ten-section structure serves as the default for comprehensive plans. The agent can combine or omit sections when they serve little purpose for a particular request.

## Benchmarks

### Does the skill help?

We gave the same 140 engineering requests to fresh sessions of `gpt-6.3-astra`, once with the v0.2.0 skill and once without it. Two AI evaluators read the plans without labels. The primary evaluator (`gpt-6.2-astra`) found the largest difference in how often the plans covered the requirements. The second (`gpt-6.3-astra`) saw the same trend with the order reversed.

| Primary evaluation | With the skill | Without the skill |
|---|---:|---:|
| Ready to use | 133/140 | 110/140 |
| Covered requirements and material failure cases | 140/140 | 123/140 |
| Stayed on task and followed the requested format | 138/140 | 137/140 |
| Median time to produce a plan | 56 s | 22 s |

The evaluator preferred the guided plan 58 times, saw a tie 71 times and preferred the other plan 11 times. Both groups could ask for a second opinion. The guided sessions did so 89 times and the others never did. Guided plans used 47.6% more words overall. Under a separate 300-word limit, both groups had nine ready plans out of 14. The scores describe this workflow, selected prompts and AI reviewers.

**Did the plans improve the code?** We tested ten tasks with `gpt-6.3-astra` and `gpt-6.2-sol`. Each model tried each task twice per condition. The request alone, an ordinary plan and a guided plan each produced 40/40 passes. These checks found no coding advantage. All models used medium reasoning effort.

[Compare the 140 pairs](benchmarks/paired-v0.2.0/cases.md) · [Planning results](benchmarks/paired-v0.2.0/planning.md) · [Coding results](benchmarks/paired-v0.2.0/coding.md) · [What the tests missed](benchmarks/paired-v0.2.0/findings.md) · [Method and downloads](benchmarks/paired-v0.2.0/README.md)

### Earlier study

The [first study](benchmarks/v0.2.0/README.md) covered 70 requests, seven comparisons with the previous planning instructions and two word-limit follow-ups. All seven comparisons favored v0.2.0. The paired study above regenerated plans for those 70 prompts and 70 new ones, this time comparing against an agent with no planning skill. The two studies answer different questions.

[Browse the first 70 examples](benchmarks/v0.2.0/README.md#all-70-cases) · [Original offline report](https://github.com/usr1l/agent-skills/releases/download/v0.2.0/engineering-planning-benchmark.html) · [Original data](https://github.com/usr1l/agent-skills/releases/download/v0.2.0/engineering-planning-benchmark-data.zip)

## Installation

### Codex

Ask Codex to install the skill directly from GitHub.

```text
$skill-installer install https://github.com/usr1l/agent-skills/tree/v0.2.0/skills/engineering-planning
```

Once installed, invoke it using:

```text
$engineering-planning
```

### Manual installation

1. Download [engineering-planning.zip](https://github.com/usr1l/agent-skills/releases/download/v0.2.0/engineering-planning.zip).
2. Extract the `engineering-planning` directory into your skills directory.
3. Confirm that the following file exists.

```text
~/.agents/skills/engineering-planning/SKILL.md
```

For repository-specific installation, use the project's `.agents/skills/` directory.

See the [official Codex skills documentation](https://developers.openai.com/codex/skills/) for additional installation and configuration options.

### Plugin installation

A separate [plugin package](https://github.com/usr1l/agent-skills/releases/download/v0.2.0/engineering-planning-plugin.zip) is available for clients supporting the included `plugin.json` format.

## Customization

All planning instructions are written in Markdown and can be modified to accommodate your engineering practices.

You can customize individual planning categories, adapt the default plan structure, introduce project-specific requirements or modify the review process.

For temporary changes, specify your preferences directly in the prompt. For persistent project-specific requirements, use your project's `AGENTS.md` file.

## Contributing

Contributions, suggestions and additional benchmark scenarios are welcome.

If you encounter a planning failure, please include the original request, generated plan, skill version and an explanation of what the plan overlooked.

Remove sensitive information before submitting examples.

[Open an issue](https://github.com/usr1l/agent-skills/issues)

## License

This project is open source and available under the [MIT License](https://github.com/usr1l/agent-skills/blob/main/LICENSE).
