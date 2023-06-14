# [`raycast(x0, y0, x1, y1, cx, cy)`](https://github.com/wsasaki01/pico8-lib/blob/main/raycast/raycast.lua)
Cast a ray from one point to another, within camera bounds.

![raycast](https://github.com/wsasaki01/pico8-lib/assets/65739117/b739fecf-e6db-4805-8339-1c090102910f)

## Prerequisites
None

## Parameters
- `x0`,`y0`: coords of origin point
- `x1`,`y1`: coords of destination point
- `cx`,`cy`: camera coords

## Use
Insert `raycast(x0, y0, x1, y1, cx, cy)`.

## Return value
Table, each value being:
- Table, `{x,y}`
  - `x`,`y`: coords of one point which the ray traversed

For example:
```
{
 {0,0},
 {0,1},
 {1,1}
}
```

## Full function
See annotated, formatted version [here](https://github.com/wsasaki01/pico8-lib/blob/main/raycast/raycast-full.lua).