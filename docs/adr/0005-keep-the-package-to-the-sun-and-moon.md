# Keep the package to the Sun and Moon

dusk answers questions about sunrise and sunset, twilight, moonrise and moonset, and lunar phase. The coordinates it works out along the way are private.

This replaces [ADR 0002](0002-publish-the-coordinate-calculations.md). We knew of no outside callers when we cut the package down. Taking out `ObjectTransit` took the whole transit file with it, down to a conversion from sidereal time that nothing else needed. We no longer have a way to follow an arbitrary object.

The cut took more than one pass. Tests were still calling `solarPosition` long after the last caller in the library had gone. The Moon's scan still needs altitude, but even there we could stop working out azimuth.

## Considered Options

- **Keep the general transit calculation.** Useful for stars, at the cost of a second set of rise and set calculations and the public coordinates to feed them.
- **Leave the conversions public.** A caller could build on them, but we'd still owe an explanation of units and conventions for each intermediate value.
