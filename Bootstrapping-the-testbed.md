### For all machines

Use nova commands to ensure all your instances run on different physical machines

Create a number of machines in your cloud use an ubuntu14-04 image

Then install git on all these machines and clone the kubernetes_on_openstack project:
```
for i in 55 54 53 52 51 50 49 48 47 46 45 44 43 173 172; do echo $i;  ssh -tA ubuntu@172.17.13.$i 'sudo apt-get update', 'sudo apt-get install git' 'git clone https://github.com/eddytruyen/kubernetes_on_openstack' 'sudo apt-get dist-upgrade -y' ; done
```

### Install kubernetes machines
For all the kubernetes machines: login as root, add to the .bashrc file in /root  the following environement variables

```
export K8S_VERSION=1.1.7
export FLANNEL_VERSION=0.5.5
export FLANNEL_IFACE=eth0
export FLANNEL_IPMASQ=false
export MASTER_IP=IP of Master node.
```

Then clone the kubernetes_repository of v1.1.7 in your HOME DIR

```
git clone https://github.com/kubernetes/kubernetes/
cd kubernetes
git checkout e4e6878 
```
To install the master execute `kubernetes_on_openstack/kubernetes-docker-multi-node-install-master.sh` as root

To install a worker node execute `kubernetes_on_openstack/kubernetes-docker-multi-node-install-worker.sh` as root

look here for more details: https://github.com/eddytruyen/kubernetes_on_openstack/wiki/Deploying-a-kubernetes-cluster-with-one-master-and-multiple-workers


### Installation of only-docker machines
For all the docker instances: execute `kubernetes_on_openstack/dockerinstall` as root


### Installation of single native mongodb databases

#### Native
For all the native mongodb instances: execute `kubernetes_on_openstack/mongo_native/mongodb_install`.

Adapt the `/etc/mongod.conf` file as indicated at the top page of https://github.com/eddytruyen/kubernetes_on_openstack/wiki/Performance-evaluation-of-Kubernetes:-the-mongodb-case

restart the mongodb database

`sudo service mongod restart`


#### in Docker 
For docker instances: execute the following docker command

```
sudo docker run -p 27017:27017 --name some-mongo -v /data/db:/data/db -d mongo:3.2.4 --storageEngine wiredTiger --logappend --logpath /var/log/mongodb/mongod.log --bind_ip 0.0.0.0
```

#### in Kubernetes
For mongodb pods: execute the following commands

```
cd kubernetes_on_openstack/kube-yaml-files-of-services/mongo
kubect label node <name of worker node> mongodbHost="true"
kubectl create -f mongo-service.yaml
kubectl create -f mongodb_hostPathVolume.yaml



### Installation of replication set in Mongo 

#### Native
For native mongodb replication setup look at https://github.com/eddytruyen/kubernetes_on_openstack/wiki/Native-mongodb-installation-notes

#### Kubernetes
Execute the following commands

```
cd kubernetes_on_openstack/kube-yaml-files-of-services/mongo/replicationset
for i in `seq 1 3`; do kubectl create -f mongo-service-$i.yaml; kubectl create -f mongo-controller-$i.yaml; done
```

Copy the content of the file `rs-initiate-command-Containerport` and modify the host fields to the IP addresses of the openstack instances 

Then open a mongo shell to one one of the instances from a YSCB benchmark container

```
docker run -it decomads/ycsb
root@06fd91ef3dca:/# cd /root
root@06fd91ef3dca:~# cd YCSB
root@06fd91ef3dca:~/YCSB# mongo -host 172.17.13.44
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
```




