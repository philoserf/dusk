# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

# Dusk

Go library for astronomical calculations: twilight, lunar phase, rise/set times.

Onboarding references: `THEORY.md` (Naur-style theory of the codebase) and `WALKTHROUGH.md` (linear code tour).
Both are hand-maintained prose, brought current at release time in one pass, not as work proceeds —
extend `THEORY.md` where a load-bearing idea has changed, and regenerate `WALKTHROUGH.md` with the
`code-walkthrough` skill. Its snippets are quoted from the source by file and symbol, not by line
range, and nothing in the gate checks them against the files they came from: re-read it before tagging.

## Commands

Run `task --list` for the current set.

**The gate is `task`.** The Go
toolchain, golangci-lint, govulncheck and bun are deliberately unpinned: a red gate on untouched
code is the signal working — answer the finding rather than pinning the tool.

Coverage is held by a **ratchet**, not a percentage: `coverage.ratchet` records the
count of uncovered statements per package, and `task ratchet` diffs the current counts
against it — so the gate fails in both directions and on a package appearing or
vanishing. A number that rises is lost coverage; one that falls is coverage to lock in
with `task ratchet:update`.

An integer rather than a percentage because a percentage holds still while a guarded
branch adds one covered statement and one uncovered, and it grows more forgiving as the
repository grows. The whole check is an awk program in `Taskfile.yml`; there is no tool
to maintain.

Reflowing blank lines splits coverage blocks, so a refactor can move these counts without
changing what the tests reach — read the diff before assuming a regression.

## Architecture

Read [docs/adr/](docs/adr/) before proposing architectural changes. Follow the existing records for numbering, filenames, prose and considered options. Link replacements both ways.

Library is a single package at the repo root, with a reference CLI under `cmd/dusk`. Zero external
dependencies — nothing outside the standard library, and the Meeus coefficient tables are transcribed
into the source rather than fetched. Module path: `github.com/philoserf/dusk/v5`.

| File        | Domain                                                                                                                                               |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `dusk.go`   | Package doc, `Observer`/`NewObserver`, event types, `stringError`, all sentinels but one                                                             |
| `solar.go`  | `SunriseSunset`, civil/nautical/astronomical twilight, all unexported solar helpers                                                                  |
| `lunar.go`  | `MoonriseMoonset`, `LunarPhase`, unexported lunar helpers, Meeus Table 47.A/B coefficients                                                           |
| `epoch.go`  | Julian dates, sidereal time, nutation, obliquity — unexported apart from `ErrDateOutOfRange`, which lives beside the range check that returns it     |
| `coord.go`  | Coordinate conversions: `eclipticToEquatorial`, `altitudeOf`, `hourAngle`. Sits one layer above `epoch.go`; reached only by `MoonriseMoonset`'s scan |
| `trig.go`   | Degree-based trig wrappers, `clamp`, `mod360`/`mod24` normalization                                                                                  |
| `cmd/dusk/` | Reference CLI over the public API: `main.go` (flags, errors), `report.go` (assembly), `render.go` (text/JSON)                                        |

`cmd/dusk` is an executable specification, not a product: it calls every exported function, and every
documented edge case is reachable with a single flag. Its exit contract is part of that — polar geometry
is a result, so the report renders and exits 0; only a misused command line (`usage:`) and an
out-of-range date (`unsupported date:`) exit 1, told apart by the message rather than the status.

## Key Conventions

- All angles in **degrees** (trig helpers in `trig.go` handle conversion)
- Angle normalization via `mod360()` and `mod24()` helpers
- Longitude is **east-positive, west-negative** (New York is -74.006)
- Meeus algorithms preferred; `solarMeanAnomaly(J)` takes days, not centuries
- `Observer` constructed via `NewObserver` — validates once at creation, fields unexported
- **The calendar day is a type, not a convention.** `SunriseSunset`, `Twilight` and
  `MoonriseMoonset` take a `Date{Year, Month, Day}`; `DateIn(t, loc)` converts an instant.
  A `time.Time` day would be read in the observer's zone, where a `time.UTC` midnight falls
  on the previous day west of Greenwich. Internally, solar builds UTC midnight and lunar
  builds true local midnight
- `LunarPhase` is the exception to the day regime: it takes an **instant**, not a day, and no
  `Observer` — phase is Sun-Earth-Moon geometry, so the observer is irrelevant
- `Twilight(date, obs, depression)` returns **both boundaries on the queried day** — one
  `Horizon` governs the day, so either both exist or neither does. Overnight darkness is two
  calls at the call site
- **The text report rounds to the minute; the JSON does not.** `cmd/dusk`'s timeline rounds
  where an event enters it, not at the `Format` call — the day-marker logic compares against
  the report's day, so a 23:59:45 sunset has to round to tomorrow's 00:00 _before_ that
  comparison. JSON keeps its seconds as the machine-readable answer, so the two renderings
  of one event may differ by up to half a minute, deliberately
- Zero-value `time.Time` signals "event did not occur" — check with `.IsZero()`
- **Polar geometry is a value, not an error.** `SunEvent.Horizon` / `TwilightEvent.Horizon`
  are `Crosses` / `StaysAbove` / `StaysBelow`; `Rise`/`Set`/`Dawn`/`Dusk` are zero unless
  `Crosses`. `Noon` is always set and `Duration` is 24h or 0. The names describe the geometry
  because at a depression angle "circumpolar" and "never rises" meant the opposite of the
  condition -- which is why those two sentinels are gone. `MoonEvent` is untouched:
  `AboveHorizon` answers a different question
- `error` returns for date out of range (validated at all public entry points)
- **Sentinel errors are `const`, not `var`** — declared as the unexported `stringError` string type
  in `dusk.go` so they cannot be reassigned. New sentinels follow that pattern, not `errors.New`
