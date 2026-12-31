# Check the observer once

`NewObserver` checks the coordinates and zone and keeps all three fields private. A caller can use the same observer for every day of the year without our checking the latitude 365 times.

Go still lets anyone write `Observer{}`. We check for its nil location at each entry that takes an observer. Neither coordinate will do as a check, since zero is a perfectly good value for both.

We dropped elevation when we closed up the struct. It had already come out of twilight, and keeping the correction for sunrise and sunset alone meant carrying one more number for every observer. A sunrise seen from a height gets no allowance for it now.

## Considered Options

- **Public fields.** Handy for a literal, but the caller could change a checked latitude to anything, including NaN, between calls.
- **Trust the constructor completely.** The first design did. A zero observer could then get as far as a call into the time package with a nil zone.
