# Leave lunation age out of phase

`LunarPhase` returns the fraction lit as a percentage, the elongation in degrees and the name of the phase. We leave it to the caller to decide whether a rough age in days will do.

`DaysApprox` divided the elongation by 360 and multiplied by 29.53059. That puts first quarter a quarter of a mean month after new moon every time. The Moon doesn't keep that schedule. We had fixed the arithmetic once already and still couldn't say how long it had been since new moon.

## Considered Options

- **Keep the estimate.** One less expression to write, but far too easy to read as elapsed time.
- **Keep Waxing.** The command passed it through to JSON. Anyone who needs the same answer can test `Elongation < 180`.
- **Publish the phase angle too.** We once did. It went into the illumination calculation and neither the command nor the rest of the package needed it back.
