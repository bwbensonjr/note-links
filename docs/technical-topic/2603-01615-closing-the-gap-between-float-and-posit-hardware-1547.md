---
id: 1547
url: https://arxiv.org/abs/2603.01615
title: '[2603.01615] Closing the Gap Between Float and Posit Hardware Efficiency'
domain: arxiv.org
source_date: '2026-11-29'
tags:
- academic-paper
- ai
- mathematics
summary: The paper proposes the b-posit, a bounded variant of the posit number format
  for HPC and AI, which caps the regime field at 6 bits to simplify hardware decode-encode
  logic. The authors report that 32-bit b-posit decoders and encoders use roughly
  60-80% less power, area, or latency than standard posit hardware, and they match
  or beat IEEE 32-bit float hardware while keeping posits' more accurate and cleaner
  numerical behavior. They argue the b-posit should inform future revisions of the
  Posit Standard.
fetch_status: success
summarizer_model: global.anthropic.claude-haiku-5-5
---

# [2603.01615] Closing the Gap Between Float and Posit Hardware Efficiency

Computer Science > Hardware Architecture
========================================

**arXiv:2603.01615** (cs)

[Submitted on 2 Mar 2026]

Title:Closing the Gap Between Float and Posit Hardware Efficiency
=================================================================

Authors:[Aditya Anirudh Jonnalagadda](https://arxiv.org/search/cs?searchtype=author&query=Jonnalagadda,+A+A), [Rishi Thotli](https://arxiv.org/search/cs?searchtype=author&query=Thotli,+R), [John L. Gustafson](https://arxiv.org/search/cs?searchtype=author&query=Gustafson,+J+L)

View a PDF of the paper titled Closing the Gap Between Float and Posit Hardware Efficiency, by Aditya Anirudh Jonnalagadda and 1 other authors

[View PDF](/pdf/2603.01615)
[HTML (experimental)](https://arxiv.org/html/2603.01615v1)
> Abstract:The b-posit, or bounded posit, is a variation of the posit format designed for high performance computing (HPC) and AI applications. Unlike traditional floating-point formats (floats), posits use variable-length fields for exponent scaling and significand, providing better efficiency for the same bit width. However, this flexibility introduces high worst-case overhead in decode-encode logic, exceeding the cost of handling subnormals for floats. To address this, the b-posit restricts the regime field to a 6-bit limit, reducing variability in regime and fraction sizes. With an exponent size eS of 5 bits, the dynamic range is $2^{-192}$ to $2^{192}$ (about $10^{-58}$ to $10^{58}$) and the quire size is 800 bits, for any precision $n>12$. This constraint improves numerical properties and simplifies hardware implementation by allowing decode-encode operations with basic multiplexers. Our 32-bit b-posit decoder circuits achieve significant improvements: 79 percent less power consumption, 71 percent smaller area, and 60 percent reduced latency compared to standard posit decoders. The 32-bit b-posit encoder shows 68 percent lower power usage, 46 percent less area, and 44 percent shorter delay. The proposed b-posit hardware exhibits superior scalability with increasing bit widths, outperforming standard posit hardware at higher precisions, with even greater advantages at 64-bit. Notably, the b-posit decode-encode hardware matches or exceeds IEEE compliant 32-bit floating-point performance, offering faster and smaller area implementation, with slight increase in worst-case power due to higher speed. The b-posit hardware design provides the clean mathematical behavior and higher accuracy of posits versus IEEE floats without the power, area, or latency costs observed for the Posit Standard (2022). We believe the b-posit should influence future standard revisions.

|  |  |
| --- | --- |
| Comments: | 25 pages, 16 figures, published in Conference on Next Generation Arithmetic 2025 |
| Subjects: | Hardware Architecture (cs.AR) |
| Cite as: | [arXiv:2603.01615](https://arxiv.org/abs/2603.01615) [cs.AR] |
|  | (or  [arXiv:2603.01615v1](https://arxiv.org/abs/2603.01615v1) [cs.AR] for this version) |
|  | <https://doi.org/10.48550/arXiv.2603.01615> Focus to learn more  arXiv-issued DOI via DataCite |

Submission history
------------------

From: Aditya Anirudh Jonnalagadda [[view email](/show-email/a3f9fe4b/2603.01615)]   
 **[v1]**
Mon, 2 Mar 2026 08:44:32 UTC (896 KB)

Full-text links:

Access Paper:
-------------

View a PDF of the paper titled Closing the Gap Between Float and Posit Hardware Efficiency, by Aditya Anirudh Jonnalagadda and 1 other authors

* [View PDF](/pdf/2603.01615)
* [HTML (experimental)](https://arxiv.org/html/2603.01615v1)
* [TeX Source](/src/2603.01615)

[view license](http://arxiv.org/licenses/nonexclusive-distrib/1.0/ "Rights to this article")

### Additional Features

* [Audio Summary](/audio/2603.01615)

### Current browse context:

cs.AR

[< prev](/prevnext?id=2603.01615&function=prev&context=cs.AR "previous in cs.AR (accesskey p)")
  |   
[next >](/prevnext?id=2603.01615&function=next&context=cs.AR "next in cs.AR (accesskey n)")

[new](/list/cs.AR/new)
 | 
[recent](/list/cs.AR/recent)
 | [2026-03](/list/cs.AR/2026-03)

Change to browse by:

[cs](/abs/2603.01615?context=cs)

### References & Citations

* [SciX](https://scixplorer.org/abs/arXiv:2603.01615)
* [Google Scholar](https://scholar.google.com/scholar_lookup?arxiv_id=2603.01615)
* [Semantic Scholar](https://api.semanticscholar.org/arXiv:2603.01615)

export BibTeX citation
Loading...

BibTeX formatted citation
-------------------------

×

loading...

Data provided by:

### Bookmark

[![BibSonomy](/static/browse/0.3.4/images/icons/social/bibsonomy.png)](http://www.bibsonomy.org/BibtexHandler?requTask=upload&url=https://arxiv.org/abs/2603.01615&description=Closing the Gap Between Float and Posit Hardware Efficiency "Bookmark on BibSonomy")
[![Reddit](/static/browse/0.3.4/images/icons/social/reddit.png)](https://reddit.com/submit?url=https://arxiv.org/abs/2603.01615&title=Closing the Gap Between Float and Posit Hardware Efficiency "Bookmark on Reddit")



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

[Which authors of this paper are endorsers?](/auth/show-endorsers/2603.01615) |
[Disable MathJax](javascript:setMathjaxCookie()) ([What is MathJax?](https://info.arxiv.org/help/mathjax.html))
