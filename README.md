# Cephies Company

A 24-moon expansion for **Lethal Company v81**. Plan a route with your crew, bring home what you can carry and decide how much to risk on the next trip.

**[Download 0.1.90](https://github.com/cephie134-hue/Cephies-Company/releases/tag/v0.1.90)** · [Install](#install) · [What's new](#whats-new) · [Upgrade and rollback](#upgrade-and-rollback)

![Cephies Company main menu with the moon Assurance in the background](assets/cephies-company-menu.png)

## Install

Use [r2modman](https://github.com/ebkr/r2modmanPlus/releases/latest) and download **both files**. Leave them compressed.

| Download | What it installs |
| --- | --- |
| [Cephies Company profile (.r2z)](https://github.com/cephie134-hue/Cephies-Company/releases/download/v0.1.90/Cephies-Company-0.1.90.r2z) | 81 community packages and the pack settings |
| [Cephies Company Core (.zip)](https://github.com/cephie134-hue/Cephies-Company/releases/download/v0.1.90/cephie-CephiesCompanyCore-0.1.90.zip) | Custom equipment, moon balance, gameplay fixes and assets |

1. Select **Lethal Company** in r2modman. Choose **Import profile → From file**, pick the `.r2z` and give the new profile a distinct name.
2. Open the new profile. Choose **Settings → Import local mod** and select the **Core ZIP**. Profile import alone skips the custom DLLs.
3. Under **Installed**, check for **82 enabled packages** including **CephiesCompanyCore 0.1.90**. Cephies Addons is included. Installing it separately would load it twice.
4. Choose **Start modded** and try a spare save first. Everyone in the lobby should use v81 and the same two files. Leave the supplied versions in place.

GitHub's automatic source downloads contain this guide and its image. Use the two linked release downloads to play.

## What's new

- **Dine and Titan swap colonies.** Dine now closes out **White Dwarfs** (Enid 450 · Rend 500 · Dine 550). Titan now opens **The Shivers** (Titan 750 · Ascension 825 · Divide 900). Fares are unchanged. Transfers within each colony follow the new groupings: Rend to Dine is 50, and Titan to Ascension is 75.
- The White Dwarfs and Shivers colony files have been updated to match.

### Also since 0.1.88

- **Earlier encounters.** Attenuation gets earlier indoor and outdoor spawns. Fray gets busier between the opening threat and nightfall. Butlers start earlier at Enid.
- **Different enemy mixes.** Expect more Hoarding Bugs at Collateral, a slightly higher Jester chance on Iveron, and fewer Barbers with more Coil-Heads and Jesters on Ascension.
- **More salvage.** Assurance returns to 13–15 regular rolls. Collateral, Iveron, Fray, Deluge, Volition and Incineration gain scrap. Ascension and Divide favor valuable pieces that are easier to bring back.
- **Better placement.** Bunker, Storehouse, Drains and Substation can place more of the loot they roll. Items have more space on shared Storehouse hallway spots.
- **Ship and equipment fixes.** Changes cover late-join prices, saved photographs, depleted tools, Company storage, lightning during departure and sound after landing.
- **A lighter install.** The pack drops an unused icon extension. File logging stays available and the default setup avoids extra database logging and texture resizing.

Use `INFO COMPANY` at the terminal to check how much scrap you need to sell. Use `WEATHER FORECAST` to check the current destination. The full Imperium development profile has an extra network object. Use matching play profiles for ordinary multiplayer.

## Upgrade and rollback

Keep the old profile until the whole crew has tested the new one. **Already on 0.1.89?** Open that profile and use **Settings → Import local mod** with the new Core ZIP only. The profile file is unchanged. **On 0.1.88 or earlier**, import both files into a fresh profile. Everyone in the lobby needs Core 0.1.90.

Profiles share the game's saves. With the game closed, back up the full `%USERPROFILE%\AppData\LocalLow\ZeekerssRBLX\Lethal Company` folder, including companion files for photos. To roll back, select your previous profile and use the corresponding backup if needed. The [previous downloads](https://github.com/cephie134-hue/Cephies-Company/releases/tag/v0.1.89) remain available.

## Credits

Pack and original add-ons by **cephie**. r2modman downloads community mods from their original Thunderstore listings. Full credits are included with the pack.
