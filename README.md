# Runesmith: Norse Armor Sets

Eight new armor sets for Valheim, one for each biome from the Meadows to the Ashlands (two for the Mistlands). Every piece is a custom model fitted to the Valheim character, with its own recipe, stats and set bonus.

Made by OblitusEs. Feedback, bug reports and contact: https://discord.gg/YaQKEmCptD

## The sets

| Set | Biome | Pieces | Set bonus (helmet + chest + legs) |
|---|---|---|---|
| **Beinhamr** | Meadows | Deer Helm, Cuirass, Greaves | *Eikthyr's Swiftness*: faster movement, less stamina while running |
| **Myrkviðr** | Black Forest | Helm, Hauberk, Trousers, Bear Cloak | *Myrkviðr's Bulwark*: slightly resistant to slash and blunt, more carry weight, less stamina per attack |
| **Mýrvörðr** | Swamp | Helm, Jerkin, Leggings, Cloak | *Élivágar's Venom*: bonus to Swimming, enemies that hit you in melee are poisoned |
| **Fjallgengr** | Mountain | Helm, Coat, Leggings, Wing Cloak | *Skadi's Stride*: immune to frost and freezing, more stamina, slightly resistant to slash |
| **Vellfari** | Plains | Helm, Lamellar, Breeches | *Plains Runner*: tar protection, faster stamina regeneration, more carry weight, slightly resistant to pierce |
| **Þokufari** | Mistlands (medium) | Helm, Scale Coat, Greaves | *Mist-Farer's Stride*: bonus to Jump, cheaper jumps, a small eitr pool, slightly resistant to slash, pierce and blunt |
| **Huldr** | Mistlands (light) | Hood, Jerkin, Leggings | *Huldr's Veil*: bonuses to Knives, Bows, Crossbows and Sneak; the mist thins around you |
| **Glóðvarðr** | Ashlands | Helm, Coat, Greaves | *Ember-Warden's Wrath*: resistant to fire, more health, more damage as your health drops |

- Capes are extra pieces and do not count towards a set bonus. The Mýrvörðr Cloak keeps you dry and the Fjallgengr Wing Cloak slows your fall.
- Armor values sit between each biome's light and heavy vanilla armor. Chest and legs each cost 2% movement speed (Huldr costs none).
- Recipes use that biome's own materials, with at most four ingredients, at the biome's usual crafting station.
- Capes, kilts and hanging pieces move with the game's own cloth physics.
- Every piece can be upgraded at the Forge of Potential with its biome's armor idol, like the vanilla armor of that biome.

## Screenshots

**Beinhamr** (Meadows)

![Beinhamr](https://raw.githubusercontent.com/SinisterEthan/Runesmith/main/screenshots/Runesmith_Beinhamr.jpg)

**Myrkviðr** (Black Forest)

![Myrkviðr](https://raw.githubusercontent.com/SinisterEthan/Runesmith/main/screenshots/Runesmith_Myrkvidr.jpg)

**Mýrvörðr** (Swamp)

![Mýrvörðr](https://raw.githubusercontent.com/SinisterEthan/Runesmith/main/screenshots/Runesmith_Myrvordr.jpg)

**Fjallgengr** (Mountain)

![Fjallgengr](https://raw.githubusercontent.com/SinisterEthan/Runesmith/main/screenshots/Runesmith_Fjallgengr.jpg)

**Vellfari** (Plains)

![Vellfari](https://raw.githubusercontent.com/SinisterEthan/Runesmith/main/screenshots/Runesmith_Vellfari.jpg)

**Þokufari** (Mistlands)

![Þokufari](https://raw.githubusercontent.com/SinisterEthan/Runesmith/main/screenshots/Runesmith_Thokufari.jpg)

**Huldr** (Mistlands)

![Huldr](https://raw.githubusercontent.com/SinisterEthan/Runesmith/main/screenshots/Runesmith_Huldr.jpg)

**Glóðvarðr** (Ashlands)

![Glóðvarðr](https://raw.githubusercontent.com/SinisterEthan/Runesmith/main/screenshots/Runesmith_Glodvardr.jpg)

## Install

Install with r2modman or Thunderstore Mod Manager. Dependencies (BepInExPack Valheim and Jotunn) are installed for you.

Manual install: copy everything from the `plugins` folder of the zip into one folder under `BepInEx/plugins`. `armorbundle`, `BlackForestCuff.png` and the `fit`, `tex` and `cache` folders must stay next to `ArmorSet.dll`.

The mod must be installed on the server and on every client.

## Config

`BepInEx/config/OblitusEs.ArmorSet.cfg`. Armor values, set bonus numbers and a few look settings (texture tint, sheen, glow of the Mýrvörðr guck, cloth reach) can be changed there. Gameplay values are synced from the server.
