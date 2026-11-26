# Haybale Rush

An interactive 3D WebGL game developed with vanilla JavaScript and the WebCGF framework. Players control a horse-drawn wagon across a procedurally generated terrain, gathering scattered hay bales and delivering them to a barn drop zone against a depleting health timer.

This project was developed for the Computer Graphics (*Computação Gráfica*) course at the Faculty of Engineering of the University of Porto (FEUP).

---

## Showcase

### Scene Overview
Wide view of the heightmapped landscape, dynamic sky dome, and procedurally placed flora.
![Scene Overview](screenshots/project-t06g01-1.png)

### Terrain and Flora
Close-up of terrain elevation variation, textured pathways, and procedural flowers.
![Flora Details](screenshots/project-t06g01-2.png)

### Player Vehicle
Detailed 3D horse-drawn wagon model with independent wheel rotation and custom materials.
![Wagon Close-Up](screenshots/project-t06g01-3.png)

### Shader Animations
Wind simulation applied to instanced grass blades alongside pulsing waypoint markers.
![Shader Animations](screenshots/project-t06g01-4.gif)

### Gameplay Demonstration
A recorded playthrough covering wagon driving physics, bale pickups, and drop zone scoring is available:
* [Watch Gameplay Demonstration (demo.mp4)](screenshots/demo.mp4)

---

## Features

### Vehicle Physics and Terrain Alignment
* **Kinematics:** Realistic wagon movement including acceleration, friction deceleration, braking, reverse motion, and steering dampening.
* **Synchronized Wheels:** Wheel rotation speed dynamically scales with wagon velocity.
* **Dynamic Surface Orientation:** The wagon samples terrain elevation at multiple offsets (front, back, left, right) around its footprint to compute real-time pitch and roll angles, ensuring smooth movement over hills and slopes.
* **Collision Detection:** Bounding-sphere collision handling with impulse bounce-back against rock clusters and barn structures.

### Procedural World and Graphics
* **Heightmapped Terrain:** A 128x128 subdivided plane displaced directly on the GPU via a GLSL vertex shader using trigonometric elevation harmonics and noise masks.
* **Multitexture Splatting:** Seamless blending between live grass, dried ground, and trail textures driven by noise maps.
* **Wind-Blown Grass Field:** Thousands of individual grass blades rendered with custom GLSL vertex shaders that calculate wind sway according to world position, time, and blade height.
* **Procedural Vegetation:** Randomized flower generation (varying stem heights, petal counts, and colors) and rock fields clustered according to noise maps.
* **Atmospheric Sky Dome:** Inverted sky sphere featuring an animated cloud layer with UV texture offset shaders and a procedural sun disc.

### Gameplay Mechanics
* **Bale Collection and Delivery:** Collect randomly spawned hay bales across the map and deliver them to the barn's illuminated drop zone to increase score.
* **Distance-Based Level of Detail (LOD):** Distant hay bales display an elevated, pulsing GLSL waypoint arrow that guides navigation. When approaching within pickup range, the marker smoothly switches to the physical 3D hay bale model.
* **Interactive Barn:** Proximity-triggered animated barn doors and rotating translucent target rings indicating the delivery point.
* **Health and Score Systems:** Health steadily depletes over time and drops upon colliding with obstacles. The game ends when health reaches zero, initiating a wagon tipping animation.

### Camera and Interface
* **Dual Camera Modes:** Toggle between a third-person chase camera (with wall-clipping prevention) and a free-roaming inspection camera.
* **Custom Shader HUD:** Screen-space health indicator rendering five hearts with GLSL fill-level shaders, alongside contextual on-screen action prompts.
* **dat.GUI Debug Panel:** Real-time controls to monitor FPS, score, high score, bales collected/delivered, and toggle invincibility mode or restart the game.

---

## Technologies Used

