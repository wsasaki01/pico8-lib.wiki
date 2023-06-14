# [`collide(x1, y1, w1, h1, x2, y2, w2, h2)`](https://github.com/wsasaki01/pico8-lib/blob/main/collide/collide.lua)
Detect collision between two rectange hitboxes.

Adapted from [doc_rob's algorithm](http://gamedev.docrobs.co.uk/first-steps-in-pico-8-hitting-things).

![collide](https://github.com/wsasaki01/pico8-lib/assets/65739117/231d57f4-7f7e-4c6b-b8a3-7613fb092a63)

## Prerequisites
None

## Parameters
- `x1`,`y1`: top left coords of hitbox 1
- `w1`,`h1`: width and height (in pixels) of hitbox 1
- `x2`,`y2`: top left coords of hitbox 2
- `w2`,`h2`: width and height (in pixels) of hitbox 2

## Use
Insert `collide(x1, y1, w1, h1, x2, y2, w2, h2)`.

## Return value
- `true` if boxes are colliding
- `false` if boxes are not colliding

## Full function
See annotated, formatted version [here](https://github.com/wsasaki01/pico8-lib/blob/main/collide/collide-full.lua).