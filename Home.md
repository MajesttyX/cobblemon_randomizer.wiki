# Cobblemon Randomizer Wiki

Cobblemon Randomizer is a NeoForge addon for Cobblemon that turns a normal Cobblemon playthrough into a randomized Nuzlocke-style challenge.

Players begin with randomized starter choices, then use Challenge Tokens to unlock legal target Pokémon from different biomes. The Challenge Journal tracks available targets, locked targets, completed targets, failed challenges, fallen Pokémon, and overall run status.

---

# Table of Contents

- [Overview](#overview)
- [Requirements](#requirements)
- [Core Gameplay Loop](#core-gameplay-loop)
- [Rules](#rules)
  - [Starter Rules](#starter-rules)
  - [Challenge Token Rules](#challenge-token-rules)
  - [Catching Rules](#catching-rules)
  - [Failed Target Rules](#failed-target-rules)
  - [Nuzlocke Death Rules](#nuzlocke-death-rules)
  - [Run Failure Rules](#run-failure-rules)
- [Gamemode Rules](#gamemode-rules)
  - [Survival Mode](#survival-mode)
  - [Creative Mode](#creative-mode)
  - [Hardcore Mode](#hardcore-mode)
  - [Spectator Mode](#spectator-mode)
  - [Multiplayer](#multiplayer)
- [Items](#items)
  - [Challenge Token](#challenge-token)
  - [Challenge Journal](#challenge-journal)
- [Journal Sections](#journal-sections)
- [Commands](#commands)
- [Configuration Options](#configuration-options)
  - [Starter Randomizer](#starter-randomizer)
  - [Restricted Pokémon Categories](#restricted-pokémon-categories)
  - [Starter IVs](#starter-ivs)
  - [Nuzlocke Death Rules Config](#nuzlocke-death-rules-config)
  - [Challenge Rules Config](#challenge-rules-config)
- [Recommended Settings](#recommended-settings)
- [Known Notes and Behaviour](#known-notes-and-behaviour)
- [Troubleshooting](#troubleshooting)
- [License and Cobblemon Notice](#license-and-cobblemon-notice)

---

# Overview

Cobblemon Randomizer adds a structured Nuzlocke-style ruleset to Cobblemon.

The mod introduces:

- Randomized starter choices.
- Configurable starter level and IV ranges.
- Challenge Tokens for biome-based target unlocks.
- A Challenge Journal for in-game run tracking.
- Catch restrictions based on unlocked targets.
- Battle-only target catching.
- Failed target handling.
- Nuzlocke death rules.
- Hardcore world-fail support.
- Player and admin commands.
- Config options for starter generation, retries, and death rules.

The main idea is simple:

> Each biome unlocks one legal target Pokémon. You may catch that target anywhere, but only during battle.

---

# Requirements

Cobblemon Randomizer is designed for:

```text
Minecraft 1.21.1
NeoForge
Cobblemon 1.7.3