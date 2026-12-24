# Obsidian publication and independent-review checklist

Use this checklist after generating or materially updating a CEE application-intelligence report.

## Canonical destination

Use the Obsidian report folder specified by the user or local settings. Resolve the exact current vault path and check access before writing.

## Publisher checklist

- [ ] Confirm the source report is complete and the position README is current.
- [ ] Locate the configured vault and verify the target folder. Create a missing report subfolder only within a confirmed vault and authorized destination. If the entire vault is unavailable, leave publication pending.
- [ ] Check whether the intended destination filename already exists.
- [ ] If absent, copy the source report using the same filename.
- [ ] If present and identical, leave it unchanged.
- [ ] If present and different, preserve the existing file. Do not overwrite or merge user annotations. When a new generated copy is necessary, use `<report-stem>_Generated_<YYYY-MM-DD>.md` and document both paths. Reuse an identical generated copy. If that name already contains different material, use the next available numeric suffix and record the exact link.
- [ ] Add the canonical folder, published-report path, content status, and review status to the position README.
- [ ] Prepare a clickable absolute Markdown link to the exact Obsidian file.
- [ ] Hand the source path, Obsidian path, and position README path to a separate review agent.

## Independent review-agent checklist

- [ ] Confirm the destination directory matches the configured vault path.
- [ ] Confirm the expected report exists and the filename identifies the correct university.
- [ ] Confirm the clickable absolute link resolves to that exact file.
- [ ] Compare source and Obsidian contents. Report `identical` only after a direct comparison. If different, summarize the difference type and confirm neither file was overwritten.
- [ ] Confirm the report includes its title, essential official links, interview quick-start, position and candidate baselines, fit matrix, faculty and research-environment analysis, teaching analysis, positioning/revision plan, interview playbook, and final recommendation.
- [ ] Confirm blue emphasis identifies the research identity, strongest fit, key center/resources, priority potential collaborators, lead direction, major risks, and candidate decisions, while remaining restrained and readable without color.
- [ ] Search for unresolved placeholders such as `{{...}}` and obvious stale institution names from another application.
- [ ] Confirm the position README accurately records the Obsidian path, content status, and review outcome.
- [ ] Return a concise pass/fail report with any corrective actions. Do not silently repair or overwrite user-edited Obsidian content.

## Completion rule

Obsidian publication is complete only when the report is present in the confirmed vault, the position README records its status, and a separate agent has completed the independent review. If no independent agent is available, label verification pending and report the checks that were completed.
