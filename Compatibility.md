# Compatibility

RPG Animations works without optional animation, backpack or rendering mods. Optional integrations do not require you to install the entire list below.

## Minecraft 26.3

These are the project's recorded compatibility targets. Coverage varies by feature and setup; this is not a guarantee for every combination or shader pack.

| Mod | Version |
|---|---|
| Punchy! | 2.8f-hotfix |
| Better Combat | 3.2.2+26.3 |
| First-person Model | 2.7.3 |
| Not Enough Animations | 1.12.6 |
| Sodium | 0.9.2 |
| Iris | 1.11.7 |
| Sophisticated Backpacks | 3.26.13.2209 |
| Traveler's Backpack | 11.4.2 |

## Minecraft 1.21.1

The following exact versions were used in the combined 1.21.1 test profile.

| Mod | Tested version |
|---|---|
| Better Combat | 2.4.0+1.21.1-neoforge |
| Cloth Config API | 15.0.140+neoforge |
| Sophisticated Backpacks | 1.21.1-3.26.12.2208 |
| playerAnimator | 2.0.4+1.21.1-forge |
| Sophisticated Core | 1.21.1-1.5.14.2413 |
| Traveler's Backpack | 1.21.1-10.1.39 |
| Sodium | mc1.21.1-0.6.13-neoforge |
| First-person Model | 2.7.3 |
| Not Enough Animations | 1.12.6 |
| Iris Shaders | 1.8.12+1.21.1-neoforge |

Version-specific coverage is listed separately. The Punchy profile below applies to the recorded 26.3 target.

## Punchy and Better Combat

Start with `AUTO` action priority. RPG Animations yields overlapping actions while leaving its other animations available. Punchy's automatic profile concerns first-person overlap; RPG third-person poses remain available. Better Combat handoff also considers active attacks.

Automatic priority does not read every Punchy internal setting or resource-pack mapping. Use per-action overrides if your setup differs. See [Configuration](Configuration).

## First-person Model

Compatibility handling temporarily yields body or hand presentation where needed, including during the wake-up intro. The mod does not rewrite First-person Model's saved settings.

## Backpacks

Sophisticated Backpacks and Traveler's Backpack have equipment gestures and supported screen previews. Previews still require explicit sharing consent. Install each backpack mod's own required dependencies.

## Other integrations

The source includes handling for selected ragdoll, carrying, corpse and seat situations to avoid competing player poses. This does not mean every version of those mods has been runtime-tested. Report an exact mod version and reproduction steps when requesting support.

## Reporting a conflict

Include both mod versions, your per-action priority setting and whether the problem affects first person, observers or both. If possible, compare the same action with RPG Animations alone in a disposable test instance.
