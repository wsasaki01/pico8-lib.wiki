# [`crack(cx, cy, strand_cnt, max_seg_length)`](https://github.com/wsasaki01/pico8-lib/blob/main/crack/crack.lua)
Create a "cracked-ice" effect.

![crack_0](https://github.com/wsasaki01/pico8-lib/assets/65739117/80dc3c87-1b72-4c8d-9898-4f9031f5691f)

## Prerequisites
None

## Parameters
For `gen_crack`:
* `cx`,`cy`: coordinates of the centre of the crack
* `strand_cnt`: no. of strands (individual cracks spreading from the centre)
* `max_seg_length`: max length of each segment (straight-lines) of a strand

For `draw_crack`:
* `crack`: output of `gen_crack()`
* `col`: colour to draw

## Use
Store the output of `gen_crack(cx,cy,strand_cnt,max_seg_length)` in `_update()`.

Pass this into `draw_crack(crack,col)` in `_draw()`.

## Return value
For `gen_crack`:
Table, formatted like so:
```
{
   {centre x, centre y},

   {
      {{end1x, end1y}, {end2x, end2y}, {end3x, end3y}, ...},
      {{end1x, end1y}, {end2x, end2y}, {end3x, end3y}, ...},
   }
}
```

Where:
* `tbl[1]` is the centre x and y coordinates
* `tbl[2]` is all the strands
* `tbl[2][n]` is the nth strand's x and y coordinates

## Full function
See annotated, formatted version [here](https://github.com/wsasaki01/pico8-lib/blob/main/crack/crack-full.lua).