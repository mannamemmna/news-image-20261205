[![make.fun · news-image-20261205](https://make.fun/badge/news-image-20261205.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![rank](https://make.fun/badge/news-image-20261205/mannamemmna/news-image-20261205/rank.svg)](https://make.fun/bounty/news-image-20261205/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![reward](https://make.fun/badge/news-image-20261205/mannamemmna/news-image-20261205/reward.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)

# news-image-20261205 — one-page world news front page for Saturday 5 December 2026

A generated newspaper front page for **Saturday 5 December 2026**, drawn from the
day's verified wire reporting. One 1024x1024 PNG, produced by a deterministic
Pillow program: same bytes on every run, no network, no clock, no RNG.

## What is on the page

- **Masthead** — THE DAILY LEDGER, WORLD EDITION, with the date band.
- **Hero** — US JET DOWN OFF HORMUZ: an American F-16 went down near the Strait of
  Hormuz and its pilot was pulled from the water by an unmanned boat, as sea mines
  set tankers ablaze in the world's busiest oil route.
- **Two feature cards** — the firing squad set for the Fort Hood killer, the first
  US military execution since 1961; and the Russian strike on a Kyiv mall that
  killed four.
- **Also on the day** — six one-line briefs: the Sarov nuclear centre blast, the
  AI-assisted hack of the FBI and CIA, the Reko Diq hostage-taking, Nepal's flood
  toll, Ralph Siegel's death, González's return to Venezuela.
- **Colophon** — the outlets each item was checked against.

Every headline was cross-checked in at least two independent outlets (Sky News,
NDTV, Reuters, AP, SCMP, BBC, NYT, RNZ) for the correct calendar day; `notes.md`
lists each item with its outlets and dates.

## Run

```bash
mkdir -p out
MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` validates the PNG (8-byte signature, IHDR first chunk, <= 1048576
bytes, each side <= 1024 px), copies it to `$MAKEFUN_OUTPUT_DIR/entry.png`
(default `/output`), then re-reads the copy to prove it landed byte-identical.
A failed gate exits 1 with one clear `ENTRY_REFUSED:` line.

## Regenerate the image

```bash
python3 generator.py      # writes entry.png (1024x1024)
```

The generator refuses to write anything if a text box would leave its panel or
overlap another string, so the layout cannot silently clip.

## License

MIT — see [LICENSE](LICENSE).
