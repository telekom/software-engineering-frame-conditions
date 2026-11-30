# System Testing
System testing is done with a completely integrated system. For a [three tier application](https://en.wikipedia.org/wiki/Multitier_architecture#Three-tier_architecture) that would typically mean that a fully integrated frontend, backend and database are tested together. System tests usually fall in the category of [End 2 End tests](https://www.softwaretestinghelp.com/what-is-end-to-end-testing/) meaning that the systems functions are from start to end.

## Main advantages
* System testing is a very powerful technique for validating a whole integrated system against requirements. Especially in conjunction with [behavior driven development](#behavior-driven-development)
* Testing is done in a environment very similar to production which prevents bugs related to differences in the environment being detected very late
* Depending on the depth and comprehensiveness of the tests, a successful system test run can eliminate the need for any further manual testing thus making the release eligible for installation in production. 

## Main challenges
* Setting up an environment where a system is fully integrated can be complicated and labour intensive. Automation can help mitigate this problem as well