- Table-driven tests everywhere, expected values from USNO/Stellarium/Meeus. Tolerances that
  reference data actually supports: **2 minutes** for sunrise/sunset, **2 minutes** for civil
  twilight, **4 minutes** for nautical and astronomical twilight (a 12-18° depression
  amplifies declination error, so twilight does **not** inherit sunrise's figure),
  **1 minute** for moonrise/moonset (measured margin is tens of seconds since the
  parallax-corrected threshold landed), **1-2%** for lunar illumination
- **A pin is either a reference value or a regression pin, and the comment says which.**
  USNO's one-day service publishes sunrise/sunset and civil twilight only, so the nautical
  pin in `solar_test.go` is uncorroborated and labelled as such. Record the measured margin
  beside a tolerance so the next reader can tell a tight test from a lucky one
- Every test and subtest is parallel (`paralleltest`), so accumulating state across subtests
  is a race — check table-wide properties in their own sequential test instead

## Lint posture

`.golangci.yml` runs `default: all` and disables only what fights this repo's deliberate design.
Each disable carries a **reason that survives reading the findings**, and no finding count, since a
count goes stale with every code change. That is the file's own rule, and the bar for adding another:
read the findings and write down why they are wrong here.

- Terse Meeus notation (`T`, `M`, `Lp`, `Mp`, `h0`) is permitted by name in the `varnamelen`
  ignore list and by disabling `gocritic`'s `captLocal`; a new one-letter name needs an entry
- gofumpt and goimports run **inside** golangci-lint, which is the single definition of formatted
  this repo has **for Go**. Two `PostToolUse` hooks in `.claude/settings.json` act on each Go file
  an `Edit` or `Write` touches, reading its path from the hook's stdin JSON: one runs
  `golangci-lint fmt` on it, so it applies exactly the gofumpt extras `.golangci.yml` enables,
  and the other runs `go test -count=1 -short ./...` and reports the last line
- **`bun fmt` is the same thing for every file that is not Go** — Markdown, JSON and YAML — run
  by `task docs` and configured by the `[fmt]` table in `bunfig.toml`.
  `embeddedLanguageFormatting = "off"` is the load-bearing setting: the default rewrites source
  inside fenced blocks, and this repository's documents quote their own compiled examples.
  The table's ignore patterns name what is out of scope and why.

## Gotchas

- Moonrise/moonset iterates minute-by-minute (1440 iterations) — slow by design
- `solarHourAngle` returns `(float64, Horizon)` — the angle is zero and meaningless unless the Horizon is `Crosses`
- **The two solar boundaries are solved independently, not mirrored.** `solarCrossing` takes
  a first symmetric estimate about transit, then re-solves each boundary against the
  declination at its own instant — near an equinox declination moves ~0.4°/day, so the
  afternoon half-day really is shorter. Against JPL DE421 the reported skew matches to the
  second and every boundary in `TestSunriseSunset_AgainstEphemeris` is within ~10s
- **`solarEclipticLongitude` is referred to the equinox of date** via its `1.71946·T`
  perihelion term. Dropping it (as before v5.2.0) refers the longitude to J2000 while the
  obliquity is of date — an error that grows ~1.7° a century, vanishes at the solstices and
  so masquerades as an equinox asymmetry. USNO's minute rounding cannot see it; DE421 can
- `solarHourAngle` takes `depression` (positive degrees below horizon) for twilight reuse; pass 0 for sunrise/sunset
- `eclipticToEquatorial` applies full nutation (Δψ + Δε); `solarDeclination` uses mean obliquity only (intentional asymmetry — NOAA simplified method for sunrise/sunset)
- **The Moon's horizon threshold is _positive_ and the Sun's is negative.** Meeus's lunar
  `h0 = 0.7275·π − 0.5667` is about **+0.125°**, because horizontal parallax outweighs
  refraction for the one body close enough for it to matter; the Sun's is −0.833°. The
  scan therefore compares `altitude > h0`, not `altitude > -h0`. Using 0.833 for both —
  which this code did until v4.1.0 — biases every moonrise early and every moonset late by
  5–12 minutes. `h0` is also recomputed per sample from the Moon's true distance, so it is
  a function, not a constant
- **A reported moon crossing is interpolated, and lands in `[cur−1m, cur)`.** That
  half-open interval is an invariant, not an implementation detail: it is what keeps the
  scan's closed upper bound from filing an event under the next calendar day, and it is
  what `FuzzMoonriseMoonset` asserts. `crossingInstant` interpolates on the difference
  `altitude − h0`, never on altitude against a fixed threshold
- **An unexported function with a test is invisible to `unused`.** The gate cannot tell you
  when the last production caller disappears — this bit twice, with `solarPosition` and
  then `lunarPosition`. After deleting or rerouting a call site, `grep` for the callee
- **Nothing in the gate reads prose.** `go build` does not resolve godoc links, `go vet`
  does not check a comment against the code beneath it, and `release-gate`'s walkthrough
  and `CLAUDE.md` rows measure staleness by commit count rather than accuracy. v5.0.0
  deleted five exported symbols and left four doc comments describing them; three survived
  a green gate through every PR in the release, and the fourth was caught only because
  `lll` objected to the line's length. **After deleting or renaming an exported symbol,
  `grep` for its name in comments as well as code**, and treat a doc comment next to
  changed code as part of the change rather than as documentation to revisit later

## Major version bumps

The `/vN` in the module path breaks `.golangci.yml` and `coverage.ratchet` until both
are hand-edited — see the `major-version-bump` skill.

## Releases

No release automation. `CHANGELOG.md` is written by hand. **Tag last**, by hand, after the gate
is green and `WALKTHROUGH.md` has been re-verified against the current source.
