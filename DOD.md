# Decision Oriented Development

**Decision Oriented Development: DOD**

A lightweight continuous development method for discovering and obtaining the project outputs that should truly exist.

DOD places decisions at the center of continuous development. By repeating the **discussion phase** and the **implementation phase**, and by separately maintaining the current decision list, the implementation that follows those decisions, and the history behind them, teams can search for what the project should truly become while keeping the active decision set lightweight and sustainable.

## Purpose, Background, and Why DOD

The purpose of DOD is to discover what a project should truly become, and to obtain that result through continuous development.

To make that sustainable across medium- and long-term development, DOD keeps the active decision list lightweight and sustainable, so the cognitive load for the next decision stays as low as possible.

The background is a common failure in projects: the current decisions, the history behind them, and the implementation details often get mixed together. When that happens, people must repeatedly dig through old context just to answer two basic questions: "What is decided now?" and "Why was it decided?"

DOD solves this by separating active decisions from discussion history and by making the source of truth for implementation explicit.

Another part of the motivation is that the source of specification is rarely explicit at the start.
It often exists as tacit understanding distributed across people, constraints, context, and prior discussion.
DOD turns that tacit source into explicit decisions in the active decision set and explicit rationale in linked discussion-record files, so implementation can proceed from a shared and inspectable basis.

## Applicability and Scope

DOD is independent of programming language, runtime, framework, build system, editor, deployment model, and repository layout.
It can guide software, scripts, configuration, schemas, infrastructure, documentation, and other project artifacts when decisions constrain what should be created or changed next.

DOD can be used for a small project with one implementation artifact or for a larger project with multiple components and languages.
The active decision set should describe constraints at the scope needed for the next implementation decision without requiring a single language or toolchain to be shared by every component.

The project-level `DECISIONS.yml` is the baseline decision list and the entrypoint for resolving the active project decision set.
A project may keep that set in one file or split it into explicitly listed shards. A shard convention such as `DECISIONS.<area>.yml` and `DECISIONS.<area>.<topic>.yml` must be declared from the root `DECISIONS.yml`; filenames and directory layout must not activate files automatically.
Shard files are parts of the same active decision set unless another active decision explicitly gives them scoped meaning. After loading, the set must remain complete and unambiguous, with unique decision identities and no unresolved same-scope conflicts.
A project may also use additional scoped decision files only when its active decisions explicitly define file discovery, decision identity, inheritance, and conflict behavior. Scoped files are additive constraints for their subtrees, not replacements for the project-level baseline; directory layout alone must never be treated as an implicit decision hierarchy.

## Core Principle

The core distinction in DOD is not whether a piece of information is important. The real distinction is whether that information constrains the next implementation decision.

DOD must keep discussion, decision, and implementation separate.
- Discussion is where investigation, research, questions, trade-offs, and evolving understanding accumulate.
- Decision is the binding definition produced from discussion. In DOD, "decision" is not limited to resolved disputes — specifications, design constraints, interface contracts, technology selections, project constitution, philosophy, governing principles, behavioral invariants, and non-goals are all decisions and must be managed in `DECISIONS.yml`.
- Implementation is the act of turning those decisions into appropriate project artifacts and, where applicable, tests and working code.

Because of that, DOD separates the following two artifacts.

**Decision List File**
The set of decision objects and binding constraints needed to make the next implementation decision correctly without reading history.

**Discussion Record File**
Stores the reasons, research, trade-offs, alternatives, and discussion history from which one or more decisions can emerge.

One discussion can produce zero, one, or many decision objects.

If leaving a fact only in the discussion record file would force the next decision to require rereading discussion history, that fact should be managed in the decision list file.

## How DOD Works

DOD works through three connected ideas:
- Separate discussion history from active decisions, and separate both from implementation work
- Allow one discussion to produce multiple decisions when the resulting constraints are independently active
- Move work through only two phases: discussion and implementation

