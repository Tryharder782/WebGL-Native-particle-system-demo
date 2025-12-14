# WebGL Native Particle System (Demo)

A high-performance, lightweight particle system prototype built with **React Three Fiber** and native **WebGL** shaders. This project demonstrates massive visual effects (volumetric smoke and glowing embers) without using external assets—everything is legally generated or procedurally rendered in a single file.

**[Designed and Developed by Arkabaev Semetei]**

## 🎮 Live Demo
> Download the `standalone.html` file and open it in any browser. No server required!

## ✨ Features

### 1. Volumetric Smoke System ☁️
- **Technique**: GPU Instancing (`InstancedMesh`) with custom billboarding shaders.
- **Performance**: Renders hundreds of volumetric puffs with minimal draw calls.
- **Visuals**: Procedural texture generation (Canvas API) for asset-free fluffiness.
- **Physics**: Simulation of rising thermal currents and wind turbulence using vertex shader math.

### 2. Glowing Ash & Embers 🔥
- **Technique**: Native WebGL Points (`GL_POINTS`) with additive blending.
- **Visuals**: High-dynamic-range (HDR) colors to simulate intense heat.
- **Turbulence**: Curl-noise approximations in the vertex shader for chaotic, natural movement.
- **Occlusion**: Smart rendering order ensures embers glow from *within* the smoke volume.

## 🛠️ Tech Stack

- **Core**: React, Three.js
- **Renderer**: @react-three/fiber
- **Camera/Controls**: @react-three/drei
- **Bundler**: Vite (SingleFile Plugin)

## 🚀 How to Run

Since this is a standalone demo, simply opening `index.html` in your browser is enough.

If you want to modify the source:
1.  Clone the repository (Note: Source code is minimal in this release).
2.  Install dependencies: `npm install`
3.  Run dev server: `npm run dev`

## 👨‍💻 License

MIT License. Free to use for educational purposes and prototypes.
