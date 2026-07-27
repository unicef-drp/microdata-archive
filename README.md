# Microdata archive — public dashboard

Live: **https://unicef-drp.github.io/microdata-archive/**

Composition, file types and duplicate candidates for the UNICEF survey-microdata
archive. One self-contained page: filters and sorting run in the browser, no server.

## What this is built from

Aggregates only. A pre-pivoted cube of a few hundred rows (`cube.json`, ~13 KB)
rather than the file-level inventory (10.8 MB), so the page cannot expose a file path
or filename even by accident. The generator refuses to write output containing one,
and checks for path *shapes* as well as known strings — a list of known-bad values
cannot anticipate.

Findings are stated without naming the country, survey or programme involved. That
detail is what a database manager needs and is not what an external reader needs to
understand the finding; publishing it would attribute data-quality defects to named
parties out of context.

## Duplicate figures are candidates

Stage 0 of the standard screen: files sharing a size. Identical size is **necessary
but not sufficient**, so every duplicate number here is an upper bound until the
candidates are hashed.

## Source

Generated from `unicef-drp/microdata-archive-dev` (private) by
`scripts/07_build_dashboard.py` with `DASHBOARD_AUDIENCE=public`. Do not edit
`index.html` here — it is generated, and the next publish overwrites it.
