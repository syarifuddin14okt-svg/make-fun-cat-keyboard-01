[![make.fun · u-jackxyz72-deny-everything-the-cat-on-the-keyboard-ffa826e7](https://make.fun/badge/u-jackxyz72-deny-everything-the-cat-on-the-keyboard-ffa826e7.svg)](https://make.fun/bounty/u-jackxyz72-deny-everything-the-cat-on-the-keyboard-ffa826e7?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-deny-everything-the-cat-on-the-keyboard-ffa826e7) [![rank](https://make.fun/badge/u-jackxyz72-deny-everything-the-cat-on-the-keyboard-ffa826e7/syarifuddin14okt-svg/make-fun-cat-keyboard-01/rank.svg)](https://make.fun/bounty/u-jackxyz72-deny-everything-the-cat-on-the-keyboard-ffa826e7/leaderboard) [![reward](https://make.fun/badge/u-jackxyz72-deny-everything-the-cat-on-the-keyboard-ffa826e7/syarifuddin14okt-svg/make-fun-cat-keyboard-01/reward.svg)](https://make.fun/bounty/u-jackxyz72-deny-everything-the-cat-on-the-keyboard-ffa826e7)

# Deny Everything: The Cat on the Keyboard

**Scene:** a big orange tabby sits squarely ON the keyboard, caught mid-crime.
Its huge innocent eyes slide sideways — looking anywhere but at you — under
raised worried brows, mouth a tiny guilty "o", one sweat drop flying. The
left paw is raised beside its face in flat denial, pink pads to the viewer,
while the right paw is still planted on the glowing red Enter key. Behind
it the monitor glows with the gibberish it just typed (`asdfjkl; qwerty
asdfghjkl;!!`), one keycap has popped off and is flying away, and the tail
curls round like it owns the desk.

**Format:** exactly 1024x1024 PNG, well under the 1 MiB gate.

## Why it wins

The whole joke reads at thumbnail size: giant cat, giant eyes, paw on keys,
gibberish screen. The denial is acted, not captioned — raised paw, averted
pupils, sweat drop — and the extra gags (flying keycap, red Enter key under
the planted paw, the `!!` at the end of the gibberish) reward the second
look without needing one.

## How to run

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
```

Node 22+, standard library only: a hand-rolled PNG encoder (zlib deflate +
CRC32) over a supersampled pixel canvas drawn with rect/ellipse/polygon/line
primitives and a tiny 5x7 pixel font for the screen gibberish. The program
validates signature, dimensions and size, writes
`$MAKEFUN_OUTPUT_DIR/entry.png` (default `/output/entry.png`), then reads it
back and verifies an exact match.
