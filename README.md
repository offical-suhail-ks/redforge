<div align="center">

# REDFORGE Engine

**A modular, native 3D game engine written in Rust.**

Built on `wgpu` · Data-oriented ECS · Runtime fully independent from the editor

![Status](https://img.shields.io/badge/status-pre--alpha-orange)
![Language](https://img.shields.io/badge/language-Rust-b7410e)
![Graphics](https://img.shields.io/badge/graphics-wgpu-blue)
![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-0078d6)
![License](https://img.shields.io/badge/license-MIT-green)

</div>

---

## Table of contents

- [Overview](#overview)
- [Design principles](#design-principles)
- [Technology stack](#technology-stack)
- [Architecture](#architecture)
- [Rendering pipeline](#rendering-pipeline)
- [Repository layout](#repository-layout)
- [Getting started](#getting-started)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)

## Overview

REDFORGE is an open-source 3D game engine organised as a Rust **Cargo workspace**. The engine
runtime, graphics, editor, asset pipeline and developer tools live in separate crates so that each
can be built, tested and shipped on its own.

> **Status: pre-alpha.** The workspace structure and crate boundaries are in place; subsystems are
> being implemented incrementally. APIs will change without notice.

**Initial target:** Windows 10/11 x64. Linux and macOS are planned as later targets.

## Design principles

- **Runtime independent from the editor.** Games ship with `redforge-runtime` only. No editor code,
  UI toolkit or authoring dependencies end up in a shipped build.
- **Strict layering.** Dependencies point downward only: applications → runtime → subsystems →
  core/platform.
- **Isolated renderer.** Graphics code is separate from scene, physics and gameplay, and talks to
  the rest of the engine through plain scene data.
- **Data-oriented.** Entities, components and systems on top of an ECS.
- **Modular by default.** Every subsystem is its own crate with a small public surface.

## Technology stack

| Layer                        | Technology         |
| ---------------------------- | ------------------ |
| Primary language             | Rust               |
| Graphics API                 | wgpu               |
| Shader language              | WGSL               |
| Windowing                    | winit              |
| Entity Component System      | bevy_ecs           |
| Mathematics                  | glam               |
| GPU data layouts             | bytemuck / encase  |
| Physics                      | rapier3d           |
| Audio                        | kira               |
| Editor UI                    | egui               |
| Editor rendering integration | egui-wgpu          |
| Model importing              | gltf               |
| Image importing              | image              |
| Serialization                | serde + RON        |
| Gameplay scripting           | Rhai               |
| Logging                      | tracing            |
| Error handling               | thiserror + anyhow |
| Build system                 | Cargo              |
| Testing                      | cargo test + Criterion |

> The stack above is the planned selection. Third-party dependencies are added to each crate as its
> subsystem is implemented.

## Architecture

Dependencies flow top to bottom. A layer may depend on the layers beneath it, never above.

```text
+---------------------------------------------------------------+
|  APPLICATIONS    Editor  |  Game Player  |  Asset Compiler    |
+---------------------------------------------------------------+
|  ENGINE RUNTIME  Game loop | Systems | Scheduling | Lifecycle |
+---------------------------------------------------------------+
|  Renderer  |  Scene   | Physics | Audio | Assets  | Scripting |
|  GPU and   |  World & |  Simu-  | Sound | Resour- | Gameplay  |
|  graphics  | entities | lation  | proc. | ces     | logic     |
+---------------------------------------------------------------+
|  REDFORGE CORE + PLATFORM                                     |
|  Memory | Types | Events | Windowing | Input | OS integration  |
+---------------------------------------------------------------+
```

The **editor** (`redforge-editor`, `apps/editor`) sits beside the runtime, not inside it. The
**player** (`apps/player`) links only the runtime.

## Rendering pipeline

```text
Scene Data
   │
   ▼
Visibility & Frustum Culling
   │
   ▼
Render Graph / Frame Scheduling
   │
   ├─▶ Depth Pre-pass
   ├─▶ Shadow Pass
   ├─▶ Opaque PBR
   ├─▶ Transparent Pass
   │
   ▼
Post Processing  (HDR · Bloom · Tonemapping)
   │
   ▼
Final Frame
```

The first renderer iterations will run these passes in a fixed order. A flexible **render graph**
will follow, so passes can be scheduled and optimised declaratively instead of being hard-coded in
one large render function.

## Repository layout

```text
redforge/
├── crates/        Engine libraries
├── apps/          Executables: editor, player, asset-compiler
├── tools/         Developer tools: project generator, shader compiler, validators
├── examples/      Runnable samples
├── templates/     Project templates used by the project generator
├── assets/        Built-in meshes, textures, materials, audio and shaders
├── docs/          Documentation
├── tests/         Workspace integration tests
├── benches/       Criterion benchmarks
└── .github/       CI workflows, issue and PR templates
```

### Engine crates

| Crate                 | Responsibility                                                    |
| --------------------- | ----------------------------------------------------------------- |
| `redforge-core`       | Shared types, math, time, events, handles and errors              |
| `redforge-platform`   | Windowing, input, OS events, filesystem                           |
| `redforge-renderer`   | Device, pipelines, shaders, materials, lighting, shadows, culling, post-processing, terrain |
| `redforge-scene`      | World, entities, components, hierarchy, transforms, serialization |
| `redforge-assets`     | Asset manager, importers, loaders, registry, cache, streaming     |
| `redforge-physics`    | Rigid bodies, colliders, joints, queries                          |
| `redforge-audio`      | Audio engine, sources, spatial audio, mixer                       |
| `redforge-scripting`  | Rhai runtime and engine bindings                                  |
| `redforge-input`      | Input mapping and action bindings                                 |
| `redforge-animation`  | Skeletal and property animation                                   |
| `redforge-ui`         | In-game UI                                                        |
| `redforge-navigation` | Navigation meshes and pathfinding                                 |
| `redforge-runtime`    | Game loop, system scheduling, lifecycle                           |
| `redforge-editor`     | egui-based editor tooling (never shipped with games)              |
| `redforge-project`    | Project files and settings                                        |
| `redforge-profiler`   | Frame profiling                                                   |
| `redforge-plugins`    | Plugin API                                                        |

### Applications and tools

| Path                      | Purpose                                         |
| ------------------------- | ----------------------------------------------- |
| `apps/editor`             | The REDFORGE editor                             |
| `apps/player`             | Lightweight game player (runtime only)          |
| `apps/asset-compiler`     | Offline asset conversion                        |
| `tools/project-generator` | Create projects from `templates/`               |
| `tools/shader-compiler`   | Validate and precompile WGSL                    |
| `tools/asset-validator`   | Check asset and project integrity               |
| `tools/build-tools`       | Packaging and release helpers                   |

### Examples

`triangle` · `spinning-cube` · `3d-scene` · `physics-demo` · `terrain-demo`

## Getting started

### Prerequisites

- [Rust](https://rustup.rs) (stable). `rust-toolchain.toml` pins the channel and components.
- A GPU with Vulkan or DirectX 12 support.
- Windows 10/11 x64.

### Build

```powershell
git clone https://github.com/redforge-engine/redforge.git
cd redforge
cargo build --workspace
```

### Check and test

```powershell
cargo fmt --all
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

### Run an app or example

Most binaries are scaffolds that print their version for now.

```powershell
cargo run -p redforge-player
cargo run -p example-triangle
```

## Roadmap

- [x] Workspace and crate structure
- [ ] Platform layer: window, input, event loop
- [ ] Renderer foundation: device, swapchain, triangle
- [ ] Camera, meshes, textures, glTF import
- [ ] PBR materials and lighting
- [ ] Shadows, depth pre-pass, frustum culling
- [ ] HDR, bloom and tonemapping
- [ ] Render graph
- [ ] ECS scene, hierarchy and RON serialization
- [ ] Physics (rapier3d) and audio (kira)
- [ ] Rhai scripting
- [ ] Editor (egui)
- [ ] Linux and macOS support

## Contributing

Contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) for setup, architecture rules
and the pull request checklist. Changes are tracked in [CHANGELOG.md](CHANGELOG.md).

## License

Released under the [MIT License](LICENSE).
