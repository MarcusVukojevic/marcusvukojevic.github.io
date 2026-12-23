---
layout: plain
permalink: /
title: "Marcus Vukojevic"
excerpt: "AI researcher and full-stack engineer in Trento. I work on one-step graph generation and evolutionary algorithms to build diverse candidate libraries with low sampling cost."
---

Hi, I’m Marcus. I’m a PhD student in artificial intelligence at the University of Trento and a full-stack engineer. My current research combines graph generation and evolutionary algorithms to build diverse libraries of candidate designs with limited time and compute.

Away from work, I spend a lot of time in the Dolomites, play ice hockey, and take my camera out when the night sky is clear.

[Email](mailto:{{ site.author.email }}) · [Google Scholar]({{ site.author.googlescholar }}) · [GitHub](https://github.com/{{ site.author.github }}) · [LinkedIn](https://www.linkedin.com/in/{{ site.author.linkedin }}/)

<div class="home-photos">
  <figure class="portrait">
    <a href="{{ '/images/marcus-climbing.jpg' | relative_url }}"><img src="{{ '/images/marcus-climbing.jpg' | relative_url }}" alt="Marcus Vukojevic wearing a helmet and climbing harness in the Dolomites" width="958" height="949" fetchpriority="high"></a>
    <figcaption>Climbing in the Dolomites.</figcaption>
  </figure>
  <div class="photos">
    <figure>
      <a href="{{ '/images/marcus-vukojevic.jpg' | relative_url }}"><img src="{{ '/images/marcus-vukojevic.jpg' | relative_url }}" alt="Marcus Vukojevic crossing the finish line of the Dolomyths Skyrace" width="1800" height="1200" decoding="async"></a>
      <figcaption>Dolomyths Skyrace<br>My home race</figcaption>
    </figure>
    <figure>
      <a href="{{ '/images/beyond-ai/milky-way.jpg' | relative_url }}"><img src="{{ '/images/beyond-ai/milky-way.jpg' | relative_url }}" alt="The Milky Way in a dark, star-filled sky" width="1800" height="1350" decoding="async"></a>
      <figcaption>Milky Way from home</figcaption>
    </figure>
    <figure>
      <a href="{{ '/images/beyond-ai/deep-sky.jpg' | relative_url }}"><img src="{{ '/images/beyond-ai/deep-sky.jpg' | relative_url }}" alt="A spiral galaxy surrounded by a dense field of stars" width="1080" height="1774" decoding="async"></a>
      <figcaption>Deep sky</figcaption>
    </figure>
    <figure>
      <a href="{{ '/images/beyond-ai/dolomites.jpg' | relative_url }}"><img src="{{ '/images/beyond-ai/dolomites.jpg' | relative_url }}" alt="Forested valleys and rocky peaks of the Dolomites" width="1400" height="1866" decoding="async"></a>
      <figcaption>Dolomites</figcaption>
    </figure>
    <figure>
      <a href="{{ '/images/beyond-ai/hockey.jpg' | relative_url }}"><img src="{{ '/images/beyond-ai/hockey.jpg' | relative_url }}" alt="Marcus Vukojevic in a yellow and black hockey jersey" width="1200" height="1728" decoding="async"></a>
      <figcaption>On the ice</figcaption>
    </figure>
  </div>
</div>

## Research
{: #focus-title}

I work on ways to generate lots of different designs quickly and cheaply. With [Evolutionary One-Step Generators (EGO)](https://arxiv.org/abs/2610.08367), we use evolution strategies to train a small model that can propose a whole graph in one pass.

What I like about having a library of candidates is that you get to compare more ideas before spending time in the lab. In biology, you could compare fluorescent dyes for imaging living cells and pick a few to test for brightness and how long they last under the microscope. In materials discovery, you could screen potential battery electrolytes for how well they conduct ions and how stable they are, then choose which ones to make and test.

I’ve also worked on language-model factuality and compression, and on benchmarks for learning on program graphs. [More about my research]({{ '/research/' | relative_url }}).

## Recent papers

{% include plain-publications.html compact=true limit=3 %}

[All publications and abstracts]({{ '/publications/' | relative_url }})

## Projects
{: #work-title}

- [Stargazer]({{ '/projects/stargazer/' | relative_url }}) is a telescope network I’m building for amateur astronomers and researchers. The Rubin LSST Transients and Variable Stars collaboration [invited me to present it in Palermo]({{ '/projects/stargazer/#palermo' | relative_url }}).
- [Tone](https://iltone.com/) helps people translate, write, and learn Ladin. I built it with local speakers.
- [SPaRKLE](https://www.esa.int/Education/ESA_Academy_Experiments_programme/Meet_the_Team_SPaRKLE) is an ESA Space Rider experiment. I lead the software and AI work for clustering gamma-ray events.
- [Lidy](https://lidy.guide/) is a live multilingual guest assistant that hotels and other accommodations can share via QR code.

[More projects]({{ '/projects/' | relative_url }})

## Beyond AI
{: #beyond-title}

I run and climb in the Dolomites and have done a few skyrunning races. I played hockey for years in Val di Fassa and now play in Trento. On clear nights, I like photographing the Milky Way and trying to pick out a bit more of what’s up there.

[More photos and life away from work]({{ '/beyond-ai/' | relative_url }})
