<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

The design draws five checkerboard layers, each at a different scale. They scroll at different speeds every frame, which gives a parallax effect, and two of them use pixel dithering to look see-through. A 16-bit LFSR (a simple pseudo-random generator) picks a new random 6-bit colour for the front layer, and the other layers' colours are worked out from it. Standard 640x480 VGA timing comes from `hvsync_generator`.

## How to test

Connect a TinyVGA PMOD to the outputs and a VGA monitor to it. Use `ui_in[2:0]` to set how often the colour changes:

- `000`: freeze the current colour
- `001`: every 1 s
- `010`: every 3 s
- `011`: every 5 s
- `1xx`: every 10 s

Pull reset low to restart.

## External hardware

TinyVGA PMOD and a VGA monitor.
