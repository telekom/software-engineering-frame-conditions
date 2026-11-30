# Guidance
This page contains some guidance on the most important aspects of creating a software design that allows for easy scalability.

## General
Scalability of software has become increasingly important due to cloud technologies, which can seamlessly add / remove resources to fit the current needs of an application. In combination with payment models like [Pay-as-you-use](https://en.wikipedia.org/wiki/Pay-as-you-use) a scalable software design can contribute significantly to low operating costs.
Scalability usually also contributes to the availability of an application for example when to instances are run on separate hardware or nodes.

Beware that scalability has its limits depending on the design you choose.  You should ensure that your design fulfills the scalability requirements of your application.  Often it is the case that a specific design only scales in a range of aspects like number of concurrent users.  Designs targeting low users counts are often simpler and easier than those required to process high volumes of traffic or data.  So choosing the design based on the desired use case helps to keep the costs down.  But nevertheless be aware that in most cases overloading a system leads to major decrease in performance or system outages.  Hence, you should not use a best-case design.

## Modularity
As with maintainability, scalability can be improved by having the design [adhere to the SOLID principles](../maintainability/guidance.md). Following these principles ensures that the design consists of loosely coupled components communicating through well defined interfaces or APIs.
This aids scalability since smaller components with a coherent functionality are usually can be scaled more precisely.

## Persistence
A big impact of the scalability of a design is the usage of persistence. Stateless designs are usually easier to scale since no synchronization needs to occur when multiple instances of a component need to change data in an atomic way.
Furthermore applications requiring [ACID transactions](https://en.wikipedia.org/wiki/ACID) usually require a transaction database which can create a bootle neck as application usage grows.

## Communication scheme
In comparison to the [Request-response](https://en.wikipedia.org/wiki/Request%E2%80%93response) communication scheme the usage of [Non-blocking](https://en.wikipedia.org/wiki/Asynchronous_I/O) or Asynchronous IO in conjunction with a [Message-Oriented middleware](https://en.wikipedia.org/wiki/Message-oriented_middleware) can contribute to the scalability of an application.
Components of the system can immediately off load messages and process the next message / request. Note that the introduction of an asynchronous communication scheme can introduce additional complexity related to processing responses.