# flame_engine

**flame_engine draws the flame it is given, and only that.** Each point owns a path through the flame's transforms (an
address) and is placed every frame by replaying it under the transforms as they are now, so the flame forms a level at a
time and follows every change at once. In: a `flame_play` or `flame_file_in`, by its input wire (there is no knob for
it). Out: a POP of points.

## Pages

- **Flam3:** Status, how many points, which attributes they carry, the start shape they form from, Reset, how fast
  and how deep the flame forms (Form time, Levels), and how points move (Steps, Clock, Shimmer).
- **Info:** Reads (what this engine reads, up its input wire).

## Knobs

The examples set Points with an expression: `x` times `y` times `points_per_pixel`, all three in the `constant1` CHOP.

<!-- knobs -->
### Page Flame

| Knob | Name | Default | Min | Max | What it does |
|---|---|---|---|---|---|
| Status | `Status` | - | - | - | Read only: the flame it draws, the levels, how fast it forms, or what is wrong. "Reads formed after about N s" is less than Form time: the last levels are finer than a pixel, so the picture looks formed before every level is in. |
| Points | `Points` | 129600 | 0 (slider) | 2e+06 (slider) | How many points draw the flame. More: smoother, slower. |
| Attributes | `Attributes` | basic | - | - | What the points carry out. Basic: P, Color, PointScale (enough to draw them). Full: every attribute the engine writes (each point's level, the place before its last step, its address; docs/attributes.md), for tools that read them. Basic is lighter for operators after the engine that copy attributes (Transform, Merge). Choices: Basic / Full. |
| Start shape | `Shape` | sphere | - | - | The shape the points start from, before they form the flame. Seen only while forming. Choices: Sphere / Box / Torus / Tube / Rectangle / Circle / Line. |
| Start fill | `Distribution` | volume | - | - | Volume: the points start inside the start shape. Surface: on its skin. Choices: Volume / Surface. |
| Start size | `Size` | 1 | 0 (slider) | 1 (slider) | How big the start shape is. |
| Reset | `Reset` | - | - | - | Start forming again from the start shape. |
| Start centre | `Startcentre` | 0, 0, 0 | -1 (slider) | 1 (slider) | Where the start shape sits. Seen only while forming: the formed flame does not keep it. |
| Form time (s) | `Formtime` | 20 | 0.01 (hard) | 60 (slider) | Seconds for the points to form the flame from the start shape. |
| Levels | `Levels` | 30 | 1 (hard) | 120 (hard) | How deep the points go at most (levels of the flame). The flame goes to what it needs, worked out from its transforms, up to this; to this when it cannot be worked out (variations that are not a shrink). Higher makes forming slower; once formed it costs nothing more. |
| Steps | `Steps` | jump | - | - | Jump (the default): a point lands on its next place at once. Slide: it glides there over the step, a softer forming; a turn you type glides into place over about a tenth of Form time, while a turn driven by an expression or CHOP follows its signal at once. Choices: Jump / Slide (when a step lasts more than one frame). |
| Clock | `Clock` | together | - | - | Together: every point steps at the same time. Staggered: each point on its own offset, so the steps do not beat. Choices: Together / Staggered. |
| Shimmer | `Shimmer` | off | - | - | Off (the default): once formed, points hold still. On: they keep taking new places on the flame, so it shimmers. |

### Page Info

| Knob | Name | Default | Min | Max | What it does |
|---|---|---|---|---|---|
| Reads | `Reads` | - | - | - | Read only: what this engine reads, found up its input wire (the wire is the only link). |
<!-- /knobs -->

## Notes

- Keep extra POPs off the engine's output path where you can; Select the attributes you need right after it.
- Measure speed by counting cooks of something that cooks every frame, not by the timeline's frame counter: with
  Realtime on, TouchDesigner skips frames to keep to the clock, so the counter reads 60 a second when it draws 7.
