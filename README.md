# DODKit

[English](README.md) | [日本語版](.docs/ja/README.md)

> **Alpha software.** DODKit is in early development. It may contain bugs or breaking changes. Use at your own risk.

DODKit is a lightweight toolkit for Decision Oriented Development (DOD).
It provides a practical structure for keeping active decisions explicit, separating decision history from current constraints, and installing reusable Copilot, Cursor, or user-directed Grok customization assets into a workspace.

## Install

The installer is a single shell script at the repository root (`install.sh`).
It supports GitHub Copilot, Cursor, and a user-directed Grok workspace convention, and installs the current DOD assets into your current workspace directory.

Installed/copied assets:
- Shared for both targets:
	- `.dodkit/templates/discussion-record.md`
	- `DECISIONS.yml` (installed only when missing; existing file is preserved even with `--overwrite yes`)
- For `copilot`:
	- `.github/agents/dod.agent.md`
	- `.github/skills/discussion/SKILL.md`
	- `.github/skills/discussion-validation/SKILL.md`
	- `.github/skills/decision-promotion/SKILL.md`
	- `.github/skills/implementation/SKILL.md`
	- `.github/skills/implementation-validation/SKILL.md`
- For `cursor`:
	- `.cursor/rules/dod-implementation-agent.mdc`
	- `.cursor/rules/discussion.mdc`
	- `.cursor/rules/discussion-validation.mdc`
	- `.cursor/rules/decision-promotion.mdc`
	- `.cursor/rules/implementation.mdc`
	- `.cursor/rules/implementation-validation.mdc`
- For `grok`:
	- `.grok/dod.agent.md`
	- `.grok/discussion.skill.md`
	- `.grok/discussion-validation.skill.md`
	- `.grok/decision-promotion.skill.md`
	- `.grok/implementation.skill.md`
	- `.grok/implementation-validation.skill.md`

The `.grok` directory is a workspace convention for files that you explicitly provide to Grok. It is not an official automatic Grok discovery path.

On reinstall, changed files declared in the selected target manifest are managed outputs, while identical files remain unchanged. When `--overwrite` is omitted, an interactive terminal asks `Overwrite this file? [y/n/A] (A = all remaining files):`; pressing Enter, `A`, or `a` accepts the current file and overwrites all remaining changed managed files without further prompts, while `y` accepts only the current file and `n` keeps it. `--overwrite yes` overwrites changed managed files without confirmation, and `--overwrite no` keeps them without confirmation. If the default ask policy has no usable terminal, changed managed files update automatically. This includes the agent and skill files, so local edits to those managed outputs can be replaced by the current templates. Existing `DECISIONS.yml` is the exception: it is project data and is never overwritten, even with `--overwrite yes` or `A`.

### Install with curl

```bash
curl -fsSL https://raw.githubusercontent.com/mkgask/DODKit/main/install.sh | bash
```

### Install with wget

```bash
wget -qO- https://raw.githubusercontent.com/mkgask/DODKit/main/install.sh | bash
```

### Optional installer arguments

```bash
# Install Cursor assets instead of the default Copilot target
curl -fsSL https://raw.githubusercontent.com/mkgask/DODKit/main/install.sh | bash -s -- cursor

# Install user-directed Grok assets
curl -fsSL https://raw.githubusercontent.com/mkgask/DODKit/main/install.sh | bash -s -- grok

# Overwrite changed managed target files without confirmation
curl -fsSL https://raw.githubusercontent.com/mkgask/DODKit/main/install.sh | bash -s -- cursor --overwrite yes

# Keep changed managed target files without confirmation
curl -fsSL https://raw.githubusercontent.com/mkgask/DODKit/main/install.sh | bash -s -- cursor --overwrite no
```

## What is DOD?

Decision Oriented Development (DOD) is a lightweight development method centered on the sustainable accumulation of decisions.

For the full specification, see [DOD.md](DOD.md).

### DODKit responsibility boundary

DODKit manages the DOD decision, discussion, implementation, and validation workflow. It does not define a repository's source-control lifecycle or choose how changes are isolated and propagated.

Branching, commits, publishing, merging, rebasing, and review policy belong to project-specific development instructions, such as a development setup or `AGENTS.md`. The DOD agent preserves the current repository state and does not perform these operations unless the user explicitly requests them or project-specific instructions authorize them. If it does perform a source-control operation, it reports that operation and the resulting repository identifiers or state.

When needed, include source-control requirements in the project's active decisions. DODKit can then follow them along with any applicable project instructions.

### Core idea

- `DECISIONS.yml` is the canonical entrypoint for active decisions and current implementation constraints.
- `.dodkit/records/{discussion-id}.md` is the DODKit default for immutable discussion history such as context, research, trade-offs, and alternatives. Place it beside the applicable owning `DECISIONS.yml`; an explicit decision `link` may use another path.

This separation helps teams make the next decision quickly without rereading broad history, while still preserving full discussion context when needed.

### Scaling decision files

A small project may keep every active decision in `DECISIONS.yml`. As categories grow, the root file can explicitly list same-project shards with an optional manifest:

```yaml
version: "1.0"
decision_files:
  - .dodkit/decisions/DECISIONS.feature.yml
  - .dodkit/decisions/DECISIONS.infrastructure.yml
decisions:
  # Cross-cutting project decisions remain here.
```

Names may become more specific, such as `DECISIONS.feature.profile.yml`, when one shard becomes difficult to scan. A few shards may stay beside the owning `DECISIONS.yml`; `.dodkit/decisions/` is an optional consolidation location as the file set grows. DODKit reads only paths explicitly listed in `DECISIONS.yml`; it does not glob or infer decision files from filenames or directory layout. Listed files form one project-wide decision set, so they must exist and decision IDs must remain unique across all files. Cross-cutting decisions stay in the root file, while category-specific decisions go into the shard that owns that concern. Additional directory-scoped decision behavior remains separate and requires an explicit project decision.

### Strengths, limits, and suitable uses

DOD is a human-led method based on the idea that humans ultimately bear responsibility: people make fine-grained decisions while AI helps investigate, implement, and validate them against the shared decision set.

- **Strengths:** Keeps current constraints and their rationale distinct, improves continuity across long-running work, and gives humans and AI the same implementation baseline.
- **Limitations:** Requires deliberate decision and record maintenance, can become heavy for trivial changes, and still depends on the quality of human judgment.
- **Best at:** Sustained product development, evolving APIs and data models, cross-artifact changes, and collaboration where context must survive handoffs.
- **Less suited to:** Disposable experiments, one-off scripts, highly exploratory work, and immediate incident response.
- **Recommended for:** Long-lived SaaS and business applications, SDKs and libraries, OSS, infrastructure and CI/CD tools, and AI-assisted repositories.
- **Overall:** Strong for continuous development where many small human decisions must remain coherent; intentionally less efficient for short-lived, low-risk work.
