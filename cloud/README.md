# Developing for the cloud

Developing applications for the cloud is different from developing applications for traditional platforms
like virtual machines or bare metal servers.
In this part of the frame conditions, we will look into the key aspects of cloud development,
including application architecture, processes, technologies and tools.

## The essence of Cloud development
> "Developing software for the cloud is like constructing a skyscraper with a team of hidden experts in the background, ensuring that the buildings foundation is strong and solid, while you focus on designing the perfect living space."

By using cloud as a platform, developers can focus on building the application itself, while the cloud provider takes care of most of the underlying infrastructure and services needed.
In order for getting the best out of the cloud, developers need to adapt to the cloud's unique characteristics and requirements (e.g. statelessness)
Since these characteristics are different from traditional platforms, migrating an existing application to the cloud can be a complex task uo to the point where it might be easier to not migrate at all.

## Key technology / process aspects

### Application architecture

The probably most well-known aspect of cloud development is the [microservice architecture](https://www.redhat.com/en/topics/microservices/what-are-microservices).
It encompasses key design principles necessary for deploying applications to a cloud environment so that it can take full advantage of the cloud's scalability, resilience, and flexibility.
Especially the aspect of scalability can have a significant impact on the design of the application. When migrating from a monolithic application to a microservice architecture, in particular.
Other paradigms like follosing the [Twelve-Factor App](https://12factor.net/) methodology can also be beneficial.

### DevOps

Cloud development mandates a working [DevOps](../devops/README.md) team / culture. Not having such a culture / team poses a significant risk to the success of a cloud project.
Some of the possible reasons for this are:
Having a non-DevOps team handle a cloud project can lead to several drawbacks. Some of the key problems include:
* **Lack of Collaboration**: Traditional teams often work in silos, which can hinder collaboration, negating the cloud benefits of faster software delivery and delays in general
* **Insufficient Monitoring and Feedback**: Due to the more dynamic nature of cloud deployments, [continuous monitoring and feedback](../devops/README.md#continuous-feedback) are crucial for running stable applications in the cloud. Non-DevOps teams tend to not have robust monitoring solutions, leading to slower detection and resolution of issues.
* **Lack of test automation**: Not having [automated tests and deployment pipelines](../devops/README.md#continuous-integration--continuous-delivery) is generally problematic since it can lead to slower software delivery and more errors. This problem is amplified in the cloud, where deployments are more frequent and dynamic thus negating the benefit of faster and more stable software deliveries in a cloud environment.  
* **Resistance to Change**: Non-DevOps teams may be resistant to adopting new tools and practices (see below). Since cloud development usually requires new tools and practices. In extreme cases, this can lead to an overall project failure or a misalignment of the setup with best practices and standards.

### GitOps

[GitOps](../devops/gitops/README.md) is the defacto standard for cloud development. It enables a declarative approach to infrastructure and application management as well as better traceability and rollback of changes. Therefore, GitOps must be part of the cloud development process.

### CI / CD

Practically cloud projects mandate [CI / CD](../cicd/README.md). The already mentioned increased change rate in cloud projects makes it necessary to have a completly automated CI / CD pipeline in place. 

### Migration of existing systems

Depending on the nature of the current system, migrating to the cloud can be a complex task. Several (partially already mentioned) aspects can have a significant impact on the migration process. For example:
* **Lack of DevOps culture**: Making a team adopt DevOps may be more challenging and most time-consuming aspect of a migration
* **Monolithic architecture**: Having to break down a monolithic architecture into microservices is probably technically the most challenging part. At the beginning of a cloud project an honest assessment whether a **true** microservice architecture can be achieved in a reasonable time frame is necessary. If not other approaches like [Containerization](https://en.wikipedia.org/wiki/Containerization_(computing)) to a [virtual machine based environment](https://en.wikipedia.org/wiki/Virtual_machine) might be a good intermediate step
* **Migration**: The migration process to the cloud might involve intermediate states where parts of the application are running in the cloud and parts are still running on-premises. This can lead to additional complexity in the deployment, increased maintenance efforts and lengthen the overall migration process. It's crucial to consider this during the time planning of the project

### Key benefits
When properly implemented cloud deployments offer (among others) these key benefits:
* **Abstraction of Infrastructure**: Hosting own infrastructure like virtual machines or bare metal servers is no longer necessary. This can lead to a cost reduction in maintenance and operational costs
* **Cost savings**: Pay only for the resources you use, reducing capital expenditure ([Pay as you go](https://www.digitalocean.com/resources/articles/pay-as-you-go-cloud-computing))
* **Improved Resilience**: Benefit from built-in redundancy and disaster recovery options (e.g rolling updates), enhancing the reliability and availability of applications.
* **Faster Software Delivery**: Expanding or adding resources is usually a matter of minutes which can make experimentation and innovation much quicker
* **Scalability**: Cloud applications / systems can be scaled on demand. This can lead to cost savings (see Cost savings above)
* **Additional Services**: Cloud providers offer a wide range of additional services like persistent storage, databases, logging, machine learning, etc. which can easily added and removed from an application / system

## Das Schiff
"Das Schiff" is the cloud platform for DT Technik provided by DCI which is dealt with in a separate [chapter](./das-schiff.md).