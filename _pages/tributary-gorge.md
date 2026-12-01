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

Here every word comes from English Wikipedia's articles about rivers. Instead of a handful of chosen words, the poem draws on the whole archive: thousands of nouns, verbs and adjectives, each appearing about as often as it does on Wikipedia. The result is deliberately unpoetic. Rivers have lengths, basins, tributaries and mouths; they flow into, rise in, and are located in. The poem shows a way of writing about rivers as measured, named and managed features of the map.

**How it works.** I collected the article text of all 31,552 English Wikipedia articles that use the river infobox (snapshot of November 30, 2026), keeping only the sentences (no infobox data, tables, lists or references). A language-analysis tool (spaCy) labeled every word's part of speech and grammatical role, which sorted it into one of Montfort's slots: nouns that begin sentences, nouns that follow "the," "of" or "into," verbs with and without objects, and adjectives. Every word used in at least five articles is included, and the poem picks each one at random, weighted by how often it appears. I removed only people's names and place names, the words "river" and "rivers," leftover formatting code, one- and two-letter fragments, and words the tool mislabeled as verbs. Every removal is listed in the [word lists spreadsheet](/tributary-gorge/tributary_gorge_wordlists.xlsx). Wikipedia text is licensed CC BY-SA 4.0.

**Energy and water use.** Building this took an estimated 0.1–1.5 kWh of electricity (about 7 to 100 phone charges) and 0.4–6 liters of water, almost all from the AI coding assistant (Claude) I used. That assumes about 35 working turns at 2.5–40 Wh per turn ([Epoch AI, 2025](https://epoch.ai/gradient-updates/how-much-energy-does-chatgpt-use)) and about 4.2 L of water per kWh ([Li et al., 2025](https://arxiv.org/abs/2304.03271)). Labeling the 7 million words took about 7 minutes of cloud computing, a few watt-hours. The poem itself runs in your browser and uses almost no energy.
