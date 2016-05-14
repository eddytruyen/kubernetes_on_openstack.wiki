# For all machines

It is important that in the topology of each test setup, the different openstack instances run on different physical machines. These instances include the various nodes of the system under test as well as the node(s) that run the YCSB benchmark.

To ensure that the topology meets this criteria, we have used the following nova commands to ensure that different workers, cluster masters and ycsb benchmark machines run on different hosts. These nova commands require admin rights or the administrator of the openstack cloud needs to associate user rights to these commands.

```
nova boot --image 18315266-7077-424e-a1fd-341d4f5fbafd --flavor c8m8 --nic net-id=ebf4fe25-7da3-4cc9-ba3c-50e270061c38 --key-name eddysputykeyathome --availability-zone nova:droplet4 kube-master
```
```
nova boot --image 18315266-7077-424e-a1fd-341d4f5fbafd --flavor c1m1 --nic net-id=ebf4fe25-7da3-4cc9-ba3c-50e270061c38 --key-name eddysputykeyathome --availability-zone nova:droplet6 kube-worker-1
```

```
nova show kube-master | grep OS-EXT-SRV-ATTR:host
```

```
nova show ycsb-2 | grep OS-EXT-SRV-ATTR:host
```



```
for i in `seq 1 4`; do echo $i; nova show kube-worker-$i | grep OS-EXT-SRV-ATTR:host; done
```

# Bootstrap from git


Then install git on all these machines and clone the kubernetes_on_openstack project:
```
for i in 55 54 53 52 51 50 49 48 47 46 45 44 43 173 172; do echo $i;  ssh -tA ubuntu@172.17.13.$i 'sudo apt-get update; sudo apt-get install git; git clone https://github.com/eddytruyen/kubernetes_on_openstack; sudo apt-get dist-upgrade -y; sudo reboot'; done
```

# Installation of kubernetes machines

For all the kubernetes machines: login as root, add to the .bashrc file in /root  the following environement variables

```
export K8S_VERSION=1.1.7
export FLANNEL_VERSION=0.5.5
export FLANNEL_IFACE=eth0
export FLANNEL_IPMASQ=false
export MASTER_IP=IP of Master node.
```

Then clone the kubernetes_repository in your HOME DIR

```
git clone https://github.com/kubernetes/kubernetes/
```
Copy the master.sh and worker.sh scripts in dir ~/kubernetes_on_openstack into dir ~/kubernetes/docs/getting-started-guides/docker-multinode/: `cp master.sh worker.sh ~/kubernetes/docs/getting-started-guides/docker-multinode`
These scripts are basically from version 1.1.7 which I improved with all the good stuff that comes from v.1.2.4.


Then install the master. Execute `kubernetes_on_openstack/kubernetes-docker-multi-node-install-master.sh` as root

To add a worker node execute `kubernetes_on_openstack/kubernetes-docker-multi-node-install-worker.sh` as root

The latest stable release of kubernetes is 1.2.4, but there is a serious bug in that version such that cpu utilization is always 100% procent. That's why we test a more stable version of Kubernetes: v1.1.7. Look here for more details: https://github.com/eddytruyen/kubernetes_on_openstack/wiki/Deploying-a-kubernetes-cluster-with-one-master-and-multiple-workers.


# Installation of only-docker machines

For all the docker instances: execute `~/kubernetes_on_openstack/dockerinstall` as root


# The Mongodb case

## Deployment of one mongodb instance

#### Native deployment
For all the native mongodb instances: execute `kubernetes_on_openstack/mongo_native/mongodb_install`.

Adapt the `/etc/mongod.conf` file as indicated at the top page of https://github.com/eddytruyen/kubernetes_on_openstack/wiki/Performance-evaluation-of-Kubernetes:-the-mongodb-case

restart the mongodb database

`sudo service mongod restart`


#### Deployment in Docker 
For each docker worker: execute the following docker command

```
sudo docker run -p 27017:27017 --name some-mongo -v /data/db:/data/db -d mongo:3.2.4 --storageEngine wiredTiger --logappend --logpath /var/log/mongodb/mongod.log --bind_ip 0.0.0.0
```



#### Deployment in Kubernetes
For mongodb pods: execute the following commands

```
cd kubernetes_on_openstack/kube-yaml-files-of-services/mongo
kubect label node <name of worker node> mongodbHost="true"
kubectl create -f mongo-service.yaml
kubectl create -f mongodb_hostPathVolume.yaml
```


## Deployment of a mongo replication set 

