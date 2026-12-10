# Idam Raja 3D (ඉඩම් රජා)

A 3D Sri Lankan property-trading board game. Roll the dice, buy towns from Mannar to Port City, build houses and hotels, and collect rent.

- 3D board, tokens and dice (Three.js)
- Online rooms with a 4-letter code (when run as a claude.ai artifact), or play on one device against CPU players
- Lottery and Gama cards, Remand, mortgages and bankruptcy

Open `index.html` in a browser to play on one device.

Game By LioNKoLLA

## Online play with Firebase

1. Go to https://console.firebase.google.com, create a project, then **Build > Realtime Database > Create database**.
2. In **Rules**, paste the contents of `database.rules.json` and publish.
3. In **Project settings > Your apps**, add a Web app and copy its config.
4. Paste the values into `window.FIREBASE_CONFIG` near the bottom of `index.html` (`databaseURL` is required).
5. Host the page (for example GitHub Pages: Settings > Pages > Deploy from branch `main`).

One player taps **Create a room** and shares the 4-letter code; friends open the same page and tap **Join**. The host's browser runs the game; if a guest leaves mid-game a CPU takes over their seat.
