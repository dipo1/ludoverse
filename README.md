# Ludoverse - 3D Ludo Game

A fully self-contained **3D Ludo game** built as a single HTML file using **Three.js (via CDN)**. This project was created for the **Nairaland Full-stack Vibe Engineering Challenge #1**.

<img src="icons/link.svg" width="20" height="20" alt=""> **Live Demo:** [http://dipo1.github.io/ludoverse](http://dipo1.github.io/ludoverse)

---

## <img src="icons/camera.svg" width="20" height="20" alt=""> Preview

![Ludoverse Screenshot](./screenshots.jpg)

---

## <img src="icons/code.svg" width="20" height="20" alt=""> Challenge Brief

This project was developed in response to the following challenge:

> Build an enjoyable **3D Ludo game** in a **single HTML file**, using **Three.js via CDN**, with clearly defined rules. Creativity, polish, performance, and unique features are strongly rewarded.

**Host:** Nairaland (Seun)

---

## <img src="icons/game.svg" width="20" height="20" alt=""> Game Features

* Fully playable **3D Ludo board** rendered with Three.js
* **Single HTML file** (no build tools, no bundlers)
* Supports:

  * 2 or 4 players
  * Local multiplayer
  * VS CPU mode
  * Single or double dice mode
* Smooth camera controls with OrbitControls
* Visual highlights for valid moves
* Pawn capture and safe zones
* Animated dice rolls
* In-game HUD and modals
* Settings for:

  * Music
  * Sound effects
  * Haptics (where supported)
  * Fast animations
* Mobile-friendly UI and touch support

---

## <img src="icons/document.svg" width="20" height="20" alt=""> Rules (In-Game)

1. Roll a **6** to move a pawn out of base.
2. Rolling a **6** grants an extra turn.
3. Landing on an opponent sends them back to base.
4. **Safe tiles** cannot be captured.
5. First player to move all **4 pawns to the center** wins.

*(Exact rules are also displayed inside the game UI.)*

---

## <img src="icons/tools.svg" width="20" height="20" alt=""> Tech Stack

* **HTML5 / CSS3 / Vanilla JavaScript**
* **Three.js** (CDN)
* Web Audio API (for music & SFX)
* No external assets or dependencies
* No backend - runs entirely in the browser

---

## <img src="icons/folder.svg" width="20" height="20" alt=""> Project Structure

```text
/
+-- index.html   # Entire game (UI, logic, 3D rendering)
```

---

## <img src="icons/launch.svg" width="20" height="20" alt=""> Running Locally

No setup required.

1. Download `index.html`
2. Open it directly in a modern browser (Chrome recommended)

> <img src="icons/warning.svg" width="20" height="20" alt=""> Some browsers may restrict audio autoplay until user interaction.

---

## <img src="icons/idea.svg" width="20" height="20" alt=""> Notable Implementation Details

* Reusable shared geometries and materials for performance
* Logical Ludo path mapping abstracted from 3D coordinates
* CPU player uses heuristic-based move scoring
* Game state fully resettable without page reload
* Adaptive camera fitting for different screen sizes

---

## <img src="icons/trophy.svg" width="20" height="20" alt=""> Submission Notes

* Developed using Git for source control
* Repository was kept private until after the deadline
* The version submitted is commit `317e27f`. Later changes are listed below
* Hosted via GitHub Pages

---

## <img src="icons/wrench.svg" width="20" height="20" alt=""> Since the Challenge (v1.5.0)

The board and the menu look the same. What changed is underneath:

| At 1280 x 860 | Before | Now |
| --- | --- | --- |
| Draw calls per frame | 149 | 23 |
| Draw calls per second on an idle board | about 8,400 | 0 |

* Render on demand.
* Everything on the board that shares a material is merged into one mesh, and so is each pawn
* The animated menu background pauses behind the board
* Leaving a game releases its WebGL context, listeners and timers
* Pawns hop from tile to tile, and pawns on one tile stand side by side
* With two players, a pawn no longer captures the other colour of its own player
* A tile with an opponent on it can be chosen by clicking the opponent, and turning the board no longer counts as a click

---

## <img src="icons/person.svg" width="20" height="20" alt=""> Author

**Dipo**

* GitHub: [https://github.com/dipo1](https://github.com/dipo1)
* Project Page: [http://dipo1.github.io/ludoverse](http://dipo1.github.io/ludoverse)

---

## <img src="icons/document.svg" width="20" height="20" alt=""> License

This project is provided for demonstration and challenge evaluation purposes. All rights reserved by the author.
