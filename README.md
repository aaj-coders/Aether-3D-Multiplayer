# AETHER — Isle of Echoes

A cinematic, mobile-friendly 3D exploration game made with Three.js. The game runs in the browser and is designed for GitHub Pages.

## Play
1. Open the GitHub Pages URL.
2. Choose **Explore Solo** for offline play, or **Create Room** to host a multiplayer session.
3. Share the invite link or full room code with a friend. They choose **Join** and enter the code.
4. Explore the island and collect the eight echo shards to awaken the sanctuary beacon.

## Controls
- Desktop: `W A S D` / arrow keys to move, `Shift` to sprint, `Space` to jump, drag the scene to look around.
- Touch: left virtual stick to move, drag the scene to look, RUN and JUMP buttons.

## Technology
- Three.js / WebGL for the 3D scene, physically based materials, procedural world geometry, lighting, fog and shadows.
- PeerJS + WebRTC data channels for peer-to-peer multiplayer. One player hosts a room; other players connect directly to that host. PeerJS Cloud provides signaling; gameplay data is sent peer-to-peer.
- Static hosting: no game server is required for GitHub Pages.

## Notes
This is a small-room cooperative prototype, not a competitive authoritative server. The room host coordinates shard collection and player snapshots. A small number of players is recommended for smooth performance. Some restrictive NATs or firewalls may prevent certain WebRTC peer connections. Three.js and PeerJS are loaded from public CDNs, so an internet connection is required to load the game.
