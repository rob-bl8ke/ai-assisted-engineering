# AI-Assisted Engineering

A personal collection of practices, skills, tools and experiments for AI-assisted software engineering.

The objective is to improve engineering quality, productivity and shared technical understanding without introducing unnecessary process, complexity or context overhead.

## Approach

- Prefer established, maintained engineering skills over custom alternatives.
- Preserve human ownership of important engineering decisions.
- Prefer deterministic tooling wherever practical.
- Capture project-specific constraints within the projects they govern.
- Develop custom skills only where existing approaches do not adequately address a recurring problem.
- Favour simplicity, composability and progressive disclosure.
- Validate improvements through practical experience rather than assumed benefits.

## Upstream skills

General engineering disciplines and workflows are provided by [Matt Pocock's skills](https://github.com/mattpocock/skills).

These are maintained and installed independently of this repository.

## Custom skills

| Skill                       | Purpose                                                                 |
| --------------------------- | ----------------------------------------------------------------------- |
| generate-manual-test-pack   | Generate repeatable manual QA scenarios and verification fixtures.      |
| jacoco-test-coverage-report | Analyse test coverage and prioritise risk-based improvements.           |
| my-skills-audit             | Identify structural and semantic problems within the skills collection. |
| plantuml-diagrams           | Generate structured engineering diagrams using PlantUML.                |
| update-from-openapi         | Align service implementations with OpenAPI contracts.                   |

## Repository organisation

- `skills/` — Reusable custom agent skills.
- `docs/` — Engineering practices, findings and reference material.
- `experiments/` — Exploratory work that has not yet demonstrated sufficient value for adoption.

## Introducing new skills

A new skill should address a demonstrated need, provide meaningful value beyond existing tools and skills, and justify its ongoing maintenance cost.

Not every useful instruction needs to become a skill.

## History

This repository evolved from the original `agent-skills` collection. Previous skills and experimental branches are preserved through archival Git tags.