# White Box Testing
[White box testing](https://en.wikipedia.org/wiki/White-box_testing) is a testing technique where the test is written with knowledge of the implementation. [Unit tests](#unit-testing) usually fall into this category.

## Main advantages
* The test is described in the same format as the unit to test
* Easy to automate with various frameworks

## Challenges
* White box testing can only test functionality that is already there. Thus missing functionality may not be discovered. [Test driven Development](#test-driven-development) can be used to mitigate this risk
* Tests are usually tightly coupled with the implementation. Thus tests might need to be changed more often as the implementation changes