Only install a replication set on worker nodes with a `c2m2` flavor because synchronisation between replicas requires more computational power than a `c1m1` machine can offer

#### Native deployment
For native mongodb replication setup look at https://github.com/eddytruyen/kubernetes_on_openstack/wiki/Native-mongodb-installation-notes

#### Deployment in Docker

On each worker node run the following command

```
sudo docker run -p 27017:27017 --name mongo-worker-1 -v /data/db:/data/db -d mongo:3.2.4 --replSet rs0 --storageEngine wiredTiger --logappend --logpath /var/log/mongodb/mongod.log --bind_ip 0.0.0.0
```
Open the file `~/kubernetes_on_openstack/kube-yaml-files-of-services/mongo/replicationset/rs-initiate-command-Containerport` and modify the host fields to the IP addresses of your worker nodes. 

Then open a mongo shell to one one of the instances from a machine on which a mongo shell is installed. For example you can run a predefined mongodb container

```
docker run -it mongo bash
root@06fd91ef3dca: #~ mongo -host <IP of one of the worker nodes>
MongoDB shell version: 3.2.4
connecting to: 172.17.13.44:27017/test
Server has startup warnings:
2016-05-14T12:43:23.137+0000 I CONTROL  [initandlisten] ** WARNING: You are running this process as the root user, which is not recommended.
2016-05-14T12:43:23.137+0000 I CONTROL  [initandlisten]
2016-05-14T12:43:23.137+0000 I CONTROL  [initandlisten]
2016-05-14T12:43:23.137+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/enabled is 'always'.
2016-05-14T12:43:23.137+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-14T12:43:23.138+0000 I CONTROL  [initandlisten]
2016-05-14T12:43:23.138+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/defrag is 'always'.
2016-05-14T12:43:23.138+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-14T12:43:23.138+0000 I CONTROL  [initandlisten]
> 
```

And copy the content from the rs-initiate command in the command line of the mongo shell

```
>rs.initiate({
...      "_id" : "rs0",
...      "version" : 1,
...      "members" : [
...           {
...                "_id" : 0,
...                "host" : "172.17.13.46",
...                "priority" : 1,
...                "arbiterOnly" : false,
...                "buildIndexes" : true,
...                "hidden" : false,
...                "slaveDelay" : NumberLong(0),
...                "votes" : 1
...           },
...           {
...                "_id" : 1,
...                "host" : "172.17.13.44",
...                "priority" : 1,
...                "arbiterOnly" : false,
...                "buildIndexes" : true,
...                "hidden" : false,
...                "slaveDelay" : NumberLong(0),
...                "votes" : 1
...
...           },
...           {
...                "_id" : 2,
...                "host" : "172.17.13.45",
...                "priority" : 1,
...                "arbiterOnly" : false,
...                "buildIndexes" : true,
...                "hidden" : false,
...                "slaveDelay" : NumberLong(0),
...                "votes" : 1
...           }
...      ],
...      "settings" : {
...               "chainingAllowed" : true,
...               "heartbeatIntervalMillis" : 2000,
...               "heartbeatTimeoutSecs" : 10,
...               "electionTimeoutMillis" : 10000
...         }
...
... });


RSO PRIMARY>

```



#### Deployment in Kubernetes
Execute the following commands

```
cd kubernetes_on_openstack/kube-yaml-files-of-services/mongo/replicationset
for i in `seq 1 3`; do kubectl label node kube-worker-$i mongodbHost-$i="true"; done
for i in `seq 1 3`; do kubectl create -f mongo-service-$i.yaml; kubectl create -f mongo-controller-$i.yaml; done
```


Open the file `rs-initiate-command-Containerport` and modify the host fields to the IP addresses of your worker nodes. 

Then open a mongo shell to one one of the instances from a machine on which a mongo shell is installed. For example you can run a predefined mongodb container

```
docker run -it mongo bash
root@06fd91ef3dca: #~ mongo -host <IP of one of the worker nodes>
MongoDB shell version: 3.2.4
connecting to: 172.17.13.44:27017/test
Server has startup warnings:
2016-05-14T12:43:23.137+0000 I CONTROL  [initandlisten] ** WARNING: You are running this process as the root user, which is not recommended.
2016-05-14T12:43:23.137+0000 I CONTROL  [initandlisten]
2016-05-14T12:43:23.137+0000 I CONTROL  [initandlisten]
2016-05-14T12:43:23.137+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/enabled is 'always'.
2016-05-14T12:43:23.137+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-14T12:43:23.138+0000 I CONTROL  [initandlisten]
2016-05-14T12:43:23.138+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/defrag is 'always'.
2016-05-14T12:43:23.138+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-14T12:43:23.138+0000 I CONTROL  [initandlisten]
> 
```

