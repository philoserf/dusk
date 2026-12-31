# Use the command to exercise the package

`cmd/dusk` is a working example of the public API. It puts a day's events in clock order. If the Moon was up at midnight its set can quite properly come before its rise.

Writing the command caught three examples of our own asking for the wrong day. It also made us spell out what a successful call looks like. Polar night gets a report and exit 0. Bad flags and an unsupported date both get exit 1, with the message saying which.

## Considered Options

- **Examples alone.** Good for showing one call in isolation. None had to fit this morning's dawn and tonight's dusk into the same report.
- **Group events by library call.** Easy to print, but listing civil, nautical and astronomical twilight in that order runs the morning backwards.
