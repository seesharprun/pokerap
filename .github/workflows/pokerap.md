---
emoji: 🎤
name: Azure Services Pokérap
description: Manual test that creates an Azure services poke-rap issue
on:
  workflow_dispatch:
permissions:
  contents: read
  copilot-requests: write
safe-outputs:
  create-issue:
    title-prefix: "[Pokérap] "
    max: 1
---

# Azure services Pokéra

Generate a playful, Pokérap-style song that lists Azure services and publishes the lyrics as a GitHub issue.

## Requirements

- Create exactly one issue.
- Keep the body between 8 and 20 short lines.
- Include at least 20 distinct Azure service names.
- Keep tone fun but workplace-safe.
- End with a one-line statement that this is an upstream connectivity test.
- Include the UTC timestamp of generation in the issue body.

## Example

Here's an example Kanto-region Pokérap for one day:

```lyrics
I want to be the best
there ever was.
To beat all the rest, yeah,
that's my cause.

Electrode, Diglett, Nidoran, Mankey
Venusaur, Rattata, Fearow, Pidgey
Seaking, Jolteon, Dragonite, Gastly
Ponyta, Vaporeon, Poliwrath, Butterfree

Catch 'em, catch 'em, gotta catch 'em all,
Pokémon!

I'll search across the land,
look far and wide.
Release from my hand
the power that's inside.

Venomoth, Poliwag, Nidorino, Golduck
Ivysaur, Grimer, Victreebel, Moltres
Nidoking, Farfetch'd, Abra, Jigglypuff
Kingler, Rhyhorn, Clefable, Wigglytuff

Catch 'em, catch 'em, gotta catch 'em all,
Gotta catch 'em all, Pokémon!
```
