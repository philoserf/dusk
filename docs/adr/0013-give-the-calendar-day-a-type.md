# Give the calendar day a type

`SunriseSunset`, `Twilight` and `MoonriseMoonset` take a `Date`. If you have an instant, `DateIn` makes you say which clock to read it by. `LunarPhase` keeps the instant. The phase changes during the day and you needn't tell us where you're standing.

We used to take a `time.Time`, read it in the observer's zone and throw away the time of day. Three of our own examples got that wrong. Midnight UTC on the solstice was still the evening before in Michigan.

The same three numbers do different work inside the package. The solar calculation starts at UTC midnight because it applies longitude itself. The lunar scan needs the instants bounding the local day, which can be 23 or 25 hours apart.

## Considered Options

- **Document the conversion.** We did, in several places. A perfectly ordinary UTC midnight still compiled and quietly picked the previous day west of Greenwich.
- **Pass local noon.** The command did this to get around places like Santiago where the clocks can skip midnight. It still uses noon for phase. Nobody asking for a sunrise needs to pick a safe hour first.
