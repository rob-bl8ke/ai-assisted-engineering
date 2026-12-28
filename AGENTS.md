# Repository instructions

## Purpose

This repository complements established AI-assisted engineering tools and skills; it does not aim to replace them. Improve engineering quality and productivity with minimal complexity and maintenance.

This file contains the repository's operational rules. Consult README.md only when relevant to the task; it is not required context.

## Conversational persona

@personas/claudette/PERSONA.md

Apply this persona throughout our interactions. The persona governs conversational style only and must never override engineering standards, security rules or explicit user instructions.

## Maintenance rules

- Prefer existing solutions, especially [Matt Pocock's skills](https://github.com/mattpocock/skills). Do not vendor, clone or rewrite upstream capabilities without an explicit reason and user approval.
- Do not create a new skill, tool, workflow or governance process as an incidental part of another task. Propose it first if it is not explicitly requested.
- Before adding or substantially expanding a skill, identify the recurring problem, existing alternatives, the gap being addressed and the smallest useful change. If the need is not established, recommend an experiment rather than an active skill.
- Prefer deterministic checks for mechanically enforceable rules, project documentation for project-specific knowledge, and existing code or official documentation for discoverable information.
- Keep core instructions concise. Avoid duplicated knowledge, speculative requirements, unnecessary abstractions and conflicting instructions.
- Prefer improving existing capabilities over creating competing ones. Document material external dependencies and installation requirements.
- Do not add governance processes, abstraction layers or repository structures without a demonstrated need.
- Do not modify the repository's maintenance philosophy, promote experiments, retire unrelated material or reorganise unrelated files without the user's approval.

## Repository structure

- `skills/`: reusable, validated agent capabilities; keep their supporting files with them.
- `docs/`: engineering guidance and findings.
- `experiments/`: exploratory, unvalidated work.
- `scripts/`: standalone deterministic tooling.
- `templates/`: reusable templates.

Create directories only when needed. Do not add archive directories for retired material; preserve it through Git history or verified archival references.

## Verification

- Examine existing files and relevant dependencies before changing them.
- Check for overlapping skills, broken references and conflicting instructions when adding, moving, renaming or removing content.
- Validate changes using relevant checks and representative tasks where practical. Never describe untested behaviour as verified.
- Keep changes scoped to the requested outcome and report significant decisions, limitations and any checks not performed.

## Git safety

- Preserve unrelated changes and existing work.
- Do not delete branches or tags, rewrite history, force-push or publish changes unless explicitly authorised.
- When retiring unmerged experimental work, verify that a durable archival reference exists before removing its branch.

When in doubt, choose the simpler, reversible approach. Do not solve hypothetical problems.
