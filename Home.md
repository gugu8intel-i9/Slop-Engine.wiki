# Slop Engine — Overview

Slop Engine is a modern, modular, GPU‑driven rendering engine focused on performance, clarity, and extensibility.  
It is designed as a lightweight but powerful foundation for real‑time graphics, experiments, and game‑engine‑level rendering pipelines.

This page introduces the engine’s architecture, systems, and design philosophy.

---

# 📦 Architecture Overview

Slop Engine is built around several core subsystems:

| Subsystem | Purpose |
|----------|---------|
| Renderer | GPU pipelines, passes, frame graph, draw submission |
| Materials | PBR materials, bind groups, shader feature flags |
| Meshes | Vertex/index buffers, mesh loading, GPU upload |
| Scene Graph | Transforms, hierarchy, culling hooks |
| Resource Manager | Asset caching, deduplication, streaming |
| Input System | Keyboard/mouse/controller abstraction |
| Camera Controller | Free‑fly, orbit, cinematic camera modes |
| Post‑Processing | Bloom, TAA, SSR, DOF, tonemapping |
| Shader Hot Reload | Live WGSL recompilation and pipeline rebuild |
| Sky & IBL | HDR skyboxes, PMREM, irradiance, BRDF LUT |
| Shadows | CSM, PCF, VSM/EVSM, shadow atlas |

Each subsystem is isolated, hot‑reloadable, and designed for minimal coupling.

---

# ⚡ Renderer

The renderer is built around a modern GPU‑driven pipeline:

- Unified 2D/3D rendering path  
- PBR shading with GGX BRDF  
- GPU‑accelerated IBL  
- Shadow atlas with cascaded shadows  
- Modular post‑processing chain  
- Bind‑group caching for zero‑waste state changes  
- Hot‑reloadable WGSL shaders  

### Frame Flow