* **WebGL:** Low-level graphics API utilized for hardware-accelerated 2D and 3D rendering in the browser canvas without third-party game engines.
* **WebCGF:** A custom WebGL framework provided by FEUP, wrapping camera matrices, scene graph nodes, basic lighting pipelines, and shader program linking.
* **Vanilla JavaScript (ES6 Modules):** Project code organized into modular ES6 classes separating scene orchestration, primitive geometry generation, input management, and gameplay logic.
* **GLSL (OpenGL Shading Language):**
  * *Terrain Shaders:* Vertex displacement using harmonic functions combined with noise maps, alongside fragment multitexturing.
  * *Grass Shaders:* Vertex animation computing wind oscillation and bending based on vertex height.
  * *Sky and Cloud Shaders:* Fragment shaders running continuous UV coordinate offsets to simulate drifting cloud cover.
  * *Waypoint Arrow Shaders:* Dynamic color pulsing and vertical oscillation for objective markers.
  * *HUD Shaders:* Screen-space fragment shader clipping heart textures based on remaining health percentages.
* **Wavefront OBJ Loader:** Integration with an external OBJ parser to load and clean complex 3D meshes (such as the horse model) and map texture coordinates.
* **dat.GUI:** Lightweight interface library for debugging runtime variables, telemetry, and camera parameters.
* **HTML5 Canvas and CSS3:** Display canvas setup and responsive full-screen container styling.

---

## Controls

| Key | Action |
| :--- | :--- |
| **W** | Accelerate forward |
| **S** | Brake / Reverse |
| **A** | Steer left |
| **D** | Steer right |
| **P** | Pick up nearby hay bale |
| **L** | Unload / Deliver hay bales at barn drop zone |
| **F** | Toggle camera mode (Follow Camera / Free Camera) |

---

## How to Run

Because this project uses ES6 JavaScript modules and asynchronously fetches external assets (GLSL shader files, textures, and OBJ models), running it directly via the filesystem (`file://`) will be blocked by browser CORS restrictions. A local HTTP server is required.

### Option 1: Python (Quickest)
If you have Python installed, open a terminal in the root folder of this repository and run:

```bash
# Python 3
python -m http.server 8080
```

Once running, navigate to:
```
http://localhost:8080/src/
```

### Option 2: Node.js (`serve` or `http-server`)
If you have Node.js installed:

```bash
npx serve .
```

Open the local URL displayed in your terminal (typically `http://localhost:3000`), then click or navigate to `/src/`.

### Option 3: VS Code Live Server Extension
1. Open this repository folder in Visual Studio Code.
2. Install the **Live Server** extension (by Ritwick Dey) from the Extensions tab.
3. Open `src/index.html`.
4. Click **Go Live** on the bottom status bar, or right-click `src/index.html` and select **Open with Live Server**.

---

## Project Structure

```
haybale-rush/
├── lib/                     # WebCGF library files and OBJ loader
├── screenshots/             # Project captures and demo video
├── src/
│   ├── index.html           # Web application entry point
│   ├── main.js              # Application bootstrap
│   ├── MyScene.js           # Core WebGL scene, game loop, and physics updates
│   ├── MyInterface.js       # Input handler and dat.GUI configuration
│   ├── barn/                # Barn structures, drop zone, and hay bale entities
│   ├── hud/                 # HUD quad primitives and heart health rendering
│   ├── models/              # Wavefront OBJ files and model textures
│   ├── objects/             # Base geometric primitives (cubes, cylinders, spheres, planes)
│   ├── shaders/             # Custom GLSL vertex and fragment shaders
│   ├── sky/                 # Sky dome, animated clouds, and sun layers
│   ├── terrain/             # Heightmapped terrain, rock fields, and grass shaders
│   └── textures/            # Image textures for materials and terrain masks
├── INSTRUCTIONS.md          # Setup and execution notes
└── README.md                # Project documentation
```

---

## Authors

Developed by:
* **Catarina Bastos** (up202307631)
* **Martim Neves** (up202305501)
* **Vasco Gonçalves** (up202305513)

Faculty of Engineering of the University of Porto (FEUP)
