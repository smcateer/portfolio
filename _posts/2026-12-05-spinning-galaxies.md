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

The image below uses the prime numbers, as described in my earlier post on [Prime Harmony](https://smcateer.github.io/portfolio/prime-harmony/), but for the purposes of this post any sufficiently irregular pattern would work just as well. In fact, too much regularity in the underlying pattern would obscure the effect I want to discuss.

<div style="width:100%; max-width:800px; aspect-ratio:16/9; background:#000;">
  <iframe
    src="https://smcateer.github.io/prime_harmony/"
    style="width:100%; height:100%; border:0;"
    title="Prime Harmony interactive pixel art"
    loading="lazy"
    allowfullscreen>
  </iframe>
</div>

## A simple shear

Hold down the right arrow in the widget above and concentrate on the first few rows of the image. You should see the rows sliding horizontally at different speeds, with the speed increasing as you go down the image.

The explanation in this case is pretty simple.

The image below illustrates what's happening with a 10 by 10 grid changing into an 11 by 10 grid. Pixels 1 to 10 stay where they are on the first row. Pixel 11 moves from the start of second row to the end of the first row. On the second row Pixels 12-20 move right by one pixel, and pixels 21 and 22 move from the start of row 3 to the end of the second row. This pattern continues as you go further down with each subsequent row moving another pixel further to the right compared to the one before.

![Row displacement as the raster width increases from 10 to 11]({{ '/assets/images/row_shifts.svg' | relative_url }})
{: style="width: 100%; max-width: 800px; display: block; margin: 1.5em auto;" }

## Something a bit more interesting

Now try the same thing, but concentrate on the region where the height down the image is approximately equal to its width. You should see something resembling a flattened rotating disk, with pixels following curved trajectories. It is particularly noticeable along the right-hand boundary, but you can see it elsewhere across the image too.

Sorry in advance for the motion sickness.

The pattern here is not the same as the pattern in the first rows - the shearing up there looks more like some sort of rotation. I'll explain why.

Counting the pixels from the top left and continuing along the 

Unlike the motion near the top of the image, the trajectories here are parabolic.

To understand why, consider what happens when we increase the width by one pixel. By the time we get down to a depth roughly equal to the width of the image, we have added approximately an entire row's worth of pixels to the preceding rows.

There is consequently a row whose contents are displaced vertically by one row, but not horizontally.

The row immediately above it is also displaced vertically, but is additionally shifted one pixel to the right. The row immediately below it is shifted one pixel to the left. Two rows away, the horizontal displacement is two pixels, and so on.

The important difference from the pattern at the top of the image is that the pixels are now moving between rows.

As we continue increasing the width, a pixel encounters progressively different horizontal displacements. These accumulate. The row of zero horizontal displacement is itself moving downwards as the image gets wider, while the pixels are moving upwards.

Following a pixel that starts in this row, its successive horizontal displacements are therefore 0, 2, 4, 6, 8, …

Its cumulative horizontal displacement is 0, 0, 2, 6, 12, 20, …

Meanwhile, its vertical displacement increases by one pixel at each step.

Linear displacement in one direction and quadratic displacement in the other gives us a parabola.

## More galaxies

The same reasoning explains why another similar pattern appears at a height of approximately twice the width of the image.

Here, increasing the width by one pixel adds about two rows' worth of pixels to the preceding rows. Instead of a vertical displacement of one row, we get a displacement of two rows, but the same principle applies. The cumulative horizontal displacement is still quadratic.

There are also less distinct versions of the pattern at fractional multiples of the width, such as one-half, one-third and two-thirds.

At half the width, for example, we have to increase the width by two pixels before the accumulated displacement corresponds to a whole row. The same parabolic motion is there, but the alignment only recurs every second frame, making the pattern less visually coherent.

In general, at a height of approximately a/b times the width, increasing the width by b pixels produces a vertical displacement of approximately a rows.

## It's not the primes

After noticing this effect, I came across a [Hacker News discussion](https://news.ycombinator.com/item?id=44888548) from 2025 about a similar prime number visualisation, in which several people independently reported seeing spinning galaxies. One even posted a screen recording.

Some of the explanations offered involved the regularities in the distribution of the primes, including the changing alignment of multiples of small prime numbers.

But the primes have nothing to do with the underlying motion. Switch to the random pattern and the galaxies are still there. If anything, they are easier to see.

I haven't been able to find an explanation online that accounts for the parabolic trajectories and their recurrence at these particular heights, although I'd be surprised if nobody had worked this out before.

I think this could make a nice classroom demonstration. It's a surprisingly elaborate visual effect, but the mathematics needed to explain it amounts to little more than adding up an arithmetic progression and recognising a quadratic relationship.

[View the source code on GitHub](https://github.com/smcateer/prime_harmony)
