---
title: Year in review
date: 2026-12-24
description: Looking back on 2026.
tags:
  - personal
  - ai
  - computing-history
---

As I look back on 2026, a specific line comes to mind, from the track "Circumstances" on
the album [Hemispheres](https://en.wikipedia.org/wiki/Hemispheres_(Rush_album)) from Canadian rock band Rush:

> Plus ça change, plus c'est la même chose - the more things change, the more
> they stay the same

Put another way, everything old is new again.

## Tokenomics

Last week on a walk I listened to an episode of the Discover SAP Business AI
Platform podcast, specifically [From Tokenmaxxing to Tokenomics: Why Business
Context Is the Key to Success | feat. Tifani
Uzunovska](https://www.youtube.com/watch?v=apsxG-RBRnQ). One of the central
topics in this episode was the cost of tokens[¹](#footnotes), and consequently
the cost of work executed.

## Mainframe memories

As my walk took me through Burland and across the Llangollen canal towards
Acton listening to Maria and Tifani talk about costs, I couldn't help thinking
back to the late 1980s.

![Moored not far from a marina entrance](/images/2026/12/mooring.jpg)

After finishing my Classics degree, I started as an analyst programmer working
at Esso Petroleum in London, on their IBM mainframes which ran
[VM/CMS](https://en.wikipedia.org/wiki/VM_(operating_system)) (a virtual
machine OS running on System/370 architecture) and
[MVS](https://en.wikipedia.org/wiki/MVS) (the "user-facing" OS running as a
guest on VM/CMS)[²](#footnotes)

My role back then was as a member of the Database Support Group. We ran
[IMS DB/DC](https://en.wikipedia.org/wiki/IBM_Information_Management_System)
for hierarchical database backed information management and transaction
processing. On top of that, we ran our new SAP R/2 systems.

One of the first tasks I had when I joined the team was to perform an
assessment of a third party IMS-compatible backup and recovery system by BMC
Software, a system called [Image Copy
Plus](https://docs.bmc.com/xwiki/bin/view/Mainframe/Data-for-IMS/IMAGE-COPY-PLUS/IMGCPYPLUS51/Using/).

I still have a paper copy of the report I produced, somewhere. And you know
what the dominant thread in that report was, besides performance? Cost. The
analysis and conclusion centred around what cost savings could be achieved.
Cost? What cost? The cost of CPU usage, DASD[³](#footnotes) access, and related
processing, in the batch jobs that ran to perform the backup housekeeping
tasks.

Everything back then was batch based; we had a complete overnight schedule of
batch jobs that processed business data in the SAP R/2 systems that we ran. And
there was an important section in every job's output that broke down the
actual costs incurred for the execution of the job steps, based on what they
did and what resources they used.

Cost was a real thing that - as analyst programmers and systems programmers
in the 1980's and early 1990s - we had to budget for, account for and worry about.

## Back to reality

And what of 2026? Well, the circle is complete, and we're now acutely conscious
of the cost of tokens, as we explore new possibilities with our agent friends.

Just this week we had a conversation in our team meeting about using different
models for different purposes, how much each one cost, and so on. I don't
remember a time between those mainframe days and these agentic days that this
was ever otherwise a topic for discussion and concern.

## Everything old is new again

And so everything old is new. Again.

Something in particular that's old and new again is the worry about careers,
skills, learning, relevance, and similar soft topics in the software context.

Over the decades, folks in our industry, especially those in the area
I've been working in - enterprise software - have been worried almost
constantly about change. About how they can remain relevant. Today it's no
different, except perhaps that the volume has been [turned up to
11](https://www.youtube.com/watch?v=4xgx4k83zzc).

This year in particular has been like a concave mirror, reflecting and
intensifying the rays emanating from the huge ball of fire in the sky that is
AI. Heating things up, agitating everyone, making us sweat, and even causing
burnout. It's hard to deny that it's the greatest upheaval in our industry
since, well, I'm not sure I want to put a stake in the ground here.

But while I've been cautious to a certain extent, there's one thing of which
I'm certain. While this seismic shift is bringing about upset, it's also creating
new avenues of learning and wonder, new ranges of mountains to climb, and new
roles and skillset requirements, the likes of which would have been hard to even
imagine a couple of years ago.

## Keep on learning

I've said this many times before over the years, so it's OK I guess that I'm
saying again here. Throughout this constant change, there's one thing that
hasn't - changed, that is. It's the number one task of any developer, any
software engineer, technician, builder, call it what you want.

[![Giving a talk titled "Learn, Share, Grow,
Repeat"](/images/2026/12/learn-share-grow-repeat.png)](https://www.youtube.com/watch?v=roYehKIaC0s)

That task is [learning](https://www.google.com/search?q=site%3Aqmacro.org+learning).

In this industry, learning is a given. It's a requirement to even stand still,
because the foundations beneath us and the structures around and above us are
moving, morphing and growing constantly.

I've given myself a chance of not being left behind by rolling up my sleeves
and getting stuck in. New concepts, new ideas ... and ultimately, new things to
discover and to marvel about.

And the best thing? As we learn, as we move through the years, we'll also be
supported by experience, and be able to recognise the patterns that repeat
themselves. The ideas, the stories, the trends, that come, go, and then come
around again.

I'll leave you with this fun and perhaps (hopefully) still controversial
thought: the future is still terminal, and that's never been as true as it is
today.

Happy learning!

## Footnotes

1. Tokenmaxxing, on the other hand, reflects the devil incarnate, a reaction
   to another vastly misguided management metric that is the modern version of
   "klocs" (thousands of lines of code) as a measure of productivity. Good
   grief.

1. Gosh, even here, everything old is new again - virtualisation is nothing
   new.

1. Direct Access Storage Device - disk, basically, in IBM speak.
