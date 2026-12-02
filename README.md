# Weatherbots

Cartoon robots argue about who's right when a big snowstorm is coming:
**Big Gus** (the GFS), **Eccy the Euro** (ECMWF, with his AI little brother, the AIFS), and **Roffus** (the RRFS, NOAA's
3 km model, operational since November 3, 2026). **Little Nammy** (the NAM) retired that day; she still appears in archived bouts.
A referee, **The Blend**, keeps score. Every number and every WPC quote comes from the real model data and WPC's own products.

**Site:** https://richmamrosh-source.github.io/weatherbots/

## How it works

Twice a day (08:40 and 20:40 UTC, after the 00z and 12z runs are published), a GitHub Actions job:

1. **Watches WPC.** Reads WPC's 2.5 km probabilistic snowfall forecast (Days 1–3). A storm opens when the area with a
   ≥40% chance of 8"+ in 24 hours exceeds 40,000 km². Settings are in `config.json`. (WPC stores these probabilities as
   0–1 fractions; the watcher converts them to percent. Before December 2026 it compared fractions with 40 and never fired.)
2. **Backfills the run-up.** When a storm opens, it pulls every 00z and 12z GFS, ECMWF IFS, ECMWF AIFS and RRFS run
   going back 6.5 days from public archives (NOAA Open Data on AWS, including the RRFS bucket `noaa-rrfs-ops-pds`, and ECMWF
   open data), so the first bout already covers the whole history.
3. **Scores each cycle.** For every run it tracks the low (the surface low, or the 500 mb closed low for storms driven by
   an upper low), takes its position and strength at the storm's target time, its **snowfall** at ~10 points, and its 500 mb
   heights. While the storm is live, runs are compared with the consensus of the other models.

   Snowfall, not rain, is what gets compared:
   - **RRFS:** its own snowfall field (ASNOW).
   - **ECMWF IFS and AIFS:** their snowfall water equivalent (`sf`) converted to depth with the Kuchera ratio.
   - **GFS:** has no snowfall field in its public files, so its precipitation is converted with the Kuchera ratio,
     counted only for the part of each 6 hours that the GFS's own precipitation type calls snow.
   - **Kuchera ratio:** from the warmest temperature between 2 m and 500 mb (2 m, 925, 850, 700, 500 mb) at the end of each
     6-hour step. Below 271.16 K it is 12 + (271.16 − T); above, 12 + 2 × (271.16 − T), never below 0.
4. **Writes a bout.** Claude (Opus 5.5 by default) writes a 3–4 minute script from those numbers, the bots' known
   biases, the latest WPC discussion quotes, and what the bots said last time. A checker rejects any number that
   isn't in the data, any spelled-out number, and any screen that doesn't exist. If the check fails twice, or the
   API is unavailable, a template bout is written instead, so the site never goes dark.
5. **Verifies.** About 30 hours after the snow ends, it scores every run against the analyzed low (GFS + ECMWF
   analyses), NWS climate-report snowfall (plus storm reports for points without a climate station), builds a scorecard by lead time, and writes a
   final bout with the decision.

Everything the page shows is in `site/data/`, committed back to this repository after each run.

## Running it by hand

**Actions → Weatherbots → Run workflow**, then pick a command:

| Command | What it does |
|---|---|
| `cycle` | The normal scheduled job. |
| `rewrite-bout` | Rewrites one bout with Claude. Storm: `2026-02-23-northeast`. Args: `--init 2026-02-20T00Z` (a cycle) or `--final`. Good for testing your API key on the archived blizzard. |
| `open-storm` | Opens a storm manually, e.g. args `--target 2026-12-20T12Z --bbox=-78,38,-69,45 --start 2026-12-20T00Z --end 2026-12-21T12Z --region Northeast` |
| `deploy-only` | Republishes the site without running anything. |

On your own machine (Linux/macOS, Python 3.11+): `pip install -r requirements.txt`, then `python run.py cycle`.
Set `ANTHROPIC_API_KEY` to get Claude-written bouts.

## Settings (`config.json`)

- `model`: the Claude model that writes bouts (`claude-opus-5-5`; `claude-fable-5-1` for a livelier, pricier script)
- `bout_lines`: target script length
- `wpc`: storm-opening thresholds
- `backfill_days`, `close_after_hours`, `stations_per_storm`

## Cost

Each Claude bout uses about 10k input and 5k output tokens, roughly 15 cents on Opus 5.5. Two per day during an
active storm. GitHub Actions and Pages are free for public repositories.

## Known limits

- WPC's machine-readable snow probabilities go out 3 days, so storms open about 3 days ahead (the backfill covers
  the earlier runs).
- The tracker follows the deepest surface low in the storm's domain at the target time. That's right for
  nor'easters and most Plains cyclones; a storm with two competing lows can confuse it.
- Snowfall from different models is made in different ways (see above), so a model's snow error mixes its precipitation
  error with its snow-ratio and precipitation-type errors. That is the forecast people use, so it is what gets scored.
- The number checker blocks numbers that appear nowhere in the data, but it cannot tell if a real number is used
  with the wrong unit.

## Layout

```
run.py                 entry point (cycle, open, bout)
config.json            settings
wb/wpc.py              WPC probability watcher
wb/fields.py           GRIB byte-range downloads (GFS, NAM, IFS, AIFS)
wb/track.py            surface-low tracking, sampling, regridding
wb/cycle.py            per-cycle scoring
wb/discuss.py          WPC discussion quotes (IEM AFOS archive)
wb/verify.py           analysis, Stage IV, climate reports, scorecard
wb/bout.py             Claude bout writer + number checker
wb/template.py         fallback bout
wb/casefile.py         the case.json the page reads
site/index.html        the Weatherbots page
site/data/             storms, bouts and case files (written by the job)
```
