title: SDK 2013 sync, class menu fix and Valve's 64-bit server launchers
summary: v1.0.6.0 syncs with Valve's December 2026 Source SDK 2013 update, fixes getting stuck KIA after reopening the class menu, and switches dedicated servers to SteamCMD's own 64-bit launchers.

# SDK 2013 sync, class menu fix and Valve's 64-bit server launchers

2026-12-18

[v1.0.6.0](https://github.com/phit/hidden-2013/releases/tag/v1.0.6.0) brings Hidden: Rebuild up to
date with Valve's December 2026 Source SDK 2013 update, fixes a class-menu bug that could trap
marines in spectator mode, and switches dedicated servers over to SteamCMD's new official 64-bit
launchers.

## Fixes

- **Class and loadout menus:** reopening the class menu without clicking Assault or Support again
  cleared your marine class, letting you play as the Hidden but leaving you stuck KIA on a camera
  once you switched back to IRIS. Leaving the class untouched now keeps your current pick (or
  defaults to Assault if you haven't picked one yet), and leaving slots untouched in the loadout
  menu keeps your existing weapons instead of re-randomizing them.
- **Hidden's hands on spectator cameras:** entering observer mode now holsters and hides the active
  viewmodel before removing weapons, so the Hidden's hands no longer stay stuck on screen.

## Engine & Servers

- **Source SDK 2013 sync:** merged Valve's December 2026 SDK update, including upstream shared
  movement and engine-interface updates.
- **Valve's 64-bit dedicated server launchers:** SteamCMD app `244310` now ships Valve's own
  `srcds_win64.exe` and `srcds_linux64`, so our server packages no longer ship custom launchers that
  collided with SteamCMD updates. The Pterodactyl egg and Linux launch command now set
  `LD_LIBRARY_PATH` to `bin/linux64` so Valve's `srcds_linux64` finds its libraries. Existing
  Pterodactyl servers should update their startup command to match the new egg.

Because the SDK sync updates shared game code, both players and servers need v1.0.6.0 to play
together.
