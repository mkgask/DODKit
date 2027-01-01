# Decision Record: agent-012-decision-file-scope-and-hierarchy

## Metadata
- Created At: 2026-07-18
- Scope: Decide whether active DOD decisions may be scoped by nested directories while preserving project-wide constraints

## Notes
- This file is append-only discussion history.
- Do not add mutable tracking fields here (status, remaining work, open action items).
- Do not keep open-question backlogs here. If clarification is needed, ask in chat and append the resolved facts.
- If a fact becomes a binding implementation constraint, promote it to DECISIONS.yml.
- Keep each entry as short as the discussion allows.
- Evidence and detailed promotion metadata are optional; omit them when the entry stays clear without them.

Append rules:

- Append at EOF only; do not edit earlier sections.
- Do not add status tracking or remaining-work items.

## Entry List

### Entry 0001 (2026-07-18)
- Why now: The current repository only needs the root-level `install.sh` implementation and one root `DECISIONS.yml`, but a future application may contain several components and internal modules written in different languages. `AGENTS.md` can be nested by directory, so the scope model for `DECISIONS.yml` needs to be considered before the repository grows around a root-only assumption.
- Findings / trade-offs: DOD currently defines `DECISIONS.yml` as the canonical list of active decisions and binding implementation constraints. The repository documentation, agent template, and installer all treat the root file as a shared workspace artifact, and the installer protects that file from overwrite. The existing decision hierarchy is inside one YAML document through categories and `sub_decisions`; it does not define filesystem-level discovery or inheritance. Keeping only the root file is simplest and keeps cross-component contracts visible, which is sufficient for the current installer scope. Allowing independent decision files in arbitrary directories without an effective-set rule would instead make it unclear which constraints apply to a file, how parent and child conflicts are resolved, where cross-component decisions belong, and whether an agent must inspect sibling or descendant directories. The bounded candidate direction is to keep the root `DECISIONS.yml` as the project-wide baseline, allow optional nested `DECISIONS.yml` files as additive constraints for their directory subtrees, resolve applicable files from the root toward the nearest ancestor, keep cross-component constraints at the root, and treat parent-child conflicts as validation failures rather than silently selecting a more specific value. The established plural filename `DECISIONS.yml` should remain unchanged; `DECISION.yml` would introduce an unnecessary terminology variant.
- Current conclusion: The repository should evolve toward a scoped hierarchy, but not by making every directory an independent decision universe. The root-only form remains valid for small projects and for the current `install.sh` implementation. A future hierarchical implementation should make root decisions apply globally and nested decisions apply only to their subtrees as additional constraints, with explicit discovery, identity, conflict, and validation rules before the behavior is enabled. This direction preserves the current canonical-root and scanability goals while leaving room for multi-module applications.
- Promotion to DECISIONS.yml: none; candidate direction is ready for discussion-validation before promotion
- Evidence / references (optional): `DOD.md`; `README.md`; `templates/agent.md`; `templates/DECISIONS.yml`; `install.sh`; `tests/install.test.sh`; `records/agent-004-installer-template-details.md`; `records/agent-005-lightweight-template-roles.md`; `records/agent-006-agent-orchestration-model.md`; `records/agent-007-phase-verification-model.md`; `records/agent-010-decision-single-field.md`

## Append Template (Copy and Append at EOF)

### Entry {next-sequence} ({timestamp})
- Why now:
- Findings / trade-offs:
- Current conclusion:
- Promotion to DECISIONS.yml:
- Evidence / references (optional):

