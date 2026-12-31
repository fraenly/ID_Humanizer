# Guide for agents

This file explains how to change id-humanizer without breaking its package or prompt.

## What this repo contains

id-humanizer is an agent skill written in Markdown. It edits Indonesian text. `SKILL.md` is the prompt that agents read, and `references/` holds detail that agents open when needed. The repo has no build step.

Keep the skill portable. Do not write instructions that limit it to one or two agent tools.

## Key files

- `SKILL.md` at the repo root is the source of truth. It contains portable YAML metadata, editing instructions and 43 patterns in nine sections (A to I).
- `references/patterns.md` holds the explanation and examples for patterns 1 to 43.
- `references/register.md` holds style by text type, context modes and technical text rules.
- `references/work-modes.md` holds the IT-work and personal modes, email patterns and vocabulary.
- `skills/id-humanizer/` is a byte-identical copy of `SKILL.md` and `references/` for GitHub CLI. Keep the copy out of ZIP downloads via `.gitattributes`.
- `README.md` (Indonesian) and `README.en.md` (English) explain purpose, installation and use.
- `CHANGELOG.md` holds the release notes, newest first, in English.
- `UPSTREAM.md` records the upstream commit and how to port changes.
- `.claude-plugin/plugin.json` describes the Claude plugin and points its skill loader at the root `SKILL.md`.
- `.claude-plugin/marketplace.json` lets users add this repo as a Claude marketplace.
- `.codex-plugin/plugin.json` and `.agents/plugins/marketplace.json` describe the Codex plugin and marketplace.
- `.cursor-plugin/plugin.json` describes the Cursor plugin. Omit a `skills` path so Cursor loads the root `SKILL.md`.
- `package.json` makes the repo a pi package. Its `pi.skills` entry points at the repo root. Do not add a `version` field; pi installs from git.
- `agents/openai.yaml` holds the display name, short description and default prompt for OpenAI-compatible agents.
- [Editing checks](tests/edits.md) describe what a good rewrite should preserve.

## Rules for changes

- Number patterns consecutively from 1. Each number has one heading in `SKILL.md` and one in `references/patterns.md`. Keep § references and the pattern count in both READMEs in sync.
- Add a pattern only when existing ones miss the tell.
- Keep `SKILL.md` at 5,500 words or fewer and its `description` at 1,024 characters or fewer. Put long examples and tables in `references/`.
- State in `SKILL.md` when to open each reference file.
- Vocabulary in `references/work-modes.md` applies in IT-work mode only. The writer's own usage wins.
- Keep `metadata.version` in `SKILL.md` in sync with the first numbered release in `CHANGELOG.md` and the Claude, Cursor and Codex plugin manifests. Do not add a top-level `version` field to the skill.
- Use the first sentence of the `SKILL.md` description in each plugin manifest.
- Keep install and use instructions neutral across agents.
- Keep both READMEs saying the same thing.
- Use invented names and data in examples. Do not add real people, organisations, systems, hosts or incidents.
- Add a short `CHANGELOG.md` note for any behavior change or non-obvious fix.

After editing the root prompt or references, copy them:

```bash
cp SKILL.md skills/id-humanizer/SKILL.md
cp references/*.md skills/id-humanizer/references/
```

Before publishing from a checkout, run:

```bash
cmp SKILL.md skills/id-humanizer/SKILL.md
diff -r references skills/id-humanizer/references
npx skills add . --list
claude plugin validate .
gh skill publish ./skills --dry-run
```

## Writing style

Use plain language in documentation, descriptions and progress reports.

- Lead with the main point.
- Use common words and active voice.
- Keep sentences and paragraphs short.
- Use one term for the same item.
- Keep exact identifiers, commands, paths, schema fields, quotations, watched phrases and behavior-bearing examples.
- Keep the full technical meaning.

## Editing the skill

- Keep the YAML metadata valid.
- Treat the prompt below the metadata as the product.
- Prefer a short, clear instruction over another exception or repeated explanation.
