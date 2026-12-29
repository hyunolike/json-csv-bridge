# Releasing

This repository publishes two artifacts. Both v2.2.0 modules are available on Maven Central
and JitPack.

| Artifact | Maven Central | JitPack |
| --- | --- | --- |
| Core library | `io.github.hyunolike:json-csv-bridge` | `com.github.hyunolike.json-csv-bridge:json-csv-bridge` |
| Spring Boot starter | `io.github.hyunolike:json-csv-bridge-spring-boot-starter` | `com.github.hyunolike.json-csv-bridge:json-csv-bridge-spring-boot-starter` |

JitPack uses module-specific coordinates for this multi-module build. The repository-level
coordinate `com.github.hyunolike:json-csv-bridge` aggregates both modules, including the
Spring Boot starter. Use the core module coordinate to keep Spring out of the runtime.
The `group` in `gradle.properties` controls the Central coordinates, not the JitPack group.

## v2.2.0 publication record

Both modules were published through the Central Portal's signed-bundle upload on
2026-12-30 (Asia/Seoul). The bundle was built from tag `v2.2.0`, commit
`2cdc93e153c8f1414bc9794e8ca404f604e6c8ec`.

- Deployment ID: `6e3b7461-c7e5-4fcc-8730-b7225dae47df`
- Signing key fingerprint: `66C4B239D51B2791049465FE2457B512B3EBCC66`
- Public key server: `keyserver.ubuntu.com`
- Both Central POM URLs listed below return HTTP 200.
- A separate consumer resolved both modules using only `mavenCentral()` and ran a JSON
  to CSV conversion. The core runtime had no Spring dependencies, and both downloaded
  JARs matched the signed bundle.

The existing Actions workflow was not used for this Central upload. Its authenticated
OSSRH-compatible upload and Portal transfer still need separate verification before
relying on automated Central releases.

## One-time setup

### 1. Claim the `io.github.hyunolike` namespace

The `io.github.hyunolike` namespace is verified in the project's Central account.
Maven Central only accepts a `groupId` you can prove you own. When setting up another
account or namespace, sign in at <https://central.sonatype.com> and follow the Portal's
namespace verification prompt.

### 2. Create a signing key

Central requires every artifact to carry a PGP signature.

```bash
gpg --full-generate-key                       # RSA, 3072+ bits, no expiry
gpg --list-secret-keys --keyid-format=long    # note the key id
gpg --keyserver keyserver.ubuntu.com --send-keys <KEY_ID>   # publish the public key
gpg --armor --export-secret-keys <KEY_ID>     # this whole block becomes SIGNING_KEY
```

### 3. Add the repository secrets

In **Settings → Secrets and variables → Actions**:

| Secret | Value |
| --- | --- |
| `SIGNING_KEY` | the full `-----BEGIN PGP PRIVATE KEY BLOCK-----` export |
| `SIGNING_PASSWORD` | the key passphrase (empty if the key has none) |
| `MAVEN_CENTRAL_USERNAME` | user token name from the Central portal |
| `MAVEN_CENTRAL_PASSWORD` | user token password from the Central portal |

Generate the user token under **Account → Generate User Token** on the Central portal —
this is not your login password.

## Cutting a release

1. Bump `version` in `gradle.properties`.
2. Update the version shown in the four README files and in `examples/`.
3. Merge to `develop`.

The `Release` workflow reads `version` from `gradle.properties`
on every push to `develop`; when no matching tag exists yet it runs lint and tests,
creates the `v<version>` tag, wakes the JitPack build, and attempts the Central upload
for both modules when publishing credentials exist. Merges that do not change the version
find the tag already present and stop early.

An Actions run marked successful does not prove Central publication: the upload step is
skipped when credentials are missing. A Git tag also does not create a GitHub Release page.
Check the publishing step and the actual artifact URLs before announcing a release.

