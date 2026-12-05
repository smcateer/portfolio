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

The idea is simple: arrange the positive integers into rows, colouring the primes white and everything else black. Changing the width of the rows reveals different patterns in the distribution of the primes. The prime factorisation of the width is displayed in the centre of the screen.

Move your mouse horizontally to explore the patterns, or use the arrow keys or on-screen buttons for finer control. Look for how the patterns of vertical black (non-prime) bars appear for numbers with a lot of small prime factors.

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
