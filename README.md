# Vladimir Koshevarov

**Software Engineer | C# & .NET | Architecture, Performance & Developer Tools**

Based in Israel.

I design and build maintainable software systems, with an emphasis on clear architectural boundaries, performance measurement, cross-platform development and automated validation. My personal projects explore the full engineering lifecycle, from API design and implementation to profiling, testing and delivery.

[Contact me](mailto:Vova.koshevarov@gmail.com) · [Public repositories](https://github.com/voffka81?tab=repositories)

## Engineering portfolio

| Project | Engineering focus |
| --- | --- |
| [LightSharp](https://github.com/voffka81/LightSharp) | IDE architecture, Roslyn integration, memory efficiency |
| [IPTVplayer](https://github.com/voffka81/IPTVplayer) | Shared application core, cross-platform UI, asynchronous playback |
| [ZX_sharp](https://github.com/voffka81/ZX_sharp) | C# emulation experiments |

## Selected projects

### [LightSharp — Cross-platform .NET IDE](https://github.com/voffka81/LightSharp)

A lightweight desktop IDE built with C#, Avalonia and Roslyn, without Electron or Node.js.

- Modular workspace, editing, language-service, build and Git components.
- Roslyn-powered IntelliSense, diagnostics and solution management.
- Automated build and test workflows across Windows, Linux and macOS.
- Performance benchmarking with a reproducible PowerShell harness.

[![LightSharp editor overview](https://raw.githubusercontent.com/voffka81/LightSharp/main/docs/screenshots/overview.png)](https://github.com/voffka81/LightSharp)

**Measured result: 90.8% lower private memory than VS Code in a preliminary Windows benchmark.**

| Metric | LightSharp | VS Code |
| --- | ---: | ---: |
| Private memory | **147.5 MiB** | 1,603.4 MiB |
| Time to first window | 3.84 s | **0.61 s** |

Median of three completed runs per editor on the same solution. Workload-specific preliminary results; equivalent language-service readiness was not independently verified. First-window time is not full IDE readiness.

[Source code](https://github.com/voffka81/LightSharp) · [Architecture](https://github.com/voffka81/LightSharp/blob/main/docs/AGENT_ARCHITECTURE.md) · [Benchmark tooling](https://github.com/voffka81/LightSharp/tree/main/tools/benchmarks)

### [IPTVplayer — Cross-platform media application](https://github.com/voffka81/IPTVplayer)

A shared .NET application core with Avalonia desktop and .NET MAUI Android clients.

- Shared channel, playlist, EPG and presentation logic across platforms.
- Platform-specific playback adapters with explicit resource ownership.
- Asynchronous stream and guide loading with stale-result protection.
- Automated regression checks, signed Android builds and release-channel updates.

| Channel browser | Quick channel switching |
| --- | --- |
| [![Channel browser](https://raw.githubusercontent.com/voffka81/IPTVplayer/master/docs/Screenshots/channel-browser.webp)](https://github.com/voffka81/IPTVplayer) | [![Channel switching](https://raw.githubusercontent.com/voffka81/IPTVplayer/master/docs/Screenshots/channel-switching.webp)](https://github.com/voffka81/IPTVplayer) |

[Source code](https://github.com/voffka81/IPTVplayer) · [Shared player architecture](https://github.com/voffka81/IPTVplayer/blob/master/docs/shared-player-architecture.md) · [Releases](https://github.com/voffka81/IPTVplayer/releases)

## Engineering approach

| Discipline | Focus |
| --- | --- |
| Software architecture | Modular design, stable APIs, dependency boundaries, resource ownership |
| Performance | Profiling, allocations, memory footprint, rendering and scalability |
| Reliability | Automated tests, asynchronous operations, cancellation and lifecycle management |
| Delivery | Git workflows, CI/CD, cross-platform builds and reproducible measurements |

## Technical toolkit

**Languages & runtime:** C#, .NET

**Frameworks & tools:** Avalonia, Roslyn, .NET MAUI, Unity, Git, GitHub Actions

**Additional interests:** Game engine architecture, real-time rendering, asset pipelines and developer productivity.

---

For professional inquiries or technical discussions: [Vova.koshevarov@gmail.com](mailto:Vova.koshevarov@gmail.com).
