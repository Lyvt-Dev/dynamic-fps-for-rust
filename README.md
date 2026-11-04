# Dynamic FPS for rust

![Dynamic FPS for rust](logo/dynamic-fps.png)

A native performance mod for **Minecraft Rust / Horizon**, independently written from
[Dynamic FPS's published feature description](https://modrinth.com/mod/dynamic-fps).
This is an unofficial Rust implementation, not a Fabric/Forge Java mod and not endorsed by Dynamic FPS's authors.
No source from the original Java mod was read or copied.

## Features

- Different render caps for active, hovered-but-unfocused, unfocused, minimized/hidden, and idle windows.
- Immediate rendering when a window changes state or regains focus.
- Low rendering rates without holding all client updates behind a one-second frame: the client loop
  continues at up to 20 Hz when rendering at 1 FPS. A user's existing lower cap is respected.
- Optional master-volume reduction, derived each tick from the user's saved volume, restored on focus.
- Optional cap while **Horizon Battery Mode** is on. This follows Horizon's existing setting; it does not detect OS power state.
- Each native window has its own hover, activity and render timing state. Closed windows are released.
- Headless/offscreen/scripted frame-count runs are excluded. The integrated/dedicated server's tick rate,
  world simulation, existing pause behavior and saved game settings are not modified.

| State | Default render cap |
| --- | --- |
| Focused, active | Inherit Horizon's cap |
| Hovered, unfocused | 30 FPS |
| Unfocused | 10 FPS |
| Minimized / OS-reported occluded / hidden | 1 FPS |
| Idle for 60 seconds | 20 FPS |
| Horizon Battery Mode enabled | At most 30 FPS |

Focus loss has a configurable 500 ms grace period. Invisible state takes priority; idle applies only to
focused windows. "Hovered" depends on cursor enter/leave events, and occlusion depends on what the OS reports.
The effective render rate can be lower because of VSync, another mod, Horizon's built-in inactivity throttle,
GPU load, or the user's own frame cap. This mod does not increase existing caps.

Volume reduction is **off by default**. When enabled, background volume defaults to 25%, minimized to 0%,
hovered to 100% and idle to 50% of the user's master volume.

The original mod's toast pausing, battery HUD/notifications and automatic OS battery detection are not
implemented. There is no in-game configuration screen in this version.

## Install

1. Put `dist/dynamic-fps-for-rust-0.1.0.hnmod` in the instance's `horizon-native-mods/` folder.
2. Enable the native mod in the Horizon launcher's **Mods** page and click **Build**.
3. Review the native-code trust prompt. Wait for **Up to date**, then launch that instance.

A `.hnmod` contains Rust source, not a ready-to-run game. Merely copying it into the folder displays
**Not built** until the launcher compiles it. First native builds can take 20–30 minutes.

Pinned Horizon revision: `998b1d8301928c0559a0f368809860a30d6d9e53` (Minecraft 26.3).
Pinned mixin tool: `e8cd0aa38cffef49cb2e088ef716baa107148c02`.
It uses the same Horizon pin as Fast Items for Horizon 0.1.0, so they can be built together.

## Configure

On first use, `config/dynamic-fps-for-rust.json` is created in the selected instance. An example is
included in this source folder. Restart after editing. A cap of `0` means inherit the engine cap;
`idle_timeout_seconds: 0` disables idle detection; `enabled: false` leaves rendering unchanged.
`apply_in_menus: false` excludes windows with no world open. Invalid configurations use defaults and
write a diagnostic to the log; an existing configuration is never overwritten.

## Build / tests

```text
cargo test --locked
cargo clippy --all-targets --locked -- -D warnings
python tools/package.py
```

These tests compile the same runtime policy and render gate injected into Horizon. They exercise actual
state/cap decisions and frame schedules using a deterministic clock. Actual window focus/hover behavior
still needs a manual test in a built game.

To validate the adapters, apply the bundle to a pristine export of its pinned Horizon source using the
pinned `horizon-mixins` tool, then run:

```text
cargo check --manifest-path <staged-horizon>/Cargo.toml -p horizon-client --lib --no-default-features --locked
```

On Windows, use a fresh staging path after changing a mixin. Staging an updated source over an existing
output is not supported by the mixin tool on Windows.

## Signing and license

MIT. The packager adapts the official MIT native-mod template; see THIRD_PARTY_NOTICES.md.
The distribution includes a Minisign signature and the author's public key. Once registered with Horizon,
keep that same public key for future releases. Never upload a private key or its password.

In-game CPU/GPU/FPS, focus, audio and multi-window behavior have not yet been measured. Do not interpret
unit tests or compilation as a claim of measured power savings. See VALIDATION.md for completed checks.

## Registry icon

Use `logo/dynamic-fps.png` as the project icon in the central registry entry.
Horizon does not accept an icon field in `horizon-registry.toml`.
The original artwork is preserved as `logo/dynamic-fps-original.png`.
