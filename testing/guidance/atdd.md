# Acceptance Test-Driven Development (ATDD)

Wikipedia provides an overview [here](https://en.wikipedia.org/wiki/Acceptance_test%E2%80%93driven_development).

Acceptance tests are from an external point of view of the system (so component or end-to-end tests).  The idea of ATDD is that the acceptance tests are created prior to coding and may be in collaboration by the development team and stakeholders, product owner, or members of a QA/I&V team.  They may even be implemented without the development team.  Their purpose is to provide a formalized and executable specification of features to implemented.  Development starts after creating those tests and the code may be verified by those tests from the beginning.

ATDD basically moves QA/I&V in the product development cycle before instead of after development.  It requires good organization of the code and development cycle to not break CI as the acceptance tests will not pass until the production code is written.  One possibility is to push the new acceptance tests for an upcomming feature into a feature branch to not break the build of the main or release branches of the project.

It is closely related to [BDD](bdd.md) and [TDD](tdd.md).  It differs from [BDD](bdd.md) by highlighting the cooperation between developers and testers.

## Advantages

* precise definition of acceptance criterions
* no human have to review a feature to confirm that the acceptance criterions are fulfilled (so review is reduced to presenting the implemented features)
* the acceptance criterions automatically contain all necessary details
* reduction of required question-answer-sessions with the PO about expected behavior
