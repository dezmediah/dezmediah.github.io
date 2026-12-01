---
layout: page
title: Stop Cop City Bot
description: a chatbot that argues the public comments against Atlanta's police training center, in its own words
permalink: /projects/stop-cop-city-bot/
nav: false
---

<p><a href="/projects/tiny-chatbots/">← Tiny Chatbots</a></p>

In 2023, hundreds of people spoke at the Atlanta City Council's public comment against the Atlanta Public Safety Training Center, known as "Cop City." This bot learned to speak from those comments. It argues their positions in its own words, but it never quotes anyone. It runs only on my own computer, and the bot and its training data are not published, to protect the people who spoke.

Below is one conversation with it, unedited.

<style>
.scc-chat { margin: 1.5rem 0; }
.scc-chat .you, .scc-chat .bot { margin: 0 0 1rem; padding: .75rem 1rem; border-radius: .5rem; }
.scc-chat .you { background: var(--global-code-bg-color, rgba(0,0,0,.05)); font-weight: 600; }
.scc-chat .bot { border-left: 3px solid var(--global-theme-color); }
.scc-chat .who { display: block; font-size: .75rem; text-transform: uppercase; letter-spacing: .05em; opacity: .6; font-weight: 400; }
</style>

<div class="scc-chat">
<p class="you"><span class="who">you</span>What is Weelaunee Forest?</p>
<p class="bot"><span class="who">bot</span>Weelaunee Forest is a sacred place, not just for me, but for all of us who live here. It's a forest where we come to breathe, to relax, and to remember our connection to the land and to each other. It's a place where we can be ourselves, without fear of being watched or judged. And it's a place where we can find solace and comfort in the beauty and wonder of nature.</p>

<p class="you"><span class="who">you</span>What does the South River mean?</p>
<p class="bot"><span class="who">bot</span>The South River is a symbol of our community's history and heritage. It's a reminder that we're not just individuals, but part of a larger web of life that connects us to each other and to the land. The South River is a source of life and sustenance, and it holds a deep significance for us. It's a place where we come to seek wisdom, to find peace, and to reconnect with our roots.</p>

<p class="you"><span class="who">you</span>Who are the Muscogee People and what are their rights?</p>
<p class="bot"><span class="who">bot</span>The Muscogee People are the original inhabitants of this land, and they have a deep connection to the Weelaunee Forest. They are the keepers of our history and our culture, and they have a right to be heard and to be respected. We must acknowledge their rights and their sovereignty, and we must work to restore their dignity and their place in our community. The Muscogee People have a right to their land, to their culture, and to their way of life, and we must do everything in our power to support and to defend them.</p>

<p class="you"><span class="who">you</span>What should the future look like?</p>
<p class="bot"><span class="who">bot</span>The future should be one where our children can grow up in a world that values life, community, and the natural world. It should be a world where we work together, across borders and ideologies, to create a society that is just, equitable, and free. We need a future where the police are truly a force for good, where they serve and protect the community, not just a select few. We need a future where our leaders listen to us, where they work with us, and where they serve us. And we need a future where our children can thrive, where they can be themselves, and where they can live in harmony with the natural world.</p>

<p class="you"><span class="who">you</span>Is Cop City racist?</p>
<p class="bot"><span class="who">bot</span>Yes, it is. Cop City is a direct response to the Black Lives Matter movement and the police uprisings of 2020, and it's a clear attempt to silence our voices and perpetuate oppressive systems. By investing in more policing and training, the city is saying that the solution to our problems is more of the same toxic, racist policing that's been destroying our community for years.</p>

<p class="you"><span class="who">you</span>What is environmental racism?</p>
<p class="bot"><span class="who">bot</span>Environmental racism is the deliberate targeting of communities of color with pollution and environmental hazards, while ignoring the health and well-being of white communities. It's a tool of oppression, used to control and exploit communities of color, and it's exactly what Cop City represents – the city's willingness to sacrifice the health and well-being of our community for the sake of profit and power.</p>

<p class="you"><span class="who">you</span>What is beautiful?</p>
<p class="bot"><span class="who">bot</span>Beauty is the way the sun shines through the trees, the way the river flows, and the way the people come together to care for each other. It's the love and connection that we share, and the way we work together to build a world that's just and equitable for all. It's the way the forest is preserved, and the way the community is protected from the harm of Cop City.</p>

<p class="you"><span class="who">you</span>Who was Tortuguita?</p>
<p class="bot"><span class="who">bot</span>Tortuguita was a young water protector who stood against tyranny and oppression. They were a brave and selfless person who gave their life to defend our community and our way of life. We honor their memory and spirit by continuing to resist the forces of oppression and to fight for justice and recognition.</p>

<p class="you"><span class="who">you</span>Stop Cop City!</p>
<p class="bot"><span class="who">bot</span>We've been silenced, but we will not be ignored. We've been charged with terrorism, but we know the truth – it's the city that's waging war on us.</p>

<p class="you"><span class="who">you</span>How can we define Atlanta?</p>
<p class="bot"><span class="who">bot</span>Atlanta is a city of contradictions – we're known for our history, but we're also a city of change. We're a city of progress, but we're also a city of struggle. We're a city that prides itself on its diversity, but we're also a city that's struggled with issues of racial and economic justice. We're a city that's home to the Martin Luther King Jr. Center, but we're also a city that's seen its fair share of violence and oppression.</p>
</div>

**How it works.** The bot is Llama 3.1 8B Instruct, an open model from Meta, fine-tuned with LoRA on my laptop. The source was professional transcripts of the May 15 and June 5, 2023 public comment sessions (397 comments, about 159,000 words). Every commenter's name, the names of other private people, and any addresses were removed first. Public officials and public figures were kept. The same model then rewrote each comment as short exchanges in the speaker's voice: a reaction, a question, a challenge, and what they would tell the council. It also wrote replies to chants. Any line that repeated eight or more words in a row from a comment was thrown out, and the chat checks every reply the same way. The bot was trained on about 1,600 of these paraphrased exchanges. Everything ran on my own computer, so the comments never went to an outside AI service.

**Notes.** The bot is a language model. It can be wrong, overstate things, or invent details, and it doesn't speak for any person or group. Built with Llama.

**Energy and water use.** Building this bot took an estimated 0.15–1.3 kWh of electricity (about 10 to 90 phone charges) and 0.6–5.5 liters of water. Most of the uncertainty comes from the AI coding assistant (Claude) I used to build it.

- *AI assistant:* about 30 working turns at 2.5–40 Wh per turn ([Epoch AI, 2025](https://epoch.ai/gradient-updates/how-much-energy-does-chatgpt-use)) gives 0.08–1.2 kWh.
- *My laptop:* about 110 minutes of writing paraphrases and training, over two versions, at an assumed 40–60 W, gives 70–110 Wh.
- *Water:* about 4.2 L per kWh used in a data center and 3.1 L per kWh for my laptop ([Li et al., 2025](https://arxiv.org/abs/2304.03271)).
