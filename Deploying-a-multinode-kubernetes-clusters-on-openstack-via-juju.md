This short note explains the steps for orchestrating a multi-node 
Kubernetes cluster on an openstack private cloud using **juju** (https://jujucharms.com).  Juju is a powerful orchestration tool for provisioning machines in the cloud and deploying services on top of it. Juju is developed by the [company behind Ubuntu](www.canonical.com), and therefore you should install juju on an openstack instance with an Ubuntu image.
As the base image for openstack instances I used `Ubuntu trusty 14.04`.

**I. Install juju and juju quickstart on an openstack instance:** 

See step 1 of https://jujucharms.com/getstarted 

**II. Configure openstack environment:** 

In order to configure juju for your openstack cloud, you have to fill in a configuration template and store it as  the `/home/ubuntu/.juju/environments.yaml` file. A template of this environment file can be downloaded from the the openstack dashboard homepage. The template looks as follows:

```
# To use Juju with your Openstack cloud:
#    1. Run: apt-get install juju
#    2. Copy this file to $HOME/.juju/environments.yaml
#    3. Complete any empty fields
#    4. Run 'juju bootstrap' and deploy services!
#
# To find out more about juju visit http://juju.ubuntu.com
environments:
  openstack:
    type: openstack
    auth-url: http://xxxxx.xxxx.xxxx.:5000/v2.0
    auth-mode: userpass
    use-floating-ip: true
    # Please provide the UUID of the network to use if you have
    # more than one network configured for your tenant.
    # network:
    region: RegionOne
    username: eddy
    # Please provide the password you use to access the
    # OpenStack cloud.
    password:
    tenant-name: eddy
    image-metadata-url:
    agent-metadata-url:
```

This template needs to be completed as follows: 

* If you want to expose the deployed apps to the public internet you have to set the `usefloatingip:` field to `true`. This also requires that you allocate a number of fixed floating IPs before deploying charms. You can create floatingips 
in the openstack dashboard or the nova command line client, e.g.: 
   * `nova floatingipcreate <external network id>`
   * Openstack dashboard > Compute > Access and Security > Floating IP > Create Floating IP 
* If your OpenStack project has multiple networks (see openstack dashboard > Project > Network > Networks), copy the ID of the network that you want to use and add it to  the `network:` entry of the template. 
* Fill in your password for accessing your openstack cloud
* Add an `image-metadata-url` field that specifies the URL of the metadata which specifies what image juju should use for provisioning new machines. The metadata which I used can be downloaded from https://people.cs.kuleuven.be/~eddy.truyen/images/. 
* Add an `agent- meta-data-url` field that specifies the URL of the metadata which specifies the specific release of the toolset for deploying juju charms. The metadata which I used can be downloaded from https://people.cs.kuleuven.be/~eddy.truyen/tools/ 
* More information about generating the metadata for images and tools can be found at https://jujucharms.com/docs/stable/howtoprivatecloud. 

**III. Bootstrap juju:**

`$ juju bootstrap`.

This commands reads the `/home/ubuntu/.juju/environments.yaml`file and creates an environment called `openstack`. 
You are now ready to deploy apps and services using juju. See the ‘juju help’ command 
or look at the homepage of juju: https://jujucharms.com/docs/stable/gettingstarted 

**IV. Deploy Kubernetes using juju:**

`$ juju quickstart u/containers/kubernetes-core/0`

The latest release of the juju bundle for kubernetes can be found at http://containers.juju.solutions/. 
There are also other bundles of kubernetes with more add-on features such as audit and logging of kubernetes clusters using Elastisearch and Kibana.

**V. Scale kubernetes by adding a unit of kubernetes:** 

`$ juju add-unit kubernetes` 

**VI. Watch the juju deployment in the jujugui:**
 
* Lookup the public IP address of the juigui service: `$juju status --format=oneline` 
* Get password of user admin: `grep admin /home/ubuntu/.juju/environments/openstack.jenv` 

**More information:**

See http://kubernetes.io/docs/ for more information about Kubernetes 
See http://kubernetes.io/docs/gettingstartedguides/juju/ for deploying kubernetes from the 
github source repository ( https://github.com/kubernetes/kubernetes). 
