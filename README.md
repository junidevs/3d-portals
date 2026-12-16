<h1 align="center">Three Monsters</h1>

<p align="center">
  <strong>Three hand-animated 3D monsters, each living in its own little world behind a magic portal.</strong>
</p>

<p align="center">
  Pick the Dragon, the Fish King or Cactoro. The camera flies through the card into that monster's
  habitat, and the monster reacts when you hover over it or click it. Built with React Three Fiber,
  so the whole scene is plain React components on top of three.js.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-61dafb?logo=react&logoColor=black" alt="React">
  <img src="https://img.shields.io/badge/three.js-000000?logo=threedotjs&logoColor=white" alt="three.js">
  <img src="https://img.shields.io/badge/React_Three_Fiber-000000?logo=react&logoColor=white" alt="React Three Fiber">
  <img src="https://img.shields.io/badge/TypeScript-3178c6?logo=typescript&logoColor=white" alt="TypeScript">
</p>

<p align="center">
  <a href="#quick-start">Quick start</a> ·
  <a href="#what-is-inside">Features</a> ·
  <a href="#how-it-works">How it works</a>
</p>

<p align="center">
  <img src="public/screenshot.png" alt="Three Monsters: three portal cards with the Dragon, the Fish King and Cactoro" width="800">
</p>

## What is inside

- **Three monsters, three worlds.** The Dragon, the Fish King and Cactoro each have their own
  animations and their own stylised habitat.
- **Portals instead of page changes.** Every habitat is drawn inside a card with `MeshPortalMaterial`
  from `@react-three/drei`. Choosing a monster moves the camera smoothly into its world, and going
  back brings you out the same way.
- **Monsters that notice you.** Hover over a monster and it reacts; click it and the camera goes in.
- **Declarative 3D.** The scene is written as React components with
  [React Three Fiber](https://github.com/pmndrs/react-three-fiber), not as imperative three.js code.
- **TypeScript everywhere.**

## Quick start

```bash
git clone https://github.com/<your-username>/three-monsters.git
cd three-monsters
npm install
npm run dev
```

Then open http://localhost:5173.

## How it works

| Part               | What it does                                                    |
| ------------------ | --------------------------------------------------------------- |
| React Three Fiber  | Renders the three.js scene from React components                |
| `MeshPortalMaterial` | Draws each habitat inside its card, as a window into another scene |
| `@react-three/drei` | Camera controls, environment and helpers                       |
| Camera transitions | Move between the overview and a chosen monster's world         |
