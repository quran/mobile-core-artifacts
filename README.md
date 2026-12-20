# mobile-core-artifacts

The Maven repository of [mobile-core](https://github.com/quran/mobile-core)'s Android and JVM artifacts, served by
GitHub Pages at `https://quran.github.io/mobile-core-artifacts/maven`.

```kotlin
// settings.gradle.kts
dependencyResolutionManagement {
    repositories {
        maven("https://quran.github.io/mobile-core-artifacts/maven") {
            content { includeGroup("com.quran") }
        }
    }
}
```

```kotlin
implementation("com.quran:mobile-core:<version>")
```

Versions before 0.2.0 were published as `com.quran:mobile-sync`.

## How it's maintained

Don't push here by hand. mobile-core's `Release` workflow adds each release, removes the versions
`retention.json` no longer keeps, and replaces `main` with a single commit, so old artifacts don't accumulate in
the history. See "Releases" in mobile-core's README.

`retention.json`:

- `keep_last`: how many of the newest releases to keep (prereleases stay until a newer release ships).
- `keep`: versions to keep regardless, for an app branch that still builds against an older one.

A change to `retention.json` takes effect with the next release.
