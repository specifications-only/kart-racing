# Target-point tracking

[Coulter's original report](https://publications.ri.cmu.edu/storage/publications/pub_files/pub3/coulter_r_craig_1992_1/coulter_r_craig_1992_1.pdf) in pursuit.pdf derives the circular target arc. For rightward displacement x and squared chord D² the signed curvature is 2x/D². Varying the target distance trades local correction against smoothing. Several road locations can meet the same distance criterion.

[Controller example](PythonRobotics.md) uses speed-dependent lookahead. The game searches only a forward interval on the selected route, rejects degenerate targets and limits steering rate. Inspect the target and desired curve in a diagnostic replay.
