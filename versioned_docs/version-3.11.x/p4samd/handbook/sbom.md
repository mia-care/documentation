---
id: sbom
title: Software Bill Of Materials (SBOM)
sidebar_label: SBOM
---

# Software Bill Of Materials (SBOM)

When developing Software as a Medical Device (SaMD), the Software Bill of Materials (SBOM) is an inventory of the software components, libraries, and dependencies that make up a software item. It covers versioning, licensing, and known vulnerabilities. P4SaMD checks the components of every SBOM against public advisories, see [Vulnerability Detection](./vulnerability_detection.md).

Medical device software must meet strict regulatory standards, such as those set by the FDA, EU MDR, ISO 13485, and IEC 62304. An SBOM accounts for every component, which supports traceability and reduces the risk of security vulnerabilities arising from third-party software.

P4SaMD generates SBOMs natively, so you do not need to run a separate scanning tool in your own CI/CD pipeline and push the result in. Open the **SBOM** tab on a software item's detail page, or the one on the **System Design** page for a project-wide view.

## How SBOMs are generated

For a software item whose **repository link** points to a resolvable git reference (branch, tag, or commit), P4SaMD can generate the SBOM automatically. It clones the linked repository at the resolved reference and scans it server-side to produce a standard [CycloneDX][cyclone-dx] document. The whole process runs inside P4SaMD, so no credentials or tooling are required on your side.

