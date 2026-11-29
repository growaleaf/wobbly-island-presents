# Wobbly Life: Island Presents Locator & Cash Tracker

Static page. Filter the 120 presents by island or reward type (cash / non-cash), search the location or requirement text, sort by number or cash reward, and tick off what you've found. Found state and the running cash-remaining total are kept only in this browser's local storage.

## Data

Parsed from `../source_bloxodes.html` (bloxodes.com, "Wobbly Island Presents" wiki page, https://bloxodes.com/wiki/wobbly-life/wobbly-island-presents, fetched 2026-11-29, page last updated 2026-11-06) via `../parse.py` into `../parsed.json`, then embedded in `data.js` by `../gen_data.py`.

120 presents parsed across 11 areas (Residential Island 13, City Island 31, Farm Island 5, Mountain Island 22, Jungle Island 22, Mansion and Paradise Island 7, Cross-Country: The Train 1, Ancient Wobbly Trials 10, Dreamland 2, Main Sewers 6, Wizard's Tent 1). Known anomaly, disclosed rather than invented: presents #58, #60, and #112-#119 have no Reward row at all on the source page -- `reward` and `reward_cash` are `null` for those, shown as "--" on the page.

## Files

- `index.html` — the page
- `data.js` — the 120 entries' area/reward/requirement/location data (also usable from Node via `module.exports`)
- `test.js` — known-answer tests, run with `node test.js`

## Caveat

Single source; verify in-game. Found/not-found state has no account and no network call -- it lives only in this browser's local storage and will not follow you to another device.
