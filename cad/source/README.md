# CAD sources

These are the editable sources of the TAZ model in Partdown, a text CAD format. `main.asm` places all bodies; every `.part` file is one part.

- Dimensions are in millimetres, Z is up and the front of the vehicle faces -Y.
- Main sizes are `param` lines at the top of each part, for example the tube wall in `chassis.part`.
- `terminal` in `main.asm` selects the Starlink terminal: 0 Mini, 1 Standard, 2 Performance. The plate and clamps follow it.
- `main.asm` lifts the body 61 mm above its own datum, so heights in the body parts are 61 mm lower than heights above ground.

If you do not use Partdown, open the STEP files in [`../`](../) instead. They hold the same shapes.
