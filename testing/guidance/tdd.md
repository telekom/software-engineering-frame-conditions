# Test-Driven Development (TDD)

Wikipedia provides an overview [here](https://en.wikipedia.org/wiki/Test-driven_development).

According to Uncle Bob aka Matrin C. Fowler the three rules of TDD are

  1. You are not allowed to write any production code unless it is to make a failing unit test pass.

  2. You are not allowed to write any more of a unit test than is sufficient to fail; and compilation failures are failures.

  3. You are not allowed to write any more production code than is sufficient to pass the one failing unit test.

## Advantages

The code is
* less error prone,
* easily testable, and
* contains exhaustive set of tests.

Hence, it is easy to
* refactor,
* modify, and
* maintain.

## Key points and pitfalls

  * TDD implies that you write tests first, but testing first does not imply TDD.

  * The developer works in a tight loop of writing simple tests and providing the production code.

  * It is important that in step 3 the developer does not implement more than required to make all tests pass even though she alreadys knows that the code will not fulfill the full requirements.  Contrary, the simplest code that only fulfills the already implemented tests and won't provide the full functionality should be used.  This forces the developer to create an extensive set of tests and may make missing test cases visible the developer was unaware of.  Hence, it is important to not deviate from the three rules.

  * Starting TDD on a project that was developed before without TDD may seem like a huge and annoying effort.  Almost always the reasons are that the code is not easily testable and there are no extensive tests available.  Hence, a lot of work has to be done upfront before new features may be easily implemented via TDD.  Of course, trying to use TDD makes just general problems visible.
