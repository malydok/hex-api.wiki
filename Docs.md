# [Hex ~~board~~ computer game](https://en.wikipedia.org/wiki/Hex_(board_game))

## Overview
- Hex is a 2-player game.
- The app consists of a front-end with the game UI and a backend for realtime communication among clients.
- The initial connection between the clients is established via a unique URL.

### Back-end
- Handles multiple game sessions in parallel.
- Generates unique session URLs.
- Syncs client states in a session.

### Front-end
- Shows a simple how-to.
- Shows initial unconnected UI consisting of:
  - "Create a game" button.
- Indicates when the second player joined and launches the game.
- Shows game UI when 2 players are connected:
  - the board (hexagons) with the current state of the game,
  - color of the player,
  - indication of the current turn,
  - total game score (if players choose to play multiple games).
- The board automatically resets after a player wins a match (after indicating who won and modyfing the game score).