# Color-as-Information Grammar

Colors and line styles are semantic, not decorative. Always declare the mapping explicitly in the prompt.

## Default Grammar for Space-Air-Ground / Offloading / Multi-Agent Systems

| Visual Element       | Meaning                                      | Typical Use                          |
|----------------------|----------------------------------------------|--------------------------------------|
| Blue (solid)         | Multimodal sensing / observation / fused map | Sensors, cameras, radar, perception  |
| Purple               | World model / reasoning / decision           | Neural modules, planners, LLM cores  |
| Amber / Orange       | Planning / offloading path / commands        | Task queues, computation offload links |
| Teal / Cyan dashed   | Coordination / feedback / semantic comms     | Inter-agent links, status loops      |
| Coral / Red-orange   | Risk / safety / emergency / constraint       | Alerts, fallback paths, human override |
| Light grey / slate   | Infrastructure / background structure        | Ground stations, base stations, links|
| Soft green           | Successful execution / validated path        | Completed tasks, confirmed offloads  |

## Line Styles

- Solid thick arrow = primary data or control flow
- Dashed = feedback, coordination, or soft constraint
- Dotted = optional / conditional / emergency path
- Double-headed = bidirectional communication

## Rules

1. Never use more than 5 chromatic colors + greys.
2. Prefer low saturation (academic, not neon).
3. White or very light grey fills for boxes; color mainly on borders and arrows.
4. When extending the grammar for a new domain, state the new mappings clearly and keep the original ones for consistency.
5. Okabe-Ito inspired defaults are preferred for color-blind accessibility when possible.

## Example Declaration (copy into every prompt)

```
Color grammar:
- Blue = multimodal sensing and observation
- Purple = spatial world model and task reasoning
- Amber = safe planning and offloading commands
- Teal dashed = coordination and feedback
- Coral = risks, assurance, and emergency actions
```
