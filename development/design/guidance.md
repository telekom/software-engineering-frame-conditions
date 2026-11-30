# Guidance
This page contains some guidance on the most important aspects of creating a software design. In order not to make this chapter to big, some aspects have been broken done in sub topics and have been put into separate pages.
The following sub topics are available:
* [Maintainability](./maintainability/guidance.md)
* [Scalability](./scalability/guidance.md)


## Influences on software design
There are a lot of [influences / considerations](https://en.wikipedia.org/wiki/Software_design#Design_considerations) to be taken into account when it comes to software design. Some of the most well known  [`-ilities`](http://codesqueeze.com/the-7-software-ilities-you-need-to-know/) are for example `Usability` or `Scalability`.\
Some of these influences might led to contradicting designs. For example designing software primarily for `Efficiency` might lead to a decreased `Reusability` because parts for extending the software have not been implemented in favor of more efficiency.\
Another aspect which is not directly associated with the software itself but rather with the process of developing it is its `Understandability`. Having an easily understandably design 
can help teams reduce the effort to train new colleagues considerably.

## Prioritize
Since there are a lot of abilities to consider you should prioritize which ones to consider the most. For example `Performance` might not be a top priority in an initial phase of development while `Usability` might be more important.

## Design what you need and efficiency
> Perfection is achieved, not when there is nothing more to add, but when there is nothing left to take away.

_Antoine de Saint-Exupéry_\
You should only include features and functionality needed now to fulfill the current requirements. Do not try to guess the future or loose the focus on what you want to achieve right now (see [YAGNI](https://de.wikipedia.org/wiki/YAGNI) and [Use proven frameworks / designs](#use-proven-frameworks--designs)).\
This also helps having an efficient design with low resource consumption.

## Design for change
A good design should be easy to change. There are some basic rules like [maintaining loose coupling between components](TODO: #Law of Demeter / Loose coupling) that can help making changes easy. Aslo [only deisgning what you need](# TODO ) helps since the amount of changes are smaller.

## Law of Demeter / Loose coupling
The most important guideline to follow when aiming at a changable design is the [law of demeter](https://en.wikipedia.org/wiki/Law_of_Demeter). Its application helps keeping components independent of each other thus making isolated changes easier.

## Favor composition over inheritance
[Favoring composition over inheritance](https://en.wikipedia.org/wiki/Composition_over_inheritance) has the benefit that the design becomes more easy to change since it is often easier _"to compose what an object can do than extend what it is"_.\
Inheritance tightly couples a component to its (usually single) parent regarding its structure. Trying to change some of the parents aspects might be difficult or even impossible depending on its visibility. Composed components on the other hand can be changed more easily by replacing the composed component.

## There's nothing wrong with Monoliths
as long as you can break them up easily. A monolithic approach might be easier at the start of a new project since the location of system boundaries might not yet be clear. Trying to make the system too modular might lead to a distributed monolith when in later it turns out that the parts of the system are still coupled.\
For easily breaking up a monolith it is important to define interface along the application can be broken up. [Favoring composition over inheritance](#favor-composition-over-inheritance) can help since designs following this paradigm [are usually more flexible](https://en.wikipedia.org/wiki/Composition_over_inheritance#Benefits)

## Use proven frameworks / designs
When starting a new project it is a good idea to look for components / frameworks that contain a proven architectural pattern or foster the use of one. Despite the fact that you don ot have to reinvent the wheel (["Not invented here syndrom"](https://en.wikipedia.org/wiki/Not_invented_here)), This usually has the benefit that topics like [maintainability](./maintainability/guidance.md) or [scalability](./scalability/guidance.md) are already built in (to a certain degres) and the design stays lean.
