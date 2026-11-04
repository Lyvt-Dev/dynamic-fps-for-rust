# Validation

Target: Horizon 998b1d8301928c0559a0f368809860a30d6d9e53, Minecraft 26.3.
Tool: horizon-mixins e8cd0aa38cffef49cb2e088ef716baa107148c02, schema 6.

- Eight standalone Rust policy/render-gate tests passed.
- Clippy with warnings denied passed for all standalone targets.
- The real mixin planner accepted all four injections and both modules.
- Combined application with Fast Items for Horizon 0.1.0 accepted all seven injections/four modules.
- Combined modded Horizon library compilation passed (horizon-client, no default features, locked/offline).
- No game process was started and no player instance or world was modified.
- Interactive window focus/minimize/hover, audio playback and power/FPS measurements have not been run.
