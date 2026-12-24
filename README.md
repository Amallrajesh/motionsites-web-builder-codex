# MotionSites Web Builder for Codex

A Codex-compatible skill for building websites, user interfaces (UI), and motion design / animation from real [MotionSites](https://motionsites.ai) reference designs.

## What it does

Starts from a real, finished design that people already love, makes it the user's own (new brand, copy, palette, media), builds it, then looks at a screenshot and fixes what is off. Works inside an existing project (React/Next/Vite, package.json, components folder) or as a single self-contained `index.html`.

## What's inside

- [Skill instructions](motionsites-build-websites-ui-motion/SKILL.md), design references, and a Python screenshot script.
- Taste rules with numbers (type, spacing, colour, motion timing, copy).
- 58 technique recipes with working code (scroll stories, Three.js, liquid glass, video loops, and more).
- A look-and-fix workflow: screenshots, QA report, fix blocking problems.

## What's not included (and why)

The example designs (`examples/`) and the media shelf (`media/`) are © MotionSites and may not be redistributed as a collection (see `UPSTREAM_LICENSE` and `NOTICE.md`). They may still be used to build websites with the skill. To use them, clone the [upstream repo](https://github.com/Motionsites-AI/claude-skill) and open its [skill folder](https://github.com/Motionsites-AI/claude-skill/tree/main/plugins/motionsites-web-builder/skills/motionsites-web-builder) or use the MotionSites MCP if connected.

## Install

Download the skill ZIP from the [latest release](https://github.com/Amallrajesh/motionsites-web-builder-codex/releases/latest) and extract it. Keep the folder containing `SKILL.md` intact.


Copy the skill folder `motionsites-build-websites-ui-motion/` into your project's `.agents/skills/` or your personal `~/.agents/skills/` directory. Or install via `$skill-installer` with the repo URL.

## Usage

- "Build a landing page hero for a luxury sleep-tracking ring."
- "Improve this page's typography while preserving its design system."

## Contributors

- [Amallrajesh](https://github.com/Amallrajesh) maintains the Codex edition.
- [OpenAI Codex](https://openai.com/codex/) assisted with the adaptation, validation, and release packaging.
- [MotionSites](https://motionsites.ai) created the original skill and technique guides.

## License

Adapted from [MotionSites Web Builder](https://github.com/Motionsites-AI/claude-skill) by MotionSites. The instructions, references, and scripts use the [MIT license](LICENSE). See the [upstream terms](UPSTREAM_LICENSE) and [attribution](NOTICE.md).
