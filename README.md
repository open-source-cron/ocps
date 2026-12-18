# OCPS: The Open Cron Pattern Specification

**📘 [Read the OCPS 1.2 Specification](./specifications/OCPS-1.2.md)** — The official 1.2 release is now available! ([OCPS 1.1](./specifications/OCPS-1.1.md) and [OCPS 1.0](./specifications/OCPS-1.0.md) remain published.) Also available at **[ocps.56k.guru](https://ocps.56k.guru)**.

---

OCPS (Open Cron Pattern Specification) is an open specification that resolves the long-standing fragmentation and ambiguity in cron expression syntax. It defines a well-defined, backward-compatible superset of the Vixie-cron format, providing a reliable, feature-rich, and incrementally adoptable standard that allows developers to write portable and predictable schedules across any compliant tool.

This repository contains the official versioned specifications for OCPS.

## Background: The Evolution of Cron

The `cron` utility has a long history with several evolutionary paths. Understanding this history is key to understanding why OCPS is structured the way it is.

  * **The Origin (AT\&T Cron):** The original cron daemon was developed at Bell Labs and was part of AT\&T's Unix. It was simple and effective but lacked many features now considered standard.

  * **The Formal Standard (POSIX):** The POSIX standard later defined a formal specification for `cron`. However, this standard is very minimal. It mandates the basic five-field format but does not include widely used features like step values (`*/5`), ranges of values (`1-5`), or names for months and days of the week (`JAN`, `MON`). An implementation can be POSIX-compliant without being very user-friendly.

  * **The De Facto Standard (Vixie/ISC Cron):** In 1987, Paul Vixie created a new implementation, `vixie-cron`, which added the user-friendly features missing from the POSIX standard. This version became immensely popular and is the default cron implementation on most Linux distributions and BSD systems. It later became known as ISC Cron. Because of its ubiquity, Vixie cron represents the syntax that most developers and system administrators know and expect.

  * **Divergent Implementations (e.g., Quartz)**: Schedulers like Quartz, originating in the Java ecosystem, introduced significant variations to the cron format. In addition to new modifiers like `L`, `W`, and `#`, Quartz altered core behaviors. It enforces a logical `AND` between the day-of-month and day-of-week fields, which requires using a `?` character to deactivate one field. Furthermore, it uses a `1-7` numbering for days of the week (Sunday=1), diverging from the Vixie cron standard where Sunday is `0` or `7`. This design choice, rooted in Java's Calendar class, has propagated to other libraries, even outside of Java, further fragmenting the cron syntax landscape.

### Why OCPS is based on Vixie Cron

OCPS chooses Vixie cron as its baseline (OCPS 1.0) because it represents the most common and widely understood cron syntax, which builds upon the minimal POSIX standard with essential, user-friendly features. By starting with a 100% Vixie-compatible foundation, OCPS ensures that the vast majority of existing cron patterns work as expected, providing a stable and familiar base upon which to incrementally add new, powerful features from other implementations.

## The OCPS Principles

The core principles behind OCPS are **Incremental Introduction** and **Backward Compatibility**. OCPS is designed to be adopted in stages, ensuring that any pattern valid in a previous version remains valid and behaves identically in all subsequent versions. This guarantees that implementers can adopt the level of complexity they need, and users can rely on consistent behavior across any OCPS-compliant tool.

## Repository Layout

This repository is structured to provide two views of the specification:

  * **/increments**: Documents describing only the *new features* proposed for each draft version. These are useful for quickly seeing what will change. Once a version is finalized, its increment is removed and its content lives in the full specification.

  * **/specifications**: The *full, consolidated* specification for each version. These documents are the canonical reference for implementers. A new specification file is published here when its corresponding increment is finalized, replacing that increment.

  * **/docs**: The documentation site at [ocps.56k.guru](https://ocps.56k.guru), built with [ombryt](https://github.com/Hexagon/ombryt) from the markdown above (`docs/prepare.sh && ombryt -C docs serve`) and published to GitHub Pages on every push to `main`.

## Versions and Specifications

Progress for each iteration is tracked through [milestones](https://github.com/open-source-cron/ocps/milestones).

| Version | Status | Revision | Title | Incremental Change | Full Specification |
| :--- | :---: | :---: | :--- | :--- | :--- |
| **1.4** | DRAFT | N/A | Logical & Implementation Semantics | [1.4 Increment](./increments/OCPS-increment-1.4.md) | N/A |
| **1.3** | DRAFT | N/A | Advanced Calendar Scheduling | [1.3 Increment](./increments/OCPS-increment-1.3.md) | N/A |
| **1.2** | **FINAL** | 1 | Second and Year-Level Precision | N/A | **[OCPS 1.2](./specifications/OCPS-1.2.md)** |
| **1.1** | **FINAL** | 1 | Predefined Schedules | N/A | **[OCPS 1.1](./specifications/OCPS-1.1.md)** |
| **1.0** | **FINAL** | 3 | The Baseline | N/A | **[OCPS 1.0](./specifications/OCPS-1.0.md)** |

## Conformance & Implementations

Each full specification document contains a "Conformance" section detailing the requirements for an implementation to claim compliance with that version.

For machine-processable conformance test vectors grouped by version, see **[`data/conformance-tests.json`](./data/conformance-tests.json)**. Its schema is **[`data/conformance-tests.schema.json`](./data/conformance-tests.schema.json)**.

For a list of known libraries and their current conformance levels, please see the **[Implementation Conformance Matrix](./CONFORMANCE.md)**.

## Contributing

This project is in its draft stages. Contributions, suggestions, and feedback are welcome. Please open an issue to start a discussion.

### Contribution Guidelines

All issues regarding the specification and organization of OCPS are handled as issues on this repository (https://github.com/open-source-cron/ocps).

The **finalization of the next iteration** of the specification is handled as a pull request that creates a full specification document from its corresponding draft increment. All discussions pertinent to this finalization should occur within that pull request.

Discussions on **future iterations, new feature requests, or proposed problems/improvements** are handled as separate issues and should be tagged appropriately (e.g., `feature-request`, `discussion`, `problem`, `enhancement`). When proposing changes to future iterations, it is **highly encouraged to open a pull request** with your proposed changes to facilitate discussion and review.

Changes to this **README** should always be submitted as a pull request.

### Revisions and Errata

Finalized specifications are immutable except for numbered Revisions, which only clarify ambiguous or underspecified behavior and never remove or reinterpret well-defined behavior (every version remains a strict superset of the previous one). Multiple finalized versions are published side by side in `/specifications`.

When a clarification changes a rule that appears in more than one full specification (e.g. a 1.0 rule repeated in 1.1):

  * Apply the same change to every later full specification in the same pull request.
  * Add a Revision row to each affected specification's revision history. A later specification's history states which earlier revision it includes (e.g. "Includes OCPS 1.0 revision 3").
  * Update the matching vectors in `data/conformance-tests.json` and regenerate `CONFORMANCE.md` if needed.
  * Update the Revision column in the table above.

Shared sections keep identical headings across specifications, so divergence can be checked with a `diff` of the shared sections. Releases are tagged on `main` using the existing scheme: `X.Y` for the initial publication and `X.Y-rN` for later revisions (e.g. `1.0`, `1.0-r3`, `1.1`); long-lived per-version branches are not used.

### Updating the Conformance Matrix

The Implementation Conformance Matrix is automatically generated from the `data/conformance.json` file. To propose changes, please edit `data/conformance.json` and submit a pull request.

If you wish to regenerate the `CONFORMANCE.md` file locally to preview your changes, you can run the generation script. This requires Deno to be installed.

**From the root of the repository:**
`cd scripts && deno run -A generate-conformance-report.ts`
