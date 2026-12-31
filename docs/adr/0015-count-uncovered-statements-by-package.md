# Count uncovered statements by package

We check in the number of statements the tests miss in each package. `task` compares both ways. If we cover one more statement the gate stays red until we lower the count, so we can't give it back unnoticed next week.

The old 80% floor left room for 46 more uncovered statements. Even holding the percentage steady lets a new guard go untested as long as enough tested code goes in with it.

The counts need reading. A blank line can split a coverage block, and one newly covered statement can hide one newly missed in the same package. When the solar correction added a fallback the extra uncovered statements led us to a civil twilight at 65.5° north that actually takes it.

## Considered Options

- **A percentage floor.** Easy to read, but the larger the package gets the more it can hide.
- **A separate Go tool.** Another program to maintain for a job that fits in the Taskfile. A little awk can read the statement counts straight from Go's profile.
