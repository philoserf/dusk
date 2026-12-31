# The caller formats the results

The four result types are plain data. `Observer` still knows how to print itself.

This replaces [ADR 0004](0004-let-results-print-themselves.md). When we finally had a program printing all four results it used none of their `String` methods. It needed individual times from several calls for one timeline, and seconds for JSON where the printed clock shows minutes.

Even the choice of when to round belongs to the program. A sunset at 23:59:45 prints as 00:00 and needs tomorrow's mark beside it. By the time we write the digits we've already had to decide which day to mark.

## Considered Options

- **Keep the methods for logging.** Convenient for a quick print, but we'd be maintaining a format nothing in dusk used.
- **Give the new horizon value a String method.** We wrote one and took it out again. The sentence the command needs depends on whether we're talking about sunrise or a depth of twilight.
