---
layout: plain
title: "Stargazer"
permalink: /projects/stargazer/
parent: /projects/
excerpt: "I’m building Stargazer to help amateur astronomers and researchers follow the changing night sky together. I presented it at the Rubin LSST TVS meeting in Palermo."
header:
  image: stargazer/sn-after.png
---

Say I’m photographing a star from the Dolomites and it starts getting brighter just before dawn. How do I find out what happens next?

A few time zones west, someone with a telescope still has hours of darkness left. I’m building [Stargazer](https://stargazernetwork.org/) so amateur astronomers and researchers can plan observations together and take turns watching the same patch of sky.

## Two nights in April

<figure class="stargazer-pair">
  <a href="{{ '/images/stargazer/sn-before.png' | relative_url }}"><img src="{{ '/images/stargazer/sn-before.png' | relative_url }}" width="600" height="600" alt="NGC 4647 with no bright point at the centre of the frame.">3 April 2022</a>
  <a href="{{ '/images/stargazer/sn-after.png' | relative_url }}"><img src="{{ '/images/stargazer/sn-after.png' | relative_url }}" width="600" height="600" alt="A new bright point below and to the left of the core of NGC 4647.">30 April 2022</a>
  <figcaption>NGC 4647 · <a href="https://doi.org/10.26131/IRSA539">Zwicky Transient Facility at Palomar Observatory</a> via NASA/IPAC IRSA</figcaption>
</figure>

The new dot in the middle of the second photo is a supernova, [SN 2022hrs](https://stargazernetwork.org/field-b35bdb97c4f836ab4a52e40e.html). What I’d love to see is a photo for every hour in between. How quickly did it brighten? When did it peak?

That’s the kind of request a research team can make on Stargazer. Observers choose the hours they can cover and upload their images. Stargazer lines up the stars so you can compare one exposure with the next. The demo uses real images and simulated observing campaigns.

Even a tiny alignment error can make a steady star look brighter. In a [test across 354 fields](https://stargazernetwork.org/science.html#ranking), Stargazer picked up 28 of 35 known supernovae. I’m still working out how often it raises a false alarm on real images.

## Invited talk in Palermo
{: #palermo}

On 16 December 2026, I gave a demo of Stargazer at the [Rubin LSST Transients and Variable Stars (TVS) Science Collaboration](https://lsst-tvssc.github.io/) meeting. INAF’s Palermo Astronomical Observatory hosted the meeting to discuss early results from the Vera C. Rubin Observatory’s Legacy Survey of Space and Time.

You can find my talk, [*Stargazer: A Global Telescope Network Connecting Researchers and Amateur Astronomers*](https://indico.ict.inaf.it/event/3688/program), in the programme.

[Try Stargazer](https://stargazernetwork.org/) · [All projects]({{ '/projects/' | relative_url }})