### Entry 0002 (2026-07-18)
- Why now: Validate the candidate hierarchy direction against the original objective and the active DOD and installer constraints before making it binding.
- Findings / trade-offs: Discussion-validation covered the current decision specification, agent guidance, installer manifest and overwrite protection, focused installer tests, and the related records about template scope, lightweight decision structure, orchestration, phase verification, and the single decision field. The candidate direction preserves the root canonical file and current root-oriented installation, addresses the future multi-module scope question, and avoids silently resolving parent-child conflicts. It also keeps the two-phase DOD model unchanged. The exact discovery algorithm, decision identity rules, merge representation, and executable support for nested files remain intentionally non-binding until a later implementation discussion.
- Current conclusion: The candidate direction fits the original objective and active constraints. Promote the root baseline, additive ancestor scope, cross-scope conflict validation, and deferred runtime activation as the agent-012 decision family.
- Promotion to DECISIONS.yml: promoted -> agent-012-decision-file-scope-and-hierarchy, agent-012-1-root-baseline, agent-012-2-nested-additive-scope, agent-012-3-cross-scope-conflict, agent-012-4-hierarchy-runtime-deferred
- Evidence / references (optional): `DOD.md`; `README.md`; `templates/agent.md`; `templates/DECISIONS.yml`; `install.sh`; `tests/install.test.sh`; `DECISIONS.yml`; `.docs/ja/DECISIONS.yml`
- Evidence / references (optional): `DOD.md`; `README.md`; `templates/agent.md`; `templates/DECISIONS.yml`; `install.sh`; `tests/install.test.sh`; `DECISIONS.yml`; `.docs/ja/DECISIONS.yml`

### Entry 0003 (2026-07-18)
- Why now: Reconsider the prior conflict behavior for non-interactive environments. A hard validation stop is undesirable when the applicable parent-child relationship provides a deterministic resolution and the environment is expected to complete in one run without user input.
- Findings / trade-offs: Non-interactive CI and batch execution cannot answer a question, so stopping on every parent-child conflict makes one-shot execution fail even when scope specificity provides an explicit ordering. Choosing the narrower child decision with a warning is different from silently overriding the parent: the diagnostic can identify the affected paths, decision IDs, conflicting constraints, and fallback that was applied. Interactive execution should still ask the user when a conflict needs a judgment call. The fallback must be limited to an unambiguous parent-child conflict; same-scope duplicates, sibling ambiguity, unknown decision identity, or any conflict without a deterministic scope relation must remain validation failures because no safe automatic choice exists.
- Current conclusion: Change the parent-child conflict rule so an interactive run asks the user with actionable conflict details, while a non-interactive run warns and continues with the narrower child decision when the scope relationship is unambiguous. Keep unresolved ambiguity as a validation failure and add an explicit decision for diagnostics, interactive resolution, and the non-interactive fallback.
- Promotion to DECISIONS.yml: promoted -> agent-012-3-cross-scope-conflict, agent-012-5-actionable-conflict-resolution
- Evidence / references (optional): `DOD.md`; `templates/skills/discussion-validation.skill.md`; `DECISIONS.yml`; `records/agent-012-decision-file-scope-and-hierarchy.md`

### Entry 0004 (2026-07-18)
- Why now: Implement the approved scope guidance in the project documentation and agent template while preserving the current root-oriented installer behavior.
- Findings / trade-offs: `DOD.md` and `templates/agent.md` now describe DOD as applicable across languages, runtimes, project layouts, components, and artifact types. The documents define the project-level `DECISIONS.yml` as the baseline, require explicit activation before scoped decision files are used, and describe deterministic validation for projects without executable test harnesses. Scoped conflict diagnostics and the interactive/non-interactive fallback are documented without enabling nested-file discovery or changing `install.sh`. Japanese mirrors were updated with the same operational meaning.
- Current conclusion: The documentation implementation preserves the approved root baseline, additive scoped constraints, deferred hierarchy runtime, and actionable conflict policy. No additional active decision was needed because the artifact-generalization language clarifies the existing DOD phase and validation contracts rather than introducing a new runtime behavior.
- Promotion to DECISIONS.yml: no new decision; the agent-012 decision family is ready for implementation approval after implementation validation.
- Evidence / references (optional): `DOD.md`; `templates/agent.md`; `.docs/ja/DOD.md`; `.docs/ja/templates/agent.md`; `install.sh`; `tests/install.test.sh`

