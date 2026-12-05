---
title: "Prime Harmony"
date: 2026-12-05
permalink: prime-harmony/
published: true
categories:
  - personal project
tags:
  - mathematics
  - procedural art
  - pixel art
---

The recent [proof of the Riemann hypothesis](https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/) prompted me to revisit a little piece of pixel art I wrote in 2014.

The idea is simple (and not particularly original) ... arrange the positive integers into rows, colouring the primes white and everything else black. Changing the width of the rows reveals different patterns in the distribution of the primes. The prime factorisation of the width is displayed in the centre of the screen.

Move your mouse horizontally to explore the patterns, or use the arrow keys or on-screen buttons for finer control.

A few things to note:
* Numbers with a large number of small prime factors ("highly composite") get a heap of vertical bands
* Numbers one above or below highly composite numbers, get those same bands, except running diagonally with a run/rise of 1 (at 2 away the run/rise is 2, and so on until the pattern is smooshed away)
* For the prime numbers, the image looks more like noise (unless its neighbour is highly composite, and inherits those diagonal bands)

<div style="width:100%; max-width:800px; aspect-ratio:16/9; background:#000;">
  <iframe
    src="https://smcateer.github.io/prime_harmony/"
    style="width:100%; height:100%; border:0;"
    title="Prime Harmony interactive pixel art"
    loading="lazy"
    allowfullscreen>
  </iframe>
</div>

The original Processing sketch has been reimplemented for the browser with AI assistance.

[View the source code on GitHub](https://github.com/smcateer/prime_harmony)
