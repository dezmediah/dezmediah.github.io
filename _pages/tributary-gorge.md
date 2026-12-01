---
layout: page
title: Tributary Gorge
description: a generative poem in the words Wikipedia uses for rivers
permalink: /projects/tributary-gorge/
nav: false
---

<p><a href="/projects/tiny-chatbots/">← Tiny Chatbots</a></p>

<p><a class="btn btn-primary" href="/tributary-gorge/">Read the poem</a></p>

*Tributary Gorge* is a remix of Nick Montfort's [*Taroko Gorge*](https://nickm.com/taroko_gorge/) (2009), a short program that writes a nature poem that never ends. Montfort released it so others could remix it, and many writers have, each keeping his program and swapping in their own words.

Here every word comes from how English Wikipedia describes rivers: as tributaries, watersheds, dams and drainage basins that drain, empty into, and discharge into one another. Lines like "Dams pass through the mouths" and "designate the navigable hydroelectric tidal —" show a way of talking about rivers as measured, named and managed resources.

**How it works.** I compared 994 random Wikipedia articles about rivers (those using the river infobox) with 1,000 random Wikipedia articles on any topic, and ranked words by how much more often they appear in the river articles (log-likelihood keyness). I picked words from the top of that list by hand and placed them into Montfort's word lists by part of speech, keeping his code and timing. The word counts are in [vocabulary.csv](/tributary-gorge/vocabulary.csv). Wikipedia text is licensed CC BY-SA 4.0.

**Energy and water use.** Building this took an estimated 12–200 Wh of electricity (about 1 to 13 phone charges) and 0.05–0.8 liters of water, almost all from the AI coding assistant (Claude) I used. That assumes about 5 working turns at 2.5–40 Wh per turn ([Epoch AI, 2025](https://epoch.ai/gradient-updates/how-much-energy-does-chatgpt-use)) and about 4.2 L of water per kWh ([Li et al., 2025](https://arxiv.org/abs/2304.03271)). The poem itself runs in your browser and uses almost no energy.