The build uses Gradle's `maven-publish` task with the OSSRH-compatible endpoint. Sonatype's
[Maven-API-like publishing instructions](https://central.sonatype.org/publish/publish-portal-ossrh-staging-api/)
include a separate transfer to the Central Portal. Validate that authenticated path and
complete the Portal release before marking Central publication complete; it has not been
verified for this project yet.

Pushing a tag by hand still works and takes the same path, except that the workflow
refuses a tag that disagrees with `gradle.properties`:

```bash
git tag v2.2.0 && git push origin v2.2.0
```

### Before the credentials exist

Until `SIGNING_KEY` and `MAVEN_CENTRAL_USERNAME` are set, the workflow still tags the
release so JitPack picks it up, and skips only the Central upload with a notice. Merging
to `develop` will not start failing because the Actions publishing credentials are absent.

### Recovering an unpublished, already-tagged version after setup

v2.2.0 is already published to Central and must not be uploaded again. For a future
version whose tag exists but whose Central publication has not completed, first check
the Portal deployment and artifact URLs. Resume an existing deployment when possible.

Adding credentials and rerunning the workflow on `develop` is not sufficient when the
version tag exists: the version check stops that branch run early. If no deployment can
be resumed and the artifacts have not been published, dispatch against that unpublished
tag without deleting or moving it. Replace `vX.Y.Z` with the actual unpublished tag:

```bash
gh workflow run release.yml --ref vX.Y.Z
```

The workflow checks that the tag matches that commit's `gradle.properties`. Confirm the
upload ran, complete any required Central Portal transfer and release, then check both
POM URLs for that version return HTTP 200. These v2.2.0 URLs are confirmed examples:

```text
https://repo.maven.apache.org/maven2/io/github/hyunolike/json-csv-bridge/2.2.0/json-csv-bridge-2.2.0.pom
https://repo.maven.apache.org/maven2/io/github/hyunolike/json-csv-bridge-spring-boot-starter/2.2.0/json-csv-bridge-spring-boot-starter-2.2.0.pom
```

Finally resolve both modules in a clean consumer project, check that the core does not
bring in Spring, and update the four READMEs from pending to published. Do not announce
publication based only on a green workflow or a successful staging upload.

### Publishing a signed bundle through the Portal

The verified v2.2.0 path did not require a Portal API token:

1. Build both modules from the release tag, including the main, sources and Javadoc JARs,
   POMs and Gradle module metadata.
2. Arrange them under `io/github/hyunolike/<artifactId>/<version>/`. Add a detached ASCII
   PGP signature for each artifact and checksums for the original files. Publish the public
   key to a Central-supported key server and verify every signature locally.
3. ZIP that Maven repository layout and use **Publish Component** in the Central Portal.
   Include both modules in the same bundle.
4. Wait for both components to pass validation, then use **Publish**. Published versions
   cannot be modified or removed.
5. Confirm the public artifact URLs and install both modules in a separate consumer project
   using only `mavenCentral()`. Verify that the core works without Spring before updating
   installation instructions.

See Sonatype's [bundle upload requirements](https://central.sonatype.org/publish/publish-portal-upload/)
and [artifact requirements](https://central.sonatype.org/publish/requirements/).

### Why tagging and publishing live in one workflow

A tag created with the default `GITHUB_TOKEN` does not trigger other workflows — GitHub
blocks that to avoid loops. Splitting "create the tag" and "publish the tag" into two
workflows would leave the second one never running.

## Running a publish locally

```bash
export SIGNING_KEY="$(gpg --armor --export-secret-keys <KEY_ID>)"
export SIGNING_PASSWORD='…'
export MAVEN_CENTRAL_USERNAME='…'
export MAVEN_CENTRAL_PASSWORD='…'

./gradlew publishAllPublicationsToMavenCentralRepository
```

Without `SIGNING_KEY` the signing step is skipped, so ordinary builds and JitPack builds
need no key at all. To check what would be uploaded without touching the network:

```bash
./gradlew publishToMavenLocal   # writes to ~/.m2/repository/io/github/hyunolike/
```

## Notes

- `centralRepositoryUrl` in `gradle.properties` points at Sonatype's OSSRH-compatible
  endpoint for the Central Portal. Sonatype has changed these endpoints before, so if an
  upload is rejected with a 401/404, check the current URL in the
  [Central Portal documentation](https://central.sonatype.org/publish/publish-portal-ossrh-staging-api/)
  and update that one property.
- The `javadoc` jar is empty because the sources are Kotlin and the project does not run
  Dokka. Central only requires the file to be present, but adding Dokka would make the
  published Javadoc actually useful.
