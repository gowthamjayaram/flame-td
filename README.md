# flame-td: fractal flames in TouchDesigner

Fractal flames are a clean, mathematical way to make fractals. A flame uses a few simple transforms. A point hops from
one transform to another, over and over, and every spot it lands draws the image. Each transform can warp space using a
variation like swirl, spiral, julia or bubble. Scott Draves invented fractal flames in 1992. Desktop tools like
Apophysis and JWildfire made them accessible to artists.

flame-td brings fractal flames into TouchDesigner, live on the GPU. Load a `.flame` file from JWildfire or Apophysis,
and the points form live: <!-- n:example_points -->518,400 of them in the examples.

**Drive the maths, not the picture.** Every number in the flame is a knob. Change one and the flame forms again as a
true flame, with its own self-similar structure. You are not pushing pixels around after the fact. You are changing the
equations. Any signal can drive a knob, including music, an LFO or MIDI.

This release gives you the core: the flame formed live as points, plus one plain way to view it. Lighting, colour,
post-processing and staging are up to you.

**What works.** <!-- n:bends_jwf -->48 of JWildfire's variations are built in, along with <!-- n:bends_ours -->3 of our
own: `golden_copies`, `post_bubble` and `juliabulb_root`. Across <!-- n:popular_total -->177 popular flames from
Electric Sheep and community packs, <!-- n:popular_import -->128 load as they are. Some variations are still missing,
including power, bent, rings and fan. If your flame needs one, please open an issue on GitHub with the `.flame` file
and I will gladly add it.

**Tested on Mac only** (TouchDesigner 2025.32280). Nobody has tested it on Windows yet. If you try it on Windows,
please share feedback so I can fix issues quickly.

**No claim of expertise.** I am not an expert in fractal flames or in TouchDesigner. This work goes as far as getting
flames running live in TouchDesigner, and stops there. Better approaches almost certainly exist, and I would love to
hear them.

Built with Claude Code. Free and open source (LGPL-2.1).

## Two kinds of things in this folder

1. **The release: three components** (`components/`: `flame_file_in`, `flame_play`, `flame_engine`). These are
   explained in full, here, in each component's README and in `docs/`. If anything about them is unclear, that is a
   gap in this release: please report it.
2. **Examples, given as they are** (`examples/`: the patches and everything in them besides the three components: the
   display, the camera, the LFO, the reset key). They show one way to use the components.
   They are not explained or supported. Reuse them if they suit you, or take `flame_engine`'s output (a POP of
   points) and draw it your own way.

## What is in it

| Component | What it does |
|---|---|
| `flame_file_in` | Reads a `.flame` file (one flame or a list) and holds it, read only. |
| `flame_play` | The flame's numbers as knobs: Pull and the Final's colour, then one section per transform: turn, shrink, shift, colour, its variations and their settings. Drive any of them with an expression or a CHOP. |
| `flame_engine` | The points. Form time, Levels, Steps, Clock, Shimmer. Out: a POP with P, Color and PointScale (or every attribute, Full). |

Wire them in that order: `flame_file_in` > `flame_play` > `flame_engine`. The components link only by wires: no knob names
another; each finds the one before it up its input wire (the wire carries one placeholder point). Any one-input POP
between them (a Null) is fine; a Merge, or a wire into a second input, breaks the link. Each component's own README
says more.

## Start

Copy the folder first, and work in your copy: opening an example makes TouchDesigner write `Backup/` and numbered saves
next to it.

1. Open `examples/first_flame/first_flame.toe`. A JWildfire flame forms over its Form time (<!-- n:formtime_default -->20 seconds; it reads
   formed sooner, since the last levels are finer than a pixel); an LFO turns transform 1. Transform colours are set on Import
   from a fixed set, not from the flame's palette (it is not read): change them on `play`.
2. Change a knob on `play`, or drive one from your own signal.
3. Your own flame: set `flame_in`'s Flame file to your `.flame` and press Import. See `docs/own_flame.md` for what
   imports.

## Build your own piece

