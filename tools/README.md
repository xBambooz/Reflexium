# Tools

Dev scripts for driving a test client, benchmarking and checking captures. None ship in the mod jar. Most talk to a client started through the agent harness (`%USERPROFILE%\source\repos\mc-agent-harness`) or Reflexium's own debug server ([docs/DEBUGGING.md](../docs/DEBUGGING.md)).

## Client control

| Script | Purpose |
| --- | --- |
| `run-debug.ps1` | Starts `runClient` with the debug server and waits for `/status` |
| `rxdbg.ps1` | CLI for the debug server: status, set, screenshot, move, turn, join, quit |

## Benchmarks

| Script | Purpose |
| --- | --- |
| `bm-quick-bench.ps1` | Benchmark Mod ABBA comparison of two Reflexium jars on the FPS Lab scene |
| `ab.sh` | Quick A/B over upscaler, quality and model combinations with `frame_mark`/`frame_stats_from` |
| `benchmark-upscaling.ps1` | Upscaling and frame generation matrix (Set A no shaders, Set B Vitrail) |
| `measure-per-frame.ps1` | Per-frame GPU/CPU pass timings, see [docs/PERFORMANCE.md](../docs/PERFORMANCE.md) |
| `run-overnight.ps1`, `launch-overnight.ps1` | Unattended old/new jar comparison runner and its detached launcher |
| `TraceCheck.java` | Checks Reflex/FG API traces produced by `bm-quick-bench.ps1` |

## Image quality and captures

| Script | Purpose |
| --- | --- |
| `CaptureAnalysis.java` | Decodes `capture` motion/depth PNGs and reprojects them (see [DEBUGGING.md](../docs/DEBUGGING.md)) |
| `upscaling-quality.ps1`, `compare-upscaling.ps1` | Matched-crop upscaling quality matrix and its metrics |
| `compare-frame-images.ps1` | Scene-only image comparison with a fixed crop |
| `iq-vector-metrics.py` | Camera correspondence on a no-wave control capture |
| `check-frame-generation.ps1` | Frame generation configuration and status matrix |

## Native reference

| File | Purpose |
| --- | --- |
| `reflex-reference.cpp`, `build-reflex-reference.ps1` | Standalone Win32/Vulkan `VK_NV_low_latency2` reference, independent of Reflexium |
| `vitrail-check.gradle` | Source-contract check against an installed Vitrail jar, without launching Minecraft |

