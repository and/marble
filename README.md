# Marble

A browser prototype of kanche (golli gundu), the Indian marbles game.

Open `index.html` in a browser. Drag back from the blue marble and let go to flick it at the marbles in the chalk ring.

## What's in it

- One self-contained `index.html`, no build step and no libraries.
- Glass marbles drawn by a ray-traced WebGL fragment shader: reflection, refraction, a cat's-eye swirl that turns as the marble rolls, soft shadows and a caustic spot.
- A small 2D physics loop at 480 Hz: mass-based elastic collisions, rolling friction, rolling without slipping.
- A synthesised marble click on collisions (Web Audio).

## Known simplifications

- Flat ground, no hole, no side spin or hopping.
- Invisible walls keep marbles on screen.
- `bounce` and `grip` are fixed in the `Component` constructor.
