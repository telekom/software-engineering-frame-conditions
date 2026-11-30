# Programming / Coding

## Technique


On a high level view programming or coding consists of:

* [Editing source code](#editing-source-code)
* [Pair programming](#pair-programming)
* [Build and test code](#build-and-test-code)
* [Use a version control system](#use-a-version-control-system)
* [Review changes](#review-changes)
* [Publish code to be available for deployment](#publish-code-to-be-available-for-deployment)
* [Code maintainance](#code-maintainance)


## Editing of source code

This comprises the process to create new code and change existing code and dependencies within the components of the software project. 

The term 'code' includes:

* source code of the software itself
* source code used to write tests for the software
* code used to build the software, using CI/CD systems
* code used to deploy the software 

Code can be edited by a single developer on his own or using [pair / peer programming techniques](#pair-programming) using an editor or IDE, following the coding styles and conventions, defined by the project.

With the help of a [source code control system](#use-a-version-control-system), the code is versioned and published according to the conventions of the project.



## Pair/Mob Programming
In the software development technique *pair programming* two programmers work together at one computer.  One is referred as the driver who sits in front of the keyboard and operates the IDE.  The other, called the navigator or observer, watches closely the code created and modified by the driver.  Both switch roles frequently.  In essence this method presents an integrated form of code reviewing with the advantages of finding defects, learning/knowledge transfer, and finding better solutions.  Especially with regards to finding better solution this method has the advantage that both are actively involved in the code design process which allows to switch early to better solutions.

Even though pair programming binds two programmers for a single task, the resulting code has fewer defects and the knowledge of the code is already spread in the team.  Pair programming theoretically offsets the increase in development time due to better code quality and hence fewer bugs which would later on require time to fix (see [*The Costs and Benefits of Pair Programming*, A. Cockburn and L. Williams](https://www.researchgate.net/publication/2333697_The_Costs_and_Benefits_of_Pair_Programming) via ResearchGate).

Pair programming has a built-in review component (both developers constantly review the other's code), it might be accompanied by a review process.  This increases the knowledge spread and furthermore reduces the chance of adding bugs to the project.  Usually the number of bugs found by a review of code produced by pair programming is lower, though the additional review process might pay off in the long run if the development team is large.

*Mob programming* extends the idea to the complete team.  The additional benefit is that all expert knowledge (software engineers, testers, etc.) is immediately available and this even reduces the need for almost all meetings.  For example, a daily is no longer required as there is no need in exchanging what was done and what the state is or talking about impedements.  Teams doing mob programming usually do not force people to participate all the time, so there is enough room to perform any other tasks if needed.  This [talk](https://www.youtube.com/watch?v=n4Wot-07v-M) gives an overview of *mob programming* and how it came to be.

In Deutsche Telekom development teams use *pair programming* and *mob programming* even though not full-time.  In parts of Telekom IT it is encouraged to use one or the other.


### Technique and tools
The standard approach to pair programming is that two programmers share a single workstation.  Other approaches, which are more compatible with remote working require additional tooling.
* Screen sharing: the simplest form of performing pair programming in a remote setup.  Has a larger overhead when driver and navigator switch seats (commit changes, pull changes, switch desktop sharing).
* IDEs and programming editors with built-in support for session sharing like Code-with-me from Jetbrains.  They allow to share the editing session such that both programmers may concurrently watch and modify the files of the project.  This even allows the navigator to fix small typos concurrently while the driver works on the real problem.  Hence it improves performances as in such cases the navigator needs not to interrupt the driver to fix those.  This advantage may be even used in non-remote settings where both programmers sit side by side in front of both of their workstations.


## Build and test code

In order to verify the new code the software is build and tested by the developer.
This involves building software artifacts that are tested.
With the help of a test environment controlled by the developer certain tests are
executed, e.g. unit tests, integration tests, etc. (TODO: add link to test chapter).

### Use Automated Tools
Automated tools help build, test and assert code quality:
* Code analyzer. E.g.: [Sonarqube](https://www.sonarqube.org/) to find pieces of source code that need improvement
* Spell Checker
* Unit/Integration Tests

## Use a version control system

A version control system can be used to persist and publish arbitrary code outside of 
the local environment of the developer, in order to make it visible to others.
In addition history information about changes is provided.

The choice of the version control tool as well as applied branching and merging strategies have to be defined by the project team. See topic [tooling](../tooling/guidance.md#version-control) for more information.


## Review changes
To assure Code Quality it is necessary to review code changes. This leads to:

* Better code quality -> [Clean Code](https://clean-code-developer.com/)
* Finding defects – improve quality regarding external aspects, especially correctness, but also find performance problems, security vulnerabilities, injected malware, ...
* Learning/Knowledge transfer – help in transferring knowledge about the codebase, solution approaches, expectations regarding quality, etc.; both to the reviewers as well as to the author
* Finding better solutions – generate ideas for new and better solutions and ideas that transcend the specific code at hand.

### Tipps for your Code Review
Keep the changes to review manageable in order to let the reviewer review your code fast.
After the review process you should give a 👍 to the merge request to signalize other reviewer and the merge request owner that you are happy with the code changes.

Especially when you have new team member it is helpful to make Code Reviews together. To do so you could use tools like Webex or [Code With Me](https://plugins.jetbrains.com/plugin/14896-code-with-me).

### Further informations on how to make a Code Review
* https://google.github.io/eng-practices/review/reviewer/
* https://medium.com/palantir/code-review-best-practices-19e02780015f


## Publish code to be available for deployment
Generally all the code in a project should be accessible to everybody involved. The process from source code to actual deployment is dealt with tin the chapter [CI/CD](# TODO ADd link)

## Code maintenance
Code maintenance deals with keeping your code consistent and in line with common software patterns and guidelines thus keeping the code clean.

### Constantly Refactor
Over the lifetime of a project requirements change, technology evolves and things are done quick and dirty. This leads to an increased complexity in the code, less readability and poor maintainability. Hence if you don't do refactoring on a regular basis, your project might end up in a situation with high technical debt, which makes it even more difficult to tackle this debt and leads to a downward spiral. The best and easiest way to do refactoring is to do it continously, hence not as a distinct user story, but while changing our code anyway. This often means refactoring is done in small steps with a low risk of failing.

Regardless of whether you are doing refactoring as part of other user stories or with distinct stories, regularily take your time to do small refactorings and always make your product owner aware of the neccessity of such stories. Whenever you experience a situation where you change code in one place, which yields an unexpected behaviour in a different area of the code, it's almost too late. Start refactoring now!

Be aware of the resistance refactoring can cause. Oftentimes there will be either sceptics who think it is too dangerous to refactor or people who tell you there is not enough time. But refactoring is inherently an improvement of the current situation, hence if you constantly postpone refactorings, you can end up in a situation where the overall success of the project is endangered. It is in the responsibility of the development team to create an awareness of such risks at the product owner and the stakeholders.

### Boy Scout Rule
Always leave a piece of code (module, class, etc.) in a better shape than you have found it.  Hence, do small refactorings everytime you touch a piece of code to constantly improve the code quality of the product.

### Hyrum's Law

> With a sufficient number of users of an API, it does not matter what you promise in the contract: all observable behaviors of your system will be depended on by somebody.

See [https://www.hyrumslaw.com/](https://www.hyrumslaw.com/).
What this means is, that over time users might get used to behavior of your API that you never guaranteed nor mentioned in your contract but has it's origin in the usage of a particular dependency. Changing this dependency (which might just be a minor version increase because of a security vulnerability) might cause considerable problems for the users of your API. In order to mitigate the risks for your users yet still allowing changes to your code, care needs to be taken when deciding which dependencies to use and how many. Your code should not depend to much on _brittle_, _hacked_, _unpublished_ or _cutting edge_ dependencies. Otherwise you face an increasing burden when trying to introduce changes to your software.
Hence, you should be aware that even if you do not break the specifications of your API, any changes made to the implementation of some API might break stuff using this API.
So even if you have extensive unit tests of your API functionality, you require system- or E2E-tests to catch those problems.

### Further readings:
*  [Why regular code refactoring is important in software development](https://medium.com/@smartym.pro/why-regular-code-refactoring-is-important-in-software-development-df64d2c15d0e)
*  [Software Engineering Anti-patterns: Refactoring as a Separate Ticket](https://medium.com/@wakingrufus/software-engineering-anti-patterns-refactoring-as-a-separate-ticket-f5b072c5de4f)

