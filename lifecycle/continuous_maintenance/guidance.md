# Continuous Maintenance

Continuous Maintenance is an important, but often neglected topic that should be part of all areas encompassing a software project.
Some projects remain dormant for quite some time, updating them becomes more difficult if changes accumulate over time.
Continuous Maintenance keeps the project _buildable, patchable_, and _releaseable_.
It also keeps the team's engagement with the project active.

In order to reduce the overall maintenance efforts and to help future developers to onboard the project, one should consider the following points:

## Source Code

* Continuously [refactor](../../development/coding/guidance.md#constantly-refactor) the code.
* [Boy scout rule](../../development/coding/guidance.md#boy-scout-rule): _"Always leave the project in a better state than you found it"_
* Consider improving all parts of the code regularly.
* Keep your compiler toolchain up-to-date.
  * Use new compiler versions, new language versions.
  * Consider new language features.
  * Consider new library features.
  * Consider better libraries when available.
* Write [standard-conforming](../../development/conventions/guidance.md) code.
  * Avoid/remove compiler-specific language extensions.
* Replace self-made solutions.
* Reduce dependencies.

## Build Environment

Updating build tools and operating systems of your build environment helps mitigating the risk of not being able to build your application any more. Keeping an eye on “end of live” and deprecation notices can give you more time to adjust your build process accordingly or to switch to another tool / operating system.

Updating the underlying operating system may be even important on the build machine if system libraries are linked statically or are otherwise included in the build artifacts.  Hence, having an outdated system library might lead to shipping vulnerable binaries.  Scanning for vulnerabilities of artifacts should be automated if possible to prevent any oversights.

Upgrades may include changes to and removal of scripts/tools developed exclusively for the project or a set of projects.  The build environment does not consist only of external build tools like *maven* or *gradle*.

This should also include the delivery pipelines in case of continuous delivery / continuous deployment.

Generally this can be achieved by handling CI/CD in the way described below.

### Continuous Integration

* Create a CI jobs that runs on a schedule (e.g. each week), not only when a change occurs
* Build the CI jobs to use the newest version of OS, compilers, external libraries, etc.
* Treat build scripts, e.g. `.gitlab-ci.yaml`, like code.
* Keep artifacts size contained
  * Temporary artifacts should be deleted promptly.
  * Remove obsolete build logs.
  * Delete old container images. (automatically?)
  * But ensure that artifacts that are required for legal reasons and *not* deleted.

### Continuous Delivery

* Update infrastructure components (e.g. Kubernetes version / Docker version) regularly.
* Deploy regularly to an integration test environment with the newest version of external systems.
* Treat deployment scripts, e.g. Ansible playbooks, like code.
