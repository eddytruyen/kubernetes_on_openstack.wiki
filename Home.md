Let me introduce myself: I am a researcher on middleware focusing on customization and dynamic reconfiguration of modular software services. You can find me at https://distrinet.cs.kuleuven.be/people/eddy.

I am involved in a cloud computing research project where we evaluate container orchestration middleware for its support for multi-tenant SaaS applications and where we will investigate what implications the popularity of [Docker](https://docs.docker.com/) containers will have on the architecture of SaaS applications.

More specifically, the goal of my current research in this project is to analyze the performance, cost-efficiency and scalability of a popular container orchestration system called [Kubernetes](http://kubernetes.io/) in comparison to a standard virtualization-based cloud computing environment. In this case, my base environment is an openstack private cloud: https://www.openstack.org/

The primary goal of this wiki is to write down some of the experiences with Kubernetes in an Openstack environment, so I don't forget about the lessons learned. Hopefully others benefit from this too. 

Specific pages of this wiki are dedicated to providing information to fellow researchs so they can reproduce my experimental environment setup using automated deployment via [Juju](http://jujucharms.org). 

I used Juju to automatically provision and deploy a multi-node kubernetes cluster on a private openstack cloud. See [here](https://github.com/eddytruyen/kubernetes_on_openstack/wiki/Deploying-a-multinode-kubernetes-cluster-on-openstack-via-juju) for more details.






 