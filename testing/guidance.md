# Guidance
This page contains some guidance on how to improve in the different areas and topics of software testing

## Types of tests
This section will introduce you to the different types of tests and their application in the different
stages of a software development process.
The different types of tests differ in terms of test scope, effort and test execution time.
Also, the types of tests are usually build on top of each other forming the so called _test pyramide_.

<img src="./images/testing_pyramide.png " alt="The testing pyramid" width="600"/>

The amount of effort for these test types rises the higher up the test types are located. Note that manual tests are to be avoided since they hinder modern software delivery techniques likes Continuous Delivery.

The most common test types are:
* [Unit tests](guidance/unit.md)
* [Integration tests](guidance/integration.md)
* [system tests](guidance/system.md)
* [smoke tests](guidance/smoke.md)
* [deployment tests](guidance/deployment.md)

## Testing techniques
This section contains links to basic techniques used for testing and throughout the lifecycle of a software product:

* [Whitebox tests](guidance/whitebox.md)
* [Blackbox tests](guidance/blackbox.md)
* [Greybox tests](guidance/greybox.md)
* [Fixed cases tests](guidance/fixedcases.md)
* [Fuzzing](guidance/fuzzing.md)
* [Property based tests](guidance/propertybased.md)

## Development methods
Whereas types and techniques are more concrete, development methods focuses on concepts on how to develop tests and
even structure your development process around testing:

* [Test-driven development](guidance/tdd.md)
* [Behavior-driven development](guidance/bdd.md)
* [Acceptance test-driven development](guidance/atdd.md)

## Testing frameworks and tools
A non exhaustive list of tools and frameworks for different programming languages and test types is available under:

* [Testing frameworks](guidance/frameworks.md)

## How to write code that is easy to test
It happens that it seems to be hard to write a tests for classes or methods. Often the reason for that is that the underlaying design
is highly coupled. Object oriented principles like dependency injection or abstraction from frameworks can help to prevent falling into that trap.
A subset of those principles are condensed into the SOLID principles:
* **S**ingle Responsibility Principle (SRP)
* **O**pen/Closed Principle (OCP)
* **L**iskov Substitution Principle (LSP)
* **I**nterface Segregation Principle (ISP)
* **D**ependency Inversion Principle (DIP)

Please also refer to the corresponding article in the Development chapter or check [principles of object oriented design](https://de.wikipedia.org/wiki/Prinzipien_objektorientierten_Designs).

### Advantages of easy to test code
Easy to test code shortens the development cycles as tests are easier to implement. Many test cases however improve code quality.    
If a code is well designed and structured, it is easy to mock behaviour of external dependencies. Having few external dependencies make it possible to just check out code, compile and test it without the need to set up a huge environment. This lowers the hurdle for new joiners to get into a project.

### Remarks
An excessive use of technique which is seen as good practice can also lead to problems, e.g. mocking too much classes or methods may end up in a situation where the actual behaviour of a class is not be tested at all.

## Automation
Automating tests is the key for a successful test strategy therefore we have donated this topic a special chapter
which contains information how and where to automate tests in your software delivery pipeline

* [Test automation](guidance/automation.md) 

## Where to go from here
Knowing more about test types, techniques and development methods it might be an option to try develop a plan
on how to apply these things onto your software project.
After a first iteration you might want to try the [maturity model](maturitymodel.md) again to see the results.
