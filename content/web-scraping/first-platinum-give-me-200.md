---
title: "Someone Got Platinum in Give me 200 (and Pitched Me the Next Level)"
date: 2026-12-15
tags: ["web scraping", "game", "tls fingerprinting", "give me 200"]
draft: false
description: "One week after launch, a player cleared all 18 levels of Give me 200 and earned platinum. Here is how the first week went, and the level they suggested that I might build."
---

A week ago I [launched Give me 200](/web-scraping/give-me-200-scraping-game/), a scraping game with 18 levels. Today someone got **platinum**. Level 17, the boss fight, done without a browser.

I'm happy about it, and a bit proud. Mostly I wanted to see what a week of real players looks like, so here are the numbers.

---

## The first week

14 people signed up. This is where they ended up:

| Levels passed | Players |
|---|---|
| 0 | 5 |
| 1 | 2 |
| 2 | 3 |
| 3 | 2 |
| 4 | 1 |
| all 18 | 1 |

A few things I noticed:

- **Five people signed up and never passed level 0.** That is the "make a request" level. Setting up the API key and the header is already a wall for some people, and that is fine. It is why level 0 exists.
- **Most players stop between levels 1 and 3.** Level 2 is the first one where you have to say who you are (the `User-Agent`), and the game starts to feel like a real site.
- **The platinum player went through the whole game in about an hour.** From sign-up to the last flag it was around 65 minutes, and all 18 flag attempts were correct. Not a single wrong flag.

That last one tells me the levels teach what they should, but it also tells me the game has a ceiling that is too low for the best players.

---

## The next level, pitched by the winner

After the platinum, the player left me a comment with an idea for a harder level. This is it, lightly shortened:

> `/guestlist` serves a JS challenge that sets a cookie. curl can't run JS, so you need a browser once. The data sits behind an API that only wants the cookie, so you mint it once in the browser, then burst with a fast client. The kicker: bind the cookie to the minter's JA4/H2 fingerprint, so the browser and the client must impersonate the exact same build or you get rejected.

I like it a lot, because it is a small version of what a real anti-bot clearance flow does:

1. **The challenge.** A page runs JavaScript and sets a cookie. A plain HTTP client never gets it.
2. **The split.** The cookie is the expensive part, so you earn it once in a real browser. The data is cheap, so you want to fetch it with a fast client.
3. **The binding.** The server remembers the [TLS and HTTP/2 fingerprint](/web-scraping/how-i-got-into-web-scraping/) of whoever got the cookie. If the fast client looks different from the browser that minted it, the cookie is worthless.

The third step is the interesting one. "Copy the cookie into your script" stops working. Your client has to match the browser's JA4 and its HTTP/2 settings (the SETTINGS frame, the header order, the pseudo-header order), not only its headers.

I replied that I might build it, and I mean it. No promises on when.

---

## What I take from this

- A level that looks fair to me can be done in an hour by someone good. The next ones should make people think, not just type.
- The best idea for a level came from a player, not from me. If you play and something feels too easy or too broken, tell me.
- Platinum is possible. It was a theory, now someone has proved it.

Congratulations to the platinum player, you are in the Hall of fame. If you want to try, [start at level 0](https://giveme200.return1101.com/).
