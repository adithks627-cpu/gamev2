# OPERATION ZERO
**ENTER THE BATTLE. CONTROL THE OUTCOME.**

Browser tactical FPS (Three.js + Node.js). Built in phases.

## Run
Requires Node.js 16+.

    cd operation-zero
    npm install      # needed for online multiplayer (socket.io)
    npm start
    # open http://localhost:3000

Needs internet on first load (Three.js and fonts load from CDNs).

## Status (honest)
| Phase | Scope | Status |
|---|---|---|
| 1 | Loading screen, 3D animated menu, Agents, Arsenal stats, Settings (saved), Profile, crosshair editor, menu audio | **Done** |
| 2 | 3D player, movement, shooting, recoil, weapons | Pending |
| 3 | First map + bot AI | Pending |
| 4 | Rounds, teams, bomb plant/defuse | Pending |
| 5 | Socket.IO server, matchmaking, rooms, reconnection | Pending |
| 6 | XP, missions, skins, history, leaderboards | Pending |
| 7 | Polish, audio assets, optimization | Pending |

Buttons for unbuilt features show a toast naming their phase and do nothing else. Multiplayer will use a real server; no fake players.

## Structure
    server/   Node backend (static host now; Socket.IO in Phase 5)
    client/   index.html, css/, js/ (data, state, audio, scene, ui, main), assets/

## Update: playable build
- **Playable now:** first-person movement, jump/crouch/walk, 4 weapons (keys 1-4: Viper-9, AR-47, Longshot, Thunder) with recoil, spread, reload, headshots, hit markers, kill feed, HUD, one arena map, 1 player vs 5 bots (4 difficulties) with rounds, and a shooting range.
- **Online (beta):** Socket.IO rooms (create / join by code / quick match), live positions, team balance, kills, scoreboard (Tab), respawn, reconnection (same tab, 30s). Hit detection is client-reported, so it is cheat-able.
- **Not built:** bomb plant/defuse, teammate bots, the other two maps, 3D weapon models/reload animations, footsteps/music, skins, missions, achievements, leaderboards, spectator mode, key rebinding, FPS limit.
- Test online with two browser tabs on http://localhost:3000.
