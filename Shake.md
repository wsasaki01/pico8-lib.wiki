# [`shake(cx, cy)`](https://github.com/wsasaki01/pico8-lib/blob/main/shake/shake.lua)
Shake the screen.

![shake](https://github.com/wsasaki01/pico8-lib/assets/65739117/06c188bf-3605-421d-b474-3a3aa877e3b4)

## Prerequisites
Global `float`: `sh_str`

## Parameters
- `cx`,`cy`: top left camera coords

## Use
For `cx` and `cy`:
- Use `0` and `0` if your game doesn't have camera movement
- Use pre-saved camera coords if otherwise applicable

Initialise `sh_str` at `0` in `_init()`.

Insert `shake(cx, cy)` in `draw()` (after `cls()` if present).

For elements which shouldn't be affected by shake (e.g. UI elements), set `camera(x, y)`, draw elements, *then* use `shake`. For example:

```
function _draw()
 cls()
 camera(cam.x, cam.y)
 print("stuff that should stay still", 10, 10, 7)
 shake(cam.x, cam.y)
 print("stuff that should shake")
end
```

## Return value
None

## Full function
See annotated, formatted version [here](https://github.com/wsasaki01/pico8-lib/blob/main/shake/shake-full.lua).