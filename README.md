# Rubiks-Cube
Java Rubiks Cube (3x3) Framework.

Minimal cube 3x3x3 with basic rotation function.

A cube has 26 cubelets (outside only) with 1-3 facelets. Every facelet has it's own orientation (Axis) -> Cubelet = EnumMap<Facelet, Axis>.

Rotation is 90 degree. To keep it as 'neutral' and widely useable as possible no faces are used (axis + side).
