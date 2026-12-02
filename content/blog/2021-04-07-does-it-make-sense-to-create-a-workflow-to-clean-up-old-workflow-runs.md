---
date: 2021-04-07
title: Does it make sense to create a workflow to clean up old workflow runs?
description: Musing on whether a GitHub Actions workflow to auto-delete old workflow runs would be worthwhile.
tags:
  - thinking-aloud
  - githubactions
  - github
---
> Originally a short post in the [Thinking Aloud](/blog/posts/2021/03/25/a-new-journal-experiment-thinking-aloud/) journal.

Does it make sense to create a workflow to clean up old workflow runs?

I'm using my dwr script right now to clean up some of the workflow runs in my repositories. It got me thinking - what about an automatic cleanup? Would it make sense to write a workflow ... to delete old workflow runs on a regular basis? There's a sort of pleasant balance in there as well, in that eventually, the runs from these cleanup workflows would be themselves cleaned up too.

In case you're interested in the `dwr` script as it stands right now, you can find it [here](https://github.com/qmacro/dotfiles/blob/master/scripts/dwr) in my dotfiles.

What do you think? Is it worth following this thought to an experimental cleanup workflow definition? What would that look like?
