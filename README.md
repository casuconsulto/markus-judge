# markus-judge

blind a/b judging surface for the markus mirror model-preference
experiment. twelve prompts, two replies each, sides shuffled per
pair, mapping sealed outside this repo until the verdicts are in.

## use

open the dev url, tap "prefer a" or "prefer b" per pair, optional note,
verdicts save on-device as you go, export verdicts json at the end.
threshold pre-set: 8+/12 one side is the flip signal, 5-7 inconclusive,
4 or fewer the other way keeps current.

## shape

static-first: all twelve pairs are in `index.html` markup, readable with
no javascript. js only enhances verdict taps, on-device saving, progress,
and export. the reason is practical: js-rendered-only surfaces handed
to oz as files are broken by default in his ios in-app viewer, which
does not run the script — judge/ratify/review surfaces are
static-first, always.

## run

any static file server over this directory, or open `index.html` directly.
deployment goes through the casu deploy driver (registry slug
`markus-judge`): canonical markus-judge.casuconsulto.click (service
channel, static) and dev markus-judge.dev.casuconsulto.click.

## glossary

| term | meaning |
|---|---|
| casuconsulto | the org that owns these projects (and its domain) |
| canonical | the public production hostname/address |
| oz | the maintainer |
