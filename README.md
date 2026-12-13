# Wall of Music

[![Wall of Music: a world map of the conservatories and music archives in the guide](assets/og.png)](https://servantsofknowledge.github.io/wall-of-music/)

**The world’s conservatories, music schools and sound archives on one wall and one map, with music libraries, instrument collections and composers’ houses, and the festivals and free concerts where anyone can listen. Free, works offline.**

A sister of [Wall of Libraries](https://servantsofknowledge.github.io/wall-of-libraries/), [Wall of Archives](https://servantsofknowledge.github.io/wall-of-archives/), [Wall of Museums](https://servantsofknowledge.github.io/wall-of-museums/) and [Wall of Galleries](https://servantsofknowledge.github.io/wall-of-galleries/). A free project of [Servants of Knowledge](https://servantsofknowledge.in/). One static site, no account, no ads, works offline after the first visit.

## Two layers

- **The wall** (`data/music.json`, built from `tools/music.py`): a hand-picked list of conservatories, gurukuls, sound archives, music libraries, instrument collections and music museums, each with one thing to listen for and how to visit or listen.
- **The world map** (`data/world-music.json`, built by `tools/world.py music`): every conservatory, music school, music or sound archive, music library and music museum on Wikidata with a location, refreshed weekly.

## All data work runs in GitHub Actions

- `world-music.yml` (Mondays, and on any push to `tools/music.py`): rebuilds the wall, fetches the world layer from Wikidata, adds cities and states, photos, websites and logos.
- `news.yml` (daily): music news for the Grand Wall of GLAM news band.
- `photo-copies.yml` (Wednesdays): copies hand-picked places’ Commons photos into the repo with credits.
- `logos.yml`: logos whenever the wall changes.

Nothing needs to be run by hand.

## Add a place

Add a row to `A` (or an event) in `tools/music.py` and push or open a pull request; the Action rebuilds `data/music.json`. Places added on Wikidata reach the map at the next weekly refresh.

## Licence

Code: MIT. Data: see [LICENSE-DATA.md](LICENSE-DATA.md).
