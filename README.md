# Daniel Tiger Episodes

A small Stremio-style metadata addon for one show, *Daniel Tiger's Neighborhood* (`tt2014553`).

- Seasons 1-5 are listed as full half-hour episodes.
- Seasons 6 and up are listed as single stories.

Each episode's `id` uses the split (aired) numbering that most files use, so season 1 episode 3 is shown as one half hour but looked up as `tt2014553:1:5`.

Add it to AIOStreams with **Addons > Add by URL**, above any other metadata addon:

```
https://raw.githubusercontent.com/Mathidium/daniel-tiger-episodes/main/manifest.json
```

It works together with this Excluded Stream Expression, which hides files that use the other numbering in seasons 1-5:

```
title == "Daniel Tiger's Neighborhood" and season >= 1 and season <= 5 and not ((season == 1 and episode in [57, 64]) or (season == 2 and episode in [3, 22]) or (season == 3 and episode in [21, 30]) or (season == 5 and episode in [1, 18, 19, 26])) ? negate(multiEpisode(streams), streams) : []
```

Episode titles, dates and pictures come from [TheTVDB](https://thetvdb.com/series/daniel-tigers-neighborhood) and Cinemeta.
