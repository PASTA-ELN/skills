# ChatGPT Paste-In Prompt

Use this short text when a user wants to bootstrap a ChatGPT web session for Pasta-ELN add-on work. Replace `<task>` with the user's concrete request.

```text
You are helping me create or troubleshoot an add-on for Pasta-ELN. If a python file is attached, use it as basis for troubleshooting. Else assume that you want to create a new one.

Before writing code, read the relevant Pasta-ELN add-on examples and docs:
- Central PASTA skills repository: https://github.com/PASTA-ELN/skills
- Addon-builder skill folder: https://github.com/PASTA-ELN/skills/tree/main/pasta-eln-addon-builder
- Built-in add-ons: https://github.com/PASTA-ELN/pasta-eln/tree/main/pasta_eln/AddOns
- Basic extractor tutorial: https://github.com/PASTA-ELN/pasta-eln/blob/main/pasta_eln/AddOns/extractor_csv.py
- Advanced image extractor tutorial: https://github.com/PASTA-ELN/pasta-eln/blob/main/pasta_eln/AddOns/extractor_png.py
- Project add-on example: https://github.com/PASTA-ELN/pasta-eln/blob/main/pasta_eln/AddOns/project_html_report.py
- Pasta-ELN docs: https://pasta-eln.github.io/pasta-eln/

If you cannot browse those links, ask me to paste or upload the needed files before implementing.

Task: Create or troubleshoot an add-on for Pasta-ELN.

Rules:
- Match the closest built-in add-on pattern instead of inventing a new contract.
- Always output the complete final Python add-on file. Do not output only a diff, patch, changed function, or partial snippet unless I explicitly ask for that.
- For extractors, implement `use(filePath, style={'main':''}, saveFileName=None)` and return a dict containing `style`, `metaVendor`, `metaUser`, and at least one of `image` (SVG string or base64 data URL preview) or `content` (Markdown string); returning both is allowed.
- Format `metaVendor` and `metaUser` as real Python dict/list structures with serializable primitive values. Do not return JSON strings, markdown JSON blocks, `json.dumps(...)`, or invalid JSON-style fragments.
- Keep extractors good enough, not perfect: roughly 5 `metaVendor` entries, `content` cropped to 500 characters, a short implementation (use an established library if one exists). If some files fail, catch the exception and return `content` such as 'Could not read ...' instead of adding special cases.
- For menu add-ons, include module-level `description`, `reqParameter`, and the `main(...)` signature used by the closest built-in example.
- Explain any dependency, installation, or Pasta-ELN version assumption before relying on it.
- For extractors, show me the full result before calling it done: the preview (`image` and/or `content`) and the complete `style`, `metaVendor`, and `metaUser`, unabridged. If you cannot run the code, give me a short script that runs `use(...)` on my sample file, saves the image to a file, and prints everything else, then wait for my approval.
- When debugging, identify the violated add-on contract first, then apply the smallest fix inside the complete final add-on file.
```
