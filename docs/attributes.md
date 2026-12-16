# What each point carries

`flame_engine`'s Attributes knob: Basic (the default) carries the first three; Full carries all of them.

| Attribute | What it is |
|---|---|
| P | The point's place. |
| Color | Its colour: it starts grey and is pulled toward the colour of each transform that moved it (by Pull, mixed in Oklab). The big copy weighs most. Alpha 1. |
| PointScale | Its size (TouchDesigner's POP name for point size. The Point Sprite MAT sizes each sprite by it: tested here, though Derivative's page names only the SOP attribute, pscale). 1 for every point in this release, so the example display counts points; scale it for your own look. |
| N | A normal (not used by the flame). |
| flame_level | The level the point is shown at (a fraction while it glides; -1: not there yet). |
| flame_prev | Where the point was one level up (before its last step). |
| flame_x | The point at its level, as the transforms place it. |
| flame_addr, flame_addr2 | Its address: which transform it took at levels 1 to 4 and 5 to 8, counted from 0 (0 is transform 1; -1 where not formed). |
| flame_rule, flame_age, flame_lag | The engine's own bookkeeping, carried from frame to frame; not for drawing. |

Basic is lighter: POPs after the engine copy every attribute, and with 1.2 million points that copying cost more than
the flame's maths (on one piece, trimming to Basic took it from 8 to 15.9 fps).