And copy the content from the rs-initiate command in the command line of the mongo shell

```
>rs.initiate({
...      "_id" : "rs0",
...      "version" : 1,
...      "members" : [
...           {
...                "_id" : 0,
...                "host" : "172.17.13.46",
...                "priority" : 1,
...                "arbiterOnly" : false,
...                "buildIndexes" : true,
...                "hidden" : false,
...                "slaveDelay" : NumberLong(0),
...                "votes" : 1
...           },
...           {
...                "_id" : 1,
...                "host" : "172.17.13.44",
...                "priority" : 1,
...                "arbiterOnly" : false,
...                "buildIndexes" : true,
...                "hidden" : false,
...                "slaveDelay" : NumberLong(0),
...                "votes" : 1
...
...           },
...           {
...                "_id" : 2,
...                "host" : "172.17.13.45",
...                "priority" : 1,
...                "arbiterOnly" : false,
...                "buildIndexes" : true,
...                "hidden" : false,
...                "slaveDelay" : NumberLong(0),
...                "votes" : 1
...           }
...      ],
...      "settings" : {
...               "chainingAllowed" : true,
...               "heartbeatIntervalMillis" : 2000,
...               "heartbeatTimeoutSecs" : 10,
...               "electionTimeoutMillis" : 10000
...         }
...
... });


RSO PRIMARY>

```

#### Installing resource consumption metrics suite at the machines

This was done using sysstat package:

```
sudo apt-get install sysstat
```
How to configure this package can be found here: http://www.leonardoborda.com/blog/how-to-configure-sysstatsar-on-ubuntudebian/


Automated scripts for installing and configuring sysstat are available in the code repository.
First execute `./install_sysstat`, then execute `sudo su`, then execute `./configure_sysstat`. To start or stop sysstat
execute `./start_sysstat` and `./stop_sysstat`. respectively. 

Or:

```
for i in 55 54 53 52 51 50 49 48 47 46 45 44 43 173 172; do echo $i; ssh -tA ubuntu@172.17.13.$i 'cd kubernetes_on_openstack; ./install_sysstat; sudo su; ./configure_sysstat'; done

for i in 55 54 53 52 51 50 49 48 47 46 45 44 43 173 172; do echo $i; ssh -tA ubuntu@172.17.13.$i 'cd kubernetes_on_openstack; ./start_sysstat'; done

for i in 55 54 53 52 51 50 49 48 47 46 45 44 43 173 172; do echo $i; ssh -tA ubuntu@172.17.13.$i 'cd kubernetes_on_openstack; ./stop_sysstat'; done

```
 
Usage of sar for analysis of results
http://bencane.com/2012/07/08/sar-sysstat-linux-performance-statistics-with-ease/

Use `sar -r ` and `sar` for memory and cpu utilisation stats, respectively

## Installing and running the YCSB benchmark

```
git clone https://github.com/brianfrankcooper/YCSB.git
sudo apt-get install default-jre default-jdk
sudo apt-get install maven
cd YCSB
mvn clean install
./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://192.168.104.109:31745/ycsb
```

You can also run a docker container of the YCSB benchmark

```
$docker run -it decomads/ycsb
root464 # cd /root/YCSB
root464 #  ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://192.168.104.109:31745/ycsb
```

### Troubleshooting

#### Surviving reboots

The kubernetes version deployed is setup to restart itself after a reboot. But this does not always happen unfortunately.
In that case you'll need to clean out all docker containers and other devices and reinstall the master or worker. The list of commands below typically do the job.

Note that the juju provided cluster https://github.com/eddytruyen/kubernetes_on_openstack/wiki/Deploying-a-highly-available-kubernetes-cluster-via-juju is a highly available setup of kubernetes that is designed from the ground up to better support multi-node kubernetes deployments in real distributed systems where nodes come and go.

```
sudo service docker stop
sudo su
cd /var/lib
rm -r kubelet
rm -r docker
umount docker/aufs/mnt/*
rm -r docker
sudo reboot
....
sudo su
cd /var/lib
umount docker/aufs
rm -r docker
cd /home/ubuntu/kubernetes_on_openstack
./kubernetes-docker-multi-node-install-(master|worker).sh
```



