# Solve each solar crossing separately

We work out solar noon once and correct each end of the day once. The first estimate puts sunrise and sunset equally far from noon. We then work out the Sun's declination at each estimate and solve again. Twilight gets the same correction.

Near an equinox declination moves about 0.4° a day. In Oslo near the September equinox the afternoon in our test is 85 seconds shorter than the morning. The old calculation couldn't make the halves differ by a second.

The first correction still left sunset late. What finally settled it was putting the Sun's longitude and the tilt of the ecliptic on the same footing. We had been using the equinox of J2000 for one and the equinox of the day for the other. With that put right the shorter NOAA calculation agrees with JPL DE421 to about ten seconds across our ten test cases.

## Considered Options

- **Mirror the morning.** Cheap and quite good at a solstice. We still use the first estimate for a boundary if the second calculation puts it out of reach.
- **Correct a second time.** Another pass made no measurable difference.
- **Follow Meeus chapter 15 throughout.** More work without an improvement on the measured times.
