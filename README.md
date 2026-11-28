# Rubiks-Cube
Java Rubiks Cube (3x3) Framework.

Package cube: classes needed for, (and to make) a functional, minimal Rubiks Cube.

A 3d cube has (logically) 3 axis with 2 sides, this makes 3x2=6 axissides (faces). 
An axis has 3 layers (Index), a side is also a Index therefor Index is an interface.
A cube has 27 (3x3x3) cubelets, containing 0-3 stickers (facelets). A sticker has an axis as orientation that can change if the cubelet is rotated.
Threrefor an EnumMap<Sticker, Axis> is used as a cubelet. 
A cube has a simple rotation function and a getStickers (3x2x3x3). To make the cube as 'neutral' and widely usable (graphic (3d), scrambler, solver etc) as possible axis and side are used instead of face.

Classes:
-enum Axis -> x, y, z
-interface Index -> getValue() 
-enum Side -> MIN, PLUS implements Idndex
-enum Sticker -> O, G, W, R, Y, B (facelets/colors)
-enum Rotation -> CLOCKWISE, COUNTER_CLOCKWISE -> row and column rotation
-class Cube(Sticker[3][2]) -> rotate(Axis, Side, Index[], Rotation)
                            -> getStickers[axis][side][row][column] (3x2x3x3)
