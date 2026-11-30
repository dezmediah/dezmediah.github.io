---
layout: page
title: Real Responses Bot
description: a chatbot that only speaks in real public comments about data centers
permalink: /projects/real-responses-bot/
img: assets/img/real_responses_bot.jpg
importance: 3
category: creative
giscus_comments: false
---

<p><a class="btn btn-primary" href="/real-responses/">Try the bot</a></p>

The Real Responses Bot answers every message with something a person actually said at a local government meeting in the United States about data centers. Nothing is generated. Ask it a question, or ask for a list, like "give me 10 responses about rivers."

**How it works.** The quotes come from the [LocalView Public Meetings Database](https://doi.org/10.7910/DVN/NJTBEM) (Barari, Simko and Reece, 2023), which collects the YouTube captions of local government meetings. I pulled every passage from 2024–2026 meetings that mention data centers or closely related terms, restored punctuation, and split the passages into sentences. When you type a message, a small language model (multi-qa-MiniLM-L6-cos-v1) running in your browser finds the statements closest in meaning. The bot then quotes them word for word, along with the town and date of the meeting.

**Notes.** The quotes come from automatic captions, so they may contain transcription errors. Speakers' names are left out. The web version searches a sample of 10,000 statements from about 5,700 meeting passages.

**Energy use.** Building this bot took an estimated 0.07–1.1 kWh of electricity, about 5 to 75 phone charges, and roughly 0.1–4 liters of water. Most of that came from the AI coding assistant (Claude) I used to build it, and the rest from my laptop. Early prototyping is not counted. When you ask the bot something, a small model runs on your own device, so each question uses very little energy. These figures are rough estimates, since AI companies do not publish per-message energy or water use.

This is one of several small chatbot experiments trained only on the language of a specific set of texts.
