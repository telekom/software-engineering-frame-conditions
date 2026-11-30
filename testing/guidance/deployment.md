# Deployment Testing
If a project decides to roll out its software using management tools like chef, ansible, puppet, etc. it is highly recommended to also verify that the resulting deployment works as expected.  
Deployment or infrastructure tests ensure that a software installation was successfull in regards to
* all components of the software have been installed correctly
* the software is configured according to the specification
* simple tests (e2e, etc.) have been executed successfully.

The community around deployment frameworks like chef, ansible or helm (in k8s cloud environments) for example offer a variety of test frame works:
|Framework|Testing Framework|
|---------|-----------------|
|Chef|ChefSpec, Serverspec, Test kitchen,...|
|Ansible|Molecule, Testinfra,...|
|Helm| Can be defined within an helm chart| 
|...|...|

## Main Advantages
As described above testing the deployment gives the confidence that a software has been installed correctly in an automated way. This saves errornuous manual testing.

## Challenges
Depending on the software to be installed the development of such deployment tests can be very complex and time consumig. 
