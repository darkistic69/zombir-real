DEAD HORIZON - endless first-person zombie shooter

HOW TO RUN
Browsers block the 3D model files when you double-click index.html.
Run a tiny local server from this folder instead:

  python3 -m http.server 8000

Then open http://localhost:8000 in Chrome, Edge or Firefox.
Needs an internet connection the first time (three.js loads from jsDelivr).

CONTROLS
WASD move, Shift sprint, mouse aim, hold left click to fire, R reload, Esc pause.

GAMEPLAY
Endless waves. Each wave is bigger and faster than the last. Zombies drop
ammo (green) and health (white) crates. Headshots kill instantly and score more.
Health regenerates when you are not being hit.

FILES
index.html            the game
assets/zombie_cop.glb runner zombies (running loop animation)
assets/zombie_female.glb  shambling zombies
assets/kriss.glb      KRISS Vector weapon (Draw/Shoot/Reload animations)
assets/tree.glb, tower.glb  scenery, recycled around you as you move
assets/grass.jpg      ground texture
