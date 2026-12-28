# Matt Pocock's skills: a visual engineering guide

**Reviewed:** 28 December 2026  
**Upstream baseline:** [mattpocock/skills](https://github.com/mattpocock/skills), main branch; [changelog](https://github.com/mattpocock/skills/blob/main/CHANGELOG.md) lists 1.3.2.

This is a human-facing orientation guide, not an agent instruction file or a copy of the skills. The installed skill definitions are authoritative for execution. Plugin versions and manually installed copies may differ from upstream; check them before relying on version-specific details.

When unsure which workflow fits, invoke [`/ask-matt`](https://github.com/mattpocock/skills/blob/main/skills/engineering/ask-matt/SKILL.md).

## 1. Main flow: idea to ship

```text
                  /setup-matt-pocock-skills
               once per repo; refresh when needed
                             |
                             v
                     /grill-with-docs
                  grilling + domain-modeling
                   decisions, glossary, ADRs
                             |
                             v
                 Need a runnable design answer?
                    /                       \
                  yes                       no
                   |                         |
        /handoff -> /prototype               |
          -> /handoff back                   |
                   |                         |
                   +------------+------------+
                                |
                                v
                       Multi-session build?
                      /                     \
                    yes                      no
                     |                        |
                 /to-spec                     |
                     |                        |
                 /to-tickets                  |
                     |                        |
             Choose execution mode            |
              /             \                 |
             v               v                v
      /implement      /implement-spec    /implement
       per ticket       whole spec       same session
     fresh sessions    parallel graph
             |               |                |
             +---------------+----------------+
                             |
                             Work complete
                       TDD + review + committed changes
                                  |
                         PR needed? -> pr
                                  |
                               /retro
                                  |
                                  v
                        Improve the environment
                     for the next engineering session
```

- **Planning:** preserve the conversation across grilling, specification and ticket decomposition when possible.
- **Small work:** after clarification, implement in the same session. No compulsory ticket ceremony.
- **Larger work:** capture decisions in a spec, then divide execution into independently verifiable tickets.
- **Implementation:** `implement` commits the work, runs `code-review` over the session's commits, and commits fixes. `implement-spec` reviews the integrated result after its tickets land.
- **Retrospective:** use `retro` on the session being evaluated before clearing it, or point it at the relevant session log afterwards.

Source: [ask-matt](https://github.com/mattpocock/skills/blob/main/skills/engineering/ask-matt/SKILL.md), [implement](https://github.com/mattpocock/skills/blob/main/skills/engineering/implement/SKILL.md) and [implement-spec](https://github.com/mattpocock/skills/blob/main/skills/engineering/implement-spec/SKILL.md).

## 2. Which entry point fits?

```text
What situation are you in?
  |
  +-- Clear feature idea in a repo --------> /grill-with-docs
  |
  +-- Idea with no working directory ------> /grill-me
  |
  +-- Incoming raw issues or requests ----> /triage
  |                                           |
  |                                       agent-ready issue
  |                                           |
  |                                       /implement
  |
  +-- Difficult bug or regression --------> /diagnosing-bugs
  |                                           |
  |                                       fix -> /retro
  |
  +-- Huge, uncertain initiative ----------> /wayfinder
  |                                           |
  |                                     map of decisions
  |                                           |
  |                                     /to-spec -> /to-tickets
  |
  +-- Architectural friction -------------> /improve-codebase-architecture
                                              |
                                      select a candidate
                                              |
                                      grilling + domain-modeling
```

Wayfinder is for discovering what must be decided, not merely distributing known implementation work. If the investigation reveals a genuinely small build, direct implementation may suffice; otherwise synthesise its decisions into a spec first.

The architecture survey identifies opportunities; it does not automatically carry out the refactoring. If a debugging investigation exposes the lack of a useful test seam, architecture improvement is another possible follow-up.

## 3. Two implementation strategies

### Sequential, engineer-driven

```text
Spec + tickets
      |
      v
Ticket A -> /implement -> review + commits
      |
  fresh context
      v
Ticket B -> /implement -> review + commits
      |
     ...
```

Choose a ticket whose prerequisites are complete. A fresh session can work from the ticket and its spec rather than carrying the previous implementation conversation.

### Parallel, orchestrator-driven

```text
                 /implement-spec
                        |
                        v
               Integration branch
                        |
             +----------+----------+
             |                     |
         Ticket A              Ticket B
       fresh subagent        fresh subagent
       own worktree          own worktree
             |                     |
             +----------+----------+
                        |
                 both blockers done
                        |
                    Ticket C
                fresh subagent
                 own worktree
                        |
                    merge result
                        |
                integration review
                        |
                 fix review findings
                        |
             resolve tickets or ready PR
```

A ticket graph defines the ready frontier; independent tickets can run concurrently. Implementers work in separate worktrees, use TDD and synchronise with the integration branch before merging. The orchestrator re-evaluates readiness as tickets finish. Final review covers the integrated result.

A draft PR is conditional on the configured tracker or the user's request, not an unconditional outcome. The integration branch is the goal; the skill does not automatically merge it into main. Worktrees are cleaned up at completion.

Example graph (A and B are independent; C requires both). The actual graph and concurrency depend on the tickets and agent harness.

## 4. Skill reference: engineering

**User** = explicitly invoked orchestration; **Model** = available to the agent when relevant (also manually callable). User-invoked workflows compose model-invoked disciplines rather than automatically chaining other user-invoked orchestration skills. The human controls the workflow boundaries.

| Skill | Invocation | Mental anchor and behaviour |
| --- | --- | --- |
| [setup-matt-pocock-skills](https://github.com/mattpocock/skills/blob/main/skills/engineering/setup-matt-pocock-skills/SKILL.md) | User | Configure tracker, triage vocabulary and domain-document layout. Run before the first engineering flow; rerun when configuration templates change. |
| [ask-matt](https://github.com/mattpocock/skills/blob/main/skills/engineering/ask-matt/SKILL.md) | User | Router for the collection. Recommends an appropriate path; checks individual skill definitions rather than treating summaries as authoritative. |
| [grill-with-docs](https://github.com/mattpocock/skills/blob/main/skills/engineering/grill-with-docs/SKILL.md) | User | Thin orchestration skill combining grilling and domain modeling so the conversation leaves durable domain knowledge. It is a real skill, despite its tiny implementation. |
| [domain-modeling](https://github.com/mattpocock/skills/blob/main/skills/engineering/domain-modeling/SKILL.md) | Model | Resolve ambiguous language, test relationships with scenarios and compare claims with the code. Update the glossary as terms settle. Offer an ADR for consequential, hard-to-reverse trade-offs whose rationale is not obvious. |
| [to-spec](https://github.com/mattpocock/skills/blob/main/skills/engineering/to-spec/SKILL.md) | User | Synthesis, not another interview. Confirm the proposed test seams, capture the problem, solution, comprehensive stories, implementation/testing decisions and exclusions, then publish to the configured tracker as agent-ready. Avoid brittle paths and implementation snippets; decision-rich prototype evidence is an exception. |
| [to-tickets](https://github.com/mattpocock/skills/blob/main/skills/engineering/to-tickets/SKILL.md) | User | Independent, demoable vertical slices with explicit blockers; prefactor first when helpful. For broad mechanical refactors, use expand/migrate/contract instead. Approve the breakdown before publishing blockers-first. Where the source is an issue, use sub-issues; do not close or rewrite the parent. Prefer native blocker links and the configured agent-ready label. |
| [implement](https://github.com/mattpocock/skills/blob/main/skills/engineering/implement/SKILL.md) | User | Build a ticket or specified change. Invoke TDD before behaviour changes. Check types and focused tests frequently; full suite at the end. Commit, review the session's commits, then commit fixes. |
| [implement-spec](https://github.com/mattpocock/skills/blob/main/skills/engineering/implement-spec/SKILL.md) | User | Build a whole ticket graph on an integration branch using fresh implementer subagents and separate worktrees. Schedule unblocked tickets, merge work, review the integrated result, resolve tickets or prepare the PR. |
| [tdd](https://github.com/mattpocock/skills/blob/main/skills/engineering/tdd/SKILL.md) | Model | Behavioural tests through agreed public seams. Confirm seams up front and describe what each covers or misses. One failing test, then minimal passing implementation. No testing internals, tautological assertions, inaccurate mocks or bulk test-first slicing. Refactoring belongs to the review stage in Pocock's current TDD skill. |
| [code-review](https://github.com/mattpocock/skills/blob/main/skills/engineering/code-review/SKILL.md) | Model | Review Standards and Spec independently, using fresh parallel foreground subagents. Pin and validate a fixed point; include tracked changes and untracked files. Find the originating spec and repo standards; if no spec exists, explicitly skip that axis. Report the two findings sets separately. |
| [diagnosing-bugs](https://github.com/mattpocock/skills/blob/main/skills/engineering/diagnosing-bugs/SKILL.md) | Model | Tight feedback first. Reproduce and minimise the failure, rank falsifiable hypotheses, probe one variable at a time, fix with a regression check at a suitable seam, and clean up instrumentation. Do not theorise before establishing the failure signal. |
| [codebase-design](https://github.com/mattpocock/skills/blob/main/skills/engineering/codebase-design/SKILL.md) | Model | Deep modules, small interfaces, meaningful seams. Ask whether deleting a module removes complexity or scatters it to callers. Interface includes behaviour, invariants and constraints, not only signatures. Compare alternative designs; favour leverage and locality. |
| [improve-codebase-architecture](https://github.com/mattpocock/skills/blob/main/skills/engineering/improve-codebase-architecture/SKILL.md) | User | Scope the survey by user direction or recent code churn. Examine friction and show before/after visuals in a temporary HTML report. Select a candidate before designing its interface through grilling. |
| [triage](https://github.com/mattpocock/skills/blob/main/skills/engineering/triage/SKILL.md) | User | Categorise incoming issues (and external PRs if configured), check for duplication and past rejection, verify the claim, clarify if needed, then apply a maintainer-approved outcome. Use the configured labels and disclose AI-authored tracker contributions. |
| [wayfinder](https://github.com/mattpocock/skills/blob/main/skills/engineering/wayfinder/SKILL.md) | User | Name a destination and map decision tickets rather than deliverables. Claim the next unblocked decision, resolve it, and expand the map only where new questions become sufficiently clear. Synthesis follows discovery. |
| [prototype](https://github.com/mattpocock/skills/blob/main/skills/engineering/prototype/SKILL.md) | Model | Answer one disputed design question with runnable code. Treat prototype code as disposable implementation, but preserve useful evidence on a prototype branch. |
| [research](https://github.com/mattpocock/skills/blob/main/skills/engineering/research/SKILL.md) | Model | Delegate investigation to a fresh background agent using first-party and primary sources. Return cited Markdown research for later decisions. |
| [pr](https://github.com/mattpocock/skills/blob/main/skills/engineering/pr/SKILL.md) | Model | Shape the PR body around a clear visual summary, evidence that behaviour changed as intended, reversibility and blast radius. |
| [retro](https://github.com/mattpocock/skills/blob/main/skills/engineering/retro/SKILL.md) | User | Review the session for improvements to the agent's environment, not the feature code. Present prioritised suggestions; mechanical mistakes become checks, judgement-dependent rules become standards. |
| [wizard](https://github.com/mattpocock/skills/blob/main/skills/engineering/wizard/SKILL.md) | Model | Produce an interactive script for tasks only the human can complete, such as provisioning or credential setup. Respect the project's secret-handling policies. |

### Core vocabulary and concepts

**Grilling frontier:** ask only decisions whose prerequisites are known, grouping currently answerable questions into a round. Provide recommendations, fetch facts independently and wait for the human's choices. Repeat until shared understanding is confirmed.

**Domain documents:** single-context repos use `GLOSSARY.md` and ADRs; multiple bounded contexts can use a root `GLOSSARY-MAP.md` pointing to their own glossaries and ADRs. Create these files when there is actual knowledge to record.

**TDD seams:** the observable public interfaces at which behaviour can be tested. Prefer existing seams; choose the smallest sufficient set, at a high enough level to exercise meaningful behaviour. A good test survives an internal refactor.

**Review axes:**

```text
                   diff + fixed point
                          |
                +---------+---------+
                |                   |
            Standards              Spec
        conventions/smells      requirements
                |                   |
                +---------+---------+
                     report both
            do not collapse into one verdict
```

The current review uses `git diff --merge-base <fixed-point>`, collects untracked files and lists commits. This includes working-tree changes, unlike a committed-only three-dot comparison. Standards discovery includes `CODING_STANDARDS.md` and `CONTRIBUTING.md` when present, alongside a Fowler smell baseline. Documented repo standards take precedence; skip checks already covered by tooling.

**Debugging gates:**

```text
Tight failure signal -> reproduce/minimise -> ranked hypotheses
        -> controlled probes -> regression check + fix -> cleanup
```

For a difficult bug, a known failing command is more useful than a plausible theory. If a clean reproduction is impossible, raise the failure frequency; if no suitable loop can be established, stop and request the missing access or evidence. For regression tests, ensure the test really detects the defect, including the current forced-mutation validation when applicable. See the live debugging skill for exact gates.

**Triage states:** category roles are bug/enhancement; state roles are needs-triage, needs-info, ready-for-agent, ready-for-human and wontfix. The configured tracker can map these to different label strings. An incoming issue can be evaluated again after the reporter supplies missing information.

**Wayfinder decision map vs delivery graph:** decision tickets frequently depend on human research, prototyping or discussion. Implementation tickets deliver behaviour. Wayfinder labels identify research, prototype, grilling and prerequisite tasks, not agent-ready delivery work. The map's unresolved but not yet articulable questions remain in the fog; out-of-scope items do not graduate into tickets without changing scope.

## 5. Productivity skills and context boundaries

| Skill | Invocation | Purpose |
| --- | --- | --- |
| [grilling](https://github.com/mattpocock/skills/blob/main/skills/productivity/grilling/SKILL.md) | Model | Reusable interview engine; frontier-based question rounds, recommendations and explicit confirmation. |
| [grill-me](https://github.com/mattpocock/skills/blob/main/skills/productivity/grill-me/SKILL.md) | User | The interview without persistence to domain docs; useful without a working directory. |
| [writing-for-agents](https://github.com/mattpocock/skills/blob/main/skills/productivity/writing-for-agents/SKILL.md) | Model | Control context and human cognitive load. Put essential steps inline, keep related information together, disclose branch-specific detail on demand, define observable completion criteria, and prune duplication or no-op instructions. |
| [handoff](https://github.com/mattpocock/skills/blob/main/skills/productivity/handoff/SKILL.md) | User | Portable, dated Markdown in OS temp storage, with suggested skills and links to existing evidence. Redact secrets and recheck transient state. |
| [wait-what](https://github.com/mattpocock/skills/blob/main/skills/productivity/wait-what/SKILL.md) | User | Re-explain a confusing message using plain language and the project's glossary. |
| [to-questionnaire](https://github.com/mattpocock/skills/blob/main/skills/productivity/to-questionnaire/SKILL.md) | User | Prepare a question set for someone else whose knowledge is needed. |
| [teach](https://github.com/mattpocock/skills/blob/main/skills/productivity/teach/SKILL.md) | User | Multi-session learning using persistent teaching artifacts in the working directory. |

### Writing for agents: mental anchors

- **Two loads:** always-present instructions consume context; too many manually selected references consume human attention.
- **Progressive disclosure:** make shared essentials visible, and load branch-specific detail through pointers. Group related material rather than scattering it.
- **Completion:** make done observable and set a sufficiently demanding bar; do not mistake a vague deliverable for verification.
- **Leading words:** use compact, familiar concepts instead of repeatedly explaining the same instruction. Prefer stating the desired behaviour; remove no-op rules and information that the environment already supplies.

### Phase boundary decision tree

```text
At a phase boundary, ask in this order:
  |
  +-- Need the full history OR enough useful context left? -- Yes -> Continue
  | No
  +-- Previous context irrelevant? ------------------------ Yes -> /clear
  | No
  +-- Need a portable continuation or side-task fork? ------ Yes -> /handoff
  | No
  +-- Next task autonomous and well scoped? ---------------- Yes -> Subagent
  | No
  +--------------------------------------------------------------> /compact
```

Compaction is the fallback, not the first response to a long session. Clarification and implementation often benefit from remaining together. Context limits and practical reasoning capacity vary by model and harness; Pocock's smart-zone figure is a heuristic, not a universal hard threshold.

Avoid clearing or compacting halfway through a phase unless forced by the harness. A cleared context is disposable to the new session, but the previous session may still be resumable. Keep the original session intact when delegating a bounded task to a subagent.

Source: [PHASE-BOUNDARIES.md](https://github.com/mattpocock/skills/blob/main/skills/engineering/ask-matt/PHASE-BOUNDARIES.md).

## 6. Feedback loop: improve the environment

```text
     Engineering session
            |
         /retro
            |
      classify friction
     /        |        \
mechanical  judgement  navigation/context
    |          |            |
 check      standards    small pointers
    |          |            |
    +----------+------------+
               |
       Next session improves
```

This is particularly relevant to our own AI-assisted-engineering repository: adopt the existing workflow, observe recurring failures, and apply the smallest appropriate improvement. It is not an automatic mandate to add another skill.

## 7. Upstream changes to remember

- 1.3.0 renamed `CONTEXT.md` / `CONTEXT-MAP.md` to `GLOSSARY.md` / `GLOSSARY-MAP.md`. If upgrading a consuming project, migrate its old files and references.
- 1.3.0 promoted `implement-spec`, `pr` and `retro` into the engineering collection and removed `resolving-merge-conflicts`.
- 1.3.2 strengthens fresh subagent isolation, standards-file discovery, tracker sub-issues, configured templates, the testing-seam explanation, and regression-test validation.
- The current `implement` and `code-review` skill bodies clarify mechanics beyond their short README descriptions. Follow the bodies.
- This guide intentionally omits volatile low-level procedure details and is not a replacement for the official skill definitions.

**Primary sources:** [upstream README](https://github.com/mattpocock/skills), [changelog](https://github.com/mattpocock/skills/blob/main/CHANGELOG.md), and the individual skill links above. Revisit these when updating the installed collection.
