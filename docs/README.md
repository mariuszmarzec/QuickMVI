# QuickMVI documentation

QuickMVI is a Kotlin Multiplatform state-management library built around stores,
intent builders, reducers, and side effects. It provides optional Compose and
navigation artifacts for client applications.

## Canonical documentation

- [Root README](../README.md) — installation coordinates, quick start, examples and API concepts.
- [Changelog](../CHANGELOG.md) — release history.

## Published artifacts

The README documents the public artifacts and dependency coordinates:

- `quickmvi` — core Store/intent APIs.
- `quickmvi-compose` — Compose state collection helpers.
- `quickmvi-navigation` — navigation helpers.

The source is split across the core, Compose and navigation library modules
(with shared Kotlin and platform source sets). Confirm exact module names and
build tasks in `settings.gradle.kts` and the Gradle build files.

## Compatibility and change notes

Changes to public API or intent/reducer/side-effect semantics must update the
README examples and, when released, the changelog. Add migration guidance when
a consumer must change code or dependencies.
