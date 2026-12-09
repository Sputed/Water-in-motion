# Water, in Motion

An interactive, browser-based fluid physics playground and educational guide exploring real-time fluid dynamics, solvers, and wave mechanics.

## 🌊 Overview

**Water, in Motion** demonstrates how simple molecular behavior—staying close without locking in place—gives rise to pressure, waves, splashing, and buoyancy. Users can directly interact with multiple fluid solvers, adjust physical parameters in real time, and explore the underlying Navier–Stokes mathematics.

## ✨ Key Features & Sections

* **Interactive 3D Wave Tank:** Drag across the water to push it, toggle rain or drop splashes, adjust ripple life, and test buoyancy with a dynamic floating block (`Block density` control). Fast-moving crests fling off droplet particles that splash back into the surface.
* **Multi-Layer Solver Lab:** Three open-source fluid methods rewritten from scratch and running simultaneously on a single 2D canvas with toggleable layers:
  * **Lattice Boltzmann:** 2D CPU lattice Boltzmann fluid solver.
  * **Stable Fluids:** Jos Stam's grid-based pressure-projection solver.
  * **Particles:** Position-based particle simulation (SPH-inspired).
* **GPU & Hybrid Solvers:** Side-by-side interactive canvases featuring a GPU-accelerated Stable Fluids solver and a hybrid grid-particle Material Point Method (**MLS-MPM**) solver.
* **Solver-Driven 3D Surface:** A 3D water surface with no wave grid of its own—surface height is driven directly by the Lattice Boltzmann density field, color by Stable Fluids dye, and buoyancy by a custom 4-corner rigid-body solver.
* **Interactive Physics Explainers:**
  * **Hydrostatic Pressure:** Depth slider illustrating linear pressure growth (\(P = P_0 + \rho g h\)).
  * **Deep-Water Wave Dispersion:** Wavelength slider demonstrating wave speed (\(c = \sqrt{g \lambda / 2\pi}\)).
  * **Buoyancy & Density:** Interactive density comparison driving the floating rigid-body block.

## 🧮 Mathematical & Algorithmic Foundation

The simulations approximate the incompressible **Navier–Stokes equations** using operator splitting:
1. **Add Forces:** Apply gravity and user drag to the velocity field.
2. **Advect:** Semi-Lagrangian backward tracing for unconditional stability.
3. **Diffuse:** Velocity smoothing via viscosity.
4. **Project:** Pressure solve and gradient subtraction to enforce incompressibility (\(\nabla \cdot \mathbf{u} = 0\)).

## 📁 Project Structure

*(Update these filenames to match your repository)*

```text
├── index.html          # Main page layout, interactive controls, and educational content
├── styles.css          # Styling and responsive layout for tanks and canvases
└── js/
    ├── main.js         # UI bindings, sliders, and animation loops
    ├── waveTank3D.js   # 3D wave grid, droplet particles, and rigid-body buoyancy
    ├── lbm.js          # 2D Lattice Boltzmann solver
    ├── stableFluids.js # CPU & GPU Stable Fluids solvers
    └── mlsMpm.js       # Material Point Method (MLS-MPM) hybrid solver
```

## 🚀 Getting Started

Because this project runs directly in the browser using HTML5 Canvas / WebGL:

1. Clone or download this repository.
2. Serve the directory using any local static server (to avoid CORS restrictions if using ES modules or shaders):
   ```bash
   # Using Python
   python -m http.server 8000

   # Or using Node.js (npx)
   npx serve .
   ```
3. Open `http://localhost:8000` in a modern web browser.

## 📚 Inspiration & References

The Solver Lab compares and draws conceptual inspiration from several open-source fluid projects, including *SPlisHSPlasH*, *LiquidFun*, *FluidX3D*, *OpenFOAM*, *Canvas Fluid Solver*, *PavelDoGreat/WebGL-Fluid-Simulation*, *jeantimex/fluid*, and *matsuoka-601/Splash*.

## 📄 License

[MIT License](LICENSE) — feel free to use, modify, and experiment with the code.