### Entry 0005 (2027-01-01)
- Why now: A growing application decision list can become difficult to scan even when each decision node is lightweight. Directory-scoped `DECISIONS.yml` files address component applicability but do not solve logical category growth inside one project-wide decision set.
- Findings / trade-offs: The proposed file convention is `DECISIONS.<area>.yml`, with optional deeper names such as `DECISIONS.<area>.<topic>.yml`. These files should be shards of the same project-wide decision set rather than implicit directory scopes. `DECISIONS.yml` remains the entrypoint and must explicitly list shard files; filename globbing or directory position alone must not activate files. The manifest makes removal and inclusion reviewable, preserves a canonical starting point, avoids hidden files, and supports recursive subdivision without making DOD prescribe a particular category taxonomy. DOD owns the invariants of a complete, explicit, unambiguous decision set. DODKit owns the optional manifest convention, resolution procedure, duplicate-ID validation, and split guidance. The runtime may resolve multiple listed shards for a project, while the existing deferred hierarchy behavior for nested directory scopes remains unchanged.
- Current conclusion: Candidate direction: allow explicitly referenced `DECISIONS.*.yml` category shards, permit further filename segments, keep all listed shards in the same project-wide decision set unless another active decision gives a scoped meaning, and require the root `DECISIONS.yml` to declare them. Do not auto-discover shards from filenames.
- Promotion to DECISIONS.yml: pending discussion validation
- Evidence / references (optional): `DECISIONS.yml` agent-012 family; DOD.md Applicability and Scope; templates/agent.md scope-resolution inputs; user proposal to split before category growth becomes unmanageable.

### Entry 0006 (2027-01-01)
- Why now: Validate the explicit category-shard direction against the existing root baseline, scoped hierarchy, and active lightweight-decision contracts.
- Findings / trade-offs: The manifest-based shard model preserves the root as the canonical entrypoint and does not activate directory-based scoping, so it does not conflict with the deferred nested-file runtime. It reduces file size without weakening `DECISIONS.yml` as the starting point because the root explicitly names every included shard. Duplicate IDs, missing listed files, and same-scope conflicts remain validation failures. Deeper `DECISIONS.<area>.<topic>.yml` filenames are only organizational labels; their meaning comes from project decisions and content, not implicit path depth. The approach is optional, so small projects can remain single-file.
- Current conclusion: Discussion validation passes. Promote an explicit same-project decision-shard convention and validation contract, then update DOD.md, README.md, the agent and templates, and their Japanese mirrors.
- Promotion to DECISIONS.yml: promote -> agent-012-6-explicit-category-shards, agent-012-7-shard-validation
- Evidence / references (optional): Entry 0005; agent-012-1 through agent-012-5; DOD.md; current template package.

### Entry 0007 (2027-01-01)
- Why now: Record implementation and closeout validation for explicitly manifested category shards.
- Findings / trade-offs: DOD.md now distinguishes same-project shards from directory-scoped decisions, and defines root DECISIONS.yml as the entrypoint. The optional decision_files manifest, explicit-path-only loading, file existence and unique-ID validation are implemented in the agent and five skills. The DECISIONS.yml template and README show DECISIONS.<area>.yml and deeper filename segments. English and Japanese artifacts are synchronized. Nested directory-scope runtime remains deferred under agent-012-4.
- Current conclusion: The implementation matches agent-012-6 and agent-012-7. Small projects can remain single-file, while growing projects can split early by explicit category ownership without auto-discovery or ambiguous hierarchy. Both decisions are approved for implementation use.
- Promotion to DECISIONS.yml: implementation approved -> agent-012-6-explicit-category-shards, agent-012-7-shard-validation
- Evidence / references (optional): `bash tests/install.test.sh`; Ruby YAML parse of both DECISIONS templates; targeted manifest and no-auto-discovery checks; `git diff --check`.

