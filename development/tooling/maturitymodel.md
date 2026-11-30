# Tooling

|   | 1. Big Challenges | 2. Baseline | 3. Intermediate | 4. Advanced | 5. Expert |
| - | -------------- | -------- | ------------ | -------- | ------ |
| Code Editing | No support for any IDE | Supporting a single IDE with IDE specific project related definitions | | Support of different IDEs by providing IDE agnostic or multi-IDE supported rule sets for (e.g. code styling) | Generic tools and definitions are used such that all features of any modern IDE are supported |
| Software Building | Manual building without build tooling | | Manual build with build tooling | Automatic builds of production / main branch | Builds of all branches automatically triggered via version control system |
| Issue and Project Tracking | No issue tracking done at all | Abusing normal office applications to track issues | | Using an issue tracking software | Provide burndown-charts and other metrics in the issue tracker |
| [Version Control System](./version_control_system.md) | **Manual merging**<br>Versioned code base.<br>Manual routines for code merges.| **VCS-Server**<br>Code base uploaded to central VCS server.<br>Manual tag and versioning. | **Automated versioning**<br>Automated tag and versioning<br>Automated routines for code merges. | **All changes versioned**<br>All changes are tracked and versioned<br>Features and bugs tracking is versioned and linked to code changes. | **GitOps**<br>Source code, build configurations, all tests including end-to-end tests,<br>and deployment logic is kept in a version control system |
