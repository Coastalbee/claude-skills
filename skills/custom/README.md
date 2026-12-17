# Custom Skills

Add your own skills here. This directory is excluded from upstream merges
to prevent conflicts when syncing with alirezarezvani/claude-skills.

## Naming Convention
Use the prefix `cb-` (Coastalbee) to distinguish custom skills:
- `cb-my-custom-skill/`
- `cb-another-skill/`

## Not here: 00-writer plugin skills

The 29 00-writer plugin skills copied in on 2026-04-14 were removed on 2026-12-17
(ECO-15): they were byte-identical to `Z:\Projects\00-writer\Plugins\`, which is the copy
00-writer actually runs. Edit them there. They remain in git history if ever needed.
The few that had diverged (how-to-guide, substack-note, thought-leadership,
youtube-description, youtube-script, youtube-titles) were kept.
