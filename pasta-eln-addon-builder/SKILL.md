---
name: pasta-eln-addon-builder
description: Create, review, and troubleshoot Pasta-ELN add-ons, including extractors, table/project add-ons, Qt dialogs, metadata extraction, style recipes, and packaging. Use when the user asks about Pasta-ELN add-ons, custom extractors for file formats, add-on errors, metadata/image return contracts, or ChatGPT paste-in prompts for Pasta-ELN add-on development.
---

# Pasta-ELN Addon Builder

## Overview

Use this skill to help a user design, implement, review, or debug Pasta-ELN add-ons. The central public location for PASTA skills is `https://github.com/PASTA-ELN/skills`, and this skill lives below that repository as `pasta-eln-addon-builder/`. Prefer the local Pasta-ELN source tree when present; otherwise use the GitHub links in the paste-in prompt and references.

## First Response

If the user asks whether a short ChatGPT web prompt with GitHub links is feasible, answer: yes, with caveats. ChatGPT can use a pasted bootstrap prompt plus linked repo docs if browsing or uploaded files are available, but it will be more reliable when the prompt names the exact URLs and asks ChatGPT to fetch or request the needed files before writing code. For sessions without browsing, tell the user to paste the relevant reference snippets or upload the files.

## Workflow

1. Classify the add-on:
   - Extractor: reads one file and returns display content plus metadata.
   - Table add-on: works on a dataframe/table view.
   - Project add-on: works on a hierarchy/project node and usually defines `main(...)`.
   - Form/definition add-on: modifies forms, metadata, or templates.

2. Load only the needed reference:
   - For the short ChatGPT paste-in text, read [references/chatgpt-pastein.md](references/chatgpt-pastein.md).
   - For implementation contracts, examples, and troubleshooting, read [references/addon-development.md](references/addon-development.md).

3. Inspect examples before coding:
   - Prefer local examples in `pasta_eln/AddOns/` if a Pasta-ELN checkout is available.
   - Otherwise use GitHub examples from `https://github.com/PASTA-ELN/pasta-eln/tree/main/pasta_eln/AddOns`.
   - Treat `extractor_csv.py` as the basic extractor tutorial and `extractor_png.py` as the advanced extractor tutorial.

4. Produce scoped output:
   - Always provide the complete final add-on file, even for debugging or small fixes. Do not output only a diff, patch, changed function, or partial snippet unless the user explicitly asks for that format.
   - For debugging, identify the failing contract first, then incorporate the smallest relevant fix into the full add-on file.
   - For reviews, check return shape, metadata shape, style handling, imports, GUI-thread assumptions, file encoding, dependency availability, and error handling.

5. Keep extractors good enough, not perfect:
   - Roughly 5 `metaVendor` entries are sufficient (e.g. file type, size, and a few fields like author, title, dates). Do not try to extract everything the format offers.
   - Crop `content` to 500 characters (`MAX_CONTENT = 500`); Pasta-ELN crops it further.
   - Prefer a short implementation: use an established library when one exists, and a simple approach over a complete parser of the format.
   - It is fine when some files fail: catch the exception and return a short `content` such as `'Could not read ...'` instead of adding special cases. Stop polishing once most files of the corpus work.

6. Show the result to the user for approval (extractors):
   - Run `use(...)` on a sample file of the target format, once per style recipe, and present the full result. If you cannot execute code, give the user the snippet from "Previewing an Extractor Result" in [references/addon-development.md](references/addon-development.md) and ask them to share its output.
   - Show `image` visually: save it to `/tmp/preview_<extension>.<svg|png|jpg>` (decode a base64 data URL; also render an `.svg` to `.png` if it cannot be viewed directly), view it, and give the user the full `/tmp/...` paths so they can inspect the files themselves. Show `content` rendered or verbatim.
   - Show the complete `style`, `metaVendor`, and `metaUser` as they are returned. Do not summarize, truncate, or filter them.
   - Ask the user to approve or change the preview, the style recipes, and each metadata entry. Do not declare the add-on finished before the user has approved it.

## Add-on Contracts

Extractor modules should usually expose `use(filePath, style={'main':''}, saveFileName=None)` and return a Python dict with `style`, `metaVendor`, and `metaUser`, plus at least one of `image` (SVG string or base64 data URL preview) or `content` (Markdown string); returning both is allowed. Some extractors also expose `data(filePath, style)` for dataframe access.

`metaVendor` and `metaUser` must be real Python dict/list structures made of serializable primitive values, not JSON strings, markdown JSON blocks, `json.dumps(...)` output, or pasted JSON fragments with invalid Python syntax.

Menu-style add-ons usually define module-level `description` and `reqParameter`, then expose `main(...)`. Match the signature of the closest built-in example because table, project, and form add-ons receive different arguments.

## Troubleshooting Priorities

Start with import errors and missing dependencies, then entry-point signature mismatches, then return dict shape, then metadata serialization, then image encoding or GUI threading. When behavior depends on Pasta-ELN internals, ask for the exact version or inspect `pasta_eln/AddOns` in that checkout.
