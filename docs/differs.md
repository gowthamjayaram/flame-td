# How this differs from flam3, JWildfire and Apophysis

- **Points, not a render.** flam3 and JWildfire throw billions of samples into a histogram and render one image. Here
  a fixed set of points (<!-- n:example_points -->518,400 in the examples) each own a path through the transforms and are placed every frame:
  the flame is a live point cloud you can light, move and draw as you like.
- **It forms.** Each point goes one level deeper at a time, so the flame grows coarse to fine over Form time. A change to a
  transform reshapes the formed flame at once (every point follows it); only a new Import starts again from the start shape.
- **Depth is capped.** A point goes as deep as the flame needs (Levels, <!-- n:levels_default -->30 at most by default). flam3's chaos game has
  no depth; for flames whose transforms shrink slowly, deep detail may need a higher Levels.
- **Colour is per transform.** Each transform has a colour and a point is pulled toward it each time the transform moves it (Pull),
  mixed in Oklab. flam3's palette and colour speed are not read: Import gives each transform a colour from a
  fixed set of 8 (repeating on a flame with more transforms), and you change it on `flame_play` (Transform N colour).
- **No density estimation, no filter, no gamma threshold.** The examples' display is the plain log density; make your
  own.
- **3D.** The variations work in 3D as JWildfire's do. A transform may also carry a full 3D affine (`coefs3d`, our own attribute:
  `docs/own_flame.md`); JWildfire and Apophysis do not write it, so only flames made for this (the rosette example) have it.
- **Some variations are ours:** juliabulb_root, post_bubble, golden_copies. A flame using them (the bloom example's) will not
  draw the same in JWildfire.
