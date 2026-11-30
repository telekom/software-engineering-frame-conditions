# GitOps
GitOps is a software development methodology that has evolved from the principles of DevOps.

## The essence of GitOps

GitOps introduces the concept of using Git as [the single source of truth](https://en.wikipedia.org/wiki/Single_source_of_truth) for the entire software development lifecycle. This means that all artifacts that make a software system are stored in one or more git repositories. This includes the source code, the infrastructure code, the configuration, and the deployment manifests. Besides the big advantage that the state of the system is always known and can be restored, another key benefit of GitOps is that it makes collaboration between the members of a DevOps team easier and more efficient.

## Key technology / process aspects

Since GitOps is a special form of DevOps, it shares the key technology and process aspects with DevOps.

### [Working DevOps](../README.md)

In order for GitOps to work a working DevOps team is a must. This means that the team is able to work in a collaborative, communicative in an efficient way.

### [Sophisticated CI/CD](../cicd/README.md)

Even more important than in a _normal_ DevOps environment are mature CI/CD pipelines / processes. Especially the traceability of the artifacts and the ability to seamlessly roll back to a previous state are important since GitOps no longer requires a manual intervention to deploy a previous state.

### GitOps tooling

GitOps requires tools and infrastructure that support the GitOps workflow. For example a cloud environment needs to be set up in a way that it can be managed through GitOps by providing tools like [ArgoCD](https://argoproj.github.io/argo-cd/) or [Flux](https://fluxcd.io/).

For non-container based environments there are tools like [Ansible](https://www.ansible.com) or [Puppet](https://www.puppet.com/open-source) and [Terraform](https://www.terraform.io) to automate configuration and setup of VMs and hardware.  These may be used to implement GitOps in those environments.

### Access control

When having all artifacts in a git repository, it is important to control who has access to which artifact. For example, a developer from a third party vendor might not be allowed to access to the production deployment manifests. Spreading the artifacts over multiple repositories and using access control mechanisms like [GitLab's access control](https://docs.gitlab.com/ee/user/permissions.html) can help to manage this effectively.

### Secret management

Since every artifact (including secrets like passwords) is stored in a git repository, it is crucial to have a secure way to manage secrets. This can be done by using a secret management tool like [Vault](https://www.vaultproject.io/) or [SOPS](https://github.com/getsops/sops).

### Enhanced Observability and Monitoring

In addition of monitoring the applications, GitOps requires monitoring the infrastructure and the deployment process as well. This means for example that the status of a deployment process is observable and can be used to collect data / feedback. GitLab provides a [monitoring and observability](https://docs.gitlab.com/ee/user/monitoring/) solution that could be used for this purpose.

### Key benefits

If implemented correctly, GitOps can yield the following benefits:

1. Transparency: Since all artifacts are stored in a git repository, the state of the system is always known and can be restored.
2. No access to infrastructure required: Changes can be done by changing the respective code in a git repository.
3. Easy rollbacks: Can be as easy as reverting a commit in a git repository.
4. Even smaller time to market: Deploying new features might be as easy as merging a merge request.
5. Enhanced traceability: Since all artifacts are stored in a git repository, it is easy to trace back who changed what and when.
