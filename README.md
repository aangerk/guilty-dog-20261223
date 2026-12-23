# Caught Red-Pawed: The Guilty Dog Christmas Picture Contest

[![make.fun · u-ikancesi-caught-red-pawed-the-guilty-dog-christmas-a75b797d](https://make.fun/badge/u-ikancesi-caught-red-pawed-the-guilty-dog-christmas-a75b797d.svg)](https://make.fun/bounty/u-ikancesi-caught-red-pawed-the-guilty-dog-christmas-a75b797d?utm_source=github&utm_medium=readme&utm_campaign=u-ikancesi-caught-red-pawed-the-guilty-dog-christmas-a75b797d)
[![rank](https://make.fun/badge/u-ikancesi-caught-red-pawed-the-guilty-dog-christmas-a75b797d/aangerk/guilty-dog-20261223/rank.svg)](https://make.fun/bounty/u-ikancesi-caught-red-pawed-the-guilty-dog-christmas-a75b797d/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-ikancesi-caught-red-pawed-the-guilty-dog-christmas-a75b797d)
[![reward](https://make.fun/badge/u-ikancesi-caught-red-pawed-the-guilty-dog-christmas-a75b797d/aangerk/guilty-dog-20261223/reward.svg)](https://make.fun/bounty/u-ikancesi-caught-red-pawed-the-guilty-dog-christmas-a75b797d?utm_source=github&utm_medium=readme&utm_campaign=u-ikancesi-caught-red-pawed-the-guilty-dog-christmas-a75b797d)

One square 1024×1024 picture: the golden retriever has taken the
host's chair at the head of the Christmas table — gold paper crown
from a cracker, napkin tucked in like a bib, one paw raised in a
stiff "who, me?" The other paw is still inside the silver platter,
which holds nothing but a picked-clean turkey skeleton.
See the bounty:
https://make.fun/bounty/u-ikancesi-caught-red-pawed-the-guilty-dog-christmas-a75b797d

![The entry: a chubby golden retriever wearing a gold paper party crown and a white napkin bib sits upright in the host's chair at a Christmas dinner table, whale eyes glancing sideways, ears flattened, cranberry sauce dabbed around its muzzle and bib, one paw raised in fake innocence and the other still resting in a silver platter holding only a picked-clean turkey skeleton, with a trail of red cranberry pawprints across the white tablecloth, spilled gravy, scattered sprouts, a knocked-back chair, untouched place settings and a lit Christmas tree behind](entry.jpg)

## The picture

- **The fake host:** crown, bib and the host's chair say this dog
  believes it was *supposed* to be at the table. That is the whole
  innocence act — one paw raised in a stiff who-me, the other still
  in the platter, while two untouched place settings wait.
- **The evidence convicts it:** one paw is still in the platter, the
  turkey is a skeleton, bright cranberry sauce is dabbed around its
  muzzle and on its bib, and red pawprints run across the
  tablecloth up to the platter.
- **The face is the timing:** whale eyes sliding sideways, ears
  flattened, eyebrows up, teeth in a tight grimace. It is not sorry;
  it is calculating whether you saw.
- **The ruined dinner reads instantly:** gravy spilled beside the
  gravy boat, scattered Brussels sprouts, a chair knocked back, two
  untouched place settings, candles and the lit tree behind.

## Why this composition

- **Face first, platter second:** at thumbnail size the eye lands on
  the crowned guilty face, then drops to the skeleton in the
  platter and the paw still in it. Expression sells the laugh; the
  platter sells the story.
- **One trail of evidence:** the cranberry pawprints lead from the
  foreground to the dog, so the picture tells its story in one
  glance with no caption and no lettering anywhere.
- **Warm against guilty:** candlelight and the tree keep it cozy
  Christmas, so the dog's panic reads as comedy rather than a mess.

## The program (`main.ts`)

Writes the picture to `/output/entry.png` (or
`$MAKEFUN_OUTPUT_DIR/entry.png` when that variable is set, for local
checks). The picture is embedded in `main.ts` as base64 JPEG data on
a single line, so the program is fully deterministic and
self-contained: Node standard library only (`node:fs`, `node:path`),
no network, no randomness, no clock, no external assets. A
self-check verifies the JPEG markers, the 1024×1024 dimensions and
the 1 MiB cap before writing. `entry.jpg` in this repo is the same
picture, included for preview; the program does not read it.

## Run

```sh
node main.ts   # writes /output/entry.png
```

## Tests

- Output is a whole JPEG, 1024×1024, 316,232 bytes — well inside the
  1 MiB gate.
- Two local runs into separate temporary output directories produce
  byte-identical output, verified with `cmp` against each other and
  against `entry.jpg`.

## License

MIT — see LICENSE.
