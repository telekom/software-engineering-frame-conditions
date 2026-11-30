# Version control system

Version control, also known as source control, is the practice of tracking and managing changes to software code.
[VCS](https://en.wikipedia.org/wiki/Version_control) (version control systems) are software tools that help software teams manage changes to source code over time.

## How it works?

Version control software keeps track of every modification to the code in a special kind of database.
If a mistake is made, developers can turn back the clock and compare earlier versions of the code to
help fix the mistake while minimizing disruption to all team members.

## What is it for?

Software developers working in teams are continually writing new source code and changing existing source code.
The code for a project, app or software component is typically organized in a folder structure or "file tree".
One developer on the team may be working on a new feature while another developer fixes an unrelated bug by
changing code, each developer may make their changes in several parts of the file tree.

Version control helps teams solve these kinds of problems, tracking every individual change by each contributor
and helping prevent concurrent work from conflicting. Changes made in one part of the software can be incompatible
with those made by another developer working at the same time. This problem should be discovered and solved in
an orderly manner without blocking the work of the rest of the team. Further, in all software development,
any change can introduce new bugs on its own and new software can't be trusted until it's tested.
So testing and development proceed together until a new version is ready.

Version control protects source code from both catastrophe and the casual degradation of human error and unintended consequences.

## What to look for?

Good version control software supports a developer's preferred workflow without imposing one particular way of working.
Ideally it also works on any platform, rather than dictate what operating system or tool chain developers must use.
Great version control systems facilitate a smooth and continuous flow of changes to the code rather than the frustrating and
clumsy mechanism of file locking - giving the green light to one developer at the expense of blocking the progress of others.

## What benefits it brings?

Regardless of what they are called, or which system is used, the primary benefits you should expect from version control are as follows.

1. A complete long-term change history of every file.

   This means every change made by many individuals over the years.
   Changes include the creation and deletion of files as well as edits to their contents.
   Different VCS tools differ on how well they handle renaming and moving of files.
   This history should also include the author, date and written notes on the purpose of each change.
   Having the complete history enables going back to previous versions to help in root cause analysis for bugs and it is crucial
   when needing to fix problems in older versions of software. If the software is being actively worked on, almost everything
   can be considered an "older version" of the software.
1. Branching and merging.

   Having team members work concurrently is a no-brainer, but even individuals working on their own can benefit from the ability
   to work on independent streams of changes. Creating a "branch" in VCS tools keeps multiple streams of work independent from
   each other while also providing the facility to merge that work back together, enabling developers to verify that the changes
   on each branch do not conflict. Many software teams adopt a practice of branching for each feature or perhaps branching for
   each release, or both. There are many different workflows that teams can choose from when they decide how to make use of
   branching and merging facilities in VCS.
1. Traceability.

   Being able to trace each change made to the software and connect it to project management and bug tracking software,
   and being able to annotate each change with a message describing the purpose and intent of the change can help not only
   with root cause analysis and other forensics. Having the annotated history of the code at your fingertips when you are
   reading the code, trying to understand what it is doing and why it is so designed can enable developers to make correct
   and harmonious changes that are in accord with the intended long-term design of the system. This can be especially important
   for working effectively with legacy code and is crucial in enabling developers to estimate future work with any accuracy.

## Version control with Git

Git is the best choice for most software teams as of 2021. While every team is different and should do their own analysis, here are the main reasons why version control with Git is preferred over alternatives.

Having a distributed architecture, Git is an example of a [Distributed Version Control System](https://en.wikipedia.org/wiki/Distributed_version_control). Rather than have only one single place for the full version history of the software as is common in once-popular version control systems like CVS or Subversion (also known as SVN), in Git, every developer's working copy of the code is also a repository that can contain the full history of all changes.

In addition to being distributed, Git has been designed with performance, security and flexibility in mind.

### Branching workflows for Git

It is hard to manage a large codebase, especially with the large teams with many developers.
To increase the code quality and team efficiency, a robust git workflow is the essential practice for the team.

#### Why is it important?

Especially for a large team, developers always be divided into different small teams, each team will keep
developing features and finally merge their codes into a central branch, usually a development branch.
Since every teams are working on their own private branch, different teams may work on the same line of
codes or amend project dependencies. Once the codes merge into the central branch, it may have merge conflicts.
If the team cannot handle the merge conflicts well, the whole project may get stuck.

#### Git Flow

The Git Flow is the most known workflow on this list. It was created by [Vincent Driessen in 2010](http://nvie.com/posts/a-successful-git-branching-model/) and it is based in two main branches with infinite lifetime:

* *master* - this branch contains production code. All development code is merged into *master* in sometime.
* *develop* - this branch contains pre-production code. When the features are finished then they are merged into develop.

During the development cycle, a variety of supporting branches are used:

* `feature-*` - feature branches are used to develop new features for the upcoming releases. May branch off from *develop* and must merge into *develop*.
* `hotfix-*` - hotfix branches are necessary to act immediately upon an undesired status of *master*. May branch off from *master* and must merge into *master* and develop.
* `release-*` - release branches support preparation of a new production release. They allow many minor bug to be fixed and preparation of meta-data for a release. May branch off from *develop* and must merge into *master* and *develop*.

Advantages

* Ensures a clean state of branches at any given moment in the life cycle of project
* The branches naming follows a systematic pattern making it easier to comprehend
* [It has extensions](https://github.com/nvie/gitflow) and support on most used git tools
* It is ideal when there it needs to be multiple version in production

Disadvantages

* The Git history becomes unreadable
* The *master*/*develop* split is considered redundant and makes the Continuous Delivery and the Continuos Integration harder
* It isn’t recommended when it need to maintain single version in production

#### GitLab Flow

The GitLab Flow is a workflow created by [GitLab in 2014](https://about.gitlab.com/2014/09/29/gitlab-flow/). It combine [feature-driven development](https://en.wikipedia.org/wiki/Feature-driven_development) and feature branches with issue tracking. The most difference between GitLab Flow and GitHub Flow are the environment branches having in GitLab Flow (e.g. staging and production) because there will be a project that isn’t able to deploy to production every time you merge a feature branch (e.g. SaaS applications and Mobile Apps)

The GitLab Flow is based on 11 rules:

1. Use feature branches, no direct commits on master
1. Test all commits, not only ones on master
1. Run all the tests on all commits (if your tests run longer than 5 minutes have them run in parallel).
1. Perform code reviews before merges into master, not afterwards.
1. Deployments are automatic, based on branches or tags.
1. Tags are set by the user, not by CI.
1. Releases are based on tags.
1. Pushed commits are never rebased.
1. Everyone starts from master, and targets master.
1. Fix bugs in master first and release branches second.
1. Commit messages reflect intent.

Advantages

* It defines how to make the [Continuous Integration](../../cicd/continuous_integration.md) and [Continuous Delivery](../../cicd/continuous_deployment.md)
* The git history will be cleaner, less messy and more readable (see [why developers prefers squash and merge, instead of only merging](https://softwareengineering.stackexchange.com/questions/263164/why-squash-git-commits-for-pull-requests))
* It is ideal when it needs a single version in production

Disadvantages

* It is more complex that the GitHub Flow
* It can become complex as Git Flow when it needs to maintain multiple version in production

#### GitHub Flow

The GitHub Flow is a lightweight workflow. It was created by [GitHub in 2011](http://scottchacon.com/2011/08/31/github-flow.html) and respects the following 6 principles:

1. Anything in the *master* branch is deployable
1. To work on something new, create a branch off from *master* and given a descriptively name (ie: *new-oauth2-scopes*)
1. Commit to that branch locally and regularly push your work to the same named branch on the server
1. When you need feedback or help, or you think the branch is ready for merging, open a [pull request](http://help.github.com/send-pull-requests/)
1. After someone else has reviewed and signed off on the feature, you can merge it into *master*
1. Once it is merged and pushed to *master*, you can and should deploy immediately

Advantages

* It is friendly for the [Continuous Integration](../../cicd/continuous_integration.md) and [Continuous Delivery](../../cicd/continuous_deployment.md)
* A simpler alternative to [Git Flow](#git-flow)
* It is ideal when it needs to maintain single version in production

Disadvantages

* The production code can become unstable most easily
* Are not adequate when it needs the release plans
* It doesn’t resolve anything about deploy, environments, releases, and issues
* It isn’t recommended when multiple versions in production are needed

#### One Flow

The One Flow is a proposed alternative in article [GitFlow considered harmful by Adam Ruka, written in 2015](http://endoflineblog.com/gitflow-considered-harmful). The main condition that needs to be satisfied in order to use OneFlow is that every new production release is based on the previous release. The most difference between One Flow and Git Flow that it has no *develop* branch.

Advantages

* The git history will be cleaner, less messy and more readable (see [why devs prefers squash and merge, instead of only merging, on this article](https://softwareengineering.stackexchange.com/questions/263164/why-squash-git-commits-for-pull-requests))
* It is flexible according to team decisions
* It is ideal when it needs to single version in production

Disadvantages

* It isn’t recommended for projects with Continuous Delivery or Continuous Deploy.
* The feature branches make it harder the Continuos Integration
* It isn’t recommended when it needs to maintain single version in production

### Git Best practices

Git is very useful for helping small teams manage their software development processes, but there are ways you can make it even more effective.

#### Formalize Git conventions for your team

Everyone should follow standard conventions for branch naming, tagging, and coding. Every organization has standards or best practices, and many recommendations are freely available on the internet. What's important is to pick a suitable convention early on and follow it as a team.

Also, different team members will have different levels of expertise with Git. You should create and maintain a basic set of instructions for performing common Git operations that follow the project's conventions.

#### Commit messages

All commits should have a short intuitive description of why the change was done. Format:

``` text
Capitalized, short summary

More detailed explanatory text, if necessary.  Wrap it to about 72
characters or so.  The blank line separating the summary from the
body is critical (unless you omit the body entirely); tools like rebase
can get confused if you run the two together.

Write your commit message in the imperative: "Fix bug" and not "Fixed
bug" or "Fixes bug."  This convention matches up with commit messages
generated by commands like git merge and git revert.
```

Don't do this:

``` plantuml
@startuml
:commit1;
note right: 14 hours ago | Created main loop & timing control
:commit2;
note right:  9 hours ago | Enabled config file parsing
:commit3;
note right:  5 hours ago | misc bugfixes
:commit4;
note right:  4 hours ago | code additions/edits
:commit5;
note right:  4 hours ago | More code
split
:commit6;
note left:  4 hours ago | Refactored
split again
:commit5.1;
note right:  4 hours ago | Here have code
:commit5.2;
note right:  3 hours ago | AAAAAAAAAAAA
end split
:commit7;
note right:  3 hours ago | ADKFJSLK
:commit8;
note right:  2 hours ago | My hands are typing words
:commit9;
note right:  2 hours ago | Haaaaands
@enduml
```

#### Merge changes properly

Each team member should work on a separate feature branch. But even when separate branches are used, everyone eventually modifies some common files. When merging the changes back into the master branch, the merge typically will not be automatic. Human intervention may be needed to reconcile different changes made by two authors to the same file. This is where you have to learn to deal with Git merge techniques.

Modern editors have features to help with [Git merge conflicts](https://opensource.com/article/20/4/git-merge-conflict). They indicate various options for a merge in each part of a file, such as whether to keep your changes, the other branch's changes, or both. It may be time to pick a different code editor if yours doesn't support such capabilities.

#### Rebase your feature branch often

As you continue to develop your feature branch, rebase it against master often. This means executing the following steps regularly:

``` bash
git checkout master
git pull
git checkout feature-xyz  # name of your hypothetical feature branch
git rebase master  # may need to fix merge conflicts in feature-xyz
```

These steps rewrite history in your feature branch (and that's not a bad thing). First, it makes your feature branch look like master with all the updates made to master up to that point. Then all your commits to the feature branch are replayed on top, so they appear sequentially in the Git log. You may get merge conflicts that you'll need to resolve along the way, which can be a challenge. However, this is the best point to deal with merge conflicts because it only impacts your feature branch.

#### Squash commits before merging

When working on your feature branch, it's fine to add a commit for even minor changes. However, if every feature branch produced 50 commits, the resulting number of commits in the master branch could grow unnecessarily large as features are added. In general, there should only be one or a few commits added to master from each feature branch. To achieve this, squash multiple commits into one or a handful of commits with more elaborate messages for each one. This is typically done using a command such as:

``` bash
git rebase -i master
```

or if you want to limit the look at up to 20 commits to consider squashing:

``` bash
git rebase -i HEAD~20
```

When this is executed, an editor pops up with a list of commits that you can act upon in several ways, including pick or squash. Picking a commit means keeping that commit message. Squashing implies combining that commit's message into the previous commit. Using these and other options, you can combine commit messages into one and do some editing and cleanup. It's also an opportunity to get rid of the commit messages that aren't important (e.g., a commit message about fixing a typo).

In summary, keep all the actions associated with the commits, but combine and edit the associated message text for improved clarity before merging into master. Don't inadvertently drop a commit during the rebase process.

#### Use tags

After you have finished testing and are ready to deploy the software from the master branch, or if you want to preserve the current state as a significant milestone for any other reason, create a Git tag. While a branch accumulates a history of changes corresponding to commits, a tag is a snapshot of the branch's state at that instant. A tag can be thought of as a history-less branch or as a named pointer to a specific commit immediately before the tag was created.

Configuration control is about preserving the state of code at various milestones. Being able to reproduce software source code for any milestone so that it can be rebuilt when necessary is a requirement in most projects. A Git tag provides a unique identifier for such a code milestone. Tagging is straightforward:

``` bash
git tag milestone-id -m "short message saying what this milestone is about"
git push --tags   # don't forget to explicitly push the tag to the remote
```

Consider a scenario where software corresponding to a given Git tag is distributed to a customer, and the customer
reports an issue. While the code in the repository may continue to evolve, it's often necessary to go back to the
state of the code corresponding to the Git tag to reproduce the customer issue precisely to create a bug fix.
Sometimes newer code may have already fixed the issue but not always. Typically, you'd check out the specific tag
and create a branch from that tag:

``` bash
git checkout milestone-id        # checkout the tag that was distributed to the customer
git checkout -b new-branch-name  # create new branch to reproduce the bug
```

Beyond this, consider using annotated tags and signed tags if they may be beneficial to your project.

#### Make the software executable print the tag

In most embedded projects, the resulting binary file created from a software build has a fixed name. The Git tag
corresponding to the software binary file cannot be inferred from its filename. It is useful to "embed the tag"
into the software at build time to correlate any future issues precisely to a given build. Embedding the tag can
be automated within the build process. Typically, the tag string `git describe` generates is inserted into the
code before code compilation so that the resulting executable will print the tag string while booting up. When a
customer reports an issue, they can be guided to send you a copy of the boot output.
