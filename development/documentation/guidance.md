# Guidance
This document provides some guidelines about documentation for software projects.  
Every stakeholder should be able to find the right level of detail in the documentation. One can expect domain knowledge of the readers.  
The documentation must be kept as simple as possible. It should be included in the repository and kept up-to-date.  
If something is not documented it should be automated such that it is at least indirectly documented.  

# Stakeholders:
[Developers](#Developers)  
[Operations / System Administrators](#Operations)  
[End Users / Support](#End-Users)  
[Security](#Security)  
[Management and external stakeholders](#Management)  

## <a name="Developers"></a>Developers
Source code documentation is needed.  
The documentation of the source code should be in English to allow international cooperation. The [clean code](https://clean-code-developer.com) guidelines must be followed. Every change in the system must be traceable and documented. Mostly a link to a user story in a commit with a helpful commit message is sufficient.
 
API documentation  
Interfaces from/to external systems must be documented. This includes short description of the parameters incl. specification of the expected return type.

Technical documentation includes:
* how to setup the environment and IDE
* Architecture documentation - Overview of the overall design and structure of the software
* how to test and install the software

Process documentation is important for software documentation because it provides information about the processes and procedures that are used to develop, test, and maintain the software being created. 

Project documentation typically refers to the documentation that is created during the development process for a software project. Project documentation is typically intended for use by the development team and other stakeholders, rather than for end users of the software. This includes architectural decisions and technical design documents.

System documentation is a type of software documentation that provides information about the architecture, components, and design of a software system. It is an important type of documentation because it provides valuable insights into how the software works, and it can help developers, administrators, and other technical stakeholders understand the system and its capabilities. It describes the hardware and software components that make up the system, as well as the interactions between those components.  

Bugs and issues must also be recorded. Normally there are systems providing this functionality.  

## <a name="Operations"></a>Operations / System Administrators
There must be documentation containing the installed releases and change history. This is usually found in the release notes.  
Also some design documents including network design can help.  
The related	stories/epics to which the changes belong can be useful.  
A description of how the system works and how the use cases can be tested.  
For system administrators and other IT professionals, it is often useful to provide installation guides that provide instructions for 
installing and setting up the software on different types of systems.  
A list of important contacts is required: contacts for other systems, next line support.  

## <a name="End-Users"></a>End Users / Support
A user guide with a description of how the system works is required, including boundary conditions like supported versions and operating systems.  
Idealiter also a FAQ and a problem solving guide are included.  
How-to guides or videos that take the user through a series of steps are very helpful.  

## <a name="Security"></a>Security
Often the security department imposes required documentation e.g. SDSK documentation.

## <a name="Management"></a>Management and external stakeholders
The management typically requires some project plans including timelines and estimations. Also project requirements specifications are documented here.  
It must be ensured that no information is only kept in the head of some people: if someone leaves the project must keep working.

# Life cycle
Documentation must be reviewed regularly. Documentation that is not used or parts are not bringing additional value must be discarded.  
The most logical source to lookup will be the source of truth, even if this are documents on the internet. So duplication should be avoided.  

# References:
[Software Documentation Best Practices](https://helpjuice.com/blog/software-documentation)  

