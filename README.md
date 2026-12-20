# Chessly server

Accounts, live online games and Swiss tournaments. Needs Node 18+. No `npm install`, no packages.

## Run it on your computer
    node server.js
Open http://localhost:3000. Sign up. **The first account becomes the admin.**
(Or set `ADMIN_USER=yourname` to choose the admin by username.)

## Put it online (so other people can play)
1. Put this folder on GitHub.
2. Create a Web Service on Render, Railway or Fly.io from that repo. Start command: `node server.js`.
3. Add a persistent disk and set the env var `DATA_DIR` to its path (otherwise accounts vanish on every deploy).
4. Set `ADMIN_USER` to your username. Use the HTTPS link the host gives you. Logins need HTTPS.
5. Optional: point your own domain at it from the host's settings.

## Run a tournament
1. The admin logs in, opens **Play** and uses the Tournaments card: name, minutes per player, rounds, **Create**.
2. Players log in and press **Join**.
3. Admin presses **Start**. Round 1 starts at once, every player gets a game, and the next round starts 8 seconds after the last game ends.
4. Standings show in the card (win 1, draw 0.5, bye 1).

## Chat, voice messages, GIFs and friends
During an online game a chat box appears under the move list.
- **Text and emoji:** type and press Enter, or tap a quick reaction.
- **Voice messages:** tap the microphone, talk (up to 30 seconds), press Send. The browser asks for microphone permission. This needs HTTPS (or localhost).
- **GIFs:** tap GIF. To search GIFs, get a free API key from developers.giphy.com and set the env var `GIPHY_KEY`. Without it, players can still paste a GIPHY or Tenor link and press Enter.
- **Friends:** press **Add friend** in the chat. Your opponent sees Accept or Decline. Friends show on the Play page with an online dot.
- Chat is kept only while the game is on the server (about an hour after it ends). Only GIPHY and Tenor links are allowed. Players can Mute the opponent's messages.

## Files
`server.js`, `chess.js`, `package.json` and `README.md` go in the project folder. `index.html` goes in a folder named `public` next to them.

## Known limits (be honest with your players)
- One server only. Games live in memory: a restart or redeploy ends running games and can stall a running tournament.
- Data is a JSON file. Fine for hundreds of players, not for thousands (move to Postgres then).
- Chat has no profanity filter or report button, and friends cannot be removed yet.
- Missing: email, password reset, draw offers, threefold repetition, rating for online games, anti-cheat, and a ban/admin screen.
- Passwords are hashed (scrypt). Sessions are HttpOnly cookies. Login is rate-limited per IP.
