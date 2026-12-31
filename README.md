# BLOODRAY

**Three spheres. Two pixels per character. One existential threat to Big GPU.**
+
+![Bloodray running in a terminal: three reflective spheres rotate over a checkerboard at sunset.](bloodray.gif)

Bloodray is a real-time, CPU-powered ray tracer written in [Blood][blood].
It transforms your terminal into a vertically integrated, multithreaded
**Sunset-as-a-Service** platform. The sun runs locally. We cut out the cloud.

## Time to first photon

Install [Blood 0.0.28][blood] and open an interactive terminal with truecolor
and Unicode support. Give it at least 24 columns and 6 rows. For maximum
shareholder value, make it full screen.

From the project directory:

```sh
blood build
./bloodray
```

Three reflective spheres should start rotating over a checkerboard floor.
If you see four, one of them is a reflection. That's organic growth.

## Executive control plane

| Key | Strategic outcome |
| --- | --- |
| `W` / `S` | Zoom in / out. Right-size the opportunity. |
| `A` / `D` | Orbit left / right. Pivot without a reorg. |
| `M` | Cycle through truecolor, ASCII, and surface normals. |
| `Space` | Pause or resume rotation. The camera still works. |
| `Q` | Execute the exit strategy. |

Try pausing the scene, orbiting until the gold sphere fills the frame, then
pressing `M` twice. You're now looking at the direction each surface faces,
encoded as RGB. This is the only dashboard where green means “up” by design.

## Our proprietary competitive moat

- **Vertical pixel densification.** Each `▀` packs two independently colored
  samples into one terminal cell. We doubled vertical resolution without
  increasing headcount.
- **Cross-functional photon alignment.** CPU workers render scanlines in
  parallel. Rays bounce between surfaces. Four light samples soften shadows.
  Nobody schedules a meeting.
- **Omnichannel delivery.** Truecolor for the keynote. ASCII for the earnings
  call. Surface normals for the engineer who has to explain the keynote.
- **Real-time observability.** The top bar reports FPS, rays per frame, and
  render time in milliseconds. The animation targets 30 FPS because the
  other 30 failed to demonstrate product-market fit.

## Due diligence

```sh
blood check
blood lint
blood test
```

Property tests check that reflections preserve vector length and that rays
aimed through sphere centers hit the near side first. We also test tangents,
misses, and rays that start inside a sphere. Our commitment to edge cases is
particularly strong for a product with no edges.

[blood]: https://github.com/anomalyco/blood#get-started
