# The caller supplies the zone

dusk takes a `*time.Location` along with latitude and longitude. The coordinates tell us where the Sun is. The zone tells us which clock to read and, for the Moon, where to start and stop looking.

The old package looked up the zone from the coordinates. Taking it as an argument let us drop `timezonemapper`, the last dependency outside the standard library. The caller now has to supply a zone and can get it wrong. Nothing checks that Grand Rapids keeps Detroit time.

## Considered Options

- **Look up the zone.** Two numbers were enough to get local times, at the cost of carrying a map of time zones with the astronomy.
- **Return UTC from a separate function.** The old package offered this too. Changing the clock on a result is easy enough with Go's `Time.In`. It won't change which day's Moon we looked for.
