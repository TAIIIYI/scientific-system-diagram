# Canonical 5-Part Prompt Template

Use this exact structure for every figure. Fill every section. Do not omit negatives.

```
【1. Scientific claim + reading order】
A Nature Review–style scientific system diagram of [topic].
Core claim: [one clear sentence stating what the figure proves or illustrates].
Reading order: [first single-agent / local behavior → then multi-node sharing / coordination → finally training, safety, or system constraints].

【2. Spatial layout relations】
- Visual center: [main object, e.g., a quadrotor UAV or central decision node]
- Information rings / layers around the center: [list 3–6 zones]
- Scene base layer: [city + forest + power infrastructure / ground terminals extending diagonally]
- Upper layer: [fleet coordination / satellite links]
- Lower layer: [digital twin / sim-to-real / edge servers]
- Corner or side: [human oversight / operator / cloud]
- Concrete objects and tasks: [list key physical entities and their roles, e.g., three small aircraft performing inspection, search-and-rescue, large-area mapping]

【3. Style definition】
Nature Review journal style. Clean 2D vector base with only light isometric perspective and soft shadows. Generous white space. Low-saturation colors. Labels tightly attached to objects. Moderate information density. Must remain readable when reduced to single-column journal width.

【4. Color-as-information (executable visual grammar)】
- Blue = multimodal sensing / observation / fused map
- Purple = spatial world model / task reasoning / decision
- Amber = safe planning / offloading paths / commands
- Teal dashed lines = coordination feedback / semantic communication
- Coral = risks / assurance / emergency landing / constraint violation
(Adjust or extend only when the domain requires it; keep the mapping explicit.)

【5. Constraints and negatives (must keep)】
Pure white background. No neon glow, no photorealistic rendering, no cyber-tech poster effects, no dark background, no excessive control panels, limited text labels. Fixed canvas aspect ratio suitable for journal or presentation.
Negative prompt keywords: no neon, no photorealistic render, no glowing tech-poster effects, no clutter, no dark background, no fake data plots, no journal logos or volume numbers.
```

## Usage Notes

- Always start with the scientific claim. Never begin with a list of objects.
- Reading order forces hierarchical thinking and prevents flat “everything-at-once” diagrams.
- Color grammar must be stated as equations (color = meaning), not vague “use blue tones”.
- Negatives are mandatory; image models default to decorative styles without them.
