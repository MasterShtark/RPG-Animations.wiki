# Compatibility

RPG Animations works without optional animation, backpack or rendering mods. Optional integrations do not require you to install the entire list below.

## Version references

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
