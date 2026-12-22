# ACE COMBAT 8: WINGS OF THEVE - Better Enemy AI Pilots Mod

Makes enemy pilots in ACE COMBAT 8: WINGS OF THEVE (Steam) fly and fight harder, with an in-game menu to choose how much.

This is an unofficial update of [Ace Pilots 0.1.0 by michael319 (Mike-0000)](https://github.com/Mike-0000/ac8-mods). A game update made the native part of the original switch itself off. This version has the addresses for **Steam build 27079173**, so it works again. No features were added or removed. It is not made or supported by the original author.

**Offline single player only.**

## Requirements

- ACE COMBAT 8 on Steam, build 27079173
- UE4SS, which the Full download includes

## Install

| Your setup | Download |
| --- | --- |
| No UE4SS yet | [`AcePilots-Unofficial-27079173-Full.zip`](https://github.com/OswaldLoh/ace-pilots-unofficial/releases/latest/download/AcePilots-Unofficial-27079173-Full.zip): the mod, UE4SS and the offline launch file |
| Already have UE4SS, AC8 Tweaks (frame generation) or another mod that includes UE4SS | [`AcePilots-Unofficial-27079173-ModOnly.zip`](https://github.com/OswaldLoh/ace-pilots-unofficial/releases/latest/download/AcePilots-Unofficial-27079173-ModOnly.zip): only the mod |

No mod manager is needed.

> **Do not install the Full zip over an existing UE4SS or AC8 Tweaks setup.** A second loader file (`dwmapi.dll`) can stop those mods from working.

### Full

1. Close the game. In Steam, right-click ACE COMBAT 8 > Manage > Browse local files.
2. Copy the `Game` and `EasyAntiCheat` folders from the zip into that folder. Merge if Windows asks. No game file is replaced.
3. In Steam, open Properties > General > Launch Options and paste this whole line:

   ```
   cmd /d /c "set EOS_USE_ANTICHEATCLIENTNULL=1&& %command% -anticheat_settings=AC8_Offline.json"
   ```
4. Start the game from Steam and play offline single player.

To go back online, clear the launch option and delete `Game\Binaries\Win64\dwmapi.dll`.

### ModOnly

1. Close the game.
2. Copy the `AcePilotsMod` folder into `Game\Binaries\Win64\ue4ss\Mods\`. Replace the files if you have the original version. Your `acepilots.ini` settings are kept.
3. Start the game the way you normally do for mods.

### Uninstall

Delete `Game\Binaries\Win64\ue4ss\Mods\AcePilotsMod`. If you used the Full zip and have no other UE4SS mods, also clear the launch option and delete `Game\Binaries\Win64\dwmapi.dll`, `Game\Binaries\Win64\ue4ss` and `EasyAntiCheat\AC8_Offline.json`.

## Controls

| Key | Action |
| --- | --- |
| F6 | Open or close the menu (mouse, arrow keys or gamepad) |
| F8 | Step through the presets: Off, All rank 5, Boosted 2, Boosted 3, Boosted 4, MAX |

Choosing a preset replaces your custom skill, aircraft and aggression values.

## Main settings

Change these in the menu or in `acepilots.ini`, which the mod creates on first start. Edits to the file are picked up within a second.

| Menu name | `acepilots.ini` | Range | What it does |
| --- | --- | --- | --- |
| Pilot rank | `ForceRank` | 0 to 5 | Rank of every enemy pilot; 0 lets the game decide, 5 is a named ace |
| Agility | `Agility` | 1 to 3 | Multiplies enemy turn rates and acceleration; above 2 they may overshoot |
| Missiles in the air | `Missiles` | 2 to 8 | Missiles each enemy can have flying at once |
| G tolerance | `BlackoutBonus` | 0 to 10 | Extra seconds of hard turning before a blackout |
| No attack queue | `IgnoreAttackQueue` | 0 or 1 | Enemies attack without waiting for a turn |
| Aircraft only | `AirOnly` | 0 or 1 | 0 also raises ground and sea units |
| Include allies | `IncludeAllies` | 0 or 1 | 1 also changes your own side |
| Manoeuvre odds change on | `FromDifficulty` | 1 to 5 | Lowest difficulty where manoeuvre odds change; 4 is Elite, 5 is Ace |
| Script bias | `ScriptBias` | 0 to 100 | Chance that a fighter type gets a harder behaviour script |

Without an `acepilots.ini`, the mod starts on the "All rank 5" preset.

## Check that it works

`acepilots.log` in the `AcePilotsMod` folder should contain:

```
installed: rank weight lookup hooked
installed: plane flight values hooked in 15 plane classes
```

If it says the code differs from build 27079173, the game has been updated again. The native part then stays off, but pilot rank and the aggression switches still work.

The mod and the bundled UE4SS version were tested together in one 39-minute offline session on build 27079173. That session used a different offline launcher, so the Full zip's launch option, which comes from the original mod, has **not** been retested on this build.

## Build from source

Only `acepilots_hook.dll` is compiled. In an x64 Visual Studio developer prompt, from the `src` folder:

```
cl /O2 /W4 /EHsc /MT /LD acepilots_hook.cpp /link user32.lib gdi32.lib
```

Compared with the original source, only the build-specific addresses, one byte signature and the build number in messages changed.

## Repository layout

- `AcePilotsMod`: the mod
- `runtime`: unmodified UE4SS and the offline launch file, as shipped in the Full zip
- `src`: source of `acepilots_hook.dll`

## Credits and licence

- Original mod by michael319 (Mike-0000), MIT licence, see [LICENSE](LICENSE).
- [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS) v3.0.1-1152-ge3ba1016 by the UE4SS-RE team, MIT licence, bundled unmodified from the [official build](https://github.com/UE4SS-RE/RE-UE4SS/releases/tag/experimental).
- Offline launch method first published with "FOV Change" by 4598llj.

UE4SS keeps its own licence in `runtime/Game/Binaries/Win64/ue4ss/LICENSE`. Not affiliated with Bandai Namco.
