
# Testing frameworks

Software testing with all of its aspects is an important topic. Therefore numerous testing frameworks
are available. Choosing one or multiple frameworks is not a question of selecting the right or
a wrong framework but choosing the testing stack that works best for a particular application.
Most likely different types of testing require different kind of testing frameworks, e.g. you most 
probably will use a different tool for unit testing than for performance testing.

Most of the time, like for programming languages and architectural choices, changing the testing 
frameworks of a project is not an easy task and will take a lot of effort. So a careful choice of the 
framework is required.

The following points can help choosing a testing framework:

* Analyse the testing requirements. 
  Which level of testing is required? (Unit testing, integration testing, performance testing, ...)
  
* If there are already testing frameworks in place for your project analyse if these still fit or 
  if they have to be replaced or new tools have to be added.

* Check what experiences and knowledge about testing methods and frameworks are present in the team 
  or within the SWE group. If possible re-use this knowledge.

* Check existing frameworks based on their:
  - functionality 
    (e.g. support for certain programming languages, test type, ...) 
  - the available documentation and community support 
    (e.g. is it easy to learn, can I easily find information and examples)
  - maintenance effort
    (e.g. how difficult is it to maintain the tests and the framework over time, is the framework 
    still supported or under active development)
  - licenses and costs
    (e.g. am I allowed to use it, do I have the money to cover invest and costs per month / year)

  
## Collection of testing frameworks and tools

This section provides a non exhaustive list of testing frameworks and tools. 
It focuses on the programming languages and technologies used within the SWE group. 

> When applicable a reference to SWE projects using the framework is given. Those references are marked as 'quotes'.


### Unit testing frameworks

__JAVA__:
* [JUnit](https://junit.org/junit5/)
  The main unit testing framework for JAVA and related languages on the JVM. Serves as basis for 
  other testing frameworks.
* [TestNG](https://testng.org/doc/)
* [Spockframework](http://spockframework.org/)
  Groovy based framework that works on top of _JUnit_, provides support for behaviour driven testing.
  Can be used to test JAVA and Groovy based applications.
> Most JAVA based SWE projects use _JUnit_. Projects from the IN-Evolution area use the _Spockframework_.

__Python__:
* [pytest](https://docs.pytest.org/)
* [PyUnit](https://docs.python.org/3/library/unittest.html)
  This is part of the Python distribution.
  
__C++__:
* [Boost Testing Library](https://www.boost.org/)
* [CppUnit](https://freedesktop.org/wiki/Software/cppunit/)

__Go__:
* [Testing package](https://golang.org/pkg/testing/)
* [Testify](https://github.com/stretchr/testify)
  Assertion and mock helpers.
> The 'A4' project uses Go and the mentioned testing frameworks.  

### BDD frameworks

__JAVA__:
* [Cucumber](https://cucumber.io/)
  Available for different programming languages, main language is Ruby.
* [JBehave](https://jbehave.org/)
* [JGiven](https://jgiven.org/)

__Python__:
* [Behave](https://behave.readthedocs.io/en/latest/)

__Go__:
* [ginkgo](https://github.com/onsi/ginkgo)
* [GoConvey](https://github.com/smartystreets/goconvey)


### Other frameworks, with different testing focus

* [Robotframework](https://robotframework.org/)
  Python based generic test automation framework

* [JMeter](https://jmeter.apache.org/)
  Performance and load testing tool, primary for web applications, also used for IN and IMS applications
> A test tool called 'SIMULAP', which is based on _JMeter_ is used in IN-Evolution projects.

* [Java Microbenchmark Harness (JMH)](https://github.com/openjdk/jmh)
  Build and run micro-benchmarks written in JAVA or other JVM languages
> _JMH_ based tests exists in some IN-Evolution component projects.

* [Testcontainers](https://www.testcontainers.org/)
  Container support for unit testing for various programming languages
> The _Testcontainers_ tooling is used by several projects within SWE. IN-Evolution uses it together with JAVA and 'A4' with Golang.
