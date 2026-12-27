# Agent Toolkit

Reusable agent and skill definitions for bioinformatics and cardiovascular multiomics workflows.

This repository is a lightweight toolkit for configuring AI coding and analysis assistants in VS Code style environments.

## Repository Layout

```text
agents/
  bioinformatician.md
  code-reviewer.md
  coder.md
  phd-bioinformatics-mentor.md
  statistician.md
  writer.md

instructions/
  CLAUDE.md
  bigpurple.md
  project-organization.md

skills/
  multiomics-integration/SKILL.md
  research-briefing/SKILL.md
  rmatt-deseq-analysis/SKILL.md
  rmatt-enrichment-analysis/SKILL.md
  rmatt-hazard-ratios-table/SKILL.md
  simplify-code/SKILL.md
  write-report/SKILL.md
  write-reviewer-response/SKILL.md
```

## What Each Folder Contains

### `agents/`

Specialized agent profiles for common research tasks. The `tools:` frontmatter uses Claude Code tool names (`Read`, `Bash`, `Edit`, …); Claude Code ignores unknown names, so an agent listing only Copilot-style tools (`read_file`, `run_in_terminal`) ends up with no usable tools.

- `bioinformatician.md`: Method selection and biological interpretation for multiomics analyses.
- `coder.md`: Implementation-focused coding agent for R/Python pipelines and debugging.
- `code-reviewer.md`: Post-change quality review agent (correctness, security, maintainability).
- `phd-bioinformatics-mentor.md`: Senior research strategy mentor for PhD-level planning.
- `statistician.md`: Biostatistics and epidemiology modeling support.
- `writer.md`: Scientific writing and editing support for manuscripts and grants.

### `skills/`

Procedural skills, one folder per skill (flat layout, each with a `SKILL.md`). This folder is the source of truth; `~/.claude/skills` holds symlinks into it. Each `name:` must be lowercase-hyphenated and match its folder (minus any `rmatt-` prefix), and each `description:` should say when to use the skill ("Use when…"), since that line is all Claude sees when deciding to load it. Avoid names that collide with Claude Code built-ins (e.g. `simplify`).

- `rmatt-deseq-analysis`: Differential expression workflows and expected outputs.
- `rmatt-enrichment-analysis`: GSEA and enrichment result generation patterns.
- `rmatt-hazard-ratios-table`: Cox model hazard ratio table generation and checks.
- `multiomics-integration`: MOFA+/DIABLO-style multiomics integration workflows.
- `research-briefing`: Curated PDF digest of recent cardiovascular and computational-biology papers (PubMed-based; includes references, scripts, and evals).
- `simplify-code`: Refactor for readability while preserving behavior (named to avoid shadowing Claude Code's built-in `/simplify`).
- `write-report`, `write-reviewer-response`: Collaborator-friendly analysis reports and point-by-point reviewer response letters.

### `instructions/`

Project-level operating instructions.

- `CLAUDE.md`: Global Claude Code instructions, symlinked to `~/.claude/CLAUDE.md`.
- `bigpurple.md`: BigPurple HPC conventions, environment modules, interpreter paths, and SLURM templates.
- `project-organization.md`: Reproducible scientific project structure and documentation requirements.

## Quick Start

```bash
git clone https://github.com/mattmuller0/agent-toolkit
cd agent-toolkit
```

No installer script is required. You can use the files directly from this repository, or create symlinks for your local assistant setup.

### Optional: link files for Copilot

```bash
PROMPTS_DIR="${VSCODE_USER_PROMPTS_FOLDER:-$HOME/Library/Application Support/Code/User/prompts}"
mkdir -p "$PROMPTS_DIR"

ln -sf "$PWD"/agents/*.md "$PROMPTS_DIR"/
ln -sf "$PWD"/instructions/*.md "$PROMPTS_DIR"/

for skill_dir in "$PWD"/skills/*/; do
  skill_name="$(basename "$skill_dir")"
  mkdir -p "$HOME/.copilot/skills/$skill_name"
  ln -sf "${skill_dir%/}/SKILL.md" "$HOME/.copilot/skills/$skill_name/SKILL.md"
done
```

### Optional: link files for Claude

```bash
mkdir -p "$HOME/.claude/agents"

ln -sf "$PWD"/agents/*.md "$HOME/.claude/agents"/

# Global instructions: Claude Code loads ~/.claude/CLAUDE.md in every session
ln -sf "$PWD"/instructions/CLAUDE.md "$HOME/.claude/CLAUDE.md"

# Skills: symlink whole skill folders (the "rmatt-" prefix is dropped from the link name)
mkdir -p "$HOME/.claude/skills"
for skill_dir in "$PWD"/skills/*/; do
  name="$(basename "$skill_dir")"
  ln -sfn "${skill_dir%/}" "$HOME/.claude/skills/${name#rmatt-}"
done
```

Safe to re-run. To update after pulling changes, run `git pull`; symlinked files will reflect the latest repo state.

### Manual Usage

1. Choose an agent file from `agents/` that matches your task.
2. Attach a relevant skill from `skills/` for repeatable analysis workflows.
3. Follow `instructions/bigpurple.md` when running analyses on BigPurple HPC.

## BigPurple HPC Notes

The included BigPurple instruction profile emphasizes:

- Loading modules explicitly (`slurm`, `git`) after `module purge`.
- Using absolute interpreter paths for R and Python.
- Organizing projects with standard folders (`config`, `data`, `output`, `logs`, `src`, `workflows`).
- Running production jobs through SLURM with consistent logging to `logs/`.

## Extending This Toolkit

To add a new capability:

1. Add a new agent profile in `agents/` with clear boundaries and handoff rules.
2. Add skill definitions under `skills/<skill-name>/SKILL.md`, then re-run the Claude link loop above.
3. Document any environment assumptions under `instructions/`.

Keep files focused, explicit about scope, and consistent with existing frontmatter fields (`name`, `description`, `tools`, `model` where applicable). Agent `tools:` should list only what the role needs: a review-only agent gets no `Write`/`Edit`.
