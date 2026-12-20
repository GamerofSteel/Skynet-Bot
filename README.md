# SkyNet Bot

SkyNet Bot is the private Discord bot of the **SkyNet** Hypixel SkyBlock community – the community around our
[SkyNet Minecraft mod](https://github.com/GamerofSteel/Skynet).

The bot is **self-hosted, runs only on our own Discord server and is not offered to other servers**.
This repository only describes the bot. **The source code is not public.**

## Hypixel API

- **Operator:** Minecraft account **Howiebert** – the applicant of the Hypixel developer application "SkyNet Bot".
- **API key:** stored only on our own server, never shared, never part of any repository.
- **Requests:** player data is only requested when a member runs a command, for linked members on a slow schedule,
  or when an admin adds a guild to the community leaderboard by hand (one member every 2.5 seconds, at most 5 guilds
  per day). There is no automatic collection of random players.
- **Caching and limits:** all responses are cached and the bot respects Hypixel's rate limit headers.
- **Endpoints used:** SkyBlock profiles, museum and garden, guild, and the public bazaar, auctions, items, skills,
  collections and election resources.

## Features

- **Profiles:** `/profile`, `/skills`, `/dungeons`, `/slayer`, `/networth`, `/garden`, `/pets`, `/gear`,
  `/accessories`, `/attributes`, `/minions` – drawn as image cards.
- **Linking:** `/verify` links a Minecraft account to Discord, checked against the Discord link in the Hypixel profile,
  and gives community roles.
- **Market:** bazaar prices, live bazaar and crafting flips, price alerts, portfolio tracker, auction notifications.
- **Community:** SkyBlock event and mayor pings, community leaderboards, levels, tickets, suggestions and applications.
- **Party Voice:** together with the SkyNet mod, members of a Hypixel party are moved into a shared voice channel.

## Previews

| Pets | Garden | Bazaar flips |
|---|---|---|
| ![Pets](preview-pets.png) | ![Garden](preview-garden.png) | ![Bazaar flips](preview-bazaar-flips.png) |

## License

Copyright © 2026 SkyNet. All rights reserved. No permission is granted to copy, use or redistribute any part of
this project.
