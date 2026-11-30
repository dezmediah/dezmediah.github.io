---
layout: page
title: Tiny Chatbots
description: chatbots built on culturally specific datasets
permalink: /projects/real-responses-bot/
img: assets/img/real_responses_bot.jpg
importance: 3
category: creative
giscus_comments: false
---

I have been exploring building chatbots on culturally specific datasets, as a way to interact with archives. See below for my experiments so far.

## Data Center Talk Bot

<p><a class="btn btn-primary" href="/real-responses/">Try the bot</a></p>

The Data Center Talk Bot answers every message with something a person actually said at a local government meeting in the United States about data centers. Nothing is generated. Ask it a question, or ask for a list, like "give me 10 responses about rivers."

**How it works.** The quotes come from the [LocalView Public Meetings Database](https://doi.org/10.7910/DVN/NJTBEM) (Barari, Simko and Reece, 2023), which collects the YouTube captions of local government meetings. I pulled every passage from 2024–2026 meetings that mention data centers or closely related terms, restored punctuation, and split the passages into sentences. When you type a message, a small language model (multi-qa-MiniLM-L6-cos-v1) running in your browser finds the statements closest in meaning. The bot then quotes them word for word, along with the town and date of the meeting.

**Notes.** The quotes come from automatic captions, so they may contain transcription errors. Speakers' names are left out. The web version searches a sample of 10,000 statements from about 5,700 meeting passages.

**Energy and water use.** Building this bot took an estimated 0.15–2.2 kWh of electricity (about 10 to 150 phone charges) and 0.6–9 liters of water. Early prototyping is not counted. Almost all of it came from the AI coding assistant (Claude) I used to build it, which is the hardest part to pin down because AI companies do not publish per-message figures. All the numbers here are estimates.

- *AI assistant:* about 55 working turns. Each turn re-reads a long conversation, and [Epoch AI (2025)](https://epoch.ai/gradient-updates/how-much-energy-does-chatgpt-use) estimates about 2.5 Wh for a chatbot reply to a 10,000-token input and almost 40 Wh for a 100,000-token input. Using 2.5–40 Wh per turn gives 0.14–2.2 kWh.
- *My laptop:* about 26 minutes of processing (adding punctuation and computing sentence meanings), at an assumed 40–60 W, gives 16–26 Wh.
- *Water:* [Li et al., "Making AI Less Thirsty" (2025)](https://arxiv.org/abs/2304.03271) give U.S. averages of 0.55 L/kWh for data center cooling, a PUE of 1.17, and 3.14 L/kWh for generating the electricity. That works out to about 4.2 L for each kWh used in a data center, and 3.1 L/kWh for my laptop.

When you ask the bot something, a small model runs on your own device, so each question uses very little energy.
