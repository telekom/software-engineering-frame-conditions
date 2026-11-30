# Devops

DevOps -and its definitions- are available in multiple forms and version. This introduction only focuses on the key aspects as we see them.
[GitOps](https://about.gitlab.com/topics/gitops/) evolved as a special form of DevOps and is covered in its own [chapter](./gitops/README.md).

## The essence of DevOps

DevOps combines [development](../development/README.md) (Dev), operations (Ops), and collaboration in order to streamline and accelerate the [software development lifecycle](../lifecycle/README.md) while increasing software quality.
This means breaking down the traditional barriers between development and operations for example by having them in the same team. Given the right guidance this approach
can foster a culture of collaboration and shared responsibility / accountability.
Thinking about this while keeping the history of people having worked for a long time in a silo based, hierarchical organisation with rigid processes in mind, it is obvious that this most likely will not work out of the box. That's why one prerequisite for DevOps to succeed is a cultural, structural and process-wise change in the organisation. Another one is that
people are willing to overcome possible biases and embrace change towards a collaborative culture as part of the transition to DevOps.

## Key technology / process aspects

### [Continuous integration / continuous delivery](../cicd/README.md)

By automating build, [testing](../testing/README.md), and deployment processes, DevOps enables frequent and effortless software releases.

### IaC and automation

DevOps fosters treating infrastructure as software, allowing teams to define and manage their infrastructure through code. Automating the provisioning of infrastructure components yields the benefits of more frequent and less error prone changes to the infrastructure.

### Continuous feedback

Monitoring applications as well as continuously collecting feedback are the drivers behind continuous improvement, learning from failures and rapid response to failures. Having [observable software](../development/observability/guidance.md) can help getting this feedback.

### Team empowerment

Empowerment means granting the teams ownership, autonomy, and accountability . This empowerment enables teams to make decisions on their own and responsible for the success of their work.

### Key benefits

Once adopted, DevOps can yield the following benefits:

1. Faster software delivery and deployment: Through continuous integration / continuous delivery.
2. Improved collaboration and communication: By empowering teams ideally in a non-silo-structured organisation
3. Enhanced quality and stability: Provided by continuous feedback and automated testing
4. Better alignment of business goals with software development: DevOps aligns software development with business goals by bringing the different stakeholders closer together
5. Faster issue resolution: Through continuous feedback and continuous delivery
6. Continuous improvement and learning culture: A vivid DevOps culture brings these features simply of its own
