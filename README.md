# XIDS Launcher

**XIDS Launcher** is a free Android Minecraft: Java Edition client based on [Starling](https://github.com/starling-client/starling) and its [Horizon Rust engine](https://github.com/ludovic111/horizon). This is an independent, unofficial fork; it is not affiliated with Mojang or Microsoft.

## Goals

- A lightweight Android experience with a **Blackhole × Amethyst** visual theme.
- Native Rust rendering and game logic, with a focus on stable frame pacing and low overhead.
- A simple interface and inexpensive visual effects for lower-end devices.
- No paid tiers, premium locks, advertisements or paid features.

Performance depends on the phone's GPU, driver, thermal limits, render distance, resolution and game workload. **100+ FPS is not guaranteed**, especially on entry-level hardware.

## Build status

The upstream source is imported and the XIDS identity and Android build pipeline are being adapted. A verified APK has not yet been produced.

The first automated build targets **Android ARM64**. Other ABIs can be added after the initial build is stable.

## Requirements

- Android 8.0 or newer.
- A compatible graphics driver. Vulkan is preferred; supported devices may use the included graphics diagnostics and fallback path.
- Your own legally obtained copy of Minecraft: Java Edition **26.3**. XIDS does not include Minecraft game files or assets.

Microsoft sign-in will remain unavailable until XIDS has its own Microsoft application registration. The upstream application's ID is not reused. Offline play remains available where supported.

## Automated build

The **XIDS Android Build** workflow builds the ARM64 APK on GitHub Actions after changes to `main`, or when manually started from the Actions tab.

Build requirements are pinned in the workflow and source tree: Rust toolchain from `tools/ci/rust-version`, Android NDK `28.2.13676358`, Android platform 36, build-tools 35.0.0 and JDK 25. During validation, APKs are stored as temporary workflow artifacts.

## Upstream and licensing

XIDS is based on [Starling](https://github.com/starling-client/starling). Source origin, notices and permissions are documented in [UPSTREAM.md](UPSTREAM.md). The applicable upstream license and third-party notices are retained; see [LICENSE](LICENSE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

The upstream fork terms require a free fork with complete public source and prohibit paid gates. They also restrict use of upstream sign-in, update, telemetry and signing services. XIDS therefore uses its own application identity and does not reuse the upstream Microsoft application ID or native-mod build service.
