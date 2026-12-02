---
date: 2021-12-23
title: Owning one's words, blogging, group chat and Docker
description: Reflecting on content ownership, decentralisation, and what it might take to containerise the older, federated communication tools we've lost.
tags:
  - thinking-aloud
  - blogging
  - decentralisation
  - docker
  - xmpp
---
> Originally a short post in the [Thinking Aloud](/blog/posts/2021/03/25/a-new-journal-experiment-thinking-aloud/) journal.

Different things have been colliding in my head about owning one's own words, decentralisation, group chat and Docker.

Today in a coffee break I read a few posts, including the classic [Your words are wasted](https://www.hanselman.com/blog/your-words-are-wasted) by Scott Hanselman, and [Blogodammerung](http://www.tbray.org/ongoing/When/201x/2012/08/18/Blogodammerung) by Tim Bray. Both written in 2012 but just as relevant today, if not more. I also read and commented in a [Twitter thread started by Christian Drumm](https://twitter.com/ceedee666/status/1473923174261829634) on the search for a usable discussion forum platform.

There may be an element of rose-tinted spectacles here, but I'm minded to think that communication and content on the Internet (yes, the Internet, not just the Web) was better in the past. Better in a number of ways:

- we blogged more, article-length and longer-form content
- we managed references to and comments on those blog posts and articles
- we owned our own words by blogging on platforms that we owned or built
- group conversation was supported by protocols that allowed us to choose our own clients
- group conversation felt also more ... asynchronous

Regarding group conversation - I'm thinking of mailing lists, where threaded conversation was the norm, and we all enjoyed participating from the comfort of our choice of email clients (not to mention the simplicity and focus of plain text email rather than the monstrous HTML based email that people can't seem to live without). I'm also thinking of Usenet, via the Network News Transfer Protocol (NNTP) which served a similar but different purpose but had the same ideas.

And then there's microblogging - I was a user of "identi.ca" before Twitter came along, and I resisted joining Twitter for a while because of the appeal of "identi.ca"'s decentralised approach (I eventually succumbed in [January 2007](https://twitter.com/qmacro)).

Talking of decentralisation - how can one not mention instant messaging here, and the wonderful Extensible Messaging and Presence Protocol (XMPP) (neé Jabber)? One could run one's own XMPP server, and control one's own identity, participating in a federated set of connections.

What's happened? Has independence and content ownership lost out to commercialism and centralisation? I'm not going to try to answer that, but instead, have a question to ponder.

What would it take to set up a starter set of tools, of clients and federated server mechanisms, in one or more coordinated Docker images, for individuals to pull, run and manage? It's not a magic bullet - some of the non-trivial challenges are in the area of connectivity and server persistence (where should the Docker containers run for long-lived lifetimes, for example?).

In my blog post from earlier today ([Truncation and neat terminal output](/blog/posts/2021/12/23/truncation-and-neat-terminal-output/)) I showed the output from `docker ps` running against the Docker context provided by the engine in [my Synology NAS](https://www.google.com/search?q=site%3Aqmacro.org+synology). In that output you can see that I'm just beginning to scratch the surface of older tools wrapped up in Docker - Weechat (an IRC client) being one of them. What might the next level of containerised tools (and federated servers) look like?

It might be a pipedream, but definitely worth thinking about. I for one would love to see more folks owning their own words, blogging on platforms they control, connecting as they see fit while disconnecting from the large centralised commercial organisations.
