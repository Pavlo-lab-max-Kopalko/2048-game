  # 2048 classical game

  ## Overview

  This project is a clean implementation of the classic **2048 puzzle game**,
  created to demonstrate the developer's ability to **implement complex game logic**
  and **efficiently manipulate the DOM** (Document Object Model). The realization
  showcases a professional level in translating complex game rules into functional
  code, managing game state, and rendering the dynamic tile grid.

  ---

  **Live Website** (Demo) | <https://pavlo-lab-max-kopalko.github.io/2048-game/>

  ---

  ## Technologies used:

  ### Frontend & Styling

  * **Core:** HTML5, CSS3/SCSS, JavaScript (ES6+)
  * **Styling:** CSS

  ### Development Tools & Ecosystem

  * **Code Quality:** ESLint, Prettier, Stylelint, `lint-html`
  * **Package Manager:** Node.js, npm
  * **Build Tool:** Parcel
  * **Deployment:** GitHub Pages

  # Prerequisites:
    * Node.js >= 20.17.0
    * npm >= 10.8.2

  ---

  # Getting Started:

  1.  **Clone the repository:**
    ```git clone https://pavlo-lab-max-kopalko.github.io/2048-game/```
  2.  **Install dependencies:**
    ```npm install```
  3.  **Run the project locally:**
    ```npm start```
    (The application will typically open in your browser).

    ---

    ## Features

  * **Game Grid:** Standard 4x4 playing field.
  * **Tile Generation:**
    * Initial generation of starter tiles (values 2 or 4).
    * Automatic spawning of a new tile after every valid move.
  * **Core Logic (Merging):**
    * Tiles with identical values merge, and the sum is added to the total score.
    * Ensures a tile can only be merged once per single move.
  * **User Control:**
    * Keyboard controls: **Arrow keys** for tile movement.
  * **Score Tracking:**
    * Real-time score update following every move.
  * **Game State (Win/Loss):**
    * Check for the 2048 tile achievement.
    * Detection of 'Game Over' status (no remaining valid moves).
    * Display of win/loss notifications.
  * **Interface & Management:**
    * **"New Game"** / **"Restart"** button to reset the field and score.
    * Basic visualization of tiles and the game grid.
