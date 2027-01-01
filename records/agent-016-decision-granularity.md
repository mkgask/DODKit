# Decision Record: agent-016-decision-granularity

## Metadata
- Created At: 2026-12-18
- Scope: Keep promoted decision nodes as small as possible through unrestricted sub-decision decomposition

## Notes
- This file is append-only discussion history.
- Do not add mutable tracking fields here (status, remaining work, open action items).
- Do not keep open-question backlogs here. If clarification is needed, ask in chat and append the resolved facts.
- If a fact becomes a binding implementation constraint, promote it to DECISIONS.yml.
- Keep each entry as short as the discussion allows.
- Evidence and detailed promotion metadata are optional; omit them when the entry stays clear without them.

Record boundary guidance:
- Keep one record focused on one cohesive decision theme. If an independent question, component, or follow-up appears, start a new record with a new `discussion-id` instead of extending unrelated history. Mention the prior record in `Evidence / references` when the new discussion continues from it.
- Use a practical reviewability signal: when a record reaches roughly 10 entries or 1,000 words, close at a natural boundary and continue in a new record with a new `discussion-id`. This is a heuristic, not a hard limit; stay in the current record only when the next same-theme entry remains concise and reviewable.

Append rules:
- Append at EOF only; do not edit earlier sections.
- Do not add status tracking or remaining-work items.

## Entry List

### Entry 0001 (2026-12-18)
- Why now: Existing guidance allows decision text to use about three lines when extra clarity is needed, and the decision-promotion skill only says to split overloaded nodes. In practice, this leaves room for AI to write long, bundled decisions instead of decomposing them.
- Findings / trade-offs: The active objective is to keep DECISIONS.yml scannable while preserving every binding constraint in the single `decision` field. The hierarchy already supports nested `sub_decisions`; limiting their count or depth would work against small decision nodes. To avoid arbitrary fragmentation, each node should represent the smallest independently binding constraint, and the tree may have any number of nodes and nesting levels.
- Current conclusion: Candidate direction: require decisions to be split as small as possible, with one independently binding constraint per node; allow any number of sub-decisions and any nesting depth. Keep every individual decision concise and do not retain the old three-line allowance as permission to combine separate rules.
- Promotion to DECISIONS.yml: none
- Evidence / references (optional): DECISIONS.yml (`agent-010-1-decision-single-field-length`); `templates/DECISIONS.yml`; `templates/skills/decision-promotion.skill.md`; user-reported verbosity issue

### Entry 0002 (2026-12-18)
- Why now: Validate the candidate direction against the original objective and active constraints before promotion.
- Findings / trade-offs: The candidate directly addresses the reported verbosity by making decomposition mandatory rather than optional. It preserves the single `decision` field, keeps each node independently binding and small, and does not impose a count or depth ceiling that would undermine decomposition. The smallest independently binding unit avoids splitting a rule into meaningless fragments.
- Current conclusion: The direction fits the objective of keeping decisions scannable while preserving explicit implementation constraints. Promote the rule by replacing `agent-010-1-decision-single-field-length` with a mandatory minimum-unit decomposition contract; synchronize the decision template and decision-promotion skill in English and Japanese.
- Promotion to DECISIONS.yml: promote/update -> agent-010-1-decision-single-field-length
- Evidence / references (optional): Entry 0001; active parent decision `agent-010-decision-single-field`; `DECISIONS.yml`; `templates/DECISIONS.yml`; `templates/skills/decision-promotion.skill.md`

### Entry 0003 (2026-12-18)
- Why now: Record implementation and closeout validation for the promoted decision contract.
- Findings / trade-offs: Updated the canonical decision, decision template, and decision-promotion skill in English and Japanese. The installer function-level test passed, edited files report no diagnostics, and the active files no longer contain the former three-line allowance.
- Current conclusion: The implementation requires concise, independently binding decision nodes, permits any number and depth of sub-decisions, and rejects bundled independent constraints or artificial hierarchy caps. The promoted decision is ready for implementation approval.
- Promotion to DECISIONS.yml: none
- Evidence / references (optional): `bash tests/install.test.sh` ([PASS] install.sh function-level tests passed); `DECISIONS.yml`; `.docs/ja/DECISIONS.yml`; `templates/DECISIONS.yml`; `.docs/ja/templates/DECISIONS.yml`; English/Japanese decision-promotion skill templates

### Entry 0004 (2027-01-01)
- Why now: The contract section in DOD.md and matching agent/skill wording still enumerate invariants, non-goals, acceptance criteria, and failure criteria in a way an AI may interpret as content required inside each decision node.
- Findings / trade-offs: The existing granularity decision already requires one independently binding rule per node and unrestricted sub-decisions. The contract must be complete across the relevant decision family, not complete inside every node. The four named categories are useful examples of contract concerns, but they are not a mandatory four-part schema. A parent node may identify the overall intent, while separate rules, including any applicable invariant, non-goal, acceptance condition, or failure condition, become small child decisions when independently binding. Requiring parent summaries to repeat every child rule would defeat lightweight nodes.
- Current conclusion: Candidate direction: define contract completeness at the decision-set level; treat the four categories as examples rather than a per-node checklist; require independently binding contract details to become separate decision nodes; and keep parent summaries concise without repeating child rules.
- Promotion to DECISIONS.yml: pending discussion validation
- Evidence / references (optional): DOD.md Decision Contract; templates/agent.md Gate A; templates/skills/decision-promotion.skill.md; templates/skills/discussion-validation.skill.md; active decision agent-010-1-decision-single-field-length.

### Entry 0005 (2027-01-01)
- Why now: Validate the candidate lightweight contract shape before promotion.
- Findings / trade-offs: The candidate preserves completeness because all implementation-binding rules still belong in the applicable decision set, while preventing four-category padding inside every node. It extends the existing smallest-independently-binding-unit rule without changing the one-field shape, artifact ownership, or lifecycle. Parent nodes may carry only overall intent, and child nodes carry the independently binding detail. The four named categories remain examples to prompt omission review, not fields that every decision must possess.
- Current conclusion: Discussion validation passes. Promote a new sub-decision requiring set-level contract completeness and independent-node decomposition, then align DOD.md and the shipped agent, decision, and skill templates in English and Japanese.
- Promotion to DECISIONS.yml: promote -> agent-010-2-lightweight-contract-decomposition
- Evidence / references (optional): Entry 0004; agent-010-1-decision-single-field-length; DOD.md Decision Contract.

### Entry 0006 (2027-01-01)
- Why now: Record implementation and closeout validation for lightweight decision contracts.
- Findings / trade-offs: DOD.md now states that contract completeness belongs to the relevant decision set, the four named concerns are examples rather than a mandatory schema, and each independently binding rule gets a concise node. The shipped agent and validation/promotion skills now enforce that shape, and the DECISIONS.yml examples use a short parent plus short child rules. English and Japanese artifacts were synchronized.
- Current conclusion: The implementation matches agent-010-2-lightweight-contract-decomposition. The installer function-level tests and targeted wording checks pass. The decision is approved for implementation use.
- Promotion to DECISIONS.yml: implementation approved -> agent-010-2-lightweight-contract-decomposition
- Evidence / references (optional): `bash tests/install.test.sh`; `git diff --check`; targeted contract-wording checks across DOD.md and templates in English and Japanese.

## Append Template (Copy and Append at EOF)

### Entry {next-sequence} ({timestamp})
- Why now:
- Findings / trade-offs:
- Current conclusion:
- Promotion to DECISIONS.yml:
- Evidence / references (optional):
