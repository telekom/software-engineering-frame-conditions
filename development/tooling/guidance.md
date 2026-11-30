# Guidance
This page contains some guidance on important topics related to tools used to develop software.

## General
Developing software typically requires different tools and processes, a so called _Development Environment_.
According to [SUSE](https://www.suse.com/suse-defines/definition/development-environment/) a
__development environment__ is the collection of processes and tools that are used to develop the source code
for a program or software product. This involves the entire environment that supports the process end to end, 
including development, staging and production servers. The development environment automates or facilitates 
the routines involved in creating, testing, debugging, patching, updating, and maintaining software, 
including long-term maintenance.


A possible grouping of tooling, used in such a _development environment_ could be:
 
* code editing (development environment)
* version control
* software build and delivery
* software testing and profiling
* software maintenance and operation

While it is impossible to give a complete overview of tools related to software development
the most important areas are described and a some tooling examples are shown. 
**The key factor for a software development team is to choose a set of tools that suites the project.**
The tools should be consistantly used by the team members.
Of course re-assessment of tooling has to be done periodically to check, if the choosen tools still
fit or if there are better options.

In addition legal aspects like licensing has to be considered for all selected tools.


### Code editing 
In order to create and edit code specific editors or IDEs (Integrated Development Environments) are 
used, which provide additional features arounde the process of writing code, e.g. code completion, build 
support, testing etc.). Depending on the chosen language different editors or IDEs may be used.

Within SWE the IDEs from Jetbrains, like [IntelliJ](https://www.jetbrains.com/de-de/idea/) or 
[Eclipse](https://www.eclipse.org/) are used most oftenly. They support different programming languages, 
like JAVA, Python, Groovy, Kotlin, Ruby, Rust, Go, C and C++. Those IDEs are well known among software 
developers and provide additional plugins to customize and enhance their functionality.

In addtion editors like _emacs_, _atom_, _visual studio code_, _vim_ can be used to write software.
There are myriads of other editors and IDEs, which cannot be listed here.

Rather than using a common IDE it is more important that the IDEs generally provide support for items like
styles, conventions, and the build tool(s) used by the project. Nevertheless maintaining multiple tools
can be difficult and time consuming so the team should agree on their primary choice. 

### Version control

It is a system that is responsible for managing changes to source code, documents or other types of 
information. It is one part in the area of _software configuration management_.

Using a version control system in modern software engineering is absolutely mandatory. 
Today's de-facto standard is [git](https://git-scm.com/) which is a free and open source distributed 
version control system, widely used in the industry and also within Deutsche Telekom.
Various _DevOps_ platforms like [github](https://github.com/) and [gitlab](https://gitlab.com) 
are based on _git_.
This is also true for the DTAGs own _DevOps_ platform [MagentaCICD](https://devops.telekom.de/)).

Further information how to use and utilize VCS is given [here](./version_control_system.md).


### Software building

Building software means a process to transfer human-readable code into an efficient executable programm.
All relevant source code files and additional artifacts are compiled into a build artifact, which could
be a binary library or and executable program. But the software build process includes a bit more than 
just compiling source code into binaries. Besides other items this process can contain for example:

* Fetching code from the version control system
* Compile the code, including modules and dependency resolution
* Run automated tests
* Link libraries, code and additional files
* Package binaries into deployable artifacts
* Store artifacts to make them available later on
* Generate and archive build logs, test reports 
* Send notifications about the build status 

Different build systems exist for different programming languages. Due to the number of programming 
languages available and the number of different build systems for each language this guide will not
contain an exhaustive list of tools. (Examples: in the C and C++ world `make` is one of the know build 
systems, in the JAVA ecosystem [gradle](https://gradle.org/) and [maven](https://maven.apache.org/) 
are widely used.)

Each project has to check which build system is suitable for the project.

### Issue and project tracking
It is important to have central tool(s) where all issues, feature requests, and changes are stored. Ideally with the ability to cross reference to source code changes or traceability to actual releases. In an ideal case these functions would be combined in a single tool. This helps keeping track of changes and work and simplifies the overall development effort.\
Example of tools used in Deutsche Telekom are:
* Jira (Gard)
* GitLab (MagentaCICD)

