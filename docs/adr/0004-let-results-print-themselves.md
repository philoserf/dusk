# Let results print themselves

Superseded by [ADR 0008](0008-the-caller-formats-the-results.md).

We gave the result types `String` methods so a caller could put a whole result in a log with `%s`. For the Sun that gave rise, noon, set and the length of daylight in one line. A missing time printed as `--:--`.

It also settled the order of the fields and the precision of the clock for anyone using that line.

## Considered Options

- **Print the fields individually.** More work for a quick look at a result, but the caller gets to choose what goes together.
