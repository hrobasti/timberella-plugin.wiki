Everything you need to produce a Timberella release, from setup to packaging.

## 1️⃣ Prerequisites
- **JDK 21** – `java -version` should print 21.x.
- **Git** – for cloning + tagging.
- **Gradle wrapper** – already checked in; no global installation required.
- **Network access** – resolves dependencies from Maven Central + `https://repo.papermc.io/`.

## 2️⃣ Environment Setup
1. Clone the Timberella repo. To work with the latest `turtle-lib` source, clone it right next to Timberella:
   ```
   /workspace/
     timberella-plugin/
     turtle-lib/
   ```
2. Need to regenerate the wrapper after a version bump? Run `gradle wrapper --gradle-version 8.10.2` once.
3. Verify your toolchain: `./gradlew -version` should mention Java 21.
4. IDE import tips:
   - Import the Timberella folder via your IDE’s Gradle wizard.
   - Refresh Gradle afterwards (IntelliJ: *Reload All Gradle Projects*, VS Code: *Gradle: Refresh* + *Java: Clean the Java Language Server Workspace*) to clear stale errors about `com.hro_basti.pluginlib.*`.
   - Stick to the wrapper (`./gradlew` / `gradlew.bat`) for run/debug configs so everyone uses Gradle 8.10.2.

## 3️⃣ Standard Build
```bash
./gradlew clean build
```
- Runs unit tests (e.g., `VersionComparatorTest`).
- Produces the shaded release at `build/libs/Timberella-<version>.jar`.
- Emits warnings if Gradle/Libraries flag deprecated APIs—check the console when upgrading Gradle.

## 4️⃣ Focused Testing
- `./gradlew test --tests "com.hro_basti.timberella.util.*"` → utility suite only.
- `./gradlew jar` → fast unshaded build for local profiling (not a release artifact).

## 5️⃣ Version Workflow
`version.properties` is the single source of truth:
```
version=x.y.z
```
- Gradle copies that value into `project.version` and expands it into `plugin.yml`.
- `shadowJar` names the final artifact `Timberella-<version>.jar`, so editing the property instantly updates filenames.

Release checklist:
1. Update `version.properties` (e.g., `1.5.0` or `1.5.0-beta1`).
2. Run `./gradlew clean build` to regenerate resources + jar.
3. Commit + tag (`git commit ...`, `git tag v1.5.0`).
4. Publish `build/libs/Timberella-<version>.jar` plus `THIRD_PARTY_LICENSES.md` / `licenses/` if distributing outside Git.

## 6️⃣ Troubleshooting Table
| Issue | Cause | Fix |
| --- | --- | --- |
| Toolchain error | JAVA_HOME not pointing to JDK 21 | Install JDK 21 and update env vars. |
| Paper API missing | Firewall blocks `repo.papermc.io` | Allow outbound HTTPS or add a mirror. |
| Shaded jar missing deps | `shadowJar` skipped | Run `./gradlew build` (it depends on `shadowJar`). |

## 7️⃣ Automation Tips
- CI jobs should run `./gradlew clean build --warning-mode all` to surface deprecations early.
- Upload artifacts + `THIRD_PARTY_LICENSES.md` to your release storage for compliance.