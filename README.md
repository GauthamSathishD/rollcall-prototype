# Rollcall: high-fidelity prototype (Team 17)

SFWRENG 4HC3 · Fall 2026 · Design Project Milestone 4

Rollcall helps organizers of recreational pickup games see who is coming, fill a dropped spot from a saved bench of go-to players, and track who has paid.

**Team 17:** Fouzan Pasha, Hamza Nadeem, Gautham Sathish, Humna Saeed (Tutorial T02)

## Open the prototype

Live version: [`https://<your-github-username>.github.io/<repo-name>/`](https://gauthamsathishd.github.io/rollcall-prototype/)

No installation or setup is needed. It runs in any modern browser on a computer or a phone.

- **Computer:** the phone appears beside a prototype guide. Pick a task (for example, "Replace a player who dropped out") to set up its scenario, then tap through the phone. Tick "Show labels for key functions" to see the numbered labels used in our report.
- **Phone (target device):** the prototype fills the screen. Tap **Tasks** at the top right to open the guide.

## Task flows

| Flow | Task | Screens |
| --- | --- | --- |
| A | Organizer replaces a player who drops out | O1 → O4 → O5 → O6 → O7 |
| B | Player drops out and suggests a friend; backups get the offer | P1 → P2 → P3 → O8; B1 → B2 / B3 |
| C | Organizer creates a game, shares it to the group chat, keeps a bench | O1 → O2 → O3 → chat; O9 |
| D | Paid game: player records an e-Transfer, organizer confirms | P4 → P5 → O10 |

All data is sample data. Notifications, texts and chat posts are simulated, and nothing is actually sent.

## Run locally

Download `index.html` and open it in a browser. It is a single self-contained file with no dependencies.
