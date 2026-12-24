# Repository guidance for Codex

## Project focus

This is a personal QMK firmware fork. The primary personal artifact is the
Lily58 `minimal-code` keymap at `keyboards/lily58/keymaps/minimal-code/`, used
with both `lily58/rev1` (ATmega32U4 / Pro Micro) and `lily58/lite_rev3`
(RP2040). The right half is master (`MASTER_RIGHT`).

When a request concerns this keymap, inspect the current keymap and inherited
keyboard/variant configuration before editing. Treat those files as the source
of truth if this guidance and the code disagree. Keep changes scoped to the
requested behavior and avoid unrelated upstream QMK changes.

## Keymap goals

Keep `minimal-code` small and fast. Existing disabled features and size-focused
settings are intentional; do not enable new features without a clear request and
a compensating size/overhead tradeoff.

The current design has two layers: `_BASE` (QWERTY with coding symbols and
`TG(_LOWER)` on the right thumb) and `_LOWER` (F-keys, VIM-position arrows,
media/brightness, and `TO(_BASE)`). OLED rendering is intended to update on
layer changes, with a 128×32 display showing `BASE` or `LOWE`; the master half
is rotated 180 degrees. Preserve these behaviors unless asked to change them.

Existing performance figures in the keymap README are measurements, not build
guarantees. Console/debug output affects scan performance; disable it for normal
firmware builds.

## Useful commands

From the keymap directory, the Makefile provides:

```sh
make compile
make flash
make clean
make json
```

Variant-specific builds can be run from the repository root with:

```sh
qmk compile -kb lily58/rev1 -km minimal-code
qmk compile -kb lily58/lite_rev3 -km minimal-code
```

Flash only when explicitly requested. For code changes, report which builds or
checks were run and their results; do not claim firmware was tested unless it
was actually built or flashed.

## Relevant files

- `keyboards/lily58/keymaps/minimal-code/`: keymap source, feature settings,
  local build helpers, and keymap documentation.
- `keyboards/lily58/config.h`: keyboard-wide OLED font configuration.
- `keyboards/lily58/lite_rev3/config.h`: RP2040-specific bootloader, USART, and
  I2C configuration.
- `keyboards/lily58/lite_rev3/keyboard.json` and
  `keyboards/lily58/rev1/keyboard.json`: variant hardware definitions.

All `.c` and `.h` files in this personal firmware should retain a compatible
GPL-2.0-or-later license header.
