# Beacon Bay

An original multiplayer quiz board game for one to four players. One device hosts the board (mirror it to a TV); everyone else joins on a phone with a link, QR code or four-letter code. No accounts and no build step.

## Host it with GitHub Pages
Settings > Pages > Deploy from a branch > `main`, `/ (root)` > Save.

## Files
- `index.html`: the whole game
- `questions.js`: the questions. Add a line to any list: `Question|right answer|wrong|wrong|wrong`
- `peerjs.min.js`, `qrcode.js`: PeerJS 1.5.4 and qrcode-generator 1.4.4, both MIT licensed

## How devices connect
The host's browser runs the game. Phones connect to it directly over WebRTC. The free public PeerJS service introduces the devices, so everyone needs internet access to join. Being on the same Wi-Fi is most reliable. Keep the host's screen awake.
