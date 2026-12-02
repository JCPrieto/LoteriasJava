# Repository Guidelines

## Project Structure & Module Organization

The core application lives in `src/main/java`, organized under the `es.jklabs` package hierarchy (desktop GUI,
utilities, and Firebase JSON helpers). Runtime assets live in `src/main/resources`, with i18n bundles under
`src/main/resources/i18n` and icons under `src/main/resources/img`. Native packaging assets for `jpackage` live under
`src/main/jpackage` (currently Linux-specific resources/scripts). Build packaging is configured in `pom.xml`, with
assembly rules in `src/assembly/cfg.xml`. Top-level launchers (`LoteriaDeNavidad.sh`, `LoteriaDeNavidad.bat`) run the
packaged JAR.

## Build, Test, and Development Commands

Use the Maven Wrapper to run the project’s pinned Maven version. On Windows, use `.\mvnw.cmd`.

- `./mvnw clean package`: compiles Java 25 sources, copies dependencies into `target/libs`, builds
  `target/LoteriaDeNavidad-<version>.jar`, and produces a distributable ZIP via the assembly plugin.
- `./mvnw -Pdist-linux package`: builds Linux native package (`.deb`) using `jpackage`.
- `./mvnw -Pdist-windows package`: builds Windows native package (`.msi`) using `jpackage`.
- `./mvnw -Pdist-mac package`: builds macOS native package (`.dmg`) using `jpackage`.
- `./mvnw test`: runs the unit test suite.
- `./mvnw -Pcoverage verify`: runs verification with JaCoCo XML coverage report generation.
- `java -jar target/LoteriaDeNavidad-<version>.jar`: runs the app locally after a build.
- `./LoteriaDeNavidad.sh` or `LoteriaDeNavidad.bat`: runs the packaged JAR placed alongside these scripts.

## Coding Style & Naming Conventions

Follow the existing Java style: 4-space indentation, `UpperCamelCase` for classes, `lowerCamelCase` for methods/fields,
and `UPPER_SNAKE_CASE` for constants. Keep package names lowercase (`es.jklabs...`). No automated formatter is
configured, so match surrounding style in modified files.
When adding XML parsing, always harden factories against XXE (disable external entities/DOCTYPE and enable secure
processing).

## Testing Guidelines

Tests live in `src/test/java` and use JUnit 5 + Mockito. Use `*Test.java` naming and keep tests focused on utility
classes and non-GUI logic where possible.
After introducing code changes, review and run the unit tests for the modified classes. If tests fail, fix them before
proceeding. Whenever a new public class or public method is added, implement its corresponding unit test.
For Swing panels, create components on the EDT (`SwingUtilities.invokeAndWait`) and stop any active `Timer` in tests
to avoid cross-test interference from background refreshes.
For asynchronous waits in tests, prefer Awaitility over `Thread.sleep()`; keep EDT flushes inside the awaited condition
when the code under test completes through Swing callbacks.
For Swing components that launch asynchronous work and create external collaborators (network/services), prefer adding
minimal package-private or overridable factory methods so tests can inject mocks without depending on live I/O.
For utility classes that perform direct HTTP calls, prefer package-private test hooks such as connection factories so
tests can cover success/error responses without relying on live network access.
For code that opens desktop integrations such as browser, mail client, or system notifications, prefer package-private
test hooks so unit tests can cover success/error paths without launching real external applications.
For Swing windows or dialogs that are hard to instantiate in headless tests, prefer extracting named/package-private
helpers for asynchronous or external-collaborator logic instead of anonymous private implementations that force tests
to rely on reflection or `Unsafe`.
For tests that touch filesystem paths, `user.home`, loggers, or other JVM-global state, isolate them with `@TempDir`
and restore any modified system properties, static state, or handlers in teardown to keep the suite deterministic.

## Commit & Pull Request Guidelines

Recent history uses short, descriptive summaries (often dependency-related). Use concise, imperative commit messages
like “Update Firebase admin to 9.7.0”. PRs should include a brief description, how to verify locally, and any
screenshots when UI changes are involved.

## Configuration & Runtime Notes

Java 25 is required. Desktop notifications are handled through `two-slices`, using `dbus-java` for the Linux D-Bus
backend; keep any notification backend changes documented in the README and the "Acerca de" dialog. Native profiles must
invoke `jpackage` from `${java.home}` so the packaged runtime matches the JDK running Maven. Keep distributed JVM
options synchronized across all three `jpackage` profiles and the top-level `.sh`/`.bat` launchers; all current
distributions enable `-XX:+UseCompactObjectHeaders`.
Linux native packaging uses explicit `--linux-package-deps` alternatives to improve compatibility between Ubuntu 22.04
and 24.04+.
The release pipeline also dispatches Linux `.deb` metadata to the external APT repository updater; keep required
repository secret/variables (`APT_REPO_DISPATCH_TOKEN`, optional `APT_REPO_OWNER`/`APT_REPO_NAME`) aligned with
`.github/workflows/release.yml`.
APT publication and dispatch details are documented in `docs/apt-repository-cicd.md`.
Release notes/changelog are maintained in `CHANGELOG.md` and should be updated on version bumps. Version bumps must also
add the corresponding dated release entry to the Linux AppStream metadata in
`src/main/jpackage/linux/loteriadenavidad-LoteriaDeNavidad.metainfo.xml`. After changing this metadata, run
`appstreamcli validate` when available and resolve validation errors before release.
Version bumps should follow semantic impact: patch for fixes, dependency maintenance and testability improvements;
minor for user-visible features or new distribution capabilities; major only for breaking changes.
