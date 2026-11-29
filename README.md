# Animator

Live app: **https://animator-zeta-ten.vercel.app/**

A browser app where small Gleam-style programs draw animated pictures. This repo holds the built site that Vercel serves.

## Extension: Color, Curves, Fills, and Motion

- **Shapes:** `Circle`, `Arc`, `Polygon`, and `Curve` (cubic Bezier), all revealed by the pen like a line.
- **Colors:** `Rgb`, `Hsl`, and translucent `Hsla`, applied with `Colored(shape, color)`.
- **Fills:** `Filled(shape, color)` fades a shape's inside in once its outline is drawn; later shapes layer on top.
- **Motion:** `Spin`, `Swing`, `Drift`, and `Pulse` keep shapes moving after they're drawn. Motions nest, so `Spin(Spin(moon, planet, 360), sun, 30)` is a moon orbiting an orbiting planet.
- **Math:** `sin`, `cos`, `sqrt`, `min`, `max`, and `range` for an integer-only language.

Try the **helicopter** example (a helicopter flying a figure-eight over a night city, with spinning rotors and a sweeping searchlight) **clockwork** (meshing gears, a pendulum, and epicycles), and **carnival** (a Ferris wheel whose gondolas stay upright, a swinging pirate ship, fireworks, and floating balloons). The Shape slider changes each drawing, and the Speed slider can pause or reverse it.
