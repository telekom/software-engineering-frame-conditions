# Software Testing

## Why is (automated) Software Testing Important?
Besides the obvious benefits of software testing like better quality, more satisfied customers and
thus (hopefully) increased revenue, it also has some lesser know impacts on the software and software development in general but which are ate lease equally important:

### Verify that all requirements are met
When a project contains automated tests for requirements or features, the software can be tested against
all requirements (may include functional as well as non functional) as part of regression testing.\
Thus making sure that all features work and no new bugs have been introduced.\
Especially when using [Acceptance Test Driven Development](./guidance/atdd.md) or [Behavior Driven Development](guidance/bdd.md).

### Enable [Continuous Integration](https://www.martinfowler.com/articles/continuousIntegration.html) and [Continuous Delivery](https://martinfowler.com/bliki/ContinuousDelivery.html)
Automated testing is a key enabler for Continuous Integration and Continuous Delivery in that test stages in either
of the two methods can be used to automatically verify that the software works as expected. This mechanism is especially powerful if [features and requirements are automatically tested](#test-verify-that-all-requirements-are-met).
The following picture illustrates the different types of testing and their relation to the different stages
in the software development lifecycle:

<img src="./images/testing_in_sw_lifecycle.png " alt="Tests in the software development lifecycle" width="600"/>

### Improve _Time to Market_
Having Continuous Integration and Continuous Delivery in place enables releasing software faster. Depending on the level of testing even delivery software on every change is possible.

### Make the status of the project visible
Information published as a result of testing may include for example unit test coverage, failing tests or the state of a
functional test of a specific feature of the current sprint.\
Automatically publishing this information creates transparency, trust and makes the status of a project of application visible to other stakeholders.

### Make software more maintainable
Thoroughly tested software makes software more maintainable since [refactorings](https://en.wikipedia.org/wiki/Code_refactoring)
and redesigns are facilitate because of the possibility to test the changes against existing unit tests.
Tests also help _capture_ the behaviour of the software. Especially when using techniques like
[test driven development](https://en.wikipedia.org/wiki/Test-driven_development)

### Make your Software more secure
Some testing techniques like _fuzzying_ test your software against a wider range of inputs or even with invalid input 
to ensure that the system is correctly dealing with malicious input from the outside.
An additional technique to ensure the software is secure are _penetration tests_. Mostly being issued by the Telekom security department those tests checks all components of the system and applications involved with all the means a "Hacker" would use to get access to the system.  
The goal of a penetration test is:
* Identify weak spots of the system
* Discover potential issues which derive from incorrect operation
* Increase the security technical and organizational level
* Confirmation of IT security by an external party

## Where to go from here
* If you got curious about the vast range of testing types and techniques, the [guidance page](./guidance.md) will give
you more information and links to deepen your knowledge.
* If you want to asses the level of maturity of your current project regarding software testing take a look at the [maturity model](maturitymodel.md).
