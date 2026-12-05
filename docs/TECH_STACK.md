# Technology Stack

| Decision           | Choice                        |
| ------------------ | ----------------------------- |
| Architecture       | Hybrid                        |
| Target             | Advanced 3D PC games          |
| Main language      | Rust (edition 2024, MSRV 1.93) |
| Graphics           | wgpu (WGSL shaders)           |
| Rendering approach | Custom clustered/Forward+ PBR |
| Native editor      | winit + egui (egui-wgpu)      |
| ECS                | bevy_ecs                      |
| Physics            | Rapier 3D                     |
| Audio              | Kira                          |
| Scripting          | Rhai                          |
| Asset pipeline     | Custom + glTF                 |
| Project format     | RON                           |
| First platform     | Windows                       |
| Future platforms   | Linux, macOS                  |
| Distribution       | Public GitHub / open source   |

Supporting crates: glam, bytemuck / encase, image, serde, tracing, thiserror, anyhow, Criterion.

`wgpu` and `egui-wgpu` versions must be kept compatible; pin them together in
`[workspace.dependencies]` when they are added, and verify on crates.io / docs.rs.
