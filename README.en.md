<p align="right">
  <a href="https://github.com/Hokuto2024/Blood-Sandbox#readme"><img alt="简体中文" height="28" src="https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-0969DA?style=for-the-badge"></a>　<a href="https://github.com/Hokuto2024/Blood-Sandbox/blob/main/README.en.md"><img alt="English" height="28" src="https://img.shields.io/badge/English-084298?style=for-the-badge"></a>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/2ef9a3f5-b711-4875-9ffd-3626de63df75" width="100" height="102" alt="Blood game emblem">
</p>

<h1 align="center">Blood — Android APK Port</h1>

<p align="center">Port by <strong>Hokuto2024</strong></p>

## About the game

Blood is a retro first-person shooter with a taste for horror and dark humor. You play as Caleb, back from the grave and armed with a double-barreled shotgun, dynamite and a voodoo doll. Fight cultists and the undead through graveyards, a speeding train and a sinister carnival as you search for each level’s exit.

This offline Android edition adds sandbox controls to the campaign. Try stopping time, pulling enemies in front of you and firing a volley. Watch the shells hang in midair until you let time run again.

**Open the sandbox menu** by tapping **Menu** above **ALT** on the right side of the screen. The game displays menu labels in Chinese. This guide uses their English translations. Both language pages link to the same APK.

[Download Blood-Sandbox.apk (about 110 MB)](https://github.com/Hokuto2024/Blood-Sandbox/releases/download/v1.0.0-beta.1/Blood-Sandbox.apk) · [Release page](https://github.com/Hokuto2024/Blood-Sandbox/releases/tag/v1.0.0-beta.1)

## Changelog

### v1.0.0-beta.1 · December 21, 2026 · First public beta

The **Menu** button replaces **EXIT**. Select **Teleport to Exit** to face the normal exit switch, then press **USE** when you want to finish the level. The port includes destinations for 25 maps. If there’s no room to land, you stay where you are.

#### Weapons

- Toggle rapid fire, 10× explosions, multishot, homing, heavy knockback and nuclear blasts.
- Use the slider to fire 2–20 shells per volley. Explosions, homing and knockback apply to the extra shells fired with your primary attack.

#### Time and abilities

- Choose normal speed, time stop or 10% slow motion. You can move and fire while time is stopped. Suspended shells resume flight when time restarts.
- Enable invisibility, enemy markers through walls or a 2–5× movement speed multiplier.
- Aim at a floor or wall, then select **Teleport to Crosshair** to teleport near your crosshair.

#### Monsters

- Start a monster brawl or recruit monsters as allies. Select **Dismiss All Allies** to turn recruits hostile again.
- Choose 2×, 5× or 10×, then select **Duplicate Monsters** to duplicate enemies. Available space and spawn limits affect the final count.
- Summon Tchernobog, a boosted stone gargoyle or a boosted butcher. Giant and miniature modes scale monster visuals to 3× or 0.1×.
- Survive endless zombie waves with a kill counter. Clear enemies with **Clear Enemies** or try **Revive Monsters** to revive monsters whose bodies remain on the map.

#### Controls and retained features

Invulnerability, all weapons, unlimited ammo and flight through walls are included. This build uses a separate Android package name and can coexist with the earlier teleport edition.

| Control | Action |
| --- | --- |
| Tap ALT | Pull enemies in front of you. Those that don’t fit stay in place. |
| Hold ALT | Use alternate fire. |
| Tap USE | Open doors or activate switches. |
| Hold USE | Toggle flight through walls. |
| JUMP / DUCK in flight | Ascend / descend. |

#### Testing and limits

The APK passed signature and resource integrity checks. Testing on physical Android devices is still pending. Save before clearing the map, duplicating enemies or trying nuclear blasts.

- Each duplication adds up to 220 monsters. Zombie reinforcements pause at 120 enemies.
- Time stop and slow motion cap extra shells at 240 simultaneously. If the game slows down, reduce the volley size or disable zombie waves.
- **Disable All Boosts** disables ongoing boosts. Spawned monsters remain on the map. Toggle flight separately.

[Report an issue](https://github.com/Hokuto2024/Blood-Sandbox/issues) with your phone model, Android version, map number, enabled features and steps to reproduce the problem.