In the discussion phase, the team investigates, records discussion history, validates the current direction, and updates one or more decision objects. In the implementation phase, the team designs, creates the appropriate implementation artifacts, and validates the resulting change against those decisions. Those artifacts may be code, configuration, schemas, documentation, infrastructure, scripts, tests, or other project outputs. Because the current decisions stay explicit, both humans and AI can start from the same source of truth without rereading all historical discussion.

## Development Flow (Only Two Phases)

**Discussion Phase** (until the relevant decisions for the current discussion scope are explicit)
- Repeat investigation, research, questions, and discussion until the active constraints for the current scope are explicit.
- A practical order inside this phase is: 1. discussion, 2. discussion-validation, 3. decision promotion.
- Always write the discussion history to its linked discussion-record file first, then validate whether the recorded direction still fits the original purpose and active constraints, and then promote the resulting active decisions to the resolved decision set.
- Do not enter implementation until the relevant decisions and decision contracts are explicit in `DECISIONS.yml`.

**Implementation Phase** (until the relevant validation passes)
- A practical order inside this phase is: 1. design, 2. test when appropriate and implement, 3. validation.
- Design, test when appropriate, implement, and validate against the active decisions.
- Treat code, configuration, schemas, documentation, infrastructure, scripts, tests, and other project outputs as implementation artifacts when they are part of the requested change.
- Do not deviate from the relevant decisions.
- If new facts are discovered, append them to the related discussion record file, and promote them to `DECISIONS.yml` if they become binding constraints.

## Decision Contract

Decision contracts are part of the active decision set, so they must be explicit in `DECISIONS.yml`.
They must be explicit to the degree necessary to keep implementation from drifting, while keeping `DECISIONS.yml` lightweight and easy to scan.

Discussion record files exist to preserve history and supporting context. They are not the canonical place for current implementation constraints.

If contract details need their own active rule, split them into multiple decision objects or sub-decisions rather than leaving the contract only in a discussion-record file.

The relevant decision set must be complete enough to keep the next implementation decision correct. Completeness belongs to the set of decision objects and sub-decisions as a whole, not to every individual node.

Contract concerns can include invariants, non-goals, acceptance criteria, failure criteria, and other independently binding conditions. These are examples of concerns to check, not a mandatory checklist or four fields for every decision.

Keep each node lightweight and limited to one independently binding rule. When a contract concern materially constrains implementation, promote it as its own concise decision or sub-decision. A parent decision can state the overall intent without repeating every child rule, and the resulting hierarchy may use any number of nodes or nesting levels needed for a complete but lightweight contract.

## Document Structure

DOD is realized through the following two document types:

Use this classification rule before writing either file:
- If the information is needed for the next implementation decision, store it in `DECISIONS.yml`
- If the information explains the discussion, research, or trade-offs from which decisions emerged, store it in the linked discussion-record file
- If information in a discussion record later becomes a binding condition for implementation, promote it into the resolved decision set as a decision object or sub-decision

Examples:
- Scope boundaries, non-goals, invariants, acceptance criteria, and failure criteria belong in the active decision set
- Interfaces, target environments, selected technologies, paths, naming rules, compatibility requirements, and other implementation constraints belong in the active decision set
- Reasons, rejected alternatives, research notes, trade-offs, and discussion history belong in linked discussion-record files
- Open questions, investigation notes, and comparison notes can stay in discussion records until they become active constraints, then they must be promoted to the decision set

Operational rule:
1. If this information were missing from `DECISIONS.yml`, could another implementer make the next change correctly without reading records?
2. If this information were missing, could tests, non-goals, constraints, or acceptance behavior be misinterpreted?
3. Is this information a current binding condition rather than an explanation of past discussion?

If the answer suggests that implementation could drift, the safe default is to store or promote the information in `DECISIONS.yml`.

