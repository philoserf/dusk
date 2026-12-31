# Report impossible crossings as errors

Superseded by [ADR 0011](0011-keep-solar-noon-on-polar-days.md).

We returned `ErrCircumpolar` or `ErrNeverRises` when the Sun couldn't cross the horizon. A moonrise missing from a day's scan got a zero `time.Time` instead. There was a distinction worth making. The Moon might rise just after midnight, whereas waiting another minute for sunrise in the middle of a polar winter wouldn't help.

The error took the whole solar result with it. Even a caller interested only in noon got no answer.

## Considered Options

- **Zero times alone.** Enough to leave a row out of a timetable, but two missing times look alike in polar summer and polar winter.
- **Carry the reason in the result.** The caller has another field to read, and gets to keep the parts of the answer that still hold.
