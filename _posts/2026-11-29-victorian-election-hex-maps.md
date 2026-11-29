---
title: "Hex my map up — 2026 Victorian election"
date: 2026-11-29
permalink: victorian-election-hex-maps/
published: true
categories:
  - personal project
tags:
  - mapping
  - hexagonal tiling
  - dataviz
  - elections
---

Six years ago I [had a go at turning Victoria's electorates into a grid of hexagons]({{ '/hex-my-map-up/' | relative_url }}). With another Victorian election upon us, I thought it would be fun to put the idea to use.

This is an entirely apolitical project. My interest is in how we visualise election results, not in advocating for any party or commenting on the outcome.

## Why hexagons?

The problem with a conventional election map is that the amount of ink given to an electorate is proportional to how much land it covers, not how many seats it represents. A handful of rural districts can dominate a map of Victoria, while much of Melbourne is barely visible.

This is hardly a new problem. In the US, [electoral college cartograms](https://blog.apps.npr.org/2015/05/11/hex-tile-maps.html) have been used to represent the number of electoral votes allocated to each state rather than its geographical area. In the UK, [Open Innovations' 2024 general election hex map](https://ge2024.hexmap.uk/) gives each constituency an equal-sized tile. The [House of Commons Library](https://commonslibrary.parliament.uk/research-briefings/cbp-10009/) also presents the 2024 results using both conventional and equal-area maps.

Victoria has 88 lower-house districts, so the idea here is to give each of them exactly one hexagon.

## The geography gets a bit weird

The approach is much the same as my 2020 experiment: automatically generate a hex grid approximating the outline of Victoria (I've filled in Port Phillip Bay), then allocate districts to tiles using a minimum-cost assignment. The cost is the eighth power of the distance between the district and tile centroids, so large displacements are penalised particularly heavily.

There are some fairly obvious compromises:

* Melbourne expands enormously and gets smooshed westwards, so the metropolitan area ends up roughly centred on where Ballarat would be on a conventional map. There is simply more room for the expanding city in the wider western part of the state.
* Some coastal districts end up inland. The coastline is a particularly awkward constraint when you're squeezing the whole state into just 88 equal-sized hexagons.
* Neighbours generally remain roughly neighbours, but this isn't guaranteed by the algorithm. The broad geographical relationships — north, south, east and west — still read reasonably well, I think.

The point is not to navigate Victoria using this map. It's to retain enough of the geography to make the results recognisable without giving vast rural districts disproportionate visual weight.

## The results

Rather than colouring each district according to its winning party, I've produced a separate map of the first-preference vote share for each of the four main party groupings, plus one for everybody else.

All five maps use the same layout and the same 0–60% colour scale. I've also matched the perceptual lightness (CIELAB L*) across the palettes, so the same vote share should have a similar visual weight regardless of colour. Values above 60% use the darkest colour, but the actual percentages are shown in the tiles.

The maps below are in descending order of statewide primary vote as at the time of writing. The order on this page will stay fixed, but the maps themselves will update as counting progresses. The Coalition combines Liberal and National votes; Other includes independents and all remaining parties.

### Coalition

![Coalition first-preference vote by district](https://smcateer.github.io/vic-primary-vote-hex-2026/maps/coalition.svg)

### One Nation

![One Nation first-preference vote by district](https://smcateer.github.io/vic-primary-vote-hex-2026/maps/one_nation.svg)

### Labor

![Labor first-preference vote by district](https://smcateer.github.io/vic-primary-vote-hex-2026/maps/labor.svg)

### Greens

![Greens first-preference vote by district](https://smcateer.github.io/vic-primary-vote-hex-2026/maps/greens.svg)

### Other

![Other first-preference vote by district](https://smcateer.github.io/vic-primary-vote-hex-2026/maps/other.svg)

## Under the bonnet

The implementation is largely vibe-coded with ChatGPT, building on my original Python code. GitHub Actions retrieves the [VEC's district results](https://www.vec.vic.gov.au/results/2026-results/district-election-page) daily, extracts the candidate-level first-preference counts, checks them against the published formal vote totals, and regenerates the maps. If a scrape or validation fails, the previous maps are retained. The geometry is generated separately and stays fixed between results updates.

These are provisional primary votes, not two-party-preferred results or predictions of seats won. The VEC's district pages may also have been updated at different times. The checks in the code are useful but aren't independent assurance of the data or the implementation.

[Have a look at the code, data and methodology](https://github.com/smcateer/vic-primary-vote-hex-2026), or [see the standalone maps](https://smcateer.github.io/vic-primary-vote-hex-2026/), where the order updates with the statewide vote shares.
