---
title: "Swirling disks in random noise"
date: 2026-12-05
permalink: swirling-disks/
published: true
categories:
  - personal project
tags:
  - mathematics
  - procedural art
  - pixel art
---

When I was mucking around with my recent post, [Prime Harmony](https://smcateer.github.io/portfolio/prime-harmony/), I noticed an odd pattern. In the visualisation below, hold one of the arrows and see if you can see a shifting pattern near the top row. Now, look further down the image and press left until the image is narrower than it is tall ... can you see what looks like a rotating or swirling pattern?

<div style="width:100%; max-width:800px; aspect-ratio:16/9; background:#000;">
  <iframe
    src="https://smcateer.github.io/prime_harmony/"
    style="width:100%; height:100%; border:0;"
    title="Prime Harmony interactive pixel art"
    loading="lazy"
    allowfullscreen>
  </iframe>
</div>

The effect was noted in a [Hacker News discussion](https://news.ycombinator.com/item?id=44888548) from 2025, where several people independently reported seeing "spinning galaxies" in a similar prime number visualisation.

## So what's going on?

The pattern near the top of the image is fairly easy to pick apart. The image below illustrates what's happening with a 10 by 10 grid changing into an 11 by 10 grid.

The top row stays put, the second row shifts one pixel to the left, the third two to the left, and so on. Pixels are shunted to the rows above to keep the books straight.

![Row displacement as the raster width increases from 10 to 11]({{ '/assets/images/row_shifts.svg' | relative_url }})
{: style="width: 100%; max-width: 800px; display: block; margin: 1.5em auto;" }

At a depth roughly equal to the width of the image, the same thing is happening, except everything gets bumped up by one row. There is now a row with no horizontal displacement, and the shifting and shunting pattern is reversed as you go upwards from that row.

![Row displacement around a height equal to the width]({{ '/assets/images/row_shift_5_to_15.svg' | relative_url }})
{: style="width: 100%; max-width: 800px; display: block; margin: 1.5em auto;" }

To my eyes, the pattern at the top looks like a *somehow not quite right* parallax effect with the top row sitting at the horizon. And the pattern further down looks like a rotating flattened disk (the galaxies from the Hacker News discussion). I wonder if it looks the same to others. It's odd how the old monkey brain interprets these patterns.

## It's not the primes

In the Hacker News discussion, some of the explanations involved regularities in the distribution of the primes, but the primes have nothing to do with it ... switching to random noise actually makes the effect more pronounced (click the circle between the arrows in the visualisation above to switch to a random pattern).

I think it would make a nice classroom demonstration because the pattern is a bit mysterious, it's an interesting exercise to figure out what's going on, and the mathematics isn't hard to work through.

[View the source code on GitHub](https://github.com/smcateer/prime_harmony)
