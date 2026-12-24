# Mango's Custom Mob Stats

A Minecraft datapack that replaces the game's flat, one-time mob-stat buffs with a real difficulty curve: every hostile mob gets exponentially stronger the longer a world survives, twelve mobs get fully custom abilities, and the whole thing is tunable in-game through a difficulty picker with its own "Custom" mode for typing in exact numbers.

Built and iterated entirely through live playtesting — every bug below was caught by actually loading the pack into a world, not just by reading the code.

## What it does

- **Day-based scaling, not a one-time buff.** Every mob's max health grows on a compounding curve (`health *= growth% / 100` per day, with a hard cap), so a zombie on day 50 is a very different fight than a zombie on day 1.
- **Three tiers of difficulty over time** (days 0–9 / 10–29 / 30+), each with its own armor curve — nothing at low tiers, then chainmail → iron → diamond → netherite with enchantments as mobs reach higher tiers, scaled further by which of the four modes below is active.
- **Four difficulty modes**, picked from clickable buttons the first time a player joins, or set any time after:
  - **Easy** — 103% daily growth, 800% cap
  - **Medium** (default) — 106% daily growth, 2500% cap
  - **Hard** — 110% daily growth, 6000% cap
  - **Custom** — type in your own growth % and cap %
- **Twelve mobs with custom abilities**, each gated by a cooldown and a pack-wide ability-cast cap so a crowd of mobs can't all fire at once and tank the server:
  - **Zombie** — horde call
  - **Skeleton** — throws a lingering potion-cloud volley; only the Tier 3 cloud actually carries Slowness, the rest are a dodgeable telegraph
  - **Creeper** — detonates into a cluster of outward-flung bombs instead of one blast
  - **Spider** — pounce leap attack
  - **Enderman** — short-range blink strike
  - **Witch** — self-heal and a thrown-potion heal-denial
  - **Evoker** — summons a vex swarm
  - **Ravager** — charge stun, with duration and a Hard-only Weakness debuff scaled by difficulty
  - **Piglin Brute** — berserk state
  - **Warden** — seismic slam (ground-pound AoE)
  - **Wither** — soul burst
  - **Ender Dragon** — three abilities unlocked by difficulty (one for Easy, two for Medium, all three for Hard), including a wing-gust knockback
- **OP-gated difficulty control.** Only a server operator, or the world owner in singleplayer, can change the difficulty — the old `/trigger`-based picker was removed specifically because triggers are callable by any player regardless of permissions.
- **Live rescaling.** Already-spawned mobs catch up to the current day/tier automatically; nothing requires a fresh world.

## Two builds, two very different Minecraft versions

| | `mangos_custom_datapack_1_21_2-1_21_8` | `mangos_custom_datapack_26_2` |
|---|---|---|
| Targets | Minecraft 1.21.2 – 1.21.8 | Minecraft 26.2 |
| Pack format | `pack_format: 81`, `supported_formats: 57–81` | `min_format: [107, 1]`, `max_format: 107` (new format-range schema) |
| Day tracking | Raw `time query day` | `time query gametime` ÷ 24000, because 26.2's new per-dimension clock system lets the daylight cycle run faster than real elapsed time — using the old method caused day counts (and HP) to blow out to absurd values within minutes |
| Status | Confirmed stable through extended playtesting; current release | Confirmed stable through extended playtesting; current release |

Both ship as a single `.zip` — drop the folder it contains straight into a world's `datapacks/` folder and run `/reload`.

## Bugs this project actually ran into (and how they got fixed)

A few of these are worth calling out because no amount of re-reading the code would have caught them — they only showed up once the pack was loaded into a real world and watched tick by tick.

- **The entire file silently fails to load from one bad line.** Minecraft's command parser is unforgiving about formatting — for example, more than one space before `run` in an `execute` chain (used here for visual column alignment) broke parsing and took the *whole containing file* down with it, including unrelated lines like scoreboard declarations. Root-caused from an in-game error log, then fixed pack-wide with a script that specifically avoided rewriting JSON text strings, so legitimate formatting inside chat messages wasn't touched.
- **A single `/damage` call can't target multiple entities.** `damage @a[distance=..6] 8 ... by @s` throws `Only one entity is allowed` the moment more than one player is in range. Fixed by tagging the source mob, iterating the target selector, and referencing the source back through its tag.
- **A Minecraft 26.2 game-engine change (new per-dimension "clock" system) decoupled the daylight cycle from real elapsed time**, which meant the scaling system's day counter could run far ahead of actual playtime — confirmed by testing, where a brand-new world showed absurd (2500%+) scaling within minutes. Fixed by switching the day source from the daylight-cycle query to the engine's fixed gametime counter.
- **A stat-resync bug that only showed up across repeated day-skips**: mobs compared their last-synced day against the *raw* day counter instead of an *elapsed-since-world-start* value, so after the first resync they silently stopped updating even as the actual difficulty kept climbing. Found via a custom testing tool built specifically to simulate day-skips under the new gametime system, then fixed across all 33 affected mob files.
- **Armor-equip sound spam**: mobs were re-applying their armor (and re-triggering the equip sound) on every tick a resync happened, even when the material hadn't changed. Fixed by stamping each mob with a signature of "tier + difficulty" and only touching the armor slot when that signature actually changes.
- **A Minecraft 26.2 schema change renamed an advancement predicate field** (`entity.type` → `entity."minecraft:entity_type"`) with no silent fallback — unrecognized fields are now hard errors. Confirmed against the official 26.2 snapshot notes and fixed across all three custom advancements.

## Structure

```
data/mangos_custom_datapack/
  function/
    load.mcfunction, tick.mcfunction        – entry points
    system/
      init/        – objective declarations, defaults, first-load sync
      scaling/      – exponential day-based HP growth + application
      difficulty/   – picker UI, OP-gated setters for Easy/Medium/Hard/Custom
      day/          – day tracking + "day changed" hook
    mobs/
      <mob>.mcfunction         – dispatcher: proximity gate, stat resync, ability trigger
      <mob>_apply.mcfunction   – tier/difficulty-scaled stats + armor for that mob
      <mob>_ability/           – custom ability logic (12 curated mobs only)
  advancement/     – custom progression tied to the dragon fight and warden
data/minecraft/tags/function/   – load.json / tick.json hooks
pack.mcmeta
README.md
```

Clean, comment-free release code — every mob is its own small file, so a difficulty number, a cooldown, or an ability's numbers can be tuned without reading through someone else's unrelated logic.

## Install

1. Download the `.zip` for your Minecraft version from this folder.
2. Drop its contents into your world's `datapacks/` folder.
3. Run `/reload` (or restart the world).
4. New players get a clickable difficulty picker on first join. An OP (or the singleplayer world owner) can reopen it any time or set a difficulty directly — see each build's own `README.md` for the exact commands.
