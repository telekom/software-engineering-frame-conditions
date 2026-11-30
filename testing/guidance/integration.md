# Integration Testing
Whereas unit testing tests individual units, integration tests test multiple units (or components) of a software as a group. At this _higher level_ integration tests verify that a components adhere to their [functional requirement](https://en.wikipedia.org/wiki/Functional_requirement)

In order to limit the scope of integration tests, [stubs](https://en.wikipedia.org/wiki/Test_stub) and [mocks](https://en.wikipedia.org/wiki/Mock_object) are used to simulate modules not to be tested.

Integration tests should be automated as well.

## Main advantages
* Integration tests detect bugs on a functional or interface level. Thus no knowledge of the source code is needed.

## Main challenges
* Integration tests usually require stubs and mocks to simulate modules of the software needed by the module to be tested. Thess stubs and mocks need to be implemented, tested and kept up to date with their concrete implementation. Thus increasing the overall development effort
* Setting up integration tests might require a considerable amount of work (for example starting simulators or configuring the system for testing). This increasing the work that needs to be put in testing. This can be mitigated by using an automated approach which can be run over and over again
