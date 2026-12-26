# Unslop UI

A skill that makes your AI agent find and remove the things that make an interface look AI generated. It works mostly by deleting.

## What it checks

1. Colored left borders used as decoration
2. Helper text that repeats the label or explains the obvious
3. A dialog that opens another dialog
4. Marketing or poetic lines where a plain noun would do
5. Sections, stat cards and filters that only fill space
6. Status badges on rows where nothing is wrong
7. Buttons and text that jump when content loads
8. Small "View" buttons instead of a clickable row
9. Invented patterns where real apps already have a good one
10. Mixed spinners and skeletons instead of one loading pattern

It also checks the loading, empty and error states, phone width, accessibility, and right to left layout for Hebrew. It keeps your features, your brand and the wording you chose.

## Install

Claude Code:

```
git clone https://github.com/asaf5767/unslop ~/.claude/skills/unslop-ui
```

Codex, GitHub Copilot and Gemini CLI:

```
git clone https://github.com/asaf5767/unslop ~/.agents/skills/unslop-ui
```

## Use

The agent should pick it up when it builds or changes a screen. You can also ask:

> Unslop this page.

> Why does this dashboard look AI generated? Review only, don't change anything.

A screenshot helps, because most of these problems are visual.

## Files

- `SKILL.md`: the instructions the agent reads
- `skill.yaml`: metadata for Muse

## Credit

The ten checks are based on [How to unslop your UI, part 1](https://x.com/gkurttech/status/2136014514784989589), a video by @gkurttech.
