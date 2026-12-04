# Pick Together

Pick Together is a timed browser puzzle game. Drag a rectangle over numbered apples with your mouse or finger. If the numbers add up to exactly 10, the apples disappear and you earn points. Make consecutive matches quickly to build a combo.

## Features

- Play alone or share a room code with friends and compete on the same board.
- Choose a board difficulty and round length in the lobby.
- See scores and board updates in real time over Socket.IO.

## Run locally

With Node.js and npm:

```bash
npm ci
node server.js
```

Open [http://localhost:3000](http://localhost:3000). Create a room and start a solo round, or open a second browser window and join with the room code. Set the `PORT` environment variable to use a different port.

The Express server serves the HTML, CSS, and JavaScript in `public/` and manages room state with Socket.IO.
