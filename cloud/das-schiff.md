# Das Schiff

[Das Schiff / T-CaaS](https://gard.telekom.de/gardwiki/pages/viewpage.action?pageId=534766694) is de facto the only
cloud platform for DT Technik provided by [DCI](https://yam-united.telekom.com/pages/data-center-infrastructure-t-dci/apps/content/t-caas-das-schiff). While it is labeled cloud it has some significant
differences compared to other cloud platforms like AWS, Azure or GCP.
The most notable difference being that das Schiff is a more _pimped_ kubernetes rather than a full cloud environment.
Most if the additional, integrated services like Networking (beyond kubernetes), Security and Identity, Big Data, 
Data storage, AI Solutions or Operations and Observability support are missing.
Notably it more or less completely misses self-service and api access.

## _**Important note**_
Das Schiff is to be replaced / converged into a new / altered version. This guidance refers to the
_old_ version of das Schiff.

## Documentation
The documentation can be found in the [Telekom Wiki](https://wiki.telekom.de/display/SCHIFFSRV/Das+SCHIFF+Knowledge+Base).
There also is a frequently updated [Blog](https://wiki.telekom.de/pages/viewrecentblogposts.action?key=SCHIFFSRV)
with news and upcoming changes.

## Cluster flavors
Das Schiff clusters come in different flavors that have significant with regard to networking and connectivity.
Depending on the type of cluster and location of the service center the cluster is located in, provisioning
network connectivity or data storage might involve other units.

## Das Schiff features / particularities
Usually every tenant gets one cluster for each environment (test, ref, prod).
Following is a list of the most prominent features / particularities of das Schiff
* Policy enforcement: Based on [kyverno](https://kyverno.io/). Objects not adhering to these [policies](https://wiki.telekom.de/display/SCHIFFSRV/ClusterPolicies) might not get deployed
* RBAC based permission model: No admin permissions for the cluster and restricted default access and service account permissions. See [Authentication concept](https://wiki.telekom.de/display/SCHIFFSRV/Authentication)
* Built-In GitOps: Das Schiff comes with [flux](https://fluxcd.io/) pre-installed which can be connected to [Magentac CI/CD Gitlab](https://gitlab.devops.telekom.de/) or [Yard](https://gitlab.yard.telekom)
* Ingress Controller: Pre-installed [ingress](https://wiki.telekom.de/display/SCHIFFSRV/Ingress) controllers for management and customer traffic based on [NGINX Ingress Controller](https://docs.nginx.com/nginx-ingress-controller/)
* Cert-Manager: Pre-installed for automatic tls certificate provisioning

Especially the first two components contribute significantly to what is allowed and what is restricted in a cluster.
RBAC / policies may differ from environment to environment.

## Organizational structure
The organizational structure (e.g support, incident management) is distributed over several teams and subject to constant reorganization.
The current process / squads and teams involved can be found [here](https://yam-united.telekom.com/pages/data-center-infrastructure-t-dci/apps/wiki/wiki-2/list/view/48a394cd-8573-47ff-972d-1cb4f53ec6c2)
Support is provided mainly by a community approach based on Microsoft Teams. See [here](https://yam-united.telekom.com/pages/data-center-infrastructure-t-dci/apps/wiki/wiki-2/list/view/83df86bf-f243-4e32-8e13-7fdb2f678719) for more information. 

## Das Schiff best practices
These best practices are an addition to the other cloud best practices (see [guidance](./guidance.md)):
* The most important recommendation is to clearly separate elements (e.g rbac definitions) from other elements of the application (making it standard k8s compliant) in order to avoid being locked in on "das Schiff"
* Mitigate the risk of failing RBAC / policy compliance by making a proof of concept, staging suitable components all the way to prod
* Try to get support from projects already on das Schiff. In order to flatten the learning curve and avoiding common pitfalls