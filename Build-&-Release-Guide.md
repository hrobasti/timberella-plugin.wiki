This document describes the full local build pipeline for Timberella, including environment setup, verification, and release packaging.

## 1. Prerequisites
- **Java Development Kit (JDK) 21** – ensure `java -version` prints 21.x.
- **Git** – required for version control and pulling dependencies.
- **Gradle Wrapper** – already committed; no global Gradle install required.
- **Network access** – resolves dependencies from Maven Central and `https://repo.papermc.io/`.

## 2. Environment Setup
1. Clone or pull the repository.
2. If you need to regenerate the wrapper (e.g., after version bumps):
   ```shell
   gradle wrapper --gradle-version 8.10.2
   ```
3. Verify Java toolchain: `./gradlew -version` should display Java 21.

## 3. Standard Build
```shell
./gradlew clean build
```
- Runs unit tests (`VersionComparatorTest`, etc.).
- Produces a single shaded artifact: `build/libs/Timberella-<version>.jar`.
- Emits Gradle warnings if deprecated APIs are used (currently from the Shadow plugin).

## 4. Testing Tips
- Use `./gradlew test --tests "com.hro_basti.timberella.util.*"` to run only utility tests.
- For faster iteration, skip shading via `./gradlew jar` (not the default release artifact).

## 5. Version Logic & Workflow
The project keeps one canonical version string in `version.properties`:
```
version=x.y.z
```
- Gradle reads this value during configuration and assigns it to `project.version`.
- The `processResources` task injects the same version into `plugin.yml` so Bukkit reports the correct number in `/timberella version`.
- `shadowJar` names the output `Timberella-<version>.jar`, so changing `version.properties` directly affects the artifact filename.

Steps per release:
1. Edit `version.properties` with the new semantic version (e.g., `1.5.0` or `1.5.0-beta1`).
2. Run `./gradlew clean build` – this regenerates `plugin.yml`, updates the shaded JAR name, and ensures tests pass.
3. Commit the change and tag it (`git tag v1.5.0`).
4. Distribute the newly named file from `build/libs/`.

## 6. Release Packaging
1. Copy `build/libs/Timberella-<version>.jar` into a staging folder.
2. Include `THIRD_PARTY_LICENSES.md` and the `licenses/` directory if distributing outside Git.
3. Publish to Modrinth/Hangar as needed (metadata managed via their dashboards).

## 7. Troubleshooting
| Issue | Cause | Fix |
| --- | --- | --- |
| Gradle fails with toolchain error | JDK 21 missing or JAVA_HOME points elsewhere | Install JDK 21 and update environment variables |
| Paper API dependency missing | Repo blocked by firewall | Allow outbound HTTPS to `repo.papermc.io` |
| Shaded jar missing dependencies | Shadow task skipped | Ensure `./gradlew build` completes and `shadowJar` runs |

## 8. Automation Hooks
- CI servers should run `./gradlew clean build --warning-mode all` to surface deprecations early.
- Consider uploading build outputs to your artifacts storage for archival.
