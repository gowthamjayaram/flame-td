# flame_play

**flame_play holds everything you change, and only that.** Each of the flame's own numbers is a knob here, to set by
hand or drive with any signal while the flame forms: each transform's turn, shrink, shift and colour, each variation's amount
and settings, Pull, the Final's colour, and variations added on top. It also shows each transform's weight share, read only. Wire it between `flame_file_in` and
`flame_engine`.

Every knob starts at the flame's own value, except the ones a `.flame` does not hold, which start at their own: each
transform's added turn and shift at 0, Pull at 0.5, the Final's colour white and off, transform colours from a set of eight. Once you change one (a number, an expression, a CHOP), it is yours, and it stays yours
when the flame is imported again: on the transform it belongs to, found by its numbers in the file (its coefficients, then
its weight, then its place); Status says what moved or went. In the examples each look is in its `.flame`, and play only
drives one turn with an LFO. Default puts every knob back to the flame's own, the Added variations back to one row at Amount
0 and Offset all to 0. A knob driven by an expression keeps it: only its value goes back underneath, so an LFO keeps
driving. A bound knob, or one a CHOP exports to, is left. Status names them.

## Pages

- **Play:** Status and Default, then the Colour section, then one section per transform and one for the Final, made for the
  flame you import.
- **Shape:** Added variations (variations added on every transform, on any flame) and Offset all (a move added to every transform).
- **Info:** Reads (what this play reads, up its input wire).

## Knobs

The table is on `bloom_flame`'s flame. A pattern row (Transform N, `<bend>`, `<setting>`) stands for one knob per transform, variation
or setting; in expressions they are named `PrN<knob>` (transform N, from 1: `Pr2turn`) and `Pb<rN or final><variation><n><setting>`
(`Pbr2cross0`, `Pbfinalgoldencopies0spread`). A variation's settings appear under their own names (julian power,
golden_copies spread ...), only the ones its type has. A knob that starts from the file has a slider range only, never a
hard limit. Added variations offers <!-- n:added_bends -->16 variations that work on any flame and need no setting beyond the
page's (Power, Branch, Turn, Low, High, Waves), not every variation that imports; its menu shows labels (Julia 3D), the flame
file names (julia3D); Waves 2 and Spherical 3D (wf) are other formulas than the waves and spherical3D a flame file may
hold.

<!-- knobs -->
### Page Play

| Knob | Name | Default | Min | Max | What it does |
|---|---|---|---|---|---|
| Status | `Status` | - | - | - | Read only: which flame this plays, or what is wrong. |
| Default | `Default` | - | - | - | Every play knob back to the flame's own value. A knob driven by an expression keeps it (its value box goes back underneath); a bound or exported knob is left. No undo. |
| Colour | `Pcolourhead` | - | - | - | The flame-wide colour: Pull, and the Final's colour. |
| Pull | `Ppull` | 0.5 | 0 (slider) | 1 (slider) | How far a point's colour moves toward each transform's colour when that transform moves it (0: never, 1: all the way). Starts at 0.5. |
| Final colour | `Pfinalcolour` | 1, 1, 1 | 0 (slider) | 1 (slider) | The Final's colour: a point takes it in by Pull after the Final, when Final colour on is on. Starts white. |
| Final colour on | `Pfinalon` | off | - | - | On: the Final's colour is blended in after the Final. Starts off. |
| Transform N | `PrNhead` | the flame's | - | - | One transform of the flame: its numbers, then its variations. |
| Transform N added turn | `PrNturn` | 0 | -180 (slider) | 180 (slider) | Turns this transform's copy by this many degrees, on top of its turn in the flame file (0: as the file). Starts at 0. |
| Transform N shrink | `PrNshrink` | the flame's | 0 (slider) | 1 (slider) | How small this transform's copy is (its largest scale; below 1 it shrinks). Starts at the flame file's own. It cannot go above the larger of the file's own and 0.995 (above it the flame would escape; Status says so). |
| Transform N shift | `PrNshift` | 0, 0 | -1 (slider) | 1 (slider) | Moves this transform's copy in X and Y (two knobs: PrNshiftx, PrNshifty), added to its move, as Offset all is to every transform. 0: as the flame. |
| Transform N weight share | `PrNweight` | the flame's | 0 (slider) | 1 (slider) | Read only: the share of points this transform takes (its weight in the flame over all the weights). |
| Transform N colour | `PrNcolour` | the flame's | 0 (slider) | 1 (slider) | This transform's colour: a point takes it in by Pull each time this transform moves it. |
| Transform N or Final <variation> | `Pb<rN or final><variation><n>` | the flame's | 0 (slider) | 2 (slider) | How much of this variation (0: off). Starts at the flame's own amount. |
| Final | `Pr0finalhead` | the flame's | - | - | The Final transform (finalxform in JWildfire): run on every point after its transform. Its variations. |
| Transform N or Final <variation> <setting> | `Pb<rN or final><variation><n><setting>` | the flame's | the setting's (slider) | the setting's (slider) | One of this variation's settings, under its JWildfire name. Starts at the flame file's value; follows flame_file_in until you change it. |

### Page Shape

| Knob | Name | Default | Min | Max | What it does |
|---|---|---|---|---|---|
| Added variations | `Add` | 0 | - | - | Variations added to every transform, on top of the flame's own: a way to warp any flame. 16 types (the ones that work on any flame); each starts at Amount 0, so the flame is unchanged until you raise it. |
| Variation | `AddNtype` | linear | - | - | The variation added to every transform. Its settings: Power (Julia 3D, Juliabulb root), Branch and Turn (Juliabulb root), Low, High and Waves (Blob 3D); greyed when the type has none. Choices: Linear / Linear 3D / Spherical / Spherical 3D (wf) / Juliabulb root / Julia 3D / Blob 3D / Waves 2 / Cylinder / Cylinder (apo) / Z cone / Cross / Scry 3D / Z move / Gaussian blur / Blur. |
| Amount | `AddNamount` | 0 | 0 (slider) | 1 (slider) | How much, on every transform. 0 = the flame exactly as it is. |
| Power | `AddNpower` | 2 | -10 (slider) | 12 (slider) | Julia 3D: the power (a whole number). Juliabulb root: the power n of v -> v^n + c (2 to 12). |
| Branch | `AddNbranch` | 1 | -4 (slider) | 4 (slider) | Juliabulb root: which up-down branch, +-(1 .. ); 1 = the first, a minus sign the mirror. |
| Turn | `AddNturn` | 0 | 0 (slider) | 11 (slider) | Juliabulb root: which turn around (0 .. n - 1). |
| Low | `AddNlow` | 0.2 | 0 (slider) | 2 (slider) | Blob 3D: the low radius. |
| High | `AddNhigh` | 1 | 0 (slider) | 2 (slider) | Blob 3D: the high radius. |
| Waves | `AddNwaves` | 6 | 0 (slider) | 20 (slider) | Blob 3D: how many waves around. |
| Offset all | `Offsetall` | 0, 0, 0 | -1 (slider) | 1 (slider) | Added to every transform's move, before its variations, as if the flame file's moves were edited. 0: the flame as it is. |

### Page Info

| Knob | Name | Default | Min | Max | What it does |
|---|---|---|---|---|---|
| Reads | `Reads` | - | - | - | Read only: what this play reads, found up its input wire (the wire is the only link). |
<!-- /knobs -->

## Driving it

Drive the equation, not the points: a signal on a turn or a variation's amount changes how the flame forms, and every
level of it answers in proportion. Use an expression (`op('lfo1')['chan1'] * 20`) or a CHOP export.
