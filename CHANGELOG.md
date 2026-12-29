# Changelog

Every release of apogee-console, newest first. Each is a `vX.Y.Z` tag with a GitHub
release carrying its section; the `grav` line in `grav.toml` says which
compiler versions it builds with.

## Unreleased

## 0.3.1 (2026-12-29)

- Needs grav 1.25.0 or later, and the new releases of the packages it depends on.

## 0.3.0 (2026-12-29)

- Needs grav 1.24.0 or later (variadic methods).
- `choice("Where?", "staging", "production")`, `output.bulletList("a", "b")` and
  `console.call("make:wizard", "Ada", "1")`: the items written out, beside the
  forms that take an `Array`. An array spreads too: `choice(question, ...names)`.
- **Fixed: a `CommandStarting` listener that threw kept an isolated command's
  lock** for a day, and its exception ended the program. The lock is released, and
  the exception is an error block and exit code 1, as one from `handle()` is.
- The examples use `fn main(args: Array<string>) -> int`.

## 0.2.5 (2026-12-09)

- Needs grav 1.15.0 or later: with 1.14, the standard library's `Pool` and
  `Locale` hid names of the packages' own.
- The library imports what it uses from other packages by name
  (`import { A, B } from "pkg"`), so a name a dependency adds in a later
  release cannot change what this package means (`grav lint`'s
  `explicit-imports`). Some checks read more plainly (`xs.isEmpty()`).
- Dependencies moved to their new releases: apogee-support 0.2.1, apogee-container 0.2.1, apogee-events 0.2.1, grav-cache 0.2.5.

## 0.2.4 (2026-11-28)

### Fixes

- A Redis connection shared by several threads (the cache, session and queue-dashboard stores, used by a multi-threaded server or queue worker) no longer mixes up replies or stalls: every command is one locked round trip (grav-redis 0.2.2). Uses the new releases of grav-cache.

## 0.2.3 (2026-11-27)

### Fixes

- Database connections that the server dropped while idle (MySQL's `wait_timeout`, a restart, a proxy's idle limit) reconnect on their next use instead of failing with "server has gone away" (grav-db 0.2.1). Uses the new releases of grav-cache.

## 0.2.2 (2026-11-25)

### Dependencies

- Uses grav-cache 0.2.2 (from their GitHub tags).

## 0.2.1 (2026-11-20)

### Requirements

- Uses the 0.2.1 release of grav-cache.

## 0.2.0 (2026-11-20)

### Requirements

- Needs grav 1.9.0 or later, and uses the 0.2.0 releases of the packages it
  depends on.

## 0.1.1 (2026-11-19)

- Uses the newer releases of grav-cache, grav-orbit, grav-db (faster row loading and query building in grav-orbit and grav-db).

## 0.1.0 (2026-11-19)

The first tagged release. Needs grav 1.7.0 or newer.

The command line of an [Apogee](https://github.com/venomous-maker) app, as Laravel's Artisan. It has:
