# Cobblemon Randomizer Wiki

Cobblemon Randomizer is a NeoForge addon for Cobblemon that turns a normal Cobblemon playthrough into a randomized Nuzlocke-style challenge.

Players begin with randomized starter choices, then use Challenge Tokens to unlock legal target Pokémon from different biomes. The Challenge Journal tracks available targets, locked targets, completed targets, failed challenges, fallen Pokémon, and overall run status.

---

## Table of Contents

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
  - [Available Targets](#available-targets)
  - [Locked Until Tomorrow](#locked-until-tomorrow)
  - [Failed Challenges](#failed-challenges)
  - [Completed Challenges](#completed-challenges)
  - [Fallen Pokémon](#fallen-pokémon)
  - [Run Status](#run-status)
- [Commands](#commands)
  - [Player Commands](#player-commands)
  - [Admin Commands](#admin-commands)
- [Configuration Options](#configuration-options)
  - [Starter Randomizer](#starter-randomizer)
  - [Restricted Pokémon Categories](#restricted-pokémon-categories)
  - [Starter IVs](#starter-ivs)
  - [Nuzlocke Death Rules Config](#nuzlocke-death-rules-config)
  - [Challenge Rules Config](#challenge-rules-config)
- [Recommended Settings](#recommended-settings)
  - [Standard Nuzlocke Experience](#standard-nuzlocke-experience)
  - [Strict Nuzlocke Experience](#strict-nuzlocke-experience)
  - [Hardcore Nuzlocke Experience](#hardcore-nuzlocke-experience)
- [Known Notes and Behaviour](#known-notes-and-behaviour)
- [Troubleshooting](#troubleshooting)
- [License and Cobblemon Notice](#license-and-cobblemon-notice)

---

## Overview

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

## Requirements

Cobblemon Randomizer is designed for:

```text
Minecraft 1.21.1
NeoForge
Cobblemon 1.7.3
```

Cobblemon is required. Cobblemon Randomizer does not include Cobblemon itself.

---

## Core Gameplay Loop

1. Start a new Cobblemon world or join a server.
2. Open the starter selection screen.
3. Choose one of the randomized starter Pokémon.
4. Receive a Challenge Journal.
5. Craft or obtain Challenge Tokens.
6. Stand in a biome and right-click a Challenge Token.
7. That biome unlocks one legal target Pokémon.
8. Check the Challenge Journal to track the unlocked target.
9. Find and battle the target Pokémon.
10. Catch the target during battle.
11. Complete the target unlock.
12. Continue unlocking targets in new biomes.
13. If one of your Pokémon faints, it becomes Nuzlocke-dead.
14. If you have no usable Pokémon remaining, the Nuzlocke run fails.

---

## Rules

### Starter Rules

When a player begins their Cobblemon journey, Cobblemon Randomizer replaces the normal starter list with randomized starter choices.

The chosen starter is the player’s first legal Pokémon.

Starter generation can be configured with:

- number of starter options
- starter level
- starter IV range
- whether baby Pokémon are allowed
- whether single-stage Pokémon are allowed
- whether legendary Pokémon are allowed
- whether mythical Pokémon are allowed
- whether Ultra Beasts are allowed
- whether Paradox Pokémon are allowed

Starter options are generated per player and saved.

---

### Challenge Token Rules

Challenge Tokens are used to unlock legal targets.

Right-click a Challenge Token while standing in a biome to unlock that biome’s target Pokémon.

Rules:

- Each biome can unlock one target.
- The biome determines the target.
- The target can be caught anywhere.
- The target must be caught during battle.
- In survival mode, a token is consumed when a new target is unlocked.
- If a target is already unlocked for that biome, using another token in the same biome will not create a second target.

---

### Catching Rules

Only available target Pokémon may be caught.

A Pokémon is legal to catch if:

- it is currently listed under Available Targets in the Challenge Journal
- it matches the unlocked species
- it is caught during battle

Direct overworld catching is blocked, even if the Pokémon is a valid target.

If the player tries to catch the wrong Pokémon, the capture is blocked.

If the player tries to catch a locked, failed, or unavailable target, the capture is blocked.

---

### Failed Target Rules

A target can fail if:

- the target Pokémon faints
- the player flees from the target battle

Depending on config, failed targets either:

- lock until the next Minecraft day, or
- fail permanently

If retries are enabled, failed targets move to the Locked Until Tomorrow section of the Challenge Journal.

If retries are disabled, failed targets move to the Failed Challenges section.

---

### Nuzlocke Death Rules

When a player-owned Pokémon faints in battle, it becomes Nuzlocke-dead.

Dead Pokémon:

- remain at 0 HP
- cannot be healed back into usability
- cannot be traded if trade blocking is enabled
- appear in the Fallen Pokémon section of the Challenge Journal
- count against the player’s run status

Dead Pokémon are not deleted. They remain in party or PC storage, but they are no longer usable for the run.

---

### Run Failure Rules

The Nuzlocke run fails when the player has no usable Pokémon remaining.

In normal worlds, run failure marks the run as failed and sends a failure message.

In Hardcore worlds, run failure triggers Minecraft’s normal Hardcore death flow.

---

## Gamemode Rules

### Survival Mode

Survival mode is the intended way to play Cobblemon Randomizer.

In survival:

- Challenge Tokens are consumed when a new target is unlocked.
- The Challenge Journal tracks the player’s run.
- Catch restrictions apply.
- Nuzlocke death rules apply.
- Failed targets follow the configured retry/permanent-failure rules.

---

### Creative Mode

Creative mode is useful for testing.

In creative:

- Challenge Tokens are not consumed.
- The token may be renamed to reflect the assigned biome target unlock.
- Core target unlock and journal tracking still work.

Creative mode is not the intended challenge experience, but it is useful for testing or server setup.

---

### Hardcore Mode

Hardcore mode adds the strictest version of the rules.

In Hardcore:

- All normal Nuzlocke rules apply.
- If the player has no usable Pokémon remaining, the Nuzlocke fails.
- Failing the Nuzlocke triggers the normal Minecraft Hardcore death flow.
- The world run ends through vanilla Hardcore behaviour.

---

### Spectator Mode

After a Hardcore Nuzlocke failure, the player may choose to spectate the world.

When the player is in spectator mode:

- Cobblemon Randomizer does not continue killing the player.
- Nuzlocke failure enforcement is skipped.
- The player can spectate normally.

---

### Multiplayer

Cobblemon Randomizer stores run data per player.

Each player has their own:

- randomized starter options
- biome target unlocks
- completed targets
- failed targets
- fallen Pokémon
- run status

Admin commands can inspect, reset, or clear another player’s run data.

---

## Items

### Challenge Token

The Challenge Token is used to unlock biome target Pokémon.

#### What it does

Right-click a Challenge Token while standing in a biome to unlock that biome’s legal target Pokémon.

The biome determines the target. The target can be caught anywhere, but only during battle.

#### How to use

1. Hold a Challenge Token.
2. Stand in the biome you want to unlock.
3. Right-click.
4. Read the chat message to see the unlocked target.
5. Open the Challenge Journal to track the target.

#### Survival behaviour

In survival mode, the token is consumed when it successfully unlocks a new target.

#### Creative behaviour

In creative mode, the token is not consumed.

#### Recipe

The Challenge Token recipe is included in the mod.

Check the Minecraft recipe book, JEI/REI if installed, or inspect the recipe JSON in the mod files.

---

### Challenge Journal

The Challenge Journal is the in-game record of the player’s Nuzlocke run.

#### What it does

The Challenge Journal tracks:

- rules
- token instructions
- run status
- available targets
- locked targets
- permanently failed targets
- completed targets
- fallen Pokémon

#### How to get it

The player receives a Challenge Journal after choosing their randomized starter.

The journal can also be crafted using the included recipe.

#### How to use

1. Hold the Challenge Journal.
2. Right-click.
3. Read the current run status and target sections.
4. Reopen the journal to refresh it.

The journal refreshes failed targets when opened, so targets that are ready to retry should move back into the correct section.

---

## Journal Sections

### Available Targets

Shows targets that can currently be caught.

These targets are legal to catch as long as they are caught during battle.

---

### Locked Until Tomorrow

Shows targets that failed today but can become available again on the next Minecraft day.

This section is used when repeated failed challenge attempts are enabled.

---

### Failed Challenges

Shows targets that failed permanently.

This section is used when repeated failed challenge attempts are disabled.

---

### Completed Challenges

Shows targets that were successfully caught.

Completed targets are no longer active targets.

---

### Fallen Pokémon

Shows Pokémon that have fainted and become Nuzlocke-dead.

These Pokémon are no longer usable in the run.

---

### Run Status

Shows a summary of the player’s current run, including:

- run state
- usable Pokémon count
- fallen Pokémon count
- available target count
- locked target count
- failed target count
- completed target count
- total target unlock count

---

## Commands

Cobblemon Randomizer uses the main command `/cobblemonrandomizer` and the shorter alias `/crandomizer`.

### Player Commands

These commands are available to normal players.

| Command | Description |
|---|---|
| `/cobblemonrandomizer challenges` | Shows your recorded biome target unlocks and each target’s current status. |
| `/crandomizer challenges` | Shortcut version of `/cobblemonrandomizer challenges`. |
| `/cobblemonrandomizer run_status` | Shows your current Nuzlocke run state, usable Pokémon count, fallen Pokémon count, and target summary. |
| `/crandomizer run_status` | Shortcut version of `/cobblemonrandomizer run_status`. |
| `/cobblemonrandomizer refresh_retries` | Checks whether any of your failed targets are ready to become available again. |
| `/crandomizer refresh_retries` | Shortcut version of `/cobblemonrandomizer refresh_retries`. |

---

### Admin Commands

These commands require operator/admin permission.

| Command | Description |
|---|---|
| `/cobblemonrandomizer challenges <player>` | Shows another player’s recorded biome target unlocks and each target’s current status. |
| `/crandomizer challenges <player>` | Shortcut version of `/cobblemonrandomizer challenges <player>`. |
| `/cobblemonrandomizer run_status <player>` | Shows another player’s Nuzlocke run state, usable Pokémon count, fallen Pokémon count, and target summary. |
| `/crandomizer run_status <player>` | Shortcut version of `/cobblemonrandomizer run_status <player>`. |
| `/cobblemonrandomizer refresh_retries <player>` | Checks whether any failed targets are ready to become available again for the selected player. |
| `/crandomizer refresh_retries <player>` | Shortcut version of `/cobblemonrandomizer refresh_retries <player>`. |
| `/cobblemonrandomizer clear_challenges` | Clears your recorded biome target unlocks. |
| `/crandomizer clear_challenges` | Shortcut version of `/cobblemonrandomizer clear_challenges`. |
| `/cobblemonrandomizer clear_challenges <player>` | Clears the selected player’s recorded biome target unlocks. |
| `/crandomizer clear_challenges <player>` | Shortcut version of `/cobblemonrandomizer clear_challenges <player>`. |
| `/cobblemonrandomizer clear_deaths` | Clears your Nuzlocke death data and removes Pokémon-level death marks from your party and PC storage. |
| `/crandomizer clear_deaths` | Shortcut version of `/cobblemonrandomizer clear_deaths`. |
| `/cobblemonrandomizer clear_deaths <player>` | Clears the selected player’s Nuzlocke death data and removes Pokémon-level death marks from their party and PC storage. |
| `/crandomizer clear_deaths <player>` | Shortcut version of `/cobblemonrandomizer clear_deaths <player>`. |
| `/cobblemonrandomizer reset_run` | Resets your run by clearing biome target unlocks, Nuzlocke death data, and Pokémon-level death marks from party and PC storage. |
| `/crandomizer reset_run` | Shortcut version of `/cobblemonrandomizer reset_run`. |
| `/cobblemonrandomizer reset_run <player>` | Resets the selected player’s run by clearing biome target unlocks, Nuzlocke death data, and Pokémon-level death marks from party and PC storage. |
| `/crandomizer reset_run <player>` | Shortcut version of `/cobblemonrandomizer reset_run <player>`. |

---

## Configuration Options

Cobblemon Randomizer generates a config file after the mod is launched. These options control starter randomization, starter stats, Nuzlocke death rules, and failed target retry behaviour.

---

### Starter Randomizer

| Config Option | Default | Description |
|---|---:|---|
| `starterSelectionSize` | `3` | Number of randomized starter choices shown to each player. Valid range: `1` to `6`. The intended Nuzlocke value is `3`. |
| `starterLevel` | `10` | Level applied to the chosen randomized starter. Valid range: `1` to `100`. Cobblemon’s normal starter level is `10`. |
| `allowBabyPokemon` | `true` | Controls whether baby Pokémon can appear as randomized starters. |
| `allowSingleStagePokemon` | `true` | Controls whether single-stage Pokémon can appear as randomized starters. |

#### `allowBabyPokemon`

| Value | Behaviour |
|---|---|
| `true` | Baby Pokémon such as Pichu, Riolu, Togepi, Munchlax, and similar baby-stage Pokémon can appear as starter options. |
| `false` | Baby Pokémon are excluded from randomized starter options. |

#### `allowSingleStagePokemon`

| Value | Behaviour |
|---|---|
| `true` | Single-stage Pokémon such as Absol, Lapras, Heracross, and similar Pokémon can appear as starter options. |
| `false` | Single-stage Pokémon are excluded from randomized starter options. |

---

### Restricted Pokémon Categories

These options control whether special restricted Pokémon categories can appear in randomized starter choices.

Challenge target unlocks always prohibit legendary, mythical, Ultra Beast, and Paradox Pokémon.

| Config Option | Default | Description |
|---|---:|---|
| `allowLegendaries` | `false` | Controls whether legendary Pokémon can appear as randomized starters. |
| `allowMythicals` | `false` | Controls whether mythical Pokémon can appear as randomized starters. |
| `allowUltraBeasts` | `false` | Controls whether Ultra Beasts can appear as randomized starters. |
| `allowParadoxPokemon` | `false` | Controls whether Paradox Pokémon can appear as randomized starters. |

#### `allowLegendaries`

| Value | Behaviour |
|---|---|
| `true` | Legendary Pokémon are allowed in randomized starter options. |
| `false` | Legendary Pokémon are excluded from randomized starter options. |

#### `allowMythicals`

| Value | Behaviour |
|---|---|
| `true` | Mythical Pokémon are allowed in randomized starter options. |
| `false` | Mythical Pokémon are excluded from randomized starter options. |

#### `allowUltraBeasts`

| Value | Behaviour |
|---|---|
| `true` | Ultra Beasts are allowed in randomized starter options. |
| `false` | Ultra Beasts are excluded from randomized starter options. |

#### `allowParadoxPokemon`

| Value | Behaviour |
|---|---|
| `true` | Paradox Pokémon are allowed in randomized starter options. |
| `false` | Paradox Pokémon are excluded from randomized starter options. |

---

### Starter IVs

| Config Option | Default | Description |
|---|---:|---|
| `starterIvMin` | `0` | Minimum IV rolled per stat for the chosen starter. Valid range: `0` to `31`. |
| `starterIvMax` | `31` | Maximum IV rolled per stat for the chosen starter. Valid range: `0` to `31`. |

Each starter IV is rolled independently between `starterIvMin` and `starterIvMax`.

Examples:

| Setting | Behaviour |
|---|---|
| `starterIvMin = 0`, `starterIvMax = 31` | Normal full-range IV rolls. |
| `starterIvMin = 15`, `starterIvMax = 31` | Each starter IV is guaranteed to be at least `15`. |
| `starterIvMin = 31`, `starterIvMax = 31` | Every starter IV is perfect. |

If `starterIvMin` is set higher than `starterIvMax`, the mod swaps the values internally so the range still works.

---

### Nuzlocke Death Rules Config

| Config Option | Default | Description |
|---|---:|---|
| `enableNuzlockeDeathRule` | `true` | Controls whether fainted player-owned Pokémon are permanently marked as unusable for the Nuzlocke run. |
| `deathMode` | `PERMANENT_FAINT` | Controls how dead Pokémon are handled. Currently, the available mode is `PERMANENT_FAINT`. |
| `onlyCountBattleFaints` | `true` | Controls whether only battle fainting triggers Nuzlocke death. |
| `announceDeathsInChat` | `true` | Controls whether Nuzlocke death and run-failure messages are sent in chat. |
| `preventDeadPokemonTrading` | `true` | Controls whether Nuzlocke-dead Pokémon are blocked from trades. |

#### `enableNuzlockeDeathRule`

| Value | Behaviour |
|---|---|
| `true` | Player-owned Pokémon that faint are marked as Nuzlocke-dead and become unusable. |
| `false` | Fainted Pokémon are not marked as Nuzlocke-dead by this mod. The Nuzlocke death system is effectively disabled. |

#### `deathMode`

| Value | Behaviour |
|---|---|
| `PERMANENT_FAINT` | Dead Pokémon remain in party or storage but are kept at `0 HP` and prevented from healing back into usability. |

#### `onlyCountBattleFaints`

| Value | Behaviour |
|---|---|
| `true` | Only Pokémon fainting during battle triggers Nuzlocke death. This is the intended normal Nuzlocke behaviour. |
| `false` | Non-battle faint events may also trigger Nuzlocke death if Cobblemon reports them through the faint event system. |

#### `announceDeathsInChat`

| Value | Behaviour |
|---|---|
| `true` | Players receive chat messages when Pokémon fall, when the run fails, when Hardcore Nuzlocke failure triggers, and when dead Pokémon trades are blocked. |
| `false` | These Nuzlocke death-related chat messages are hidden, but the underlying rules still apply. |

#### `preventDeadPokemonTrading`

| Value | Behaviour |
|---|---|
| `true` | Nuzlocke-dead Pokémon cannot be traded. |
| `false` | Nuzlocke-dead Pokémon are not blocked from trades by this mod. |

---

### Challenge Rules Config

| Config Option | Default | Description |
|---|---:|---|
| `allowRepeatedFailedChallengeAttempts` | `true` | Controls whether failed target encounters can become available again after the next Minecraft day. |

#### `allowRepeatedFailedChallengeAttempts`

| Value | Behaviour |
|---|---|
| `true` | If a target Pokémon faints or the player flees from the target battle, that target locks for the current Minecraft day and becomes available again the next Minecraft day. |
| `false` | If a target Pokémon faints or the player flees from the target battle, that biome target permanently fails and cannot be retried. |

---

## Recommended Settings

### Standard Nuzlocke Experience

Recommended for most players:

```toml
starterSelectionSize = 3
starterLevel = 10
starterIvMin = 0
starterIvMax = 31
allowBabyPokemon = true
allowSingleStagePokemon = true
allowLegendaries = false
allowMythicals = false
allowUltraBeasts = false
allowParadoxPokemon = false
enableNuzlockeDeathRule = true
onlyCountBattleFaints = true
announceDeathsInChat = true
preventDeadPokemonTrading = true
allowRepeatedFailedChallengeAttempts = true
```

---

### Strict Nuzlocke Experience

Recommended for players who want harsher rules:

```toml
allowRepeatedFailedChallengeAttempts = false
enableNuzlockeDeathRule = true
preventDeadPokemonTrading = true
```

---

### Hardcore Nuzlocke Experience

Recommended for players who want the world to end when the run fails:

```toml
enableNuzlockeDeathRule = true
onlyCountBattleFaints = true
preventDeadPokemonTrading = true
```

Then play in a Minecraft Hardcore world.

---

## Known Notes and Behaviour

- Challenge target unlocks are tied to biomes.
- The biome unlocks the target, but the target may be caught anywhere.
- Target Pokémon must be caught during battle.
- Direct overworld catching is blocked.
- Challenge target unlocks always prohibit legendary, mythical, Ultra Beast, and Paradox Pokémon.
- Starter options can allow or disallow restricted Pokémon categories through config.
- Dead Pokémon are not deleted.
- Dead Pokémon remain in party or PC storage but are kept unusable.
- The Challenge Journal refreshes when opened.
- The retry refresh command only refreshes targets that are actually ready.
- In Hardcore, Nuzlocke failure triggers vanilla Hardcore death flow.
- Spectator mode is ignored by failure enforcement so players can spectate after Hardcore failure.

---

## Troubleshooting

### The starter screen does not show randomized starters

Check that:

- Cobblemon Randomizer is installed.
- Cobblemon is installed.
- You are using the supported Minecraft, NeoForge, and Cobblemon versions.
- The player has not already chosen a starter.

---

### I cannot catch a Pokémon

Check the Challenge Journal.

You can only catch Pokémon that are listed under Available Targets.

The Pokémon must also be caught during battle.

---

### My target is locked

If the target is under Locked Until Tomorrow, wait until the next Minecraft day.

You can also run:

```text
/cobblemonrandomizer refresh_retries
```

If the target is ready, it will become available again.

---

### My target failed permanently

Permanent target failure happens when:

```toml
allowRepeatedFailedChallengeAttempts = false
```

With this setting disabled, failed targets cannot be retried.

---

### A dead Pokémon will not heal

This is intended.

Nuzlocke-dead Pokémon remain at 0 HP and cannot be healed back into usability unless an admin clears death data.

---

### I need to reset my run

Admins can run:

```text
/cobblemonrandomizer reset_run
```

or for another player:

```text
/cobblemonrandomizer reset_run <player>
```

This clears biome target unlocks, Nuzlocke death data, and Pokémon-level death marks from party and PC storage.

---

### Hardcore keeps killing me after I spectate

This should be fixed.

When the player is in spectator mode, Cobblemon Randomizer skips failure enforcement.

If this happens again, make sure you are using the latest release.

---

## License and Cobblemon Notice

Cobblemon Randomizer is All Rights Reserved.

You may download and use the compiled mod for personal gameplay through approved release pages.

You may not reupload, redistribute, fork, port, modify, or publish modified versions of this mod without permission.

Cobblemon is a separate project and is not bundled with this mod.

Cobblemon Randomizer depends on Cobblemon as an external mod and does not include Cobblemon’s jar, source code, textures, models, sounds, or other assets.

Cobblemon belongs to its respective creators.