# scientific-system-diagram

Agent Skill for generating structured, Nature-style scientific system diagrams (especially space-air-ground integrated scenes, computation offloading architectures, and algorithm structure diagrams with visual elements).

## Features

- Scientific claim + reading order first
- Executable color-as-information grammar
- Dual output: image-model prompt + editable vector guidance (.drawio / SVG)
- Specialized constraints for scene diagrams and algorithm structure diagrams

## Installation

```bash
# For Claude Code / Codex style skills
npx skills add <your-github-username>/scientific-system-diagram
# or clone into your skills directory
```

## Usage

```
Use the scientific-system-diagram skill to generate a Nature-style scene diagram for a space-air-ground integrated system with computation offloading.
```

## Structure

- `SKILL.md` — main skill definition
- `references/prompt-template.md` — canonical 5-part template
- `references/color-grammar.md` — semantic color mapping
- `references/figure-types.md` — type-specific constraints

## License

MIT (or choose your preferred license)
