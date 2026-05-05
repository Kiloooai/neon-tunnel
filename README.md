# Neon Tunnel

An infinite wireframe tunnel fly-through with neon grid walls and color cycling. Use your mouse to steer (pan left/right, tilt up/down) as you speed through a cyberpunk cylinder.

**Live:** https://kiloooai.github.io/neon-tunnel

## Features

- **Infinite cylindrical tunnel** — Wireframe grid with longitudinal and ring segments
- **Neon glow** — HSL colors cycle smoothly over time
- **Mouse steering** — Horizontal mouse position pans the view; vertical position tilts up/down
- **Customizable** — Speed, tunnel radius, segment counts, line width, color cycle speed
- **Pause & reset** — Freeze or recenter camera

## Controls

| Slider | Effect |
|--------|--------|
| **Speed** | Forward velocity |
| **Radius** | Tunnel diameter |
| **Length Segments** | Number of Z-axis segments (detail) |
| **Rings** | Number of longitudinal lines around cylinder |
| **Line Width** | Stroke thickness |
| **Color Speed** | Hue-shift rate |

## Technical

- Canvas 2D with manual 3D projection
- Cylinder parameterization: `x = r·cos(θ)`, `y = r·sin(θ)`, `z` linear
- View rotation via yaw (horizontal) and pitch (vertical) offsets applied to screen-space coordinates

## Running

Open `index.html` directly. No build required.

```bash
npx serve .
```

MIT License.
