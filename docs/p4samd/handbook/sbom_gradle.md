---
id: sbom_gradle
title: SBOM for Gradle Projects Without a Lockfile
sidebar_label: SBOM for Gradle Projects
---

# SBOM for Gradle Projects Without a Lockfile

The SBOM scanner reads Gradle dependencies from `gradle.lockfile`, the file Gradle writes when dependency locking is enabled. Many Gradle projects, Android apps in particular, do not lock their dependencies, and some teams cannot change the repository to add the lockfiles.

For these projects P4SaMD reads the dependencies **declared** in the build files instead, and adds them to the SBOM marked as declared. Nothing is built: the build files are read as text, Gradle is never run, and no code from your repository is executed.

A declared SBOM lists your direct dependencies with the versions written in the build. It is not the full dependency tree Gradle resolves when it builds the app. Read [What a declared SBOM does not show](#what-a-declared-sbom-does-not-show) before you rely on it, and see [Getting a complete SBOM](#getting-a-complete-sbom) for the two ways to replace it with a resolved one.

## When it applies

A Gradle project is a directory with a `build.gradle` or `build.gradle.kts` file. During every scan, for each Gradle project that has no `gradle.lockfile` of its own:

- If the project has a lockfile, the scanner reads it as usual and nothing on this page applies to it.
- If it has none, P4SaMD reads its declared dependencies.

The root of a multi-project build does not need its own lockfile. Test-only modules (Android `com.android.test` modules) and build-logic projects (convention plugins, `buildSrc`) are not part of the product and are not read as projects.

You do not need to configure anything. The next scan of the software item does it.

## What is read

P4SaMD reads, as text:

- `settings.gradle` or `settings.gradle.kts`: the included projects, the repositories and the version catalogs.
- Version catalogs, such as `gradle/libs.versions.toml`, including bundles.
- `gradle.properties`.
- Each project's build file: the `dependencies` block, constants and properties used in it, `constraints`, and the Android build features.
- Scripts applied with `apply from:`, when they are files in the repository.
- Build logic in included builds and in `buildSrc`: convention plugins, the dependencies they declare, and constants such as `Libs.coreKtx`.

Only the dependencies that end up in the shipped app are listed. Included: `implementation`, `api`, `runtimeOnly`, `coreLibraryDesugaring` and the variants of these for release build types and flavors. Left out: test and debug configurations, `compileOnly`, annotation processors (`kapt`, `ksp`, `annotationProcessor`), lint and build tooling. A configuration name P4SaMD does not recognize is included, so that a SOUP component is not missed.

Some dependencies are added by Gradle plugins rather than written in the build: the Kotlin standard library, the Android data binding and view binding runtimes, and the Spring Boot dependency versions. P4SaMD adds these too.

## Versions and licenses

The version of each dependency is taken from the build: a literal version, a version catalog entry, a constant or property, or a `constraints` block. When a dependency has no version of its own and the project imports a BOM (a `platform(...)` dependency), P4SaMD reads the version the BOM manages.

Licenses, and the versions managed by BOMs, come from the dependencies' Maven POM files, looked up in Maven Central and in Google's Maven repository. Repositories that your build adds on its own, such as JitPack or a vendor repository, are not contacted. Their dependencies are listed without a license, and the warning names those repositories.

A lookup that fails never fails the scan. The dependency stays in the SBOM, without the missing information.

## Recognizing declared components

Declared components appear in the same tables as the others, marked so you can tell them apart.

| Where | What you see |
|---|---|
| Warning above the component table | **Gradle dependencies read from build files**, with the projects concerned, the number of dependencies read and the limits below. Further lines appear only when they apply: dependencies with no version, repositories that were not contacted, build files too large to read, and lookups that were rate limited. |
| Version selector | The snapshot is marked with a warning, like the other [scan warnings](./sbom.md#scan-warnings). |
| Component table | A **Declared** badge next to the version. Its tooltip explains that the component was read from the build files at the declared version. |
| Toolbar | An **N declared** filter that shows only the declared components. It appears only when the snapshot has some. |
| Expanded row and comparison drawer | A **Source** field reading **Declared**. |
| Project-wide view | A package is marked declared when any software item lists it as declared. The filter works there too. |

Components read from lockfiles or other manifests carry no badge.

## Exports

CycloneDX exports, JSON and XML, mark each declared component with the property `p4samd:dependency:resolution` set to `declared`, so the marking travels with the regulatory artifact. SPDX and CSV exports do not carry it.

## Version pinning

Declared versions are stored as written. Gradle version selectors such as `1.+`, `+`, `latest.release`, `latest.integration` and version ranges such as `[1.0,2.0)` are marked with the **unpinned version** badge, and a dependency with no version counts as missing a version. Use the version pinning filters on the SBOM tab to find them. See [Browsing an SBOM](./sbom.md#browsing-an-sbom).

## What a declared SBOM does not show

- **Transitive dependencies.** Only the dependencies your build declares are listed, not the ones they bring in.
- **The versions Gradle selects.** When two dependencies ask for different versions of the same library, Gradle picks one, often the higher. The SBOM shows the version written in the build.
- **Dependencies computed in build code.** Dependencies added in loops, looked up by a computed name, or declared by plugins that are not part of the repository are not seen.
- **Conditions.** A dependency declared inside an `if` is listed whatever the condition.
- **Licenses from other repositories.** Dependencies from repositories other than Maven Central and Google's Maven repository have no license.

Review declared components with these limits in mind when you use the SBOM for SOUP identification, licensing or vulnerability assessment.

## Getting a complete SBOM

A declared SBOM is a starting point. For an SBOM resolved by Gradle, use one of these:

- **Commit the lockfiles.** Enable [Gradle dependency locking](https://docs.gradle.org/current/userguide/dependency_locking.html), run `./gradlew dependencies --write-locks` for each project, commit the `gradle.lockfile` files and scan again. Projects with a lockfile are read from it, and their components carry no **Declared** badge.
- **Import an SBOM from the build.** Generate a CycloneDX SBOM in your own build, for example with the CycloneDX Gradle plugin, and [import it](./sbom.md#importing-an-sbom) on the SBOM tab.

## Accuracy

Before release, the reading of build files was compared with Gradle's own resolution of the direct dependencies of seven public Android and JVM projects written in different styles (Groovy and Kotlin build scripts, version catalogs, `buildSrc`, convention plugins, BOMs). Every direct dependency Gradle resolved was found. The few extra components were declared on purpose, for example desugaring libraries that are packaged into the app. Where versions differed, Gradle had selected a higher version than the one declared.

## On-premise installations

The license and BOM lookups need outbound HTTPS access to `repo.maven.apache.org` and `dl.google.com`. The installation can run a cache for these files inside your cluster, so each file is downloaded once. See [Optional Requirements](../installation/on-premise.mdx#optional-requirements).
