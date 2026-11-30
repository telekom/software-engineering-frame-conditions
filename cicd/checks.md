## Motivation
There are a number of reasons for doing automated checks during a [software development life cycle](https://en.wikipedia.org/wiki/Systems_development_life_cycle): Verify code quality, check code style, [security vulnerability analysis](https://cve.mitre.org/) and so on.\
All these checks aim at ensuring a certain level of software quality. In order to obtain feedback as fast as possible checks should be done at a stage or location as far ahead as possible in a SDLC. Code style checks for example could be done as code is written in an IDE while enforcing security policies for the deployment in a specific environment may sometimes only be done during deployment.\
This document tries to introduce some rules on which checks to do at which location.

## Locations for checks
Depending on the tools and tool chains used, multiple stages / locations can be used for doing software checks:
* During development on the development computer
* Prior to committing to git (if git is used as source control)
* When pushing a commit. For example GitLab Server hook (if GitLab is used as a remote server)
* During CI/CD (e.g. GitLab CI/CD pipelines)
* During deploying to an environments (e.g. Policy enforcement during deployment)

When deciding when to do which checks the guiding principle should be to do checks as early as possible. Finding problems or bugs early can reduce the time for fixing the bug significantly. For example detecting a bug in a piece of code written moments ago is usually easier than doing so one week later. Likewise finding bugs after a longer list of changes have been introduced is more complicated compared to a finding it in a small change set. Keep in mind though that when choosing the location, the time needed for doing the actual check needs to be considered. Doing a full build on a single change of a line of code on the development machine might take to long and may considerably slow down the development process.\
\
The following table contains a list of possible stages and location checks could be done
| Location  | Description  |
|---|---|
| IDE  | Modern IDEs offer the possibility to perform some checks while typing or saving |
| Local build system  | Some build systems (like Gradle) offer the possibility to perform certain checks on the development machine. Sometimes even continuously|
| Local git commit hooks  | When using git for source control hooks can be used to do checks before committing|
| Remote git commit hooks  | When using git remotes like GitHub or GitLab hooks can be defined on the remote side to do checks for example prior to committing |
| CI-Cycle | The CI process running on every change can be used to run more extended checks and test s like Unit test and Integration Test which require a more sophisticated setup |
| CD-Pipeline | The CD pipeline can be used to run checks and tests that require an environment more similar to the production environment. Checks might include E2E-Tests|

## Types of checks
Types of checks mainly differ in their domain (e.g. test coverage, security) to the artifacts they apply (e.g. source code, container images) and the time it takes to do the test.
These classifiers help selecting the appropriate location for a specific check. For example: Unit tests being done directly after the source code was changed on the development machine.\
Some checks -like unit tests- might need to be done multiple times. For example on the local
development machine as well as in the CI pipeline. The reason for this is to ensure that the check has been done at least once and that it results have been captured for example as a test report stored in GitLab.\
The following table contains some checks that are usually part of a typical software project's life cycle:
| Check  | Description  |
|---|---|
| Code Style | Checks whether the code adheres to a given Code style (format) |
| [Static Code Analysis](https://en.wikipedia.org/wiki/Static_program_analysis) (Linting)| A check for analysis the source code for possible flaws and adherence to best practices |
| [Unit tests](https://en.wikipedia.org/wiki/Unit_testing) | Typically automated tests for units or modules of source code |
| [Integration tests](https://en.wikipedia.org/wiki/Unit_testing) | Usually automated test for combined testing of software modules |
| [Performance tests](https://en.wikipedia.org/wiki/Software_performance_testing) | Usually automated as well, these tools assert the performance of the application |
| [Code coverage](https://en.wikipedia.org/wiki/Code_coverage) checks | Validation that tests covered a specific percentage of the source code |
| Design compliance checks | These might include checking for allowed dependencies |
| E2E tests | Test a system or software product from beginning to end which involves all parts of the software and possibly associated systems |
| [License Compliance](https://docs.gitlab.com/ee/user/compliance/license_compliance/) | Used to search your software's dependencies for their licenses and compliance with the license of your own software.  |
| [Static Application Security Testing](https://docs.gitlab.com/ee/user/application_security/sast/)| A check of source code (application, infrastructure, etc.) for known vulnerabilities |
| Vulnerabilities check | Check for checking generated software artifacts like [containers](https://www.docker.com/resources/what-container) or installable files for [vulnerabilities](https://en.wikipedia.org/wiki/Vulnerability_(computing)) |

## When to do which checks
The following table contains a guide for when to do which check at which stage of the software development lice cycle. Note that the applicability of the check largely depends on the tools and technologies used for developing the software in question.\
When choosing the right location the most important criteria should be to provide feedback as early as possible, so that possible problems can be evaluated (and fixed) timely. Other aspects of choosing the right location might be the duration of the check or a specific environment needed for the check.\
The following table contains a guideline on when to do which check:

| Check  | Location(s)  | Description  |
|---|---|---|
| Code Style  | IDE to CI-Cycle  | Style checks could be done (repeated) from the IDE to Ci-Cycles. Thus giving early feedback to the author |
| Static Code Analysis | IDE to CI-Cycle | A ci cycle on a ci server not only including the unit changed is usually the best location |
| Unit tests  | IDE to CI-Cycle  | To a smaller scope in the IDE or the development computer, on a larger scope in a ci cycle |
| Integration tests  | CI-Cycle  | Due to the nature of these tests of being more difficult to setup, they are usually done on the ci server |
| Performance tests  | CI-Cycle to CD-Pipeline | Depending on the scope of the tests (e.g on module or system scope) these checks can be done during a CI cycle or in a specific environment for the whole system |
| Design compliance checks | Local build system to CI-Cycle | Location depending on the scope of the check |
| Code coverage checks | Local build system to CI-Cycle | The location might depend on whether to combine coverages of different types of tests (e.g. unit / integration) |
| E2E tests  | CD-Pipeline | Best put in a stage of the CD pipeline that runs in a suitable environment |
| License compliance | Local Build system to CI-Cycle | Depending on the tools used doing this kind of check might not be done easily on a development machine. |
| Vulnerabilities check | CI-Cycle to CD-Pipeline | Depending on where building the installable artifacts is done |

## Why code reviews are still needed
The question might arise why code reviews still need to be done when all necessary checks are done automatically as part of the development life cycle ? One reason for that is that while automated checks are suitable for doing syntactical or technical checks, they lack the ability to spot problems related to overall concepts of the software. An example would be trying to answer the question whether a certain functionality that might span multiple pieces of code has been implemented in an efficient, understandable and maintainable fashion. Code metrics collected by the checks might help there but ultimately only the feedback and thoughts of a human familiar with the matter can help answering that question.\
So it is important to make Code reviews a mandatory practice.

## Challenges
### Maintenance
As with all software artifacts of a project, scan configurations need to be properly maintained in order to be effective. This is especially true for security and vulnerability scans.\
Things that might help maintaining a proper configuration may include:
* Regularly [Review](#why-code-reviews-are-still-needed) scans, even if there are no changes to the application
* Review scan configuration when adding / upgrading technologies
* Make [CI jobs](https://docs.gitlab.com/ee/ci/jobs/) containing scans fail even on slightly differences on the expected outcome. Checking for return codes might just not be enough
* Use predefined and maintained scan jobs. GitLab offers a vast variety of [job templates](https://gitlab.com/gitlab-org/gitlab-foss/tree/master/lib/gitlab/ci/templates) that can be easily included.
### Checked artifacts against deployed artifacts
There are an number of tools that can significantly alter the characteristics of a system during deployment. These are usually used to incorporate changes to the deployment for different environments.\
Although this usually does not apply to the application's source code, [infrastructure code](https://en.wikipedia.org/wiki/Infrastructure_as_code) or manifests used in a declarative description of a system (e.g. [Kubernetes manifests](https://kubernetes.io/docs/reference/glossary/?all=true#term-manifest)) are often subject to such modifications during deployment. For example templating or customization tools like [Helm](https://helm.sh/) or [kustomize](https://kustomize.io/) could be used to change the version of a specific container image being used during deployment which might not have been security checked in the CI/CD pipeline.\
When using these kind of tools special care needs to be taken, to check the actual deployed configuration / application. As with all checks and tests, keeping the differences between deployment environments as small as possible helps since additional checks could be done more easily in a `dev` or `staging` environment than in `production` environment.

## Some example from our projects

### Frame conditions

Although strictly speaking not a software development project, our frame conditions use a tool to tests that all the links we add to pages are actually reachable. This tool is part
of the CDI/CD pipeline of this project and runs on every push. This way we can detect faulty links almost immediately and the author of the commit gets direct feedback.
The nature of this checks makes it a little bit hard to put it into one of the test types mentioned above.
If you think of a page of this frame conditions as a unit and given how often this test is run, this type of test would be classified as a unit test. Big documentation projects like
the [kubernetes documentation](https://github.com/kubernetes/website) have far more sophisticated CI/CD pipelines that even render the complete project.

### InEvo
IN-Evolution uses JAVA technology with __gradle__ as build tool. Thus lot's of plugins are avialable, which can be used to enhance the build process.
(Nevertheless the IN-Evolution developers decided to create own, customized __gradle__ plugins to support tight integration of 3rd party plugins and tooling into the build and CI/CD process.)

The following checks and features are realized in the IN-Evolution projects:

* Continuous builds are possible, since __gradle__ itself offers this functionality.
* Code style is enforced, using the [spotless](https://plugins.gradle.org/plugin/com.diffplug.gradle.spotless) plugin.
  (_Eclipse_ and _IntelliJ_ IDEs are supported, so code style and formatting can be used from build tooling and IDE.)
* The [sonarqube](https://plugins.gradle.org/plugin/org.sonarqube) plugin is used to control the projects SonarQube server.
* Additionally the plugins [spotbugs](https://plugins.gradle.org/plugin/com.github.spotbugs) and __pmd__ plugin are used with dedicated IN-Evolution 
  specific rules, which allow for static code analysis. (The same rules are also enforced by the __SonarQube__ server.)
* With the help of [dependeny-license-report](https://plugins.gradle.org/plugin/com.github.jk1.dependency-license-report) the licenses 
  of all included dependencies are checked. Whitelisting of licenses is possible.
* Some projects use the [degraph](https://plugins.gradle.org/plugin/de.obqo.gradle.degraph) plugin to check and enforce architectural 
  decisions, like separation of modules and components.
* Unittesting is based on [spockframework](https://spockframework.org/), which provides a behaviour driven was of defining tests, using _Groovy_ 
  on top of the _JUnit_ framework.
* Integration testing is specific to IN-Evolution, since various network protocols have to be supported, even with the help of 3rd party simulators.
  The whole integration of this external simulators is done, using __gradle__ and custom DTAG crafted plugins.

### SPECTRE
Additionally to the tools used by the InEvo, the SPECTRE team uses the following:
* [gradle versions plugin](https://github.com/ben-manes/gradle-versions-plugin) to determine which dependencies have updates
* Simulators: to support the integration tests, the code is run without mock objects and interacts with the simulators
* Pilot nodes in production where some parts of traffic are routed to. This allows to test code changes for a small number or percentage of clients.

### WLAN (backend)
The WLAN system mainly consists of `C++` based applications that are (or will be) deployed containerized to a kubernetes cloud environment. CI/CD pipelines are mostly automated with the integration testing being done manually.\
The following table contains the list of checks done in a SDLC. Please note that the table makes a distinction between application code (`C++`) and infrastructure code (`docker`,`helm` and `k8s`) :
| Check  | Location(s)  | Description  |
|---|---|---|
| Code Style (application code) |Local build system, CI-Cycle | Adherence to a specific C++ code style is done during build which may be run locally or on the ci server|
| Static Code Analysis (application code) |Local build system, CI-Cycle | Same as code style|
| Unit tests | IDE, CI-Cycle| Unit tests are done on the local development machine as well as in a CI-Cycle (each commit)|
| Code coverage checks | IDE, CI-Cycle| Since these are done as part of unit testing, the same locations apply|
| Integration tests / E2E tests | CD-Pipeline | Due to the nature of these tests needing an integrated environment, these tests can only be done once a release has been promoted from dev to testing |
| Static Code Analysis (docker)| CD-Pipeline | Dockerfiles and containers are analysed using [trivy](https://github.com/aquasecurity/trivy) when a release is made |
| Code Style  (helm, k8s)| CI-Cycle | Linting for helm and k8s manifests is done using helm itself and [kubeval](https://github.com/instrumenta/kubeval). These checks are done on every change to infrastructure code |
| Static Code Analysis (k8s)| IDE, CI-Cycle | The k8s manifests generated by helm are analysed using [checkov](https://github.com/bridgecrewio/checkov) and the [kyverno cli](https://kyverno.io/docs/kyverno-cli/) using the same policies as in the runtime environment |
| Vulnerabilities check (containers, k8s)| CI-Cycle | See Static code analysis checks for infrastructure code |
| Secret detection| CI-Cycle | Scanning of files for secrets using [Gitleaks](https://github.com/zricethezav/gitleaks) as well as unencrypted [SOPS](https://github.com/mozilla/sops) |
