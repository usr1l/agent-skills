# Agent skills

[Engineering Planning](skills/engineering-planning/SKILL.md) helps a coding agent turn a software request into a plan you can check before implementation. It looks for the constraints that could change the decision, then lays out the work, failure cases and ways to verify the result.

For example, suppose your uploader needs to handle 35 files per second. The service allows 100 requests per second, other jobs use 10, and each file takes three requests. That leaves capacity for **30 files per second**. Adding workers cannot reach the target. The [sample plan](benchmarks/v0.2.0/cases/56.md) sets a budget of about 2.57 requests per file, including retries, and checks how the service could meet it.

[Install in Codex](#install-in-codex) · [Browse 70 worked examples](benchmarks/v0.2.0/README.md#all-70-cases) · [Download v0.2.0](https://github.com/usr1l/agent-skills/releases/tag/v0.2.0)

## Install in Codex

In a Codex conversation, ask the built-in skill installer to install the tagged version.

```text
$skill-installer install https://github.com/usr1l/agent-skills/tree/v0.2.0/skills/engineering-planning
```

To install manually, download [engineering-planning.zip](https://github.com/usr1l/agent-skills/releases/download/v0.2.0/engineering-planning.zip) and extract it into `~/.agents/skills/`. The resulting path should be `~/.agents/skills/engineering-planning/SKILL.md`. For a single repository, use its `.agents/skills/` directory instead. Choose one installation location to avoid duplicate entries.

If your client accepts a plugin archive with a root `plugin.json`, use [engineering-planning-plugin.zip](https://github.com/usr1l/agent-skills/releases/download/v0.2.0/engineering-planning-plugin.zip) instead.

In the Codex CLI or IDE, type `$` to find the skill. If it does not appear, restart Codex. See the [Codex skills guide](https://developers.openai.com/codex/skills/) for discovery and installation details.

## Try it

```text
$engineering-planning Our uploader averages 22 files per second and needs
to sustain 35. We have a shared limit of 100 requests per second. Other
jobs use 10, and every file needs three requests. We cannot raise the
quota. Plan the optimization and explain how to test it.
```

Try adding “Keep the answer under 150 words” or “Give me only the decisions we need to make first.” The skill treats those as instructions for that request. Asking for a plan does not authorize code changes, experiments or publication.

## How it works

The [routing guide](skills/engineering-planning/references/ROUTING.md) covers new projects, features, bug fixes, refactors, migrations, optimizations and investigations. The agent checks its initial choice against the available evidence. For example, [one report of missing notes](benchmarks/v0.2.0/cases/24.md) led to an investigation that protected the device copy before testing a suspected cache change.

For substantial work, the [planning guide](skills/engineering-planning/references/PLANS.md) covers the goal, constraints, design choices, implementation order and verification in ten sections. Small requests can take [three sentences](benchmarks/v0.2.0/cases/01.md). When delegation is available and permitted, a [separate reviewer](skills/engineering-planning/references/REVIEW.md) checks substantive plans. Otherwise the author performs the checks and discloses that limitation.

## Benchmark

The [v0.2.0 benchmark](benchmarks/v0.2.0/README.md) includes 70 original requests, seven comparisons with the previous edition and two shorter follow-ups. AI readers preferred the current edition in all seven comparisons. Its paired responses used 55% more words in total. The benchmark assessed plans for fictional scenarios. No one implemented or tested the proposed systems.

[Compare the two inventory migration plans](benchmarks/v0.2.0/cases/47.md) or [download the searchable offline report](https://github.com/usr1l/agent-skills/releases/download/v0.2.0/engineering-planning-benchmark.html).

## Feedback and license

If a plan missed a constraint, [open an issue](https://github.com/usr1l/agent-skills/issues) with a minimal example, the skill version and the decision you expected. Remove private code, credentials and customer data first.

The skill and benchmark materials are available under the [MIT License](LICENSE).
