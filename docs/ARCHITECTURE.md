# REDFORGE Architecture

REDFORGE is a **hybrid**, 3D-first engine for advanced PC games, built as a Cargo workspace.

## Layers

```text
REDFORGE EDITOR      Scene editor | Material tools | Terrain | Asset browser | Inspector | Profiler
        |            (native desktop, winit + egui; uses shared runtime APIs)
        v
REDFORGE RUNTIME     Renderer | Scene | Physics | Assets | Audio | Scripting
        |            (the game execution layer)
        v
REDFORGE FOUNDATION  Core | Platform | Memory conventions | Events | OS abstraction
```

The standalone **player** links the runtime and selected modules only. Games never ship
development tools.

## The one rule

**The editor must never become a dependency of the standalone player** (or of any runtime crate).

## Rendering

Custom clustered / Forward+ PBR renderer. `wgpu` provides GPU access; the render graph, frame
scheduling and passes are REDFORGE's own. Progression:

1. Hardware-accelerated rendering
2. 3D meshes, cameras and depth
3. PBR materials and dynamic lighting
4. Shadow maps and clustered lighting
5. HDR, bloom and tonemapping
6. GPU-driven culling and instancing
7. Volumetric atmosphere, fog and advanced post-processing
8. Global illumination and ray-tracing research

## Principle

REDFORGE owns its architecture and developer experience. Libraries accelerate development; they do
not dictate what the engine can become.
