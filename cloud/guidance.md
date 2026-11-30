# Cloud development

## Application architecture

### Microservices

### Modular Monolith
A [Modular Monolith](https://www.thoughtworks.com/en-de/insights/blog/microservices/modular-monolith-better-way-build-software) is an application that has independent modules, but is deployed as a single unit.
If needed, modules can be extracted and deployed independently.
The main differences to a [Pure Monolith](#pure-monolith) is that modules have clear boundaries and do not share data.  
The advantage of this architecture is that it simpler to create, deploy and manage than a [microservice architecture](#microservices) yet still allows for independent development of modules and a incremental evolution into a microservice architecture.  
This can make a modular monolith a good intermediate step for a migration from a [pure monolith](#pure-monolith) to a [microservice architecture](#microservices).

### Pure Monolith
Generally there is nothing wrong with a monolithic architecture although above-mentioned [modular monolith](#modular-monolith) or [microservices](#microservices) are often preferred for cloud development.
Monoliths lack key attributes of cloud-native applications. Most prominently, effective scalability.
This architecture often cause headaches when teams try to migrate an existing monolithic application to the cloud. It is often difficult to break down a monolithic application into modules, define interfaces and then deploy them independently.
In a worst case this can lead to a [distributed monolith](#avoid-distributed-monolith) which can negate all benefits of a cloud deployment.
To ease time pressure and reduce risk, migrating to a [modular monolith](#modular-monolith) and then to a [microservice architecture](#microservices) might be a better strategy.

### Avoid: Distributed Monolith
Distributed Monolith refers to an architecture where an application is split up into multiple microservices, but are still tightly coupled.
The main principle violated by this pattern is that microservices should be independent of each other.  

In a distributed monolith, changes to one microservice (e.g. version update) inevitably require changes to other microservices (potentially all of them).
This may result in the loss of all benefits of microservices (independent deployment, scalability, etc.).  
Even worse, it may increase complexity and maintenance since updates for example need to be coordinated across multiple services.
The following signs can be helpful in identifying the risk of developing a distributed monolith:
* **Bidirectional dependencies**: If two components depend on each other, they can not be developed or updated independently.
* **Shared data models**: If two components share data models (e.g. classes / structs of interfaces) they may need to be updated always together.
* **Behaviour dependencies**: If a component relies on a specific behaviour of another component, not expressed through its contract, they can not be developed independently.

## DevOps
DevOps is mandatory for cloud development as DevOps practices like shift left, continuous delivery, complete observability, and continuous feedback are essential
for a successful cloud project / system. See chapter [DevOps](../devops/README.md) for more information on DevOps guidance.

## GitOps
Although it is theoretically possible to develop cloud applications without GitOps, it is not recommended. GitOps is the defacto standard for cloud development.
See chapter [GitOps](../devops/gitops/README.md) for some more information on GitOps and guidance.

## CI / CD
As already mentioned above, continuous integration and continuous delivery are mandatory for cloud projects.
See chapter [CI / CD](../cicd/README.md) for more information.

## Migration of existing systems

## When not to choose cloud
