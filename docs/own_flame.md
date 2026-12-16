# Bring your own flame

Make a flame in JWildfire or Apophysis, save it as `.flame`, set `flame_file_in`'s Flame file to it and press Import.
A file with several flames lists them in Flame in file. Status says what was imported, or why not.

## Variations that import (<!-- n:bends_import -->51)

<!-- gen:bends -->
linear, linear3D, spherical, zcone, cross, scry_3D, blob3D, gaussian_blur, julia3D, ztranslate, waves2, spherical3D_wf, cylinder, cylinder_apo, pre_blur, blur, julian, spiral, spherical3D, waves, bubble, horseshoe, pdj, hemisphere, rectangles, swirl, disc, popcorn, blur3D, diamond, fan2, heart, curl3D, flatten, zblur, sinusoidal, julia, juliascope, rings2, curl, radial_blur, eyefish, polar, fisheye, handkerchief, ex, hyperbolic, exponential; and 3 of our own: juliabulb_root, post_bubble, golden_copies.
<!-- /gen:bends -->

Plain `julia` imports, and so do Apophysis' common 2D variations in this list (polar, ex, handkerchief, eyefish ...). Variations
not in the list are refused (power, bent, rings, fan, ...): see Tested below for how often that happens on real flames.

A variation with settings takes them from the file. A setting the file leaves out takes JWildfire's default:
<!-- gen:defaults -->
blob3D low 0.3, high 1.2, waves 6; pdj a 1, b 2, c 3, d 4; rectangles x 0.3, y 0.2; fan2 x 0.5, y 1.2; curl3D cx 0, cy 0.05, cz 0.05; julian dist 1; juliascope dist 1; rings2 val 0.01; curl c1 0.1, c2 0; radial_blur angle 0.5.
<!-- /gen:defaults -->

## Our three variations

JWildfire and Apophysis do not have these, so a flame that uses them draws only here. Their settings are knobs on
`flame_play` (and juliabulb_root is also one of the Added variations).

- **golden_copies:** many copies of the transform's result, set out in a golden-angle spiral (each turned 137.5 degrees from
  the last), each point landing in one copy at random. Amount is a copy's size, Radius how far out they sit, Spread how
  much each next copy shrinks, Count the average number of copies. With post_bubble after it, the copies cover a ball:
  `bloom_flame`'s dome, below (Amount 0.5, Spread 0.886, Radius 1.9, Count 10). Try Count 5 to 30, Spread 0.8 to 0.95.

  ![bloom_flame: golden_copies and post_bubble make a dome of flowers](golden_copies.png)

- **post_bubble:** wraps the transform's result onto a ball (JWildfire's bubble, run after the transform's other variations, on their
  result). Amount scales the result first, so it sets how far round the ball it wraps. Try 1 to 3 (`bloom_flame`: 3).
- **juliabulb_root:** one n-th root of the point in 3D (the triplex power of White and Nylander, n = Power). Transforms that
  take a root and then move draw a Juliabulb, a 3D Julia set. Power, Branch and Turn work together: Power 2 to 12;
  Branch picks the root from top to bottom (1, 2 ...; a minus sign mirrors it), try 1 or -1; Turn picks which of the n
  roots around z, 0 to Power - 1.

## Refused (the flame does not import; Status says why)

- A variation not in the list above.
- julia3D, julian or juliascope with no power in the file: JWildfire picks a random one there, so the file does not say
  what the flame is. A power that rounds to 0 is refused too.
- A variation's fx_priority other than 0 (a pre or post variation; flatten also accepts 1).
- A transform setting other than the ones below.

## Read, or ignored

- Read: each transform's affine (and `coefs3d` for 3D), weight, post affine, its variations, the Final. `coefs3d` is our own
  attribute, not written by JWildfire or Apophysis: 12 numbers, the 3 x 3 matrix by rows then the move
  (m00 m01 m02 m10 m11 m12 m20 m21 m22 tx ty tz); with it the transform's 2D affine is not used.
- Read only at the default, refused otherwise: opacity 1; chaos 1 everywhere (JWildfire's xaos).
- Ignored: a transform's name; its colour settings (color, symmetry, color_type, material and the mod_ settings: transform
  colours are set on `flame_play`); the flame's camera and image settings (center, scale, rotate, size, palette,
  brightness, gamma).

## Depth

The engine works out how many levels the flame needs from how fast its transforms shrink, and goes that deep, capped by
Levels (<!-- n:levels_default -->30 by default). A variation that is not a plain shrink cannot be worked out: then the flame goes to Levels itself,
and Status says "not estimated".

## Tested

Measured on outside flames (a flame file with several flames counts each one):

- **Popular flames:** <!-- n:popular_import -->128 of <!-- n:popular_total -->177 import (<!-- n:popular_percent -->72%). The set: the 50
  top-rated sheep of each of Electric Sheep's generations 243, 244 and 247 (143 that still download) and four
  mfcreative.co.uk flame packs (34 flames). The refused use a variation not in the list, opacity or chaos (xaos) other
  than the default, or a pre or post variation.
- **The first set:** <!-- n:first_import -->35 of <!-- n:first_total -->39 (JWildfire's bundled flames and an MIT-licensed Apophysis set). The 4
  refused: three use julia3D with no power (JWildfire's random one), one (JWildfire's benchmark1) uses variations not in the
  list.

The flames are not shipped (their licences differ).
