# B_K LIVE — Private two-person video call

This is a small Node.js website with WebRTC video calling and a WebSocket signaling server. Each room accepts a maximum of two connected users.

## Run locally
1. Install Node.js 18 or newer.
2. In this folder run `npm install`
3. Run `npm start`
4. Open `http://localhost:3000` in a browser.

Camera/microphone access on other devices requires HTTPS. For internet use, deploy this whole project as a Node web service (for example, on Render) with build command `npm install` and start command `npm start`. Open the HTTPS URL on both phones. One person taps **Create private room**, shares the displayed code, and the other enters it under **Join with a code**.

## Important limitations
- The server enforces a maximum of two WebSocket connections per room.
- The room code is a join secret, not identity verification. Anyone who obtains it before the room fills could join. Share it privately.
- This starter uses a public STUN server. Some mobile networks/firewalls require a TURN relay for reliable calls; a TURN service may need to be configured in `public/app.js`.
- A normal website cannot reliably prevent screenshots, screen recording, another device filming the screen, or browser/OS capture. The page only discourages the browser context menu; it is not screenshot protection.
- Calls are peer-to-peer WebRTC media. The signaling server forwards connection setup messages, not the video stream.
- This is a starter project, not a security-audited service. Do not use it for highly sensitive conversations.
