# THE DETECTIVE — Multiplayer Mystery Game

A mobile-friendly, real-time party game built with Node.js, Express and Socket.IO.

## Features
- Private rooms with 4-character codes
- 2–10 players per room
- Three fictional mystery cases
- Suspect profiles, motives and evidence boards
- Players submit private accusations
- Host reveals the solution
- Correct accusations earn 3 points
- Scores persist across cases while the room stays alive
- Responsive layout for phones and desktops

## Run locally
1. Install Node.js 18 or newer.
2. In this folder run `npm install`.
3. Run `npm start`.
4. Open `http://localhost:3000` in your browser.

For friends on different devices, deploy as a Node Web Service on Render. Build command: `npm install`. Start command: `npm start`. The service must support WebSockets. Free hosting may sleep when idle; active room data is in memory and is lost if the server restarts.

## Gameplay
One player creates a room and shares the room code. Everyone else joins. The host opens a random case. All players inspect the same evidence and suspects, then privately submit an accusation. The host reveals the solution; correct detectives receive 3 points. The host can then open another case.

All cases and characters are fictional. This is a casual party-game prototype, not a persistent production service.