### Entry 0008 (2027-01-01)
- Why now: The DOD method still names `records/{discussion-id}.md` directly, while the DODKit template assumes a workspace-root `records/` directory. Once category shards are used, decision files may also clutter decision-owning directories unless DODKit provides an optional consolidated location.
- Findings / trade-offs: DOD should own record semantics and explicit links, not a physical path. DODKit already installs managed assets under `.dodkit`, making `.dodkit/records/` a natural default for append-only history that does not need frequent discovery. For decision shards, `.dodkit/decisions/` is an optional consolidation location when the number of shard files grows; root or app-level `DECISIONS.yml` remains the active baseline, and a few `DECISIONS.*.yml` files may stay beside that baseline if that is clearer. Every actual shard remains explicitly listed through `decision_files`, and record links resolve from the decision file that owns them.
- Current conclusion: Candidate direction: move the concrete `records/` path from DOD to DODKit defaults. DODKit defaults new records to the nearest owning scope's `.dodkit/records/`, and permits explicitly listed shards under `.dodkit/decisions/` without requiring that location. Preserve adjacent `DECISIONS.*.yml` as a valid small-layout option.
- Promotion to DECISIONS.yml: pending discussion validation
- Evidence / references (optional): DOD.md physical-path references; templates/agent.md and five skills; installed `.dodkit/templates/discussion-record.md`; agent-012 shard decisions.

### Entry 0009 (2027-01-01)
- Why now: Validate the candidate DOD/DODKit placement split against the root baseline, directory scopes, and explicit shard manifest.
- Findings / trade-offs: The split keeps DOD layout-neutral because DOD only requires linkable discussion history. DODKit gains a stable hidden-data convention without making `.dodkit` the only valid place: explicit links may override record location and explicit `decision_files` paths may target either `.dodkit/decisions/` or adjacent files. The nearest applicable decision scope supplies the default so an app-level `DECISIONS.yml` can use its own `.dodkit/records/`. Same-project category shards share the owning root scope's record set. Existing repositories can retain explicit legacy paths rather than being migrated implicitly.
- Current conclusion: Discussion validation passes. Promote two DODKit placement rules, then update DOD.md to remove fixed physical paths and update templates, examples, skills, and README to use `.dodkit/records/` and optional `.dodkit/decisions/` defaults.
- Promotion to DECISIONS.yml: promote -> agent-012-8-dodkit-record-location, agent-012-9-optional-dodkit-decision-store
- Evidence / references (optional): Entry 0008; agent-012-1 through agent-012-7; DOD layout independence; DODKit installer-managed `.dodkit/templates/` convention.

### Entry 0010 (2027-01-01)
- Why now: Record implementation and closeout validation for DODKit's `.dodkit` placement defaults.
- Findings / trade-offs: DOD.md no longer hardcodes a physical records path and requires only a linkable discussion record. DODKit templates default new records to `.dodkit/records/` beside the applicable owning decision scope while preserving explicit links to legacy or alternate paths. The optional `.dodkit/decisions/` store is documented for growing shard sets, while a few shards may remain adjacent to their owning `DECISIONS.yml`. Agent, five skills, README, and decision templates are synchronized in English and Japanese without enabling directory-scope behavior implicitly.
- Current conclusion: The implementation matches agent-012-8 and agent-012-9. Existing explicit record paths remain valid, and DODKit defaults do not become mandatory physical locations. Both decisions are approved.
- Promotion to DECISIONS.yml: implementation approved -> agent-012-8-dodkit-record-location, agent-012-9-optional-dodkit-decision-store
- Evidence / references (optional): `bash tests/install.test.sh`; Ruby YAML parsing; targeted absence/presence checks for physical paths, explicit links, `.dodkit/records/`, and `.dodkit/decisions/`; `git diff --check`.
