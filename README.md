# CEE Faculty Search for Codex

This skill supports two common tasks. Use it to find and verify faculty openings in civil and environmental engineering or to build an application and interview dossier from a job posting. It includes official-source verification, eligibility and fit screening, faculty and facility research, and optional publication to Obsidian.

## Install

Copy the entire [skill directory](skills/cee-faculty-search/SKILL.md) at `skills/cee-faculty-search` into your Codex user skills directory. For project-only use, place it under `.agents/skills/` in the project. Start a new session if the skill does not appear in the picker. [OpenAI skills documentation](https://learn.chatgpt.com/docs/build-skills)

## Invoke

```text
$cee-faculty-search Find U.S. tenure-track assistant professor openings in environmental engineering and relevant environmental microbiology.
$cee-faculty-search Run the workflow for <official posting URL>. Use the CV and statements I supplied.
$cee-faculty-search Recheck the dates and interview priorities in my existing position dossier.
```

Optionally add a private `local-settings.md` beside the installed `SKILL.md` with an application root, tracker root, Obsidian report folder, research profile location, timezone and preferred search scope. The skill also accepts these inputs in a prompt. Keep candidate files, private settings, existing tracker data and real position dossiers in your private workspace. The repository contains generic templates and workflow instructions.
