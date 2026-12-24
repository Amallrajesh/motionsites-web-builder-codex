# Conversion notes

Source: https://github.com/Motionsites-AI/claude-skill (MotionSites Web Builder)
Converted for: Codex (Agent Skills format)
Output repo: `motionsites-web-builder-codex` (skill folder: `motionsites-build-websites-ui-motion`)

## What changed when converting SKILL.md to Codex format
- Kept `name` and `description`; rewrote `description` so it triggers for
  building websites, user interfaces (UI), and motion design / animation.
- Dropped Claude Code-only frontmatter keys: allowed-tools, disallowed-tools,
  model, effort, context, agent, background, hooks, paths, shell,
  when_to_use, argument-hint, arguments, disable-model-invocation,
  user-invocable.
- Removed Claude Code dynamic-context constructs from the body: `` !`...` ``
  shell-injection lines, `@file` references, `${CLAUDE_PROJECT_DIR}` and
  `${CLAUDE_SESSION_ID}` placeholders.

## Why examples/ and media/ are excluded
Per the upstream LICENSE: the example prompts and media are © MotionSites
and may not be resold or redistributed as a collection. They may still be
used to build websites with the skill.

## Where to get them
Clone the upstream repo (https://github.com/Motionsites-AI/claude-skill)
or use the MotionSites MCP if connected.
