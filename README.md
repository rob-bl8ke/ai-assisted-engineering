# AI-Assisted Engineering

A personal collection of skills, tools, experiments and practical guidance for AI-assisted software engineering.

The objective is to improve engineering quality and productivity without introducing unnecessary complexity, context overhead or maintenance.

This repository complements [Matt Pocock's skills](https://github.com/mattpocock/skills). It is not intended to replicate his engineering framework or teach agents everything they already know. To see how to use Pocock's skills, [navigate here](.\docs\pocock-skills-workflow.md).

## Philosophy

- Prefer established, well-maintained solutions over building our own.
- Prefer reusable engineering disciplines over exhaustive language and framework instructions.
- Use the agent's existing knowledge and the codebase as primary sources of context.
- Keep project-specific conventions, decisions and constraints in the projects they govern.
- Enforce mechanical rules with deterministic tooling wherever practical.
- Treat custom skills as a response to demonstrated needs, not anticipated ones.
- Keep instructions short, composable and easy to maintain.

## Repository structure

| Location | Purpose |
| --- | --- |
| `skills/` | Custom, reusable agent capabilities that provide distinct value. |
| `personas/` |	Optional agent conversational styles, independent of engineering practices. |
| `docs/` | Engineering guidance, research findings and lessons learned. |
| `experiments/` | Exploratory work that has not yet been adopted. |
| `scripts/` | Standalone deterministic tools and automation. |
| `templates/` | Reusable starter artifacts and templates. |

These are permitted locations, not mandatory directories. Create them only when needed. Each skill's own supporting scripts, references and assets should remain with that skill.

## Choosing the right solution

Consider these options in order, using more than one where appropriate.

| If the need is... | Prefer... |
| --- | --- |
| Already addressed adequately by an existing solution | Adopt that solution. |
| A rule that can be checked reliably | A linter, formatter, test, build configuration or script. |
| Information readily available in the codebase or official documentation | Discovery or reference, rather than duplicating it. |
| A project-specific convention or architectural decision | Documentation in the consuming project. |
| A useful fact, lesson or example | A short document or template. |
| An uncertain idea | An experiment, not an active skill. |
| A recurring engineering task requiring judgement or a guided workflow | A custom skill, if existing solutions are insufficient. |

## When to introduce a custom skill

A new skill should satisfy all of the following:

- It addresses an observed, recurring engineering need.
- Existing skills or tools do not address that need adequately.
- It provides meaningful value beyond generic model knowledge and project documentation.
- A guided workflow or bundled capability is a suitable way to solve the problem.
- Its expected benefit justifies its maintenance cost.

Start with the smallest useful implementation. Validate it on representative work before promoting it from an experiment into the active collection.

Avoid creating a new skill merely because a language, framework, pattern or topic exists. Specialised technical skills are welcome when they solve a demonstrated problem.

## Maintaining the collection

- Install Pocock's skills independently and let upstream maintain them. Do not copy or fork them into this repository by default.
- Keep local extensions focused on capabilities that the upstream collection does not provide sufficiently.
- Avoid overlapping skills, duplicate instructions, conflicting rules and unnecessary dependencies.
- Prefer improving a suitable existing skill over creating a competing one.
- Keep detailed reference material out of core instructions unless it is genuinely necessary.
- Document important external dependencies and installation requirements. Review upstream changes that could affect local workflows.
- Update affected references and check dependent skills when moving, renaming or removing material.
- Keep experiments separate from active skills. Promote them based on evidence, not the effort already invested.
- Retire material that no longer adds value. Use Git history for merged work and verified archival tags for unmerged experiments when preservation is needed. Do not maintain an active archive directory simply to avoid deleting obsolete material.

Do not introduce additional governance processes, abstraction layers or repository structures without a demonstrated need.

## Validation

When introducing or changing a skill, tool or workflow:

1. Describe the problem and the intended improvement.
2. Check for an existing solution and unintended overlap.
3. Make the smallest change that addresses the problem.
4. Exercise the change on a representative task; run relevant deterministic checks where available.
5. Retain, refine or retire it according to the results.

Record meaningful limitations and findings. Do not confuse a well-written instruction with evidence that it works.

## Working with agents

This README is human-facing documentation and may grow to include examples, rationale and usage guidance.

[AGENTS.md](AGENTS.md) is the authoritative, self-contained set of operational instructions for agents maintaining this repository. Agents need not read the README unless it is relevant to their task. Keep shared maintenance principles consistent across both files, but do not copy human-facing explanations or examples into agent instructions.

For Claude Code, the root `CLAUDE.md` can import those instructions using `@AGENTS.md`. Avoid maintaining separate copies of the same rules for different agents.

## Guiding principle

**Adopt before building. Automate before instructing. Document before creating a skill. Experiment before committing to maintenance.**
