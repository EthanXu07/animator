# Animator

Live app: **https://animator-zeta-ten.vercel.app/**

A browser app where small Gleam-style programs draw animated pictures. This repo holds the built site that Vercel serves.

## Extension: Color, Curves, Fills, and Motion

- **Shapes:** `Circle`, `Arc`, `Polygon`, and `Curve` (cubic Bezier), all revealed by the pen like a line.
- **Colors:** `Rgb`, `Hsl`, and translucent `Hsla`, applied with `Colored(shape, color)`.
- **Fills:** `Filled(shape, color)` fades a shape's inside in once its outline is drawn; later shapes layer on top.
- **Motion:** `Spin`, `Swing`, `Drift`, and `Pulse` keep shapes moving after they're drawn. Motions nest, so `Spin(Spin(moon, planet, 360), sun, 30)` is a moon orbiting an orbiting planet.
- **Math:** `sin`, `cos`, `sqrt`, `min`, `max`, and `range` for an integer-only language.

Try the **carnival_city** example, one night scene that uses every feature: a patrol helicopter flying a figure-eight with spinning rotors and a sweeping searchlight, a clock tower with meshing gears and a pendulum, a Ferris wheel whose gondolas stay level, a swinging pirate ship, fireworks, a tiny solar system, and a swaying flower garden. The Shape slider speeds it up and adds detail, and the Speed slider can pause or reverse it.
