# Crypto Wars - multiplayer browser game (starter version)

## Requirements
- Node.js 20 or later
- Internet access once to install npm packages

## Run
1. Extract the ZIP.
2. Open a terminal inside the `crypto-wars` folder.
3. Run `npm install`.
4. Run `npm start`.
5. Open `http://localhost:3000` in your browser.

For friends on the same Wi-Fi network, share `http://YOUR-COMPUTER-LAN-IP:3000` (your firewall may need to allow Node.js). For players outside your network, deploy this Node.js app to a web host that supports WebSockets; do not expose your home computer directly to the internet.

## How to play
- Host creates a six-digit code and chooses 15, 30, 60 minutes, or Endless.
- Other players enter the code on the same server.
- Host starts; each player has 100 crypto.
- Buy miners, upgrade defenses, set a fictional game password, launch simulated attacks, block players, and run security sweeps.
- Highest wallet balance at the end wins. Refreshing or leaving loses that player's progress. Rooms are in memory and reset on server restart.

## Important notes
- All hacking is simulated game math, not real network attacks.
- Passwords are fictional game values only; never enter real passwords. No user accounts or persistent database exist.
- This is an initial playable prototype, not a production-hardened public service. The scanner upgrade is cosmetic in this version; sweeps report logs and no persistent threats are modeled.
