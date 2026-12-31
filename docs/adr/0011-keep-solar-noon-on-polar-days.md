# Keep solar noon on polar days

`SunriseSunset` returns noon even on a day without a sunrise. `Horizon` says whether the Sun crosses, stays above or stays below. The missing times are zero and daylight under the midnight sun is 24 hours.

This replaces [ADR 0003](0003-report-impossible-crossings-as-errors.md). We were working out transit only to discard it, and the command was turning the error back into a value. In Tromsø in winter we can now put noon between civil dawn and civil dusk.

The same three answers work at any depth of twilight. If the Sun never gets 18° below the horizon it never gets fully dark. It says nothing about whether the Sun set.

## Considered Options

- **Keep the two errors.** They told polar day from polar night, but left no noon or length of daylight in the result.
- **Use Horizon for the Moon too.** A day without a moonrise tells us little about what's possible. `AboveHorizon` tells us where the Moon started the day, which we need even on days when it crosses.
