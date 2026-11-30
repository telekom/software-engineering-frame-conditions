# Guidance
This page contains some guidance on how to improve in the area of maintainability in software design

## Influences on the maintainability
Some aspects of a design may have a negative impact on its maintainability right from the start:
* Using an exotic technology (depending on the scope and timeframe)
* Choosing non-standard / unique design
* Lack of documentation of the reasons for choosing the design (why?)

Other aspects that may effect the maintainability might develop as the software grows:
* Failure to adhere to the given design
* Insufficient evolution of the design as technology and paradigms change over time
* Likewise first evaluate if new technologies provides advantages for the given project
* Negligence to keep complexity under control as new features are added

## Adherence to SOLID patterns
Designing software follow the SOLID design principles makes the design more understandable, flexible, and maintainable. This results in a variety of positive aspects that range from reduced development times for features to easier _onboarding_ of new colleagues.

## Design the design for change
Since the design is the basis of a given software it might seem strange to make it easily changeable. But looking at the pace of change in software industry, having a design with high changeability makes it not only easier to react to changes but also allows you to change the design mor often.\
The changeability of a design is influenced by many factors. As a general use of thumb the design should only fullfil its requirements at any given point in time. Following the [YAGNI](https://en.wikipedia.org/wiki/You_aren%27t_gonna_need_it) principle can help achieve this goal. In addition the timely removal of scarcely or obsolete portions as part of a [regular housekeeping](#reviews) helps maintaining the changeability over time.

Being able to change the design might be needed to meet new scalability requirements.  For example after a considerable growth of users.

## Complexity, learning curve and team knowledge
A good, sleek (non complex) code design usually makes onboarding and leaving of team members easier. New team members do not have to climb a steep learning curve which in turn help them getting productive faster. Likewise a senior, long term team member leaving does not lead to a severe loss of knowledge.\
Since not all team members can be experts in all parts of a piece of software, [T-Shaped knowledge](https://en.wikipedia.org/wiki/T-shaped_skills) is usually a desireable form of knowledge distribution in a team.\
Furthermore techniques like pair programming or merge request reviews help to distribute knowledge in the team.

## Documentation
As with all parts of software, documenting the design is a good idea. Writing down the reasons for a having chosen a specific design is equally important as documenting the design itself to prevent thins like _"Changing the design because I don't understand it"_.
In addition the documentation of the design should adhere to all the rules outlined for documentation on software as a whole.

## Keep track of method / technologies
As technology or method of a chosen design might change it is always good to keep an eye on changes to these underlying parts of the design. Sometimes designs are implicitly chosen by choosing a specific framework (e.g.: the [Spring framework](https://spring.io/) introduces [Inversion of control](https://en.wikipedia.org/wiki/Inversion_of_control)). Thus checking every now and then how these frameworks are maintained prevents you from sudden _end of life_ scenarios.\
Likewise certain designs get out dated over time (e.g. [Multitier architecture](https://en.wikipedia.org/wiki/Multitier_architecture)) while others become more prominent (e.g. [Event driven design](https://en.wikipedia.org/wiki/Event-driven_architecture)). Checking 
wether the applicability of a design makes sense should be regularly done.

## Reviews
As is true for probably all software artifacts, constantly reviewing the design helps spotting weaknesses or problems early on, thus generally reducing the effort to fix potential flaws oe shortcomings.
