# flame-td: fractal flames in TouchDesigner

<table>
<tr>
<td width="33%" valign="top"><video src="https://github.com/user-attachments/assets/d8740291-c79b-434a-a5ed-3c9b2f7dae2d"></video></td>
<td width="33%" valign="top"><video src="https://github.com/user-attachments/assets/eed293e4-42f7-4b14-98d8-a0728b351330"></video></td>
<td width="33%" valign="top"><video src="https://github.com/user-attachments/assets/2bc81e35-2065-48f6-a364-0fd1f330bd03"></video></td>
</tr>
<tr><td align="center">bloom_flame</td><td align="center">tree_flame</td><td align="center">rangoli_flame</td></tr>
</table>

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

## Quick start

1. Download this repository (Code > Download ZIP) and unzip it. Work in a copy: opening an example makes TouchDesigner
   write `Backup/` and numbered saves next to it.
2. Open `examples/first_flame/first_flame.toe`. The flame forms over about <!-- n:formtime_default -->20 seconds; an
   LFO turns transform 1.
3. On `play`, change a knob (a transform's shrink, a variation's amount) and watch the flame form again.
4. Your own flame: on `flame_in`, set Flame file to your `.flame` and press Import (`docs/own_flame.md` says what
   imports).

## What is in it

| | |
|---|---|
| `flame_file_in` | Reads a `.flame` file and holds it, read only. |
| `flame_play` | Every number in the flame as a knob: each transform's turn, shrink, shift and colour, each variation's amount and settings. Drive any of them. |
| `flame_engine` | Forms the points on the GPU. Out: a POP with P, Color and PointScale. |
| `examples/` | `first_flame` (JWildfire's TINA0008), `rangoli_flame` (a 3D rosette), `bloom_flame` (a ball of flowers), `tree_flame` (a spiral tree). |

Wire them `flame_file_in` > `flame_play` > `flame_engine`.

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

## More

- `docs/guide.md`: how the parts fit, building your own piece, driving a knob from sound, the examples' display.
- `docs/own_flame.md`: bring your own flame (the variations that import, what is refused and why).
- `docs/attributes.md`: what each point carries.
- `docs/differs.md`: how this differs from flam3, JWildfire and Apophysis.
- `docs/glossary.md`: the words used here.
- Each component's own README (in `components/`): every knob.

## Licence and credits

LGPL-2.1 (see `LICENSE`). Fractal flames are Scott Draves' (with Erik Reckase: "The Fractal Flame Algorithm"). The
variation formulas follow JWildfire (Andreas Maschke, LGPL-2.1+) and flam3. The bloom method credits Chiara
Biancheri (lindelokse), "Apophysis Blooms". Colour is mixed in Oklab (Björn Ottosson). The dice use the pcg3d hash
(Jarzynski and Olano, JCGT 2020).
