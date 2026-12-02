# the-beatles-light

Black box with the "The Beatles" logo cut into the bottom, and a white insert that fills the letters. The box follows the outline of the logo at a constant distance, so the whole thing is a lightbox for a LED strip or a lamp. Based on the logo in `_ref/The_Beatles_logo.svg`.

## Parts

- `box` – black: the walls follow the outline of the logo (`margin` mm from the nearest point of the logo, rounded corners, flat bottom edge), the floor has the letters cut out.
- `insert` – white: the letters of THE and BEATLES plus one thin sheet under the whole logo (it fills all the space between the letters and joins both words, so the insert is one piece). The insert is put in from the inside of the box: the letters go through the cut-outs in the floor and the sheet lies on the inner side of the floor, so they cannot fall out. The sheet overlaps the floor by `link_overlap` around the letters and stays clear of the walls (the margin never gets smaller than `wall + link_overlap + gap + 0.25`).
- `back` – the back wall: a plate with the outline of the box and a thin lip that fits into the box (friction fit, `lip_gap` clearance), with a raised strip (0.5 mm, 12 mm wide) on the inner side for gluing the LED strip and a hole at the end of it on the side of the letter B (7 mm wide, as high as the strip) for the tail of the LED strip. It closes the open side of the box and is held by five snap-fit latches: spring arms with a hook on the back wall (three on the flat bottom edge, one at the top of THE, one at the top of the B) that snap into pockets in the inner face of the walls of the box (the pockets do not go through the wall, so nothing is visible outside).

The logo is mirrored in the model, so it reads correctly when you look at the bottom of the box from below. The letters are embedded in the `.scad` (no external file needed).

## Printing

- `box`: print with the bottom (outer face) on the bed.
- `insert`: one piece, turned over for printing (rotated, not mirrored): the thin sheet lies on the bed and the letters grow from it, so nothing hangs in the air. The lowest corner is at the origin.
- `back`: printed with the outer face on the bed, the lip pointing up. It is turned over (rotated, not mirrored) relative to its place on the box.
- The counters of the letters (inside of the B and the A) and a few thin strips between touching letters are loose islands of the floor. They are held by the thin layer of the insert: glue them to it.

## Parameters

| Parameter | Meaning |
|---|---|
| `logo_width` | width of the whole logo (the logo scales with it), default 80.166 mm |
| `height` | total outer height of the box, with the floor |
| `wall` | thickness of the walls |
| `floor_t` | thickness of the floor = thickness of the letters of the insert |
| `margin` | distance of the outer wall from the nearest point of the logo, for the default size of the logo; it scales with the logo, so the box looks the same at any size (never smaller than `wall + link_overlap + gap + 0.25`) |
| `plate_fill` | the outline of the box fills the gaps and bays between the letters narrower than twice this value (scales with the logo too) |
| `gap` | clearance between an insert and its cut-out |
| `link_overlap` | how far the thin layer overlaps the floor around every cut-out letter (the letters cannot fall through the holes), default 1 mm |
| `back_t` / `lip_h` / `lip_w` / `lip_gap` | thickness of the back wall, height and thickness of its lip, clearance between the lip and the walls |
| `led_t` / `led_w` / `led_y` | raised strip on the inner side of the back wall for gluing the LED strip: height 0.5 mm, width 12 mm, position of its middle from the lowest edge of the logo (0 = no strip) |
| `led_hole_w` | hole at the end of the strip on the side of the letter B: width along the strip (as high as the strip), 7 mm; 0 = no hole |
| `ctl_holes` / `ctl_body_w` / `ctl_body_l` / `ctl_tunnel_l` / `ctl_tunnel_w` / `ctl_wall` / `ctl_ear_r` / `ctl_ear_pos` / `ctl_screw_d` | four M3 holes (3.4 mm) in the back wall for screwing the box from `../laskakit-wled-case` onto its outer face. The box lies horizontally under the raised strip for the LED strip, the end of its tunnel is flush with the outer end of the hole for the LED strip (so it covers it) and the tunnel runs along the strip. The holes are at the four ears of that box (two at the end of the tunnel, `ctl_ear_pos` = 20 mm from the end, and two at the far end of the box), so the box needs no change; the other `ctl_*` values are its dimensions. A hole that would get outside of the back wall (a small logo) is not made: all four fit from `logo_width` about 230 mm, three from about 120 mm. |
| `latches` / `latch_w` / `latch_t` / `latch_hook` / `latch_len` | the five snap-fit latches of the back wall: on/off, width of the spring arm (6 mm), its thickness (1.2 mm), how far the hook sticks out (0.8 mm), length of the arm (10 mm, longer = more flexible) |
| `link_t` | thickness of the thin sheet of the insert |

The logo looks the same at any `logo_width`: the margin, the fill of the outline and the position of the LED strip scales with it. The thicknesses (`wall`, `floor_t`, `gap`, `link_*`, `back_t`, `lip_*`) and the width of the LED strip stay in millimetres. The scale of the logo file is not known (1 unit of the SVG = 1 mm is assumed), so set `logo_width` to the size you want.

## Logo source

The logo in `_ref/The_Beatles_logo.svg` is from Wikimedia Commons: <https://commons.wikimedia.org/wiki/File:The_Beatles_logo.svg> (original file: <https://upload.wikimedia.org/wikipedia/commons/3/33/The_Beatles_logo.svg>). The file is marked there as public domain (a text logo below the threshold of originality; author Ivor Arbiter and Apple Corps. Ltd., source https://www.thebeatles.com), but it also carries a trademark notice: copyright does not restrict its use, the trademark rights may. Check them before you publish or sell anything made with the logo.
