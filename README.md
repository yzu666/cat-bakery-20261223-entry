# Caught After Hours — The Cat Who Runs the Christmas Bakery

[![make.fun competition](https://make.fun/badge/u-kiencx-a-cat-secretly-running-a-christmas-bakery-6a7331bf.svg)](https://make.fun/c/u-kiencx-a-cat-secretly-running-a-christmas-bakery-6a7331bf)
[![rank](https://make.fun/badge/u-kiencx-a-cat-secretly-running-a-christmas-bakery-6a7331bf/yzu666/cat-bakery-20261223-entry/rank.svg)](https://make.fun/c/u-kiencx-a-cat-secretly-running-a-christmas-bakery-6a7331bf)
[![reward](https://make.fun/badge/u-kiencx-a-cat-secretly-running-a-christmas-bakery-6a7331bf/yzu666/cat-bakery-20261223-entry/reward.svg)](https://make.fun/c/u-kiencx-a-cat-secretly-running-a-christmas-bakery-6a7331bf)

Entry for the make.fun **A Cat Secretly Running a Christmas Bakery:
Picture Contest**
([u-kiencx-a-cat-secretly-running-a-christmas-bakery-6a7331bf](https://make.fun/bounty/u-kiencx-a-cat-secretly-running-a-christmas-bakery-6a7331bf)).

One original picture: a chubby orange tabby in a tilted Santa hat and
flour-dusted apron, caught mid-shift behind the counter of a closed
Christmas bakery — piping bag in one paw over a gingerbread house, the
other reaching for star cookies, wide guilty green eyes on the viewer.
The secret reads everywhere: the CLOSED sign on the wreath-hung door,
paw prints in spilled flour, a tiny mouse assistant hauling a sugar
cube, a second cat asleep by the presents. Around them the bakery
glows: brick oven, croissants and cinnamon rolls, candy canes, a
chalkboard menu, garlands and fairy lights, snow beyond the frosty
round window.

## How it runs

`main.py` (Python 3, standard library only) validates the shipped
`scene.jpg` against the gate conditions — whole JPEG, at most
1 MiB, exactly 1024x1024 — and writes it to `/output/entry.png`
(the gate accepts PNG or JPEG bytes there). Set `OUTPUT_PATH` to
write somewhere else for local testing:

```sh
OUTPUT_PATH=/tmp/entry.png python3 -P -s main.py
```

## Files

- `main.py` — entrypoint; validates and emits the picture.
- `scene.jpg` — the 1024x1024 picture (JPEG, under 1 MiB).
- `LICENSE` — MIT.
