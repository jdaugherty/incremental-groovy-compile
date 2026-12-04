# Contributing

Thank you for your interest in this project.

## Setting up

The build needs Java 21, the version in `.sdkmanrc`. With [SDKMAN!](https://sdkman.io/):

```bash
sdk env install
./gradlew build
```

`./gradlew build` compiles the plugin, runs the functional tests on every supported Gradle version, and checks
that every file has a license header. It is what the pull request is built with.

## Making a change

- Read "How it is made" in the [README](README.md) first. Most of the compiler is derived from Gradle, and those
  files, which say so at their top, are kept as close to Gradle's as the fix allows: change only what is needed,
  and leave their formatting alone.
- A change of behavior comes with a functional test in `src/test` that shows what Gradle does alone and what the
  plugin does.
- New files take the license header of the other files. Markdown needs none.
- If the change affects what is recompiled or how long it takes, say so in the pull request: a maintainer can run
  the Benchmark workflow on it.
- Support for another Gradle version is a change of its own, see "Moving to a newer Gradle version" in the README.

## Pull requests

Open the pull request against `main`. A maintainer labels it `enhancement`, `bug`, `documentation` or
`maintenance`, which is the heading it gets in the release notes.

## Reporting a problem

Open an issue with the versions of Gradle, Groovy and the plugin, and, if you can, a small project that shows it. A
compilation that fails or compiles too much only incrementally is best shown by the two builds and the change
between them.

For a security problem, use "Report a vulnerability" under the Security tab of the repository instead of an issue.

## License

Contributions are licensed under the [Apache License 2.0](LICENSE).
