---
title: On writing - an observation and a tip
date: 2026-12-15
description: A bit of practical advice for writing, and a lovely observation.
tags:
  - blogging
  - learning
  - tools
---

[Cassidy Williams](https://cassidoo.co/) recently shared writing advice in a
post titled [Writing advice I've collected over
time](https://cassidoo.co/post/writing-advice/), a post which forms part of her
"Blogvent" series (blogging every day in December) for 2026.

A couple of the items really resonated with me. One was a piece of practical
advice, another was a somewhat philosophical observation.

The tip was from Derek Sivers, described in his article [Writing
one sentence per line](https://sive.rs/1s). You can read the whole article
yourself, but essentially it boils down to two things:

- Multiple separate lines in Markdown (the source format I and many use for
  writing) will automatically be merged into a single paragraph when rendered
- This means we can write each sentence as a separate line, which allows us to
  judge and edit each sentence on their individual merits

It's a fascinating idea, one that I might try out myself. What's stopping me
right now? Well, I like to constrain my source lines to a limited width, and I
do that by reflowing them especially if they're long. I use `gwap` inside a
keymap defined like this:

```lua
vim.keymap.set('n', '<leader>fp', 'gwap')
```

It's such a habit that it will take me a bit of time to experiment with
different text object definitions and work out if I can reflow multiple lines
in a contiguous "paragraph". Moreover, I'm not sure the original effect that
Derek describes (where each new line represents the start of a completely new
sentence) will be observable if sentences are split across more than one line.

The observation was from Tom White, within a piece titled [Why I
write](https://www.whitenoise.email/p/why-i-write), and is this:

> Writing offers a propulsive catharsis: if reading is the inhale, then writing
> is the exhale.

I love the idea of breathing in and breathing out as representing the two sides
of [learning](https://qmacro.org/tags/learning/): the conscious effort to
increase one's understanding, followed by the explicit act of sharing that
understanding.
