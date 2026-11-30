# Behavior-Driven Development

Wikipedia provides an overview [here](https://en.wikipedia.org/wiki/Behavior-driven_development).

Behavior-driven development combines the techniques and principles of [TDD](tdd.md) with the ideas of domain-driven design.  It encourages the collaboration among developers, QA, and non-technical or business members of a software project and provides a framework how the software development process should be managed by business and technical sides.

BDD is often performed with the help of domain-specific languages (DSLs) like Gerkin which are easy to read, write, and understand by non-technical languages by using natural-language constructs.\
The instructions and conditions expressed in DSL like Gherkin is implemented into executable instructions in so called _step definitions_. These step definitions can be implemented in various programming languages (e.g. Java, Python). The picture below illustrates the relation through a UI-test example:\
\
<img src="../images/bdd.png " alt="Tests in the software development lifecycle" width="300"/>\
The feature file contains a human readable description of the feature. The step implementations contain the corresponding instructions. The instructions in turn automate a browser in this example.

## Advantages

  * collaboration between business and technical team members
  * precise definition of required behavior of the software
  * executable specification/tests of the behavior of the business logic
  * no human have to review a feature to confirm that the acceptance criterions are fulfilled (so review is reduced to presenting the implemented features)

## Challenges

* since BBD tests usually test a whole system, building preconditions for the tests to run can be cumbersome