Automatic generation is not available for software items without a resolvable git reference, for example third-party or SOUP components with no linked repository. The SBOM tab shows a banner explaining why, and you can [import a CycloneDX file manually](#importing-an-sbom) instead.

### Triggering a scan

A scan can start in three ways:

- **Manually**: click **Generate SBOM** (or **Re-scan** if one already exists) on the SBOM tab.
- **Automatically on change**: linking a new repository to a software item, or changing which version/ref it points to, triggers a fresh scan.
- **On a schedule**: configure a **daily** or **weekly** automatic scan for a software item from the SBOM tab. The schedule targets the item's active version and shows badges for when it last ran and when it's next due.

While a scan is running, the tab shows a **generating** status. If a scan does not report back within the expected window (for example after an interruption), P4SaMD detects and recovers it, so you can re-scan.

### Scan warnings

A scan can finish successfully and still not see your dependencies. When that happens, the SBOM tab shows a warning above the component table instead of an empty list that could be read as "no dependencies". The version selector marks any snapshot that carries a warning.

- **No supported dependency manifest found**: the scan did not find any lockfile or dependency manifest that the scanner supports, so the SBOM lists no components. This does not mean your software has no dependencies. Commit the lockfile of your package manager, then re-scan.
- **Gradle dependencies not scanned**: the scanner reads Gradle dependencies only from lockfiles, and one or more Gradle projects in the repository have none. The warning names the directories. Enable Gradle dependency locking and commit the lockfiles it writes, for example with `./gradlew dependencies --write-locks` for each project, then re-scan.

If the repository cannot be changed, [upload an SBOM](#importing-an-sbom) generated outside P4SaMD instead.

- **Gradle dependencies read from build files**: when a Gradle project has no lockfile but its direct dependencies could be read from its build files, the warning says so. See [Components declared in Gradle build files](#components-declared-in-gradle-build-files).

The scan itself still counts as completed, and a scheduled scan is not reported as failed.

## Browsing an SBOM

Once a scan completes, the SBOM tab shows the **status** (not generated / generating / ready). From there you can:

- **Download** the raw generated document.
- Browse the full **component table** for the software item, with filtering.
- Use the **version selector** to switch between SBOMs generated for different versions or refs of the same software item, and compare a component's dependency footprint at an earlier point.
- Open a **diff** between two scans of the same version to see which components were added, removed, or changed.

For each component you can review its identity (name, version, and **manufacturer**) and set a per-version **status** and **notes**, for example to record that a flagged component has been reviewed and accepted. The status is scoped to the P4SaMD version you're working in, so the same component is tracked independently across releases of your product.

A component whose version does not identify an exact release (for example, a version range instead of a pinned version) is marked with an **unpinned version** badge. Two filters let you isolate unpinned components in the component table, so you can find and pin them down before a release.

### Components declared in Gradle build files

Many Gradle projects, Android apps for example, do not use dependency locking. For these, P4SaMD reads the direct dependencies that the build files declare, without running Gradle, and lists them in the SBOM. These components are marked as **Declared**:

- a **Declared** icon with a tooltip beside the version, in the component table of a software item and in the project-wide view;
- a **Source** field in the expanded row;
- the full badge in the Compare drawer.

A **N declared** chip next to the pinning chips filters the table to these components. It is hidden when there are none.

A declared component is less complete than one from a lockfile: its version is the one written in the build file, its transitive dependencies are not listed, and nothing that the build computes in code is seen. A banner above the table names the Gradle projects concerned and the number of dependencies read, and adds what could not be read, for example dependencies without a version or build files that were too large. Commit the lockfiles, or [import an SBOM](#importing-an-sbom) generated outside P4SaMD, to get a complete list.

A version written as a range that ends with a plus sign, such as `1.+`, and the Gradle keywords `latest.release` and `latest.integration` are treated as unpinned.

Vulnerability detection uses these components too, matched on the declared versions.

## Reconciliation

The **Reconciliation** view, alongside the SBOM tab on a software item's detail page, compares that item's declared SOUP components against its most recent SBOM scan and classifies each one as:

- **Matched**: the design and the scan agree.
- **Version mismatch**: the design and the scan disagree on version.
- **Manufacturer mismatch**: the design and the scan disagree on manufacturer. This is flagged independently of a version mismatch, so a component can show both at once.
- **Matched but not comparable**: the component is present on both sides but P4SaMD cannot compare one of its fields.
- **Design only**: the component appears in the design but not in the latest scan.
- **Scan only**: the component appears in the latest scan but not in the design.

Resolve each mismatch with one of the following actions:

- **Accept the scanned value**, replacing the designed one.
- **Fill in a missing value**, when the design is incomplete.
- **Mark as approved as designed**, keeping the designed value over the scanned one.
- **Match or unlink** the scanned component against a design item.
- **Create a draft entry** from the scanned component.
- **Remove** the component from the design.
- **Ignore** the mismatch with a written justification.

Select multiple rows to resolve them together. A **bulk action** shows a preview of exactly what it will change before you confirm it. Once a mismatch is resolved, it is excluded from the outstanding count until the underlying scan changes again.

A badge on the Software Items list flags any item with reconciliation outstanding, so you can find items that need review without opening each one.

## Project-wide view

The **System Design** page's SBOM tab gives you a project-level view across every software item's system design in the current version:

- An aggregated **component table** across all software items, with filtering.
- A project-wide **export** of the combined SBOM.
- A project-wide **diff** between two scans.

Use it to see what changed across the whole product between two releases without opening every software item individually.

## Importing an SBOM

If a software item can't be scanned automatically (no resolvable git reference), or the scan cannot see its dependencies (see [Scan warnings](#scan-warnings)), import an existing CycloneDX file for it instead. The **preview** step shows what will be recorded. Nothing is saved until you confirm.

## Exporting

You can export an SBOM at any time, either for a single software item's scan or as a project-wide aggregate. The export menu separates the two kinds of output:

- **Regulatory SBOM formats** (such as CycloneDX): the standard, machine-readable artifact for your compliance records, auditors, and customers.
- **CSV**: a human-readable summary of the component table. This is not the regulatory SBOM artefact and should not be submitted as one.

## Troubleshooting

- If a software item's SBOM tab shows **not generated**, check that it has a repository linked and that the linked reference (branch/tag/commit) can be resolved. If it can't (for example, a component with no linked repository), use [manual import](#importing-an-sbom) instead.
- If a scan stays in **generating** for an unusually long time, automatic recovery eventually marks it as failed. Retry the scan.
- Component **status/notes** are per-version. If a note you expect is missing, check that you're looking at the P4SaMD version it was recorded against.

[cyclone-dx]: https://cyclonedx.org/
