---
name: scientific-system-diagram
description: Use this skill when the user wants to create structured prompts or editable vector specifications for scientific system diagrams — especially space-air-ground integrated scenes, computation offloading architectures, multi-layer system overviews, and algorithm structure diagrams that include visual elements rather than pure text boxes. Triggers include 空天地一体化, 计算卸载, system diagram, architecture figure, Nature-style review figure, scene diagram, algorithm structure, .drawio, SVG, or requests for editable scientific system figures.
---

# Scientific System Diagram

## Overview

This skill compiles research descriptions of complex systems (space-air-ground networks, edge computing offloading, multi-agent coordination, etc.) into structured, executable prompts for high-quality Nature-style scientific figures. It prioritizes scientific claim first, reading order, spatial layout, and color-as-information grammar, while supporting both image-model prompts and editable vector outputs (.drawio / SVG).

## Core Principles (always enforce)

1. Scientific claim and reading order come before any visual description.
2. Color and line style carry meaning (visual grammar), not decoration.
3. Prefer clean 2D vector / flat academic style with controlled information density.
4. Strong negative constraints to block neon, photorealistic, cyber-poster, and cluttered outputs.
5. Dual output track: (A) complete image-model prompt, (B) structured description suitable for .drawio or SVG generation.

## Workflow

1. **Parse input**  
   Extract the system description, key entities (satellites, UAVs, ground terminals, edge servers, cloud, users), data/control flows, offloading paths, and algorithm modules. If a file is provided, read the relevant sections (methods, system model, architecture).

2. **Confirm figure type and output goal**  
   - Scene diagram (物理实体 + 信息流 + 场景，如空天地一体化 + 卸载)  
   - Algorithm structure diagram (模块 + 数据流 + 嵌入可视化，非纯文字框)  
   - System overview / taxonomy  
   Output preference: image prompt / .drawio-ready structure / both (default both).

3. **Build the Figure Brief using the 5-part template** (see references/prompt-template.md)  
   Always produce:
   - 【1. Scientific claim + reading order】
   - 【2. Spatial layout】
   - 【3. Style definition】
   - 【4. Color-as-information grammar】
   - 【5. Constraints & negatives】

4. **Apply domain-specific color grammar** (see references/color-grammar.md)  
   Default for space-air-ground / offloading systems:
   - Blue = sensing / multimodal perception / observation
   - Purple = world model / reasoning / decision
   - Amber = planning / offloading path / commands
   - Teal dashed = coordination / feedback / semantic communication
   - Coral = risk / safety / emergency / constraint violation

5. **Generate dual outputs**  
   - A complete, copy-paste-ready English (or bilingual) prompt for image models.  
   - A structured layout description that can be turned into .drawio XML or SVG (layers, groups, connectors, icon suggestions).

6. **Final check reminder**  
   Remind the user to verify scientific accuracy of entities, flows, labels, and that no fabricated data or journal logos appear.

## Output Format

Always structure the response as:

**Figure Brief**  
(5-part template filled)

**Image Prompt**  
(complete, ready-to-paste prompt)

**Editable Vector Guidance**  
(high-level .drawio / SVG structure: main layers, key groups, suggested icons, connector types)

If the user only wants one track, respect that preference.

## References

- references/prompt-template.md — the canonical 5-part template
- references/color-grammar.md — reusable color and line semantics
- references/figure-types.md — specific constraints for scene vs algorithm diagrams

## Notes

- Do not invent scientific claims or entities not present in the user input.
- Keep labels short and controlled.
- Prefer pure white background and low-saturation academic palette.
- When targeting .drawio, describe hierarchical groups and connectors clearly so another agent or the user can implement them.
