# Road centerline parameterization

[Yuksel, Schaefer and Keyser](https://www.cemyuksel.com/research/catmullrom_param/catmullrom.pdf), archived in research/papers/yuksel.pdf, distinguish uniform, chordal and centripetal knot spacing. Within their family the centripetal choice rules out cusps and self-intersections inside an individual nondegenerate cubic segment. It does not certify a whole lap or the swept road width. The [reference implementation](three-curves.md) supports more than one parameterization.

The release uses explicitly frozen Bézier controls derived from centered uniform differences. No centripetal guarantee is assumed. Validate tangents, width, curvature and nonadjacent separation on the actual submitted controls. Authoring tools may propose centripetal smoothing for uneven edits, then must rebuild and revalidate the geometry.
