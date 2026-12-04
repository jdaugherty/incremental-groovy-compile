# AGENTS.md

A Gradle plugin, `io.github.jdaugherty.incremental-groovy`, that compiles Groovy incrementally. Its compiler is a
fork of the classes of Gradle's own Groovy compiler, with the changes of
[gradle/gradle#39622](https://github.com/gradle/gradle/pull/39622) applied. [README.md](README.md) explains what it
fixes, how it is made and how it is measured: read it before changing the compiler.

## Commands

```bash
sdk env install                 # the JDK of .sdkmanrc, Java 21
./gradlew build                 # compile, functional tests, license headers (RAT), about a minute
./gradlew test --tests '*FunctionalTest'   # the tests alone; each runs on the versions of testedGradleVersions in build.gradle
./gradlew rat                   # license headers only
./gradlew centralBundle         # what a release would upload, in build/central-bundle
./gradlew benchmark -Pbenchmark.size=small   # minutes to half an hour; never part of build
```

`./gradlew build` is what CI runs, and has to pass before a change is done.

## Layout

| Path            | What it is                                                                                           |
|-----------------|------------------------------------------------------------------------------------------------------|
| `src/main`      | The plugin and its task, Groovy, `@CompileStatic`. The only public API.                              |
| `src/impl`      | The compiler, Java 17, mostly forked from Gradle. Loaded by its own class loader (`ImplementationLoader`), reached only through `CompilerBackend`. |
| `src/worker`    | The classes that run in the compiler daemon, Java 8, forked from Gradle.                             |
| `src/test`      | Spock functional tests that run real builds with TestKit on every supported Gradle version.          |
| `src/benchmark` | The benchmark, run by hand or by the Benchmark workflow.                                             |
| `gradle/*.gradle` | Script plugins applied by `build.gradle`: publishing, the upstream import, the benchmark.          |

## Rules

1. **Forked files stay close to Gradle.** A file whose header says it is derived from Gradle is compared with
   upstream when moving to a new Gradle version. Change in it only what the fix needs: no reformatting, no renames,
   no cleanup. Keep Gradle's license header and the "derived from" note. Files that are new here
   (`SaltedCache`, `StashedClassFiles`, `GroovyCompilerBackend`, ...) are not bound by this.
2. **Never run `importUpstream` into the project** unless asked: it overwrites the forked files and the changes
   made to them. Import into a scratch directory with `-PimportInto=` and compare.
3. **The Gradle version is not a dependency to bump.** `src/impl` and `src/worker` compile against the jars of the
   wrapper's distribution and use internal classes of Gradle. Moving the wrapper, `FIRST_SUPPORTED` and
   `FIRST_UNSUPPORTED` in `IncrementalGroovyPlugin`, `testedGradleVersions` in `build.gradle` and the table of
   supported versions in the README go together, as described under "Moving to a newer Gradle version" in the README.
4. **`src/worker` is Java 8** and must not depend on Groovy classes beyond what Gradle's worker does, nor on
   `src/impl` or `src/main`. `src/main` must not refer to classes of `src/impl` except through `CompilerBackend`.
5. **Every file has a license header.** `./gradlew rat` fails the build otherwise. New files take the header of
   `build.gradle`, "Copyright the original author or authors"; Markdown is exempt.
6. **A change of behavior has a functional test**, written as the existing ones are: a build that fails or
   recompiles too much with Gradle alone, and does not with the plugin, for each Gradle version.
7. **Benchmark numbers in the README come from the Benchmark workflow** on a GitHub-hosted runner, not from a
   local run. Do not edit them by hand.
8. Gradle scripts use the lazy APIs (`tasks.register`, `tasks.named`, `configureEach`, providers) and keep task
   actions free of `project`, so that the configuration cache keeps working.

## Style

- Commit subjects are a plain imperative sentence saying what the commit does, such as "Take over the timeout of
  the GroovyCompile task". No prefixes, no trailing period.
- Comments and documentation say why, in full sentences, as the existing ones do.
- `.editorconfig` has the formatting: four spaces, LF, 120 columns.

## CI and releases

- `build.yml`: `./gradlew build` on pushes and pull requests; on `main` it also publishes a signed snapshot.
- `release-notes.yml`: keeps the draft of the next GitHub release, for the version of `gradle.properties`.
- `release.yml`: publishing a GitHub release stages the version on Maven Central, waits for the `release`
  environment to be approved, releases it, and opens the pull request to the next snapshot.
- `benchmark.yml`: started by hand.

Never publish a GitHub release, push a `v*` tag, or run `publishToMavenCentral` or `releaseMavenCentralDeployment`
unless asked to: a release to Maven Central cannot be undone. Actions in workflows are pinned to a commit, with the
version in a comment; Dependabot moves them.
