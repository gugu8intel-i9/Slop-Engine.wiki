
### Supported Features

- HDR rendering  
- ACES/Filmic tonemapping  
- Bloom (multi‑scale)  
- TAA with jitter  
- SSAO (HBAO‑style)  
- SSR (hierarchical raymarch)  
- Motion blur  
- Depth of Field  
- Color grading (LUT)  

---

# 🎨 Materials

Slop Engine uses a flag‑driven PBR material system.

### Supported Maps

- Albedo  
- Normal  
- ORM (Occlusion/Roughness/Metallic)  
- Emissive  
- Clearcoat + roughness  
- Sheen + color  
- Transmission  
- Subsurface  

### Material Features

- Automatic bind‑group caching  
- Hot‑reloadable shader includes  
- Bitmask‑based feature toggles  
- GPU‑friendly layout  

---

# 🧱 Mesh System

- Static and dynamic meshes  
- Zero‑copy GPU upload  
- Shared vertex/index buffers  
- Mesh deduplication  
- GLTF loading (if implemented)  
- Bounding volumes for culling  

---

# 🌳 Scene Graph

A lightweight hierarchical transform system:

- Parent/child relationships  
- Local + world matrices  
- Dirty‑flag propagation  
- Optional ECS integration  
- Hooks for:  
  - Frustum culling  
  - Occlusion culling  
  - LOD selection  

---

# 📷 Camera Controller

Supports multiple modes:

- Free‑fly  
- Orbit  
- Follow  
- Cinematic spline  
- Orthographic  

Includes:

- Smooth damping  
- Collision‑aware movement  
- Extracted frustum planes for culling  

---

# 🌤 Sky & IBL

Slop Engine includes a full GPU‑accelerated IBL pipeline.

### Features

- HDR skybox loading  
- PMREM generation  
- Prefiltered specular cubemap  
- Irradiance convolution  
- BRDF LUT generation  
- Procedural sky (optional)  

---

# 🌑 Shadows

Shadow system includes:

- Cascaded Shadow Maps (CSM)  
- PCF3 / PCF5  
- VSM / EVSM  
- Stable texel snapping  
- Shadow atlas allocator  
- Contact shadows  

---

# 🧩 Resource Manager

Handles all asset loading and caching:

- Reference‑counted GPU resources  
- Texture/mesh/shader deduplication  
- Async loading support  
- Streaming‑friendly design  
- Extremely low RAM footprint  

---

# 🔥 Shader Hot Reload

A core feature of Slop Engine:

- Watches WGSL files for changes  
- Rebuilds pipelines safely  
- Supports `#include` directives  
- Displays error overlays  
- Zero‑downtime shader iteration  

---

# 🧪 Post‑Processing Pipeline

Modular pass chain:

| Pass | Description |
|------|-------------|
| Bloom | Multi‑scale, thresholded |
| TAA | Jittered sampling + history |
| SSAO | HBAO‑style |
| SSR | Hierarchical raymarch |
| Motion Blur | Velocity‑based |
| DOF | Circle‑of‑Confusion |
| Tonemapping | ACES/Filmic |
| Color Grading | LUT‑based |

---

# 📁 Directory Structure

