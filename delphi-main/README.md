
---

# Delphi: Infinite 3D Tunnel Experience

An immersive, fully procedural 3D tunnel scroll built with **Three.js** and **GSAP**. This project demonstrates high-performance web graphics by utilizing object pooling and mathematical generation to create an "infinite" world that remains lightweight on system resources.


## ✨ Key Features

* **Infinite Bidirectional Scroll:** Seamlessly navigate up or down through a mathematically endless tunnel.
* **Procedural Generation:** Walls and image placements are generated on the fly, ensuring no two "sections" feel repetitive while keeping the initial bundle size small.
* **Object Pooling:** Highly optimized memory management. Instead of creating thousands of objects, the engine recycles 3D assets once they leave the viewport.
* **GSAP-Powered Motion:** Silky smooth camera transitions and parallax effects handled by GreenSock.
* **Dynamic Image Mapping:** Portraits are mapped onto 3D planes within the tunnel grid, creating a "hall of clones" effect.

---

## 🛠 Tech Stack

* **[Three.js](https://threejs.org/):** The core 3D engine used for rendering the tunnel, lighting, and textures.
* **[GSAP (GreenSock)](https://www.google.com/search?q=https://greensock.com/):** For complex timeline management and smooth scroll-bound animations.
* **[Vite](https://vitejs.dev/) / [Next.js](https://nextjs.org/):** (Choose your framework) for the build pipeline and deployment.
* **Mathematics:** Heavy use of trigonometry and modular arithmetic to calculate the infinite loop and positioning.

---

## 🚀 Getting Started

### Prerequisites

* Node.js (v18 or higher)
* npm or yarn

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/satishydv/delphi-3d-tunnel.git
cd delphi-3d-tunnel

```


2. **Install dependencies**
```bash
npm install

```


3. **Run the development server**
```bash
npm run dev

```



---

## 🧠 Technical Deep Dive

### Object Pooling & Memory Management

To prevent the "infinite" scroll from consuming device RAM, this project implements a **recycle-and-reuse** pattern.

* A fixed number of "segments" (planes/grids) are created at initialization.
* As a segment moves behind the camera's `near` plane, its position is recalculated and moved to the far end of the tunnel.
* This keeps the total draw calls and geometry count constant regardless of how far the user scrolls.

### Procedural Layout

The grid system is generated using a simple mathematical formula:



This ensures that the tunnel geometry wraps around perfectly, creating the illusion of an endless corridor.

-
