# particles
# Interactive 3D Particle System with Hand Tracking

An interactive WebGL experience that uses real-time hand gesture recognition to control a 3D particle system. Built with **Three.js** for rendering and **MediaPipe Hands** for gesture detection — no controllers needed, just your webcam.

## Features

- 🌐 **5,000 dynamically animated particles** rendered in real time
- ✋ **Gesture-based shape morphing** — finger count switches between 5 templates:
  - ✊ 0–1 finger → Sphere
  - ✌️ 2 fingers → Heart
  - 🤟 3 fingers → Flower
  - 🖖 4 fingers → Saturn
  - 🖐️ 5 fingers → Fireworks
- 🤏 **Pinch-to-scale** — distance between thumb and index finger controls particle spread
- 🖐️ **Hand-tracked positioning** — moving your hand shifts the entire particle system in 3D space
- 🎨 **Dynamic color shifting** based on particle position and time
- ✨ **Smooth interpolation (lerp)** for fluid, natural transitions between shapes

## Tech Stack

- [Three.js](https://threejs.org/) — 3D rendering (r128)
- [MediaPipe Hands](https://google.github.io/mediapipe/solutions/hands.html) — real-time hand landmark detection
- Vanilla JavaScript, HTML5, CSS3

## How to Run

1. Clone the repo
2. Serve `particles.html` via a local server (webcam access requires a secure context):
```bash
   python -m http.server 8000
```
3. Open `http://localhost:8000/particles.html` in Chrome or Edge
4. Allow camera access and start gesturing!

## Demo

*(Add a screenshot or GIF of the particle system in action here)*
