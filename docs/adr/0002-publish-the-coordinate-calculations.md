# Publish the coordinate calculations

Superseded by [ADR 0005](0005-keep-the-package-to-the-sun-and-moon.md).

The rewrite kept coordinate conversions and the transit of an object among the things you could ask dusk for. With a right ascension and declination of your own you could find when a star rose, reached its highest point and set. We even replaced the minute search for that highest point with a direct calculation.

That made the units of the intermediate steps part of the public bargain. `HourAngle` alone took sidereal time in hours and right ascension in degrees.

## Considered Options

- **Publish the steps individually.** The original package went as far as offering several ways to calculate the Moon's position. The rewrite dropped the separate Lawrence functions and kept one set of conversions.
- **Keep the coordinates private.** Fewer conventions to learn, but no way to bring a star of your own. This is where we ended up.