1. Start from an example: save `examples/first_flame/first_flame.toe` under a new name. Its three components are the
   release; everything else in it (the camera, the display, the reset key, the LFO) is ordinary TouchDesigner, yours to
   keep, change or replace. To start from an empty patch instead, drag the three `.tox` from `components/` in, wire
   them `flame_file_in` > `flame_play` > `flame_engine`, and add your own camera and render (the examples show one way).
   A dropped `.tox` may keep a link to its file: if its Common page's External .tox holds a path, clear it so the
   component is saved inside your `.toe`. **A quick look** at the points before any render: add a Null POP after
   `flame_engine` and turn on its viewer (the node's Viewer flag; or right-click > View... for a window); you see the points forming.
2. Set `flame_in`'s Flame file to your flame and press Import.
3. Drive the flame: put your signal (an LFO, audio, MIDI, a slider) on `play`'s knobs. A turn, a shrink or a variation
   amount changes how the flame forms.
4. Make your look from `engine`'s output (P, Color, PointScale): render it your way, or keep the plain display to
   start.

Examples: `first_flame` (JWildfire's TINA0008), `rangoli_flame` (a 3D rosette; the LFO turns its centre),
`bloom_flame` (a ball of flowers, after Chiara Biancheri's Apophysis Blooms; its flame uses two variations of ours, so
JWildfire will not draw it the same), `tree_flame` (a spiral tree of three transforms; the LFO unfurls it by turning
both limbs).

Each example is a plain patch: the three components, plus a few TouchDesigner operators that are not part of them and
come with the example, not with the `.tox`: `constant1` (the render size x and y, and points_per_pixel; `engine`'s Points is
x × y × points_per_pixel, so the point count follows the render size; type a plain number instead if you like), `keyboardin1`
(key 1 resets: the points form again; `null1`, a Null CHOP after it, is what the engine reads), `lfo1` (the signal on
a `play` knob), a camera, and the display. Every one keeps TouchDesigner's own name (`geo1`, `render1`, `glsl1` ...), so
its type shows at a glance; only the three components carry names of ours. In an empty patch, add the ones you need.

**One job each.** `flame_in` holds what the `.flame` file says, and only that: its transforms (weight and coefficients) and
variations, read only. `play` holds everything you change, and only that: each transform's turn, shrink, shift and colour, each
variation's amount and settings, Pull and the Final's colour. `engine` draws what it is given. A `play` knob starts at the
file's value (or, for what no file holds, at its own: Pull 0.5, the Final's colour white and off, transform colours from a
set of 8) and follows the file until you change or drive it; from then on it is yours, and it is what draws. To change
the flame for good, change the `.flame` and Import again: `play` keeps your changes on the transforms they belong to (each
transform found by its numbers in the file: its coefficients, then its weight, then its place) and says in its Status what
moved or went. `play`'s Transform N added turn turns a transform further than the file does, from 0. Everything is saved in your
`.toe`.

The display in the examples: `engine` > `geo1` (a Geometry COMP; an In POP inside takes the engine's points), drawn
with `pointsprite1` (a Point Sprite MAT that adds the points up) > `render1` > `analyze1` (the average count per pixel,
over the whole frame, empty pixels too) > `glsl1` (a GLSL TOP, as flam3 does it: each pixel is brighter the more points
land on it, coloured by their average colour; its shader, in `glsl1_pixel`, explains itself) > `null2`, the output. Two
knobs, on `glsl1`'s Vectors page: Brightness (0.15) and Gamma (4). The average is all the points over all the pixels,
so a flame spread wide reads darker and one packed small reads brighter: set Brightness to suit. The colours are
averaged as they are (plain RGB), so where points of different colours overlap they can mix a little muddy. Use it as it
is, or draw `engine`'s points your own way: its Color is plain sRGB.

## The flame's space

The points sit in the flame's own space: the file's camera and image settings (center, scale, rotate, size, palette,
brightness) are not read, so a flame sits where its file puts it, at any size: many fit inside about -1 to 1, not all
are centred (`first_flame`'s camera is moved off the middle for TINA0008). Framing, light and look are yours.

## Colours and variation settings

- **Transform colours** do not come from the flame's palette (it is not read). `play` gives each transform a colour from a fixed
  set of 8; change or drive them there (Transform N colour).
- **A variation's settings** (julian's power, golden_copies' spread, radius and count, pdj's a to d ...) are knobs on `play`,
  under their own names, next to the variation's amount. `flame_in` shows them as the file has them (its Low, High, Waves
  and Power slots; each slot's help says which setting it holds for each variation).
- **Nothing writes a `.flame` back**: what you change on `play` stays in your `.toe`; there is no export to JWildfire or
  Apophysis yet.

## Drive a knob from sound

1. Add an Audio File In CHOP and pick your song in File.
2. Add an Analyze CHOP after it, Function: RMS Power. Its one channel is the song's loudness, frame by frame.
3. On a `play` knob, type an expression that uses it, for example on Transform 2's added turn: `200 * op('analyze1')[0]`.
   Or drag the channel onto the knob (CHOP Reference).

**A knob's name, for expressions** (shown when you hover over the knob or click its label, and in `flame_play`'s
README): `P`, then the
transform or variation, all lowercase, underscores and other signs dropped. Transforms count from 1: `Pr2turn` is Transform 2's added
turn, `Pr2shrink` its shrink. A variation: `Pb`, its transform (`r2`, or `final`), its type, which one of that type on the transform
(from 0), then the setting if it has one: `Pbr1gaussianblur0` (transform 1's gaussian_blur), `Pbfinaljulian0power`.
(`flame_file_in`'s rows count from 0, as TouchDesigner numbers sequences: its `Rule0weight` is Transform 1.)

Scale and offset it until it reads; a Lag or Filter CHOP after the Analyze smooths it.

## Measuring speed

Count the cooks of something that cooks every frame (a render's `totalCooks`, two readings over the wall clock), or
read the Perform CHOP. Not the timeline's frame counter: with Realtime on, TouchDesigner skips frames to keep to the
clock, so the counter moves 60 a second even when it draws 7.

## Tested on

macOS on Apple Silicon, TouchDesigner 2025.32280. Not yet tested on Windows: reports welcome.

## More

- `docs/own_flame.md`: bring your own flame (the variations that import, what is refused and why).
- `docs/attributes.md`: what each point carries.
- `docs/differs.md`: how this differs from flam3, JWildfire and Apophysis.
- `docs/glossary.md`: the words used here, mostly JWildfire's and Apophysis' own, and the few of ours (turn, shrink, level, copy ...).

Where this can lead: the author's pieces made with it (links to come).

## Licence and credits

LGPL-2.1 (see `LICENSE`). Fractal flames are Scott Draves' (with Erik Reckase: "The Fractal Flame Algorithm"). The
variation formulas follow JWildfire (Andreas Maschke, LGPL-2.1+) and flam3. The bloom method credits Chiara
Biancheri (lindelokse), "Apophysis Blooms". Colour is mixed in Oklab (Björn Ottosson). The dice use the pcg3d hash
(Jarzynski and Olano, JCGT 2020).
