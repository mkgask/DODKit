# Decision Record: agent-017-dodkit-vcs-boundary

## Metadata
- Created At: 2027-01-01
- Scope: Keep DODKit's shipped templates within DOD's responsibility while delegating source-control lifecycle policy to project-specific development instructions.

## Notes
- This file is append-only discussion history.
- Do not add mutable tracking fields here (status, remaining work, open action items).
- If a fact becomes a binding implementation constraint, promote it to DECISIONS.yml.

## Entry List

### Entry 0001 (2027-01-01)
- Why now: DODKit guidance caused an agent to create and use source-control branches in a way that produced equivalent changes on separate histories, making later merge behavior more difficult. The current template does not clearly define when a branch should be reused, created, switched, merged, or reported.
- Findings / trade-offs: DOD.md already scopes DOD as independent of repository layout and focuses DOD on decisions, discussion history, implementation, and validation. DODKit must support that method but does not own a repository's source-control lifecycle. Project-specific branch selection, commit, push, merge, rebase, and review rules belong in external development setup such as MyDevSetup, project AGENTS.md, or active project decisions. DODKit may still require preservation of the existing working state and reporting of source-control actions that an agent actually performs under external authorization. The main escape points found in templates/ are the commit, push, branch, and merge rules in templates/agent.md and the Git-specific `git diff` fallback in templates/skills/implementation-validation.skill.md. templates/discussion-record.md and the other skills contain no source-control lifecycle policy requiring removal.
- Current conclusion: Keep DODKit tool-neutral. Remove prescriptive source-control lifecycle policy from the agent and replace the Git-specific diff wording with a neutral changed-content inspection rule. Retain a narrow safety boundary: DODKit does not initiate source-control operations without explicit user request or project-specific authorization, preserves current repository state, and reports any source-control operation it performs.
- Promotion to DECISIONS.yml: pending discussion validation
- Evidence / references (optional): DOD.md Applicability and Scope; templates/agent.md Verification Rules and Version Control Rules; templates/skills/implementation-validation.skill.md Guardrails; user report of duplicate equivalent commits on divergent histories.

### Entry 0002 (2027-01-01)
- Why now: Validate the candidate DODKit boundary before promoting it into active decisions.
- Findings / trade-offs: Prescribing Git workflow would exceed DOD's tool-neutral method, conflict with an external MyDevSetup layer, and still leave branch-reuse choices underspecified. Removing all repository-safety guidance would be equally weak because agents can damage existing work if they perform source-control actions casually. A narrow, tool-neutral prohibition and reporting rule resolves both concerns without defining a branch strategy.
- Current conclusion: Discussion validation passes. Promote a DODKit responsibility boundary that leaves source-control lifecycle policy to project-specific instructions while requiring preservation of repository state, explicit authorization for source-control operations, and reporting of performed operations.
- Promotion to DECISIONS.yml: promoted -> agent-017-dodkit-vcs-boundary and agent-017-1 through agent-017-4
- Evidence / references (optional): Original objective in this discussion; DOD.md independence from repository layout; scoped review of templates/agent.md, templates/discussion-record.md, and templates/skills/*.skill.md.

### Entry 0003 (2027-01-01)
- Why now: Record the implementation and closeout result for the approved DODKit source-control boundary.
- Findings / trade-offs: templates/agent.md now delegates source-control lifecycle choices, preserves local repository state, requires explicit authorization before state-changing operations, and requires reporting when DOD performs such operations. templates/skills/implementation-validation.skill.md now uses tool-neutral changed-content wording instead of `git diff`. The matching Japanese templates were updated. templates/discussion-record.md and the other skills required no changes because they do not prescribe source-control operations.
- Current conclusion: The implementation matches the promoted boundary and all installer function tests pass. DOD.md remains unchanged because its existing scope is already appropriate. A pre-existing YAML parse issue at the long agent-002-8 decision remains outside this task's change scope.
- Promotion to DECISIONS.yml: implementation approved for agent-017-dodkit-vcs-boundary and agent-017-1 through agent-017-4
- Evidence / references (optional): `bash tests/install.test.sh`; targeted `rg` checks over templates and Japanese translations; `git diff --check` for changed template files.

### Entry 0004 (2027-01-01)
- Why now: Clarify that source-control reporting is conditional so the instruction cannot be read as encouraging the DOD agent to perform an operation.
- Findings / trade-offs: A sentence that begins with the report command can still invite a reader to infer that an operation is expected. Leading with an explicit `If the DOD agent performs...` condition removes that ambiguity while preserving the requirement to report every authorized operation that actually occurs.
- Current conclusion: The reporting rule applies only after the DOD agent has performed a source-control operation. It must not be interpreted as an instruction to initiate one.
- Promotion to DECISIONS.yml: clarified agent-017-3-report-vcs-actions without changing its approved status
- Evidence / references (optional): bilingual wording review of templates/agent.md and .docs/ja/templates/agent.md.

### Entry 0005 (2027-01-01)
- Why now: Align user-facing documentation with the approved DODKit source-control responsibility boundary.
- Findings / trade-offs: The README described DOD's artifacts and workflow but did not explain that source-control lifecycle policy belongs to project-specific development instructions. Adding a compact responsibility-boundary section prevents users from treating DODKit guidance as a branch, commit, publish, merge, rebase, or review policy while clarifying that project decisions can still contain project-specific source-control requirements.
- Current conclusion: The English and Japanese READMEs now document the boundary without changing DOD.md or redefining DOD itself.
- Promotion to DECISIONS.yml: none; this is documentation alignment for agent-017-dodkit-vcs-boundary
- Evidence / references (optional): README.md; .docs/ja/README.md; `git diff --check` for both files.

## Append Template (Copy and Append at EOF)

### Entry {next-sequence} ({timestamp})
- Why now:
- Findings / trade-offs:
- Current conclusion:
- Promotion to DECISIONS.yml:
- Evidence / references (optional):
