# Online co-op: plan (one page)

**Status: not in RC8.** The iOS game has no network play: its binary has Game Center (leaderboards, achievements) and no
match, socket or lobby code. Online co-op therefore has to be built by the runtime from nothing. It is its own project
after the RC8 release. Local co-op (extra controllers on one device) is a different thing and is part of RC8.

## What it has to do

Two phones each run the full game. Only the players' inputs travel; both games must then compute exactly the same frames.
That is "lockstep" netcode: the kind that fits a game whose whole state cannot be copied between devices every frame.

## What must be proven first (in this order; each one can end the project)

1. **The simulation is deterministic.** Same seed + same inputs on two devices give the same room after N frames. Test: the
   runtime records inputs and a per-frame hash (entity positions, HP, RNG seeds, room state) on two phones, offline, and the
   hashes are compared. Known risks: floating point differences between chips, anything timed by wall clock, uninitialised
   memory, the particle and audio systems reading the RNG.
2. **All randomness is seeded and in step.** Every RNG the game uses must advance identically; mods must be the same set, in
   the same order, with the same settings (a mod list hash is part of the handshake).
3. **Inputs can be injected.** The runtime already hooks the input-device queries (`mod-input-action`); the remote player's
   inputs have to enter through the same door as a second controller, before the game reads them.
4. **A second player can join at all.** The local co-op join path (extra controller, co-op menu) must work on iOS first.

## Approach once those hold

- **Transport:** Apple's Network.framework over the local network first (two phones on one Wi-Fi), then Game Center real-time
  matches for play over the internet (no own servers, NAT handled by Apple). Only inputs + a frame number + a state hash go
  over the wire: a few dozen bytes per frame.
- **Timing:** input delay of 2–4 frames on both sides; the game advances a frame only when both inputs for it are known
  (30 simulation frames per second, so a late packet shows as a short stall, never as different outcomes).
- **Desync detection:** both sides exchange the state hash every 30 frames; a mismatch stops the session with a report (the
  first differing value), it never tries to continue.
- **Rules of a session:** same game version, same runtime version, same mod list and settings, same save unlock state for
  item pools (or the host's unlock table is sent once at the start).

## What testing needs

Two iPhones with the same build, on one Wi-Fi, and someone to hold the second one. Nothing here can be shown on the Mac.

## First milestone (decides whether to go on)

Offline determinism: one recorded run replayed on a second phone ends with identical hashes for 10 minutes of play with
no mods, then with the default mod set. If that fails and the cause is in the game's own code, online co-op is not
possible without patching game code, which this project does not do.