**Decision List Files**: mutable, project decision register
- The project-level `DECISIONS.yml` is the canonical entrypoint and baseline for active decision objects and binding constraints.
- Optional files may shard the same project-wide set when `DECISIONS.yml` explicitly lists them. Treat names such as `DECISIONS.<area>.yml` and deeper filename segments as organizational labels, not inferred scope or automatic discovery rules.
- Validate the resolved set after loading: every listed file must exist, decision IDs must be unique across the set, and same-scope ambiguity must fail validation.
- If scoped decision files are enabled by explicit project decisions, resolve the applicable set from the project baseline through the relevant ancestors. Scoped files add constraints and do not hide the baseline.
- A new implementer should be able to start here without rereading broad history.
- Keep entries concise, but do not omit any active rule that can change implementation.
- Prefer many small decisions or sub-decisions over a few overloaded entries.
- Top-level categories should usually express a concern area or domain such as `Feature`, `Infrastructure`, `Business Logic`, `Security`, `Data`, or `CI/CD`.
- Do not default to splitting the top level by lifecycle axes such as specification, design, implementation, or test. When those axes independently constrain work, express them as decisions or sub-decisions inside the relevant concern category.
- The core fields are `id` and `decision`. `status` and `link` are optional but recommended when they help keep the active set understandable.
- Keep descriptive content in the `decision` field and use it to state the currently active implementation constraint for each decision object.
- A parent decision can point to the shared discussion record for one discussion or research thread, and sub-decisions can inherit that `link` unless they need a different record.
- Decision objects can be nested up to 5 levels, though 3 levels is usually enough.

**Discussion Record File**: immutable, discussion history only
- The physical location is defined by the project or toolkit; the active decision set must provide an explicit link or equivalent location reference.
- **This file is discussion history only — it is not a specification document, design document, or operational playbook**
- It stores the background, investigation, trade-offs, alternatives, and discussion process behind one discussion or research thread.
- It is append-only: new observations can be appended as they emerge, but existing entries are not rewritten to track progress.
- It may include implementation-discovered facts when those facts are part of the history of how the decision evolved.
- **Do not write mutable tracking fields here: status indicators, remaining-work checklists, open action items, or any content expected to be updated after the fact.** That content belongs in `DECISIONS.yml` or in implementation artifacts.
- Do not use this file as the only place to store active implementation constraints. If a fact becomes binding, promote it to `DECISIONS.yml` immediately.

This separation makes it possible to get both **what the project decisions are** and **why they became that way** with minimal effort at the right time.

## Decision Enforcement

DOD does not work if decisions remain only as remembered intent.
They must be enforced in implementation.

- Tests and other suitable validation mechanisms enforce the behavioral and structural side of active decisions. When no executable test harness exists, use deterministic checks appropriate to the artifact, such as parsing, linting, schema validation, rendered-output comparison, or focused manual inspection.
- Automated checks such as hooks can enforce consistency between `DECISIONS.yml`, tests, and implementation.
- Discussion-validation enforces that only directionally sound conclusions become active decisions.
- When scoped decision files are active, conflict diagnostics should identify the applicable file paths, decision IDs, conflicting constraints, and selected fallback. Interactive runs ask the user about an unambiguous parent-child conflict; non-interactive runs warn and prefer the narrower child only when the scope relation is unambiguous. Same-scope or otherwise ambiguous conflicts remain validation failures.
- The exact enforcement mechanism is project-specific, but some enforcement mechanism is required; otherwise decisions remain advisory and implementation drift becomes likely.

## Validation

The exact validation approach may differ by project and artifact type.
When executable behavior is being changed and a suitable test framework is available, the recommended default is fail-first TDD.
For documentation, configuration, schemas, infrastructure, or other non-code changes, use the smallest deterministic validation that can detect the relevant failure modes.

## Notes

DOD is not ADR.
It is not SDD (Specification-Driven Development).
It is not IDD (Intent-Driven Development).

Those methods can still be referenced, but do not let them pull the process away from DOD's core principles.
