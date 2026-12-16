---
id: 1514
url: https://arxiv.org/abs/2612.23815
title: '[2612.23815] Decoupling the Unix Dynamic Linker from the C Library'
domain: arxiv.org
source_date: '2026-12-16'
tags:
- academic-paper
- c
- compilers
- security
summary: The paper argues that the Unix dynamic linker (loader) and the C library
  are tightly coupled, so anyone wanting to experiment with a custom loader must also
  replace the system libc, which discourages innovation. The authors define a small
  public interface that separates the loader (handling loading, linking, and thread-local
  storage) from libc (everything else), and they validate this with glibc, musl, and
  FreeBSD's libc without changing their ABIs. They demonstrate the benefit by building
  a from-scratch loader that works with all three libc implementations and adds features
  like load-time whole-program analysis for control-flow protection, each requiring
  only small loader changes.
fetch_status: success
summarizer_model: global.anthropic.claude-haiku-5-5
---

# [2612.23815] Decoupling the Unix Dynamic Linker from the C Library

Computer Science > Operating Systems
====================================

**arXiv:2612.23815** (cs)

[Submitted on 15 Dec 2026]

Title:Decoupling the Unix Dynamic Linker from the C Library
===========================================================

Authors:[Rui Ueyama](https://arxiv.org/search/cs?searchtype=author&query=Ueyama,+R), [Takahiro Shinagawa](https://arxiv.org/search/cs?searchtype=author&query=Shinagawa,+T)

View a PDF of the paper titled Decoupling the Unix Dynamic Linker from the C Library, by Rui Ueyama and 1 other authors

[View PDF](/pdf/2612.23815)
[HTML (experimental)](https://arxiv.org/html/2612.23815v1)
> Abstract:The loader, or dynamic linker, builds a process's memory image before the program runs. Its work includes mapping shared libraries into memory, resolving symbols and applying relocations. On Unix-like systems, the loader is tightly coupled with the C library. A program that uses a loader of its own must therefore also bring its own libc in place of the system's, which is too great a maintenance burden for most developers. This holds back innovation in the loader.
>   
> This paper shows that the loader and libc can be separated. We define a small public interface between them. In it, the loader owns loading, linking and thread-local storage, and libc owns everything else. We reorganize glibc, musl and FreeBSD's libc around the interface without changing their ABIs and validate them with their own test suites. To demonstrate what the separation enables, we write a loader from scratch that works with all three C libraries. We add three features to it, such as performing a whole-program analysis at load time to strengthen control-flow protection. Each needs only a small change to the loader and none to libc. With this separation, loader ideas that required changing libc for everyone can now be explored by anyone in their own programs.

|  |  |
| --- | --- |
| Comments: | 14 pages |
| Subjects: | Operating Systems (cs.OS); Software Engineering (cs.SE) |
| Cite as: | [arXiv:2612.23815](https://arxiv.org/abs/2612.23815) [cs.OS] |
|  | (or  [arXiv:2612.23815v1](https://arxiv.org/abs/2612.23815v1) [cs.OS] for this version) |
|  | <https://doi.org/10.48550/arXiv.2612.23815> Focus to learn more  arXiv-issued DOI via DataCite (pending registration) |

Submission history
------------------

From: Rui Ueyama [[view email](/show-email/31c083e6/2612.23815)]   
 **[v1]**
Tue, 15 Dec 2026 06:05:52 UTC (32 KB)

Full-text links:

Access Paper:
-------------

View a PDF of the paper titled Decoupling the Unix Dynamic Linker from the C Library, by Rui Ueyama and 1 other authors

* [View PDF](/pdf/2612.23815)
* [HTML (experimental)](https://arxiv.org/html/2612.23815v1)
* [TeX Source](/src/2612.23815)

[![license icon](https://arxiv.org/icons/licenses/by-4.0.png)
view license](http://creativecommons.org/licenses/by/4.0/ "Rights to this article")

### Additional Features

* [Audio Summary](/audio/2612.23815)

### Current browse context:

cs.OS

[< prev](/prevnext?id=2612.23815&function=prev&context=cs.OS "previous in cs.OS (accesskey p)")
  |   
[next >](/prevnext?id=2612.23815&function=next&context=cs.OS "next in cs.OS (accesskey n)")

[new](/list/cs.OS/new)
 | 
[recent](/list/cs.OS/recent)
 | [2026-12](/list/cs.OS/2026-12)

Change to browse by:

[cs](/abs/2612.23815?context=cs)  
[cs.SE](/abs/2612.23815?context=cs.SE)

### References & Citations

* [SciX](https://scixplorer.org/abs/arXiv:2612.23815)
* [Google Scholar](https://scholar.google.com/scholar_lookup?arxiv_id=2612.23815)
* [Semantic Scholar](https://api.semanticscholar.org/arXiv:2612.23815)

export BibTeX citation
Loading...

BibTeX formatted citation
-------------------------

×

loading...

Data provided by:

### Bookmark

[![BibSonomy](/static/browse/0.3.4/images/icons/social/bibsonomy.png)](http://www.bibsonomy.org/BibtexHandler?requTask=upload&url=https://arxiv.org/abs/2612.23815&description=Decoupling the Unix Dynamic Linker from the C Library "Bookmark on BibSonomy")
[![Reddit](/static/browse/0.3.4/images/icons/social/reddit.png)](https://reddit.com/submit?url=https://arxiv.org/abs/2612.23815&title=Decoupling the Unix Dynamic Linker from the C Library "Bookmark on Reddit")



Bibliographic Tools

Bibliographic and Citation Tools
================================

Bibliographic Explorer Toggle

Bibliographic Explorer *([What is the Explorer?](https://info.arxiv.org/labs/showcase.html#arxiv-bibliographic-explorer))*

Connected Papers Toggle

Connected Papers *([What is Connected Papers?](https://www.connectedpapers.com/about))*

Litmaps Toggle

Litmaps *([What is Litmaps?](https://www.litmaps.co/))*

scite.ai Toggle

scite Smart Citations *([What are Smart Citations?](https://www.scite.ai/))*

Code, Data, Media

Code, Data and Media Associated with this Article
=================================================

alphaXiv Toggle

alphaXiv *([What is alphaXiv?](https://alphaxiv.org/))*

Links to Code Toggle

CatalyzeX Code Finder for Papers *([What is CatalyzeX?](https://www.catalyzex.com))*

DagsHub Toggle

DagsHub *([What is DagsHub?](https://dagshub.com/))*

GotitPub Toggle

Gotit.pub *([What is GotitPub?](http://gotit.pub/faq))*

Huggingface Toggle

Hugging Face *([What is Huggingface?](https://huggingface.co/huggingface))*

ScienceCast Toggle

ScienceCast *([What is ScienceCast?](https://sciencecast.org/welcome))*

Demos

Demos
=====

Replicate Toggle

Replicate *([What is Replicate?](https://replicate.com/docs/arxiv/about))*

Spaces Toggle

Hugging Face Spaces *([What is Spaces?](https://huggingface.co/docs/hub/spaces))*

Spaces Toggle

TXYZ.AI *([What is TXYZ.AI?](https://txyz.ai))*

Related Papers

Recommenders and Search Tools
=============================

Link to Influence Flower

Influence Flower *([What are Influence Flowers?](https://influencemap.cmlab.dev/))*

Core recommender toggle

CORE Recommender *([What is CORE?](https://core.ac.uk/services/recommender))*

* Author
* Venue
* Institution
* Topic


About arXivLabs

arXivLabs: experimental projects with community collaborators
=============================================================

arXivLabs is a framework that allows collaborators to develop and share new arXiv features directly on our website.

Both individuals and organizations that work with arXivLabs have embraced and accepted our values of openness, community, excellence, and user data privacy. arXiv is committed to these values and only works with partners that adhere to them.

Have an idea for a project that will add value for arXiv's community? [**Learn more about arXivLabs**](https://info.arxiv.org/labs/index.html).

[Which authors of this paper are endorsers?](/auth/show-endorsers/2612.23815) |
[Disable MathJax](javascript:setMathjaxCookie()) ([What is MathJax?](https://info.arxiv.org/help/mathjax.html))
