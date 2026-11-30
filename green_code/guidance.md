# Green code

## General idea
In the context of environmental sustainability, **green code** refers to programming practices and software design principles that aim to minimize the environmental impact of software. This can include optimizing code to reduce energy consumption, choosing energy-efficient algorithms, and considering the carbon footprint of data centers and hardware.

## Tools
* [Kepler](https://sustainable-computing.io/). Tool to estimate power consumption at the process, container, and Kubernetes pod levels (Used in Deutsche Telekom)
* [Redfish](https://en.wikipedia.org/wiki/Redfish_(specification)). A suite of specifications for providing a RESTful interface for the management of servers, storage, networking, and converged infrastructure (Used in Deutsche Telekom)
* [Intel VTune profiler](https://www.intel.com/content/www/us/en/developer/tools/oneapi/vtune-profiler.html#gs.ih46wk) or other profilers. Provide insights into how your code is using CPU resources and helps identify energy inefficiencies.
* [SonarQube](https://en.wikipedia.org/wiki/SonarQube). Can be configured to include rules and metrics for energy-efficient coding practices.

## Influences
The following factors can generally contribute positively or negatively to the power consumption of a software system.  

Note that many of these influences are interdependent and can have positive or negative effects on each other. For example, a feature that is optimized for power consumption might require a more complex architecture, which in turn could increase power consumption.  

In the end only constant [measurement](#best-practices) can show if the overall power consumption is affected positively or negatively.

### Organizational structure
In silo based organizations with no overall responsibility for power consumption, the reduction of power consumption in department A may
lead to an increase in department B.  

For example if department A optimizes their software to reduce CPU usage by offloading more processing to a shared database managed by department B (e.g. using more _expensive_ SQL queries rather than doing filtering in the code), the database might experience increased load. This increased load could in turn lead to higher power consumption. Thus overall power consumption might increase.  

Hence it is important to have the overall power consumption in mind when optimizing for power consumption (big picture) and to collaborate with other departments to ensure that the overall power consumption is actually reduced.

### Features
Every new feature adds more or less power consumption to the overall system. So it is important to estimate the power consumption of a feature as part of the feature development process.  

Not that for the estimation of overall power consumption, it is important to keep in mind that power is not only consumed during runtime but also during development. The more features are developed, the more code is written, the more tests are executed. This is commonly referred to as [gray energy / embodied energy](https://en.wikipedia.org/wiki/Embodied_energy). And in a CI/CD environment the tests and linting etc. done for a feature adds to the overall power consumption over the lifetime of the feature / systems.  

Prone to this problem could be _overengineering_ where features are developed excessively compared to their actual use, or rarely used features.

### Architecture
The architecture of a system can have a very big impact on the overall power consumption. For example a monolithic architecture might consume more power than a microservice architecture, or vice versa.  

Which kind of architecture is more power efficient depends on the specific system. Consider for example a [Monolith](https://en.wikipedia.org/wiki/Monolithic_application) including all features with self managed, thread bases scaling. This might consume less power than a [Microservice](https://en.wikipedia.org/wiki/Microservices) architecture which usually includes some form of overhead (e.g. more deployments, more non functional resource usage or more network traffic).  
On the other hand the system might scale better with a microservice architecture individually scaling up and down as needed.
There might be one or more points during runtime where one architecture is more power efficient than the other.

All this might make estimating the power consumption upfront very difficult. In addition positive influences on power consumption might have negative effects on other aspects of the system (e.g. maintainability and complexity).

Other factors of an architecture that can influence power consumption are:
* Redundancy / Geo redundancy. More redundancy might lead to more power consumption as resources are duplicated.
* Scaling at the application level. As mentioned above, a fully scalable microservice architecture might consume less power than a monolithic architecture.
* Scaling at the cluster level. Scaling down individual nodes of a cluster, or migrating workloads to other nodes or even other data centers might reduce power consumption.

As above mentioned considerations are very complex, one key aspect is to keep the software architecture open for changes. This way it is possible to adapt the architecture as more insights are gained about the power consumption (inspect and adapt).

### Code style / algorithms
Today, as we approach software development with an ["everything is code"](https://www.dynatrace.com/knowledge-base/everything-as-code/) mindset, the way a system is coded has become more important than than ever. And of course this can have a big impact on the power consumption of a system.  

Here are some examples to consider:
* Code optimization for power consumption. Wisely chosen algorithms can help reduce power consumption considerably. For example, a [BubbleSort](https://en.wikipedia.org/wiki/Bubble_sort) algorithm consumes more power for larger datasets than a [QuickSort](https://en.wikipedia.org/wiki/Quicksort) algorithm.
* Optimize [hot code / hot code paths](https://www.hackterms.com/hot%20code). The more often a code path is executed, the more power is consumed. Optimizing these code paths thus can reduce power consumption.
* [Image structure / layers](https://docs.docker.com/get-started/docker-concepts/building-images/understanding-image-layers/) (containerized applications). Images with lots of layers can consume more power than images with fewer layers, because each layer is a separate file system and thus consumes more resources. Using less layers or [squashing layers](https://medium.com/@geralexgr/create-single-image-layers-with-docker-squash-ade36cf9217) can reduce power consumption.
* Efficient implementation of [hashcode](https://docs.oracle.com/javase/7/docs/api/java/lang/Object.html#hashCode()). Hashcode might be called very often in a system (e.g hasb-based collections, object comparison) and thus an efficient implementation can reduce power consumption.

### Deployment platform
When it comes down to the deployment platform, the ability to _share resources_ is the biggest factor that can influence power consumption. In combination with a seamlessly scaling architecture thus freeing up resources when not needed, the power consumption can be reduced considerably.  

Sharing and scaling resources can be done at different levels. Resources for example could be shared at the data center level (common for cloud), the cluster level between tenants ([multi tenancy](https://en.wikipedia.org/wiki/Multitenancy)), or the application level (e.g. between different components).  

Scaling can be done on multiple levels as well: At the application level (usually horizontally), at the cluster level ([cluster autoscaling](https://kubernetes.io/docs/concepts/cluster-administration/cluster-autoscaling/)) and at the data center level (e.g. adding or removing servers / vms).  
Note that the effectiveness of scaling on power consumption is in parts dependent on it quality. For example if a cluster scales up and down very often,(flapping) the power consumption might increase due to the overhead of scaling.

### CI/CD pipelines
* Incremental pipeliens (only test / compile what changed)
* Pipeline / Repository structure (Mono-repo vs. Repo per app)
### 
* More environments use more resources thus need more power
### Type of hardware
* For example servers with different hardware profiles (iCore, pCore)
### Progamming language
* Compare usage of native languages (C) vs. Platform independent languages (Java)
### Caching
* Caching computed results may decrease power usage
* Caching data locally might reduce network / storage usage, hence reduces power consumption
### Application configuration
### Security
* Are databases / clusters sharable ? Multi-tenancy allowed ?
### Operations
* Only collect what you need
    * Monitoring
    * Logging
    * Metrics
* Efficient logging pipelines

## Trade offs

## Best practices
* Measure power consumption... really
* Use real world workload for measuring
* Use main use cases for measuring since optmizating edge cases might not be efficient
* Really measure power consumption using some of the tools mentioned above

## Quotations
Premature optimization is the root of all evil
Don't believe, measure