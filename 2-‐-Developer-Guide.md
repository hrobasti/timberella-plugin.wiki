This document targets contributors who need to build Timberella from source, extend functionality, or troubleshoot code-level issues.

## 1. Repository Layout
```
plugins/timberella-plugin/
├─ build.gradle          # Paper plugin build script (shadowJar enabled)
├─ settings.gradle       # Includes ../turtle-lib via composite build
├─ src/main/java/...     # Plugin source
├─ src/main/resources/   # Config + locale templates
└─ THIRD_PARTY_LICENSES.md
```
Timberella depends on `plugins/turtle-lib` via Gradle composite build, so ensure that repository is checked out as a sibling (`../turtle-lib`).

## 2. Tooling & Requirements
- **Java 21** (Temurin or equivalent). Configure `JAVA_HOME` accordingly.
- **Gradle Wrapper** (do not install system Gradle; use `./gradlew` / `gradlew.bat`).
- **Git** for version control.
- IDE of choice (IntelliJ IDEA, VS Code with Java extensions). Enable annotation processing.

## 3. Building & Testing
```bash
./gradlew clean build        # compiles + runs tests + produces shaded jar
./gradlew shadowJar          # only build the shaded Paper artifact
./gradlew test               # run unit tests (currently VersionComparator focus)
```
Artifacts land in `build/libs/timberella-paper-<version>.jar`.

## 4. Versioning Strategy
- `version.properties` holds the release version. If absent, Gradle falls back to `gradle.properties`.
- Update `version.properties` when cutting releases; commit the change so `paper-plugin.yml` and binary names stay in sync.
- Tag releases following `vMAJOR.MINOR.PATCH` (e.g., `v1.3.0`).

## 5. Coding Guidelines
- **Language features:** Java 21, prefer records/sealed classes only when they do not inflate bytecode for plugin targets.
- **Nullability:** Use `Objects.requireNonNull` for constructor dependencies and explicit null checks for API inputs.
- **Logging:** Route player-facing output through `MessageService`. Use `getLogger()` for console-only diagnostics.
- **MiniMessage:** All user-visible strings live in `lang/*.yml`. Do not inline MiniMessage strings in code.
- **Configurability:** Any new features must expose toggles/fallbacks in `config.yml` with sane defaults.

## 6. Working with turtle-lib
- turtle-lib lives at `../turtle-lib` and is included via composite build (`includeBuild("../turtle-lib")`).
- When editing turtle-lib, run `./gradlew :plugins:turtle-lib:publishToMavenLocal` if you need to test the published artifact path; otherwise the composite build auto-picks up source changes.
- Shared helpers used today: `MessageService`, `LangLoader`, `UpdateChecker`, `ConfigWatcher`, `VersionComparator`.

## 7. Localization Workflow
1. Add keys to `src/main/resources/lang/en_US.yml` first.
2. Mirror keys across other locales (machine translations acceptable, but mark TODOs if manual review is pending).
3. Run the plugin once; `MessageService` syncs new keys into deployed `plugins/Timberella/lang/` files without overwriting user customizations.
4. Keep placeholders consistent (`<prefix>`, `<prefix_label>`, `<player>`, etc.). Document any new placeholders in the Server Admin User Guide.

## 8. Testing & QA
- **Unit tests:** Add or extend tests under `src/test/java`. Prefer deterministic tests (no Bukkit mocks unless necessary).
- **Manual QA:** Stand up a Paper test server, copy the shadowed JAR, enable debug logging (`log-detail: true`), and exercise commands + modules.
- **Performance:** Use timings or Spark to verify large tree operations remain below target thresholds; adjust `batch-size` defaults cautiously.

## 9. Release Checklist
1. Update `CHANGELOG` (if applicable) and `version.properties`.
2. Run `./gradlew clean build` and ensure tests pass.
3. Verify `THIRD_PARTY_LICENSES.md` reflects dependency changes.
4. Publish release artifacts (GitHub Releases, Modrinth, Hangar as applicable).
5. Update README/wiki snippets if user-facing behaviour changed.

## 10. Contributing
- Fork the repository, create feature branches (`feature/<topic>`), and open pull requests against `main`.
- Keep commits focused; reference issue numbers in commit messages when relevant.
- Expect code review focusing on API stability, permissions security, and localization.
- Portions of the codebase were created with AI assistance; always review generated patches for Paper compliance and licensing.

Happy hacking! Reach out via issues or discussions if you need clarification on internal helpers or release automation.

## 11. FAQ Snippets
- **Why does Gradle fail to find turtle-lib?** Ensure `../turtle-lib` exists relative to the Timberella repo. If you prefer a published artifact, remove the composite include and depend on the Maven coordinate instead.
- **Tests won’t run because Bukkit classes are missing.** Unit tests avoid Bukkit APIs; if you add integration-style tests, use lightweight stubs or a mocking library. Never spin up a server inside Gradle.
- **Shadow jar exploded to huge size — what changed?** Check for accidental `implementation` scope dependencies (e.g., Paper API) or debug jars added to the runtime classpath. Only `turtle-lib`, MiniMessage, Gson, and bStats should be shaded.
- **How do I add a new config option safely?** Add it to `config.yml`, provide a default, document it in the Server Admin Guide, and ensure `ConfigDefaults` merge won’t overwrite user values. Emit a log entry when applying fallback values.
- **Can I script releases?** Yes — wire `./gradlew clean build` plus your upload tooling (GitHub CLI, Modrinth API). Keep secrets out of the repo and prefer CI variables.
