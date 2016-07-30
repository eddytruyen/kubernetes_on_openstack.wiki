### Creating an hyperkube container with an appropriate openstack configuration 

First of all, you need to start the hyperkube container with 2 options `cloud-provider=openstack` and `cloud-config=`file that is located inside the hyperkube container or on a mounted host path`.

The cloud_config file can be found in here: https://github.com/eddytruyen/kubernetes_on_openstack/tree/master/hyperkube

To get the cloud_config file in hyperkybe I decided to try to add the file into the image. Steps to do that

* First build the appropriate version of the kubernetes project
```
git clone https://github.com/kubernetes/kubernetes
cd kubernetes
git checkout v1.1.7 
build/run.sh hack/build-go
```
The last command actually runs the entire build process in a Docker container.

* Then edit 2 files in directory kubernetes/cluster/images/hyperkube.

Edit the Makefile to ensure that the VERSION variable is set to v1.1.7 and that a Docker image is being build and pushed for your own registry.  Also edit the Dockerfile to ensure that your cloud_config file is copied into the Dockerfile. 

4. Run make
Depending on the version of Kubernetes run `make` or `make push`

### Creating a cinder volume

Attaching a volume to an openstack instance via the dashboard is easy and self-explaining.
In Linux this volume is available as a device under /dev/sdb for example.

To make the volume available for kubernetes, it is recommended to create a filesystem on it, mount it once and then unmount it again
 
First you have to create a disk partition for this device using fdisk:
`fdisk /dev/sdb`
Then you get a menu where you can add a partition and then write the partition to the disk. The name of the partition is sdb1 (partition 1 on disk b).

Second you make a filesystem on the disk using mkfs: `mkfs.ext4 /dev/sdb1`

Finally you mount the filesystem into the directory tree of /: 
```
mkdir /my/own/datadir
mount -t ext4 /dev/sdb1 /my/own/datadir
```
As file system type typically ext4 is choosen, hence the ext4 extensions of mkfs and the -t option in mount


Finally unmount the volume again and deattach the volume from the openstack instance using the dashboard.

### Run Kubernetes with the modified hyperkube container 

Add the 2 above options for initializing kubernetes with openstack as cloud provider
See `master.sh` and `worker.sh` in the code repository. Don't forget to copy these 2 files to the `~/kube-deploy/docker-multinode/` directory.

### Moment of truth.

See kube-yaml-files-of-services/kube-mongo in code repository.
A cinder volume is referenced in the pv.yaml file. The persistent volume is bound to an application via a claim.
A mongodb pod mounts its data/db dir to the claimed directory.

### Nope :(

Unfortunately, the Cinder plugin of Kubernetes fails to mount the volume into the container. I have tried  get cinder to work in the latest version, starting up kubernetes using openstack-heat as KUBERNETES_PROVIDER. Nope. it didn't work. 

# Flocker to the rescue?

## Installation of the Flocker cluster
I followed instructions from https://docs.clusterhq.com/en/latest/kubernetes-integration/manual-install.html

There was some ambgiuty in Section configuring authentication (https://docs.clusterhq.com/en/latest/kubernetes-integration/configuring-authentication.html)
It is the idea that you generate node certificates for each openstack instance to which volumes should be attached. You have to generate these node certificates from the openstack instance where the flockercli package is installed, and in the directory where the cluster.crt certificate is stored. Then scp to each openstack instance a pair of certificate and private key to /etc/flocker and rename these files to node.crt and node.key. Also scp the cluster.crt file to each openstack instance.  

## Integration with Cinder
Next you have to create an [`agent.yml`](../../tree/master/flocker/agent.yml) file in the /etc/flocker/ directory to let Flocker talk to Cinder.

## Installing Flocker client

Install the flockerctl command at the control-service node. https://docs.clusterhq.com/en/latest/flocker-features/flockerctl.html

To run flockerctl, you need an APIUser certificate. How to create one is specified here:https://docs.clusterhq.com/en/latest/kubernetes-integration/generate-api-certificates.html. You also need to set 3 environment variables:

```
export FLOCKER_CERTS_PATH=/etc/flocker
export FLOCKER_USER=kubernetes
export FLOCKER_CONTROL_SERVICE=172.17.13.43
```

## Bug 

There is a bug in version 1.13:

See: https://github.com/ClusterHQ/flocker/issues/2841

Quick fix: update file `cinder.py` in directory `/opt/flocker/lib/python2.7/site-packages/flocker/node/agents/` with new file in code repository `flocker/cinder.py`.

This bug has been resolved in version 1.14

## Integrating Kubernetes and Flocker

I used the docker-multinode project at kubernetes/kube-deploy to create a portable multi-node Kubernetes cluster
I created a [small fork](https://github.com/eddytruyen/kube-deploy/tree/master/docker-multinode) of this project to integrate Kubernetes with Flocker. This modification entails that the necessary environment variables and security credentials for accessing Flocker are passed to the hyperkube containers of Kubernetes. 

## Final Tips

You have to specify a name when creating a dataset. Otherwise the kubernetes agent will not be able to find the dataset.

To create a dataset with a name you have to specify the following command

```
flockerctl create -m name=my-volume -s 50G -n 265a0498
```

Flocker will then complain to Kubernetes that it can't find the dataset by its datasetID, but this warning is skipped by Kubernetes. Next the Pod will start its containers and the volume is linked with a subdirectory of `/flocker` directory.
