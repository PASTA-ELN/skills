# Agent Guidance

## Purpose

This repository holds knowledge for LLMs that help users of the electronic lab notebook PASTA-ELN
(https://github.com/PASTA-ELN/pasta-eln). It has two consumers:

- **Skills** for coding agents and chat assistants (Codex, Claude, ChatGPT), e.g. `pasta-eln-addon-builder/`:
  `SKILL.md` with `name`/`description` frontmatter, details in `references/`.
- **The lab companion** inside PASTA-ELN (`pasta_eln/lab_companion/`). At each new chat it downloads `Context.md`
  (default `https://raw.githubusercontent.com/PASTA-ELN/skills/main/Context.md`) into its system prompt and reads
  linked pages with its `read_page` tool. A push to `main` takes effect at the users' next chat, without a release.

The code keeps only the companion's role and output style; everything the companion should know goes here.

## Structure

- `Context.md`: the index. How the companion should help (didactic rules), then sections of links, each with one
  line saying when the page helps. Every page the companion should find must be reachable from here.
- `lab-companion/`: pages written for the companion, e.g. how to present verify reports, extractors.
- `<skill>/`: one folder per skill.
- `Readme.md`: for people; not read by the companion.

## Writing pages

- Links are relative to the page that contains them. `read_page` accepts only pages below the folder of
  `Context.md` and URLs that `Context.md` links to directly; an external page linked only from a subpage is unreachable.
- Link the online documentation as plain text (`https://pasta-eln.github.io/pasta-eln/_sources/<page>.rst.txt`),
  do not copy it. Add knowledge here only where the documentation lacks it.
- Keep pages short and task-oriented: the index is in every prompt, pages cost a tool round each.
- Tone: help users become better users without lecturing: name the menu path, say where to look, give the next
  step to investigate.
- Menu paths, action names, and behaviour must match the current PASTA-ELN code; verify them in the pasta-eln
  repository (local clone `../pasta-eln`) before writing them.
- The companion is read-only: its pages describe steps for the user, never actions the companion performs.
