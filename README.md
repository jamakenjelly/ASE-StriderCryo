# ASE-StriderCryo

Adds a /podstrider command that puts a tamed, allow-listed dino (default: Tek Strider) into an empty cryopod the player ALREADY owns - one is never created, and if they have none the command refuses. Builds the same 'Dino' FCustomItemData payload ArkShop's cryopod code builds in production, minus the MissionTemporary flag so the pod is handed back empty and reusable after the dino is deployed. Bypasses CanCryo/BPCanCryo entirely. Targets by ray-cylinder against the dino's full body axis so large creatures can be aimed at anywhere, not just at their feet. Also contains a GlobalCryoTuning section that shortens the server-wide ~300s Buff_CryoCooldown (confirmed working; its CryoCooldownBaseDuration sub-option is inert and cannot work - see the design doc).

For ARK: Survival Evolved (ArkApi 3.56). Private backup of the confirmed-working build.

- [`release`](release): the DLL and configs as running on the servers (webhooks, passwords and tokens blanked).

## How it works
**Commands**
- `/podcheck` (chat)

## Install
Copy the files in [`release`](release) into `ShooterGame/Binaries/Win64/ArkApi/Plugins/StriderCryo/` and run `plugins.load StriderCryo` (or restart the server).

## Source code

The source code is kept private. This repo holds the release only.
