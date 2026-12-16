---
id: 1560
url: https://leancrew.com/all-this/2026/10/xkcd-and-fourier/
title: XKCD and Fourier - All this
domain: leancrew.com
source_date: '2026-11-26'
tags:
- mathematics
summary: This blog post by Dr. Drang discusses XKCD's comic about Fourier series and
  the Gibbs phenomenon, which causes ringing near discontinuities that doesn't shrink
  as more terms are added, instead concentrating at the corners. The author notes
  that understanding this behavior makes the comic's joke less funny to someone familiar
  with Fourier approximations.
fetch_status: success
summarizer_model: global.anthropic.claude-haiku-5-5
---

# XKCD and Fourier - All this

![](../../../resources/snowman-200.jpg)

[And now it’s all this](https://leancrew.com/all-this/)
=======================================================

I just said what I said and it was wrong 
Or was taken wrong
------------------------------------------------------------

[Next post](https://leancrew.com/all-this/2026/11/images-the-clipboard-and-applescript/)
[Previous post](https://leancrew.com/all-this/2026/10/squaring-the-triangle-with-help/)

[XKCD and Fourier](https://leancrew.com/all-this/2026/10/xkcd-and-fourier/)
===========================================================================

October 29, 2026 at 8:45 PM by Dr. Drang

If you’ve done Fourier series approximations of functions, you had three reactions to [today’s XKCD comic](https://xkcd.com/3317/):

![https://imgs.xkcd.com/comics/gravitational_square_wave.png](https://imgs.xkcd.com/comics/gravitational_square_wave.png "https://imgs.xkcd.com/comics/gravitational_square_wave.png")

First, of course, was a smile of recognition. Then came a “wait a minute” as you realized that the [Gibbs phenomenon](https://leancrew.com/all-this/2023/02/swings-and-roundabouts/) doesn’t get smaller as you add more terms to the Fourier expansion; it just concentrates itself at the corners:

![Gibbs phenomenon examples for square wave](https://leancrew.com/all-this/images2023/20230213-Gibbs%20phenomenon%20examples%20for%20square%20wave.png "Gibbs phenomenon examples for square wave")

That ringing never goes away. Here, for example, is the plot for

∑k=1,3,5,…994kπsin⁡(kπx)

![Square wave approximation](https://leancrew.com/all-this/images2026/20261029-Square%20wave%20approximation.png "Square wave approximation")

Finally, you realized that thinking like this ruins the joke.

[Next post](https://leancrew.com/all-this/2026/11/images-the-clipboard-and-applescript/)
[Previous post](https://leancrew.com/all-this/2026/10/squaring-the-triangle-with-help/)

Site search
===========

Meta
====

* drdrang at leancrew
* [Blog archive](https://leancrew.com/all-this/archive/)
* [RSS feed](https://leancrew.com/all-this/feed/)
* [JSON feed](https://leancrew.com/all-this/feed.json)
* [Mastodon](https://fosstodon.org/@drdrang)
* [GitHub repositories](http://github.com/drdrang)

Recent posts
============

Credits
=======

This work is licensed under a
[Creative Commons Attribution-Share Alike 3.0 Unported License](http://creativecommons.org/licenses/by-sa/3.0/).

© 2005–2026, Dr. Drang
