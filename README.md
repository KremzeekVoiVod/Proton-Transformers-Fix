# Proton-Transformers-Fix
Custom Proton workaround for the Steam online crash in Transformers: Rise of the Dark Spark.
# Proton-Transformers-Fix

A custom Proton build that addresses the Steam online crash in Transformers: Rise of the Dark Spark (App ID 245760).

## The problem

The game crashes when Steam is online after receiving Steam callback 336 (FriendRichPresenceUpdate_t).

## The fix

Based on Valve Proton 11.0-3, commit e78e1232.

The patch filters callback 336 exclusively for App ID 245760.

## Installation

1. Download the archive from Releases when available.
2. Extract it into `~/.local/share/Steam/compatibilitytools.d/`.
3. Completely restart Steam.
4. Open the game's Properties and select Compatibility.
5. Select Proton-Transformers-Fix.
6. Launch the game.

## Tested

- Bazzite Linux
- NVIDIA RTX 5090
- AMD Ryzen 7 9800X3D
- Steam online mode
- Single-player gameplay

## Known issues

- The game may hang on the connecting screen when exiting. (will go back to main screen if given time 3 min for me)
- Achievements have not yet been verified.
- Windows and Steam Deck versions have not been tested with this fix.

## Source code

Based on https://github.com/ValveSoftware/Proton

The source modification is included in Transformers-Proton-Fix.patch.

## Disclaimer

This is an unofficial, experimental compatibility fix and is not affiliated with Valve or Activision.
