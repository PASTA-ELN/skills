# PASTA Skills

This repository contains Codex skills for PASTA-related workflows. The central public location is https://github.com/PASTA-ELN/skills.

## Available Skills

### Pasta-ELN Addon Builder

Location: `pasta-eln-addon-builder/` below https://github.com/PASTA-ELN/skills.

Purpose: help create, review, and troubleshoot Pasta-ELN add-ons, including file extractors, table add-ons, project add-ons, metadata extraction, style recipes, and ChatGPT web-dialog bootstrap prompts.

Key files:

- `pasta-eln-addon-builder/SKILL.md` - main skill instructions.
- `pasta-eln-addon-builder/references/chatgpt-pastein.md` - short prompt to paste into ChatGPT when using the web dialog.
- `pasta-eln-addon-builder/references/addon-development.md` - implementation contracts, examples, and troubleshooting guidance.
- `pasta-eln-addon-builder/agents/openai.yaml` - UI metadata for skill listings.

## ChatGPT Web Usage

Copy the prompt from `pasta-eln-addon-builder/references/chatgpt-pastein.md` into ChatGPT, then attach an existing add-on file for troubleshooting or describe the add-on to create.

The prompt intentionally tells ChatGPT to:

- Fetch or request the referenced Pasta-ELN files before writing code.
- Output the complete final Python add-on file, not only a diff or snippet.
- Format `metaUser` and `metaVendor` as Python dict/list structures, not JSON strings.
- Match the closest built-in Pasta-ELN add-on pattern.

## Validation

Validate the skill structure with:

```bash
python3 /home/steffen/.codex/skills/.system/skill-creator/scripts/quick_validate.py /home/steffen/FZJ/PASTA/Skills/pasta-eln-addon-builder
```

If `PyYAML` is missing, install it first:

```bash
python3 -m pip install PyYAML
```

## License

MIT. See `LICENSE`.
