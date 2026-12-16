# Glossary

| Here | In JWildfire / Apophysis | Means |
|---|---|---|
| transform | transform (xform) | One map of the flame: it makes a smaller copy of the whole. |
| variation | variation | A formula that warps a transform's copy (spherical, julia3D ...). Its amount is the variation's weight. |
| Final | final transform | A transform applied to every point after its own transform. |
| weight | weight | How often a transform is picked. `flame_file_in`'s Weight is the file's own number; `flame_play`'s Transform N weight share is that number over all the transforms' weights: the share of points the transform takes. Both read only on purpose: a transform's weight is set in the flame file (change it there and Import again). |
| turn | (no flam3 name) | An added turn of a transform's copy, in degrees, on top of its turn in the flame file (0: as the file). It turns the transform's linear part (its affine without the move) about z. |
| shrink | (the affine's scale) | How small a transform's copy is: its largest scale. On `play` it cannot go above the larger of the file's own and 0.995 (a cap, so the flame cannot escape). |
| shift | (the affine's move, c and f) | Moves a transform's copy in x and y (a transform's move is 2D in the file); `play`'s Offset all has z too, for 3D flames. |
| level | iteration | How many transforms a point has been through. |
| copy | | The picture a transform makes of the whole; copies hold copies, level by level. |
| big copy | | A level-1 copy: the copy one transform makes of the whole, before any copy inside it. A point's colour weighs most toward its big copy's transform. |
| address | | The transforms a point took, level by level: which copy of which copy it is in. |
| Pull | (colour speed, roughly) | How strongly a point takes each transform's colour. |
| form | | The points going level by level from the start shape to the flame. |
