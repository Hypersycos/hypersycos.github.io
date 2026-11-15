---
layout: post-with-contents
title: Warframe Reworks
permalink: warframe-reworks
order: 3
description: "A collection of my thoughts on [Warframe](https://www.warframe.com/)'s balance"
images: [{path: "public/images/other/Warframe Reworks.webp"}]
project_tags: {other: ["Design Analysis"]}
project_category: Game Related
---

## Intro

As someone with over 4000 hours logged in [Warframe](https://www.warframe.com/), I naturally have many opinions on the state of the game. When I take the time to formalise them, I put them here. While I obviously think it'd be great if they do get picked up, this is mainly a design exercise for me.

If you're already familiar with Warframe, scroll on down to the [Reworks](#reworks) section. Otherwise below is a short summary of the game and relevant concepts.

## "What is Warframe?" in a Nutshell

Warframe is a third-person class-based looter-shooter. Over its 13 years of updates the game has unsurprisingly experienced significant amounts of power creep.

In its infancy gameplay was generally slower, more measured and much more lethal. In contrast modern Warframe is known for its fast pace and high mobility, with players able to blitz through entire rooms of enemies in seconds while being completely self-sufficient.

Some would argue that nowadays the biggest hurdle to an experienced player doing solo level-cap content isn't the difficulty, but the time required for a mission's level to scale to it!

As the game developed some frames have stood the test of time, and many have also been reworked. However, there's still a few left that stick out, either due to clunkiness or not keeping up with the modern game flow. There are also frames that are fine power-wise, but have one or more abilities which are essentially dead weight. These categories are what I consider the most deserving of reworks, and they're what I focus on.

### Key Concepts

#### Warframes
Every Warframe has 4 innate stats:
- **Health:** your fail-state - if you have 0hp then you die
- **Armor:** a damage reduction applied to your Health (not Shields), with every 300 points of armor adding another multiple of your health to your effective hit points
- **Shields:** hit-points that
  - naturally regenerate after not taking damage for a period of time
  - have an innate 50% damage reduction
  - provide a brief invulnerability upon breaking (0.3s to 2.5s, depending on capacity)
- **Energy:** your mana pool. Most abilities cost energy - and without enough you're unable to cast them

Every warframe also has 4 abilities and a passive. Each ability can have an Augment mod installed, which modifies its effects.

#### Modding

Every Warframe can have up to 8 mods and two arcanes installed. These can be simple stat increases, such as +100% health or +45% ability range, ability augments or more complicated effects.

#### Primes

Every warframe is given a "Primed" upgrade a few years after its release. These upgrades are only stat upgrades, the functionality is the same between variants.

## Reworks

{% for rework in site.warframe_reworks %}
  <h3><a href="{{ rework.url }}">{{ rework.title }}</a></h3>
  <span class="post-date">{{ rework.date | date_to_string }}</span>
{% endfor %}