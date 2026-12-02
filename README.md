# Block Nations: Brawl 3D

A standalone 3D open-world block-brawler web game built with Three.js and a flat 1990s retro Windows interface.

## Features

- **16x16 Flag Studio**: Draw custom nation flags with Brush, Flood Fill, Clear, and a live rotating 3D cube preview.
- **Open World Environment**: Explore a wide grassy map with block trees, rocks, berry bushes, swaying grass tufts, and boundary posts.
- **Solo & Multiplayer Modes**:
  - **SOLO**: Fight wild enemy commanders, raiders, and random ambush squads with configurable bot difficulty (Easy, Normal, Hard).
  - **LOCALHOST**: Sync across tabs on localhost / local servers using `BroadcastChannel` (no bots).
  - **HOST ROOM / JOIN ROOM**: Peer-to-peer multiplayer via PeerJS with custom flags and live action sync (no bots).
- **Desktop & Touch Controls**: Supports WASD/Arrow keys, mouse/keyboard punches and Dash Slam, camera rotation, and on-screen touch controls.

## Controls

- **Move**: `W A S D` or `Arrow Keys` (or virtual joystick on touch)
- **Punch**: `Left-Click`, `J`, or `Z`
- **Dash Slam**: `Space`, `Right-Click`, `K`, or `X`
- **Rotate Camera**: `Q` / `E` or `Shift + Drag` (or touch drag)