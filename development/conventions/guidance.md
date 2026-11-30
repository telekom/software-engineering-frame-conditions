# Conventions and Documentation

Conventions are only useful if they are followed.  Hence, every convention, which may be automatically checked, should be enforced by tooling (see also [topic tooling](../tooling/maturitymodel.md#tooling))
The goal of the conventions should be to simplify onboarding of new team members as well as the day-to-day work with the code base.


## Code Style

One of the most prominent parts of conventions is code styling.  If code files use different coding coventions it makes it inherently harder to read, understand, and maintain the existing code.
Therefore, all files should follow a common style.
There exists tooling to automatically check and enforce code style for almost all programming languages.
These tools are often able to auto-format the code following the style definition.

It would be optimal if all projects follow the same style guide as it makes switching projects easier.  For various reasons this is not always feasible (e.g. Android applications commonly use a different style guide than Spring applications).  Thus projects may deviate from a common coding style, although this deviation should not be based on personal preference.


## Naming

Naming of variables, classes, methods, and other objects, relevant to the code, should follow a common style.  It furthermore should always capture the intention and meaning of the code objects.  So the naming should be dictated by the problem domain.  It should guide how the objects are used to implement the desired features of the application.

Furthermore names may include prefixes or postfixes to convey additional meaning.  For example, all factory classes' names may by convention end in `Factory`.

Names may consist of multiple words.  There are different ways to concatenate them.  You should always only follow one in your project.  Often, the way multiple word names are constructed is dictated by the programming language or standard API.  In this case, the projects should never deviate from this convention.


## Packaging and Directory Structure

Many modern programming languages, like Java, require a specific directory structure, which must be followed to use the standard tooling.
Other languages might not impose any restrictions on file naming or the directory structure.  In this case, projects should define a coherent directory structure and file name concept to make it easier to find source code.

Large projects should be split into multiple sub-projects where feasible to simplify locating features and code.  Furthermore it improves reusability and testability, if one is able to work with smaller closed pieces.  Many tools support such a split up.  The directory structure and the packaging should reflect the split up.


## Documentation

In an ideal case source code should be self documenting. That is; No need for further documentation using comments. Comments should be used only in cases where the codes intent is not obvious and can not be made obvious by refactoring. Which would be preferred over documenting. Goal of the documentation should be that an average developer can be easily integrated thus he can get productive in a short amount of time. Writting comments in plain english usually is preferred.
Some cases for comments include:
* Unusual code or solutions because of (thrid party) bugs / workarounds can shortly be commented with `why` and an option link to the issue
* Usage of standard patterns / algorthmns which may not be well known
* When using non trivial regular expressions it is sometimes not obvious what they do. A short comment can help to understand its intent
* Sometimes constraint from other parts are not obvious but crucial to understand the code. These shold be documented
* Non obvious usage constraints (e.g. correlation between parameters or number ranges)
* Documentation of public APIs
