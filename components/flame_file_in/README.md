# flame_file_in

**flame_file_in holds what the `.flame` file says, and only that.** It reads a fractal flame from a `.flame` file
(JWildfire, Apophysis): its transforms, each transform's weight and coefficients, its variations and their settings. Every knob that shows
the flame is read only; only Flame file, Flame in file and Import are yours to set. Wire its output into `flame_play` (or straight into `flame_engine`).

Nothing you change lives here: a transform's turn, shrink, shift and colour, a variation's amount and settings, Pull and the
Final's colour are knobs on `flame_play`. A `.flame` also carries a palette index and a colour speed per transform; they are
ignored on purpose: colour is set in TouchDesigner, on `flame_play`. To change the flame for good, change the `.flame`
(in JWildfire or Apophysis) and Import again. The flame is saved in your `.toe` with the patch; no other file is written.

## Pages

One page, **Flame**: the file, the flame in it, Import and Status (what was read); then Transforms, one row per transform (its
Weight and Coefs, as the file writes them); then Variations, one row per variation (which transform, which type, how much, its
settings).

## Knobs

A pattern row (Transform N, Variation N) stands for one row per transform or variation; rows are numbered by TouchDesigner from 0, everywhere
else transforms count from 1. Values here have no Min or Max: they are whatever the file holds. A variation setting's slot (Low,
High, Waves, Power) holds a different setting per type: its help names them. A row added or changed by hand is put back,
and Status says to change it in `flame_play`.

<!-- knobs -->
### Page Flame

| Knob | Name | Default | Min | Max | What it does |
|---|---|---|---|---|---|
| Flame file | `Flamefile` | - | - | - | The flame file to read: a .flame from JWildfire or Apophysis (one flame or a list of flames). |
| Flame in file | `Flamename` | none | - | - | Which flame of Flame file Import takes: a file can hold several (Apophysis and JWildfire save them together). A file with one flame shows its name. Choices: the flames in the file. |
| Import | `Import` | - | - | - | Read the flame file (again): its transforms and variations. The knobs you changed on flame_play stay, each on its transform (found by its numbers in the file: its coefficients, then its weight, then its place); flame_play's Status says what moved or went. |
| Status | `Status` | - | - | - | Read only: what was imported, or why it was refused. |
| Transforms | `Rule` | the flame's | - | - | The flame's transforms: each one makes a smaller copy of the whole. Transform 1 is the first. Read only. |
| Weight | `RuleNweight` | the flame's | - | - | Read only: this transform's weight, as the flame file says (how often it is picked, against the others). |
| Coefs | `RuleNcoefs` | the flame's | - | - | Read only: this transform's coefficients, as the flame file writes them: a d b e c f (x row and y row interleaved, the move last), or 12 numbers for a 3D transform. Change the transform on flame_play. |
| Variations | `Bend` | the flame's | - | - | The flame's variations: each warps one transform's copy (or the Final's) by a formula. Read only. |
| Transform | `BendNtarget` | the flame's | - | - | Which transform this variation belongs to (Final: applied to every point after its transform). Choices: Transform 1 / Transform 2 / Final. Read only. |
| Variation | `BendNtype` | the flame's | - | - | The variation's formula (its name in JWildfire and Apophysis). Choices: linear / linear3D / spherical / zcone / cross / scry_3D / blob3D / gaussian_blur / julia3D / waves2 / ztranslate / spherical3D_wf / cylinder / cylinder_apo / pre_blur / blur / juliabulb_root / julian / post_bubble / golden_copies / spiral / spherical3D / waves / bubble / horseshoe / pdj / hemisphere / rectangles / swirl / disc / popcorn / blur3D / diamond / fan2 / heart / curl3D / flatten / zblur / sinusoidal / julia / juliascope / rings2 / curl / radial_blur / eyefish / polar / fisheye / handkerchief / ex / hyperbolic / exponential. Read only. |
| Amount | `BendNamount` | the flame's | - | - | How much of this variation (its weight in the flame file). 0: off. Read only. |
| Low | `BendNlow` | the flame's | - | - | Setting 1 of this variation, greyed when its type has none. blob3D: low; juliabulb_root: branch; rings2: val; radial_blur: angle; curl: c1; golden_copies: spread; pdj: a; rectangles, fan2: x; curl3D: cx. Read only. |
| High | `BendNhigh` | the flame's | - | - | Setting 2 of this variation, greyed when its type has none. blob3D: high; juliabulb_root: turn; julian, juliascope: dist; curl: c2; golden_copies: radius; pdj: b; rectangles, fan2: y; curl3D: cy. Read only. |
| Waves | `BendNwaves` | the flame's | - | - | Setting 3 of this variation, greyed when its type has none. blob3D: waves; golden_copies: count; pdj: c; curl3D: cz. Read only. |
| Power | `BendNpower` | the flame's | - | - | Setting 4 of this variation, greyed when its type has none. julia3D, juliabulb_root, julian, juliascope: power; pdj: d. Read only. |
<!-- /knobs -->

## Notes

- Transform colours: the flame's palette is not read. `flame_play` gives each transform a colour from a fixed set of 8 (repeating on a flame with more transforms); change it there.
- What imports and what is refused: `docs/own_flame.md`.
