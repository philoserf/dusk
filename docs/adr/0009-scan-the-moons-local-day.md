# Scan the Moon's local day

We look for the Moon a minute at a time from one local midnight to the next. The Moon moves enough during the day that we have no single hour angle to solve as we do for the Sun. On a day the clocks go back we look through the extra hour too.

Each minute costs a fresh trip through both of Meeus's tables for lunar position. The distance we get along with longitude and latitude tells us how much to allow for parallax. We subtract the resulting threshold from the Moon's altitude at each sample. When the difference changes sign we interpolate between the two samples to find the crossing. That lets us use the sample at tomorrow's midnight without reporting a moonrise at midnight tomorrow for today.

A brief graze can still fit between samples. We keep the first rise and first set we find and say whether the Moon was up at the start. A duration made by subtracting rise from set went wrong whenever the set came first.

## Considered Options

- **Report the first sample on the other side.** That put the crossing up to a minute late and could put it on the wrong day.
- **Use a fixed depression of 0.833°.** The old scan did. Parallax more than offsets refraction for the Moon, putting the threshold a little above zero. The wrong side of zero cost us five to twelve minutes, much more than the step of the scan.
