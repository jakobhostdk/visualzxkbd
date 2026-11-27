# visualzxkbd

Phosphor-lab visualization of the ZX Spectrum's 40-key membrane
keyboard. Full single-key BASIC layout (main letter, top keyword,
red SYMBOL SHIFT glyph, CAPS SHIFT combinations), 8×5 matrix diagram
with scan-row highlight, live port `$FE IN` byte for the currently
selected row, and physical keyboard pass-through.

Companion to [visualula](https://visualula.traeck.it); appears in
[visualzx](https://visualzx.traeck.it) as the KBD component.

## Deploy

Pushes to `main` build and deploy to the Hetzner swarm at
[visualzxkbd.traeck.it](https://visualzxkbd.traeck.it).
