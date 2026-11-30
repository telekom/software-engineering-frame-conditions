# Continuous Integration
Continuous integration (CI) is the practice of automating the integration of code changes from multiple contributors into a single software project.
One of the primary benefits of adopting CI is that it will save time during development cycle by identifying and addressing conflicts early. It’s also a great way to reduce the amount of time spent on fixing bugs and regression by putting more emphasis on having a good test suite. 

The first step on journey to continuous integration: 
# Setting up automated testing.
1. Understanding the different types of tests
To get the full benefits of CI, you will need to automate your tests to be able to run them for every change that is made to the main repository. We insist on running tests on every branch of your repository and not just focus on the main branch. This way you will be able to capture issues early and minimise disruptions for your team.

Unit tests:- are narrow in scope and typically verify the behaviour of individual methods or functions.
Integration tests:- make sure that multiple components behave correctly together. This can involve several classes as well as testing the integration with other services.
Acceptance tests:- are similar to the integration tests but they focus on the business cases rather than the components themselves.
UI tests:- will make sure that the application functions correctly from a user perspective.

2. Use code coverage to find untested code
Once you adopt automated testing it is a good idea to couple it with a test coverage tool that will give you an idea of how much of your codebase is covered by your test suite.
It is good to aim a coverage above 80% but be careful not to confuse high percentage of coverage with a good test suite. A code coverage tool will help you find untested code but it is the quality of your tests that will make the difference at the end of the day.

3. Refactoring is an opportunity to add tests

How to adopt continuous integration
1. Integrate early and often
2. Keep the build green at all time
3. Write tests as part of your stories
4. Write tests when fixing bugs
5. CI will enable your QA Engineers to scale quality

Continuous integration in 5 steps:-
1. Start writing tests for the critical parts of your codebase.
2. Get a CI service to run those tests automatically on every push to the main repository.
3. Make sure that your team integrates their changes everyday.
4. Fix the build as soon as it’s broken.
5. Write tests for every new story that you implement.

# Git hooks for continuous integration:-
Server-side Git hooks:- pre-receive hooks are an especially powerful compliment to continuous integration because they can prevent developers from pushing code to master, unless the code meets certain conditions.
So we can add a server-side hook that looks for incoming merges to master. When it finds one, the script checks the latest build on your branch, and if there are any failing tests, the merge is rejected. 

Client-side Git hooks: a post-checkout hook script that exposes branch build status right inside the terminal window.
But remember that Git hooks are vendor-neutral, so you can customize them to work with whatever tool stack you have.

# Advantages :-
1. CI helps to avoid merge conflicts, difficult-to-fix bugs, duplicated code and discrepant coding strategies
2. CI helps to decrease code review time and makes the project code more homogenous
3. CI speeds up the development process and pushes releases closer
4. CI ensures continuous feedback
5. CI helps to reduce the project backlog

# CI tools
With many Continuous Integration tools available in the market, it is quite a tedious task to select the best tool for your project. Following is the list of top few CI tools with popular features and download links.
1. Buddy:- https://buddy.works/?utm_source=20_best_ci_tools&utm_medium=referral&utm_campaign=guru99
2. Jenkins:- https://jenkins.io/download/
3. TeamCity:- https://www.jetbrains.com/teamcity/download/#section=windows
4. BiG EVAL:- https://go.bigeval.com/dataops-automation/?utm_campaign=Guru99%20-%20CI%20Tools&utm_source=guru99&utm_medium=blog
5. GoCD:- https://www.gocd.org/download/
6. Bamboo:- https://www.atlassian.com/software/bamboo
7. Gitlab CI:- https://about.gitlab.com/installation/
8. CircleCI:- https://circleci.com/
9. Codeship:- https://codeship.com/ 

## CI servers

Following is the list of CI servers which are in use and/or are considering using. There are, of course, a vast number of options but mostly widely used are as follows:-

1. Anthill:- Now distributed by IBM and implemented in Java. It has a proprietary license.
2. Bamboo:- Atlassian’s CI server isn’t open source, but the Java code is provided to customers for free. It is also free for open source and community projects to use.
3. Buildbot:- An open source offering - Brian Warner’s Python based CI tool.
4. Continuum:- An Apache build tool developed in Java.
5. Cruise Control:- First shipped in 2001, CruiseControl can fairly claim to be the server that started it all. It was originally developed by employees at ThoughtWorks, but is now an independent project. It's open source, and has versions written in Java, C# and Ruby.
6. easyCIS:- Freeware CI server developed by Václav Zahradník on top of the .NET framework.
7. FinalBuilder Server/Continua CI:- CI server from VSoft written in C#.
8. Go:- ThoughtWorks' continuous delivery tool written in Java.
9. Gump:- The Apache Software Foundation's first CI tool. Written in Python it supports Apache Ant and Maven, amongst others.
10. Hudson:- Java CI server now managed by the Eclipse Foundation.
11. Jenkins:- An open source tool written in Java. The project was forked from Hudson after a dispute with Oracle and is now led by CloudBees.
12. Mojo:- OpenMake’s free Java-based CI server.
13. Parabuild:- Java-based server from Viewtier Systems.
14. Pulse:- Java-based CI server from Zutubi.
15. QuickBuild:- PMEase’s Java-based CI tool.
16. Sin:- CI tool written in C# by Casper Hornstrup. It supports Subversion and is licensed with GPL.
17. TeamCity:- Java-based CI server from JetBrains, makers of IntelliJ.
18. Team Foundation Server:- Microsoft’s CI sever, widely used by .NET developers.
19. TravisCI:- Hosted continuous integration service for the open source community.
20. Zed:- Java-based CI Server from Hericus Software

