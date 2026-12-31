# Daniel Tiger Episodes

A small Stremio-style metadata addon for one show, *Daniel Tiger's Neighborhood* (`tt2014553`).

- Seasons 1-5 are listed as full half-hour episodes, in the same order as [Wikipedia](https://en.wikipedia.org/wiki/List_of_Daniel_Tiger's_Neighborhood_episodes).
- Seasons 6 and up are listed as single stories.

Each episode's `id` is the number that files use, so season 1 episode 3 is shown as one half hour but looked up as `tt2014553:1:5`. In parts of seasons 1 and 5 the files follow Amazon's order, so those numbers jump around on purpose (season 1 episode 27 is looked up as `tt2014553:1:57`).

Add it to AIOStreams with **Addons > Add by URL**, above any other metadata addon:

```
https://raw.githubusercontent.com/Mathidium/daniel-tiger-episodes/main/manifest.json
```

It works together with this Excluded Stream Expression, which must come first in the list. It hides files that use another numbering in seasons 1-5:

```
/*Daniel Tiger S1-5: full half-hour files only*/ title == "Daniel Tiger's Neighborhood" and season >= 1 and season <= 5 ? (not ((season == 1 and episode in [61, 76]) or (season == 2 and episode in [3, 22]) or (season == 3 and episode in [21, 30]) or (season == 5 and episode in [1, 20, 25, 26])) ? negate(multiEpisode(streams), streams) : (season == 2 and count(keyword(streams, 'filename', episode == 3 ? 'The Baby is Here' : 'Nighttime in the Neighborhood')) > 0 ? negate(keyword(streams, 'filename', episode == 3 ? 'The Baby is Here' : 'Nighttime in the Neighborhood'), streams) : [])) : []
```

Episode titles, dates and pictures come from [TheTVDB](https://thetvdb.com/series/daniel-tigers-neighborhood) and Cinemeta.
