# library-template

Template for [Polyvariant](https://github.com/polyvariant) libraries: Scala 3, cross-built for
JVM / JS / Native on [sbt-typelevel](https://typelevel.org/sbt-typelevel/), with CI, publishing,
Scala Steward, and Mergify wired up.

## Using this template

1. Click **"Use this template"** in GitHub's UI to create your repository.
2. Rename the library everywhere it's referenced:
   - `name := "library-template"` in `build.sbt`
   - the `org.polyvariant.librarytemplate` package and the sample `LibraryTemplate` object/test
   - this `README.md`
3. Adjust `build.sbt`: `tlBaseVersion`, `startYear`, `developers`, and the set of cross
   platforms (`JVMPlatform`, `JSPlatform`, `NativePlatform`) you actually want to build.
4. Regenerate the GitHub Actions workflows after any build change:
   ```
   sbt githubWorkflowGenerate
   ```
   (Mergify config regenerates via `sbt mergifyGenerate`.)
5. Delete the sample `LibraryTemplate` source/test and start writing your library.

## What's included

- **sbt-typelevel** — cross-building (JVM/JS/Native), MiMa binary-compatibility checks,
  header + scalafmt checks, and Sonatype publishing on tag.
- **Generated CI** (`.github/workflows/`) — do not hand-edit; change `build.sbt` and rerun
  `sbt githubWorkflowGenerate`.
- **Scala Steward** (`.scala-steward.conf`) with a 7-day cooldown.
- **Mergify** (`.mergify.yml`) — auto-merges Steward's patch/minor PRs once CI is green.

## Publishing

For the first release, push a tag: `git tag v0.1.0 && git push origin v0.1.0`. CI then runs
`tlCiRelease`.

After that, in public repositories, a monthly "Suggested release" issue lists any unreleased changes.
Comment `/release` on it (you need write access) to create that patch release. For any other version,
push a tag as above.

Publishing needs the usual sbt-typelevel secrets: `PGP_SECRET`, `PGP_PASSPHRASE`,
`SONATYPE_USERNAME`, `SONATYPE_PASSWORD`.

## License

Apache 2.0.
