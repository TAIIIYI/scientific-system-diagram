# Figure Type Constraints

## 1. Scene Diagram (空天地一体化 / System Scene)

Goal: Show physical entities in a shared environment plus information and computation flows.

Must include:
- Clear vertical or diagonal layering (space / air / ground)
- Concrete physical objects (satellites, UAVs, ground terminals, base stations, users)
- Offloading or data paths drawn as colored arrows with the grammar
- At least one digital-twin or edge-server layer if relevant
- Human oversight element if the system has operator involvement

Avoid:
- Pure abstract boxes with no scene context
- Over-crowding the base layer
- Making every object the same size (hierarchy of scale)

Recommended layout pattern:
- Base: ground infrastructure extending diagonally or horizontally
- Mid: UAV / aerial layer with task-specific aircraft
- Top: satellite / space layer
- Side or bottom: digital twin + human operator

## 2. Algorithm Structure Diagram (with embedded visuals)

Goal: Show modules and data flow while including small visual elements (not pure text boxes).

Must include:
- Clear sequential or hierarchical module layout
- Short labels only
- At least 2–4 embedded miniature visuals (icons, simplified plots, small network sketches, sensor symbols)
- Data / control arrows using the color grammar
- Decision or offloading branch points highlighted

Avoid:
- Empty white boxes with only text
- Long paragraph labels inside modules
- Rainbow-colored modules

Recommended pattern:
- Left-to-right or top-to-bottom pipeline
- Key modules have a small monochrome or limited-color thumbnail inside
- Feedback loops drawn with dashed teal lines
- Final output or safety module marked with coral accent

## 3. Hybrid System + Algorithm Overview

When both scene and algorithm need to appear:
- Upper or left part = physical scene
- Lower or right part = algorithm pipeline
- Explicit visual bridges (arrows) between physical entities and algorithmic modules
- Keep overall reading order coherent (scene first → algorithm second, or vice versa according to the claim)
