This wiki page explains setting up a cluster with One master node and multiple worker nodes. A worker node is more light-weight than a master node. 

A master node includes the following containers:
* a kubelet agent
* an api server
* a repliation controller
* a pod scheduler
* a service proxy (which loadbalances across the pods to which the service subscribes via its label selector)

A worker node only includes:
* a kubelet agent
* a service proxy

Kubernetes is evolving at a quick pace. Comparing version 1.1.7 with the latest release at the time of this writing (version 1.2.3), a lot of additional functionalities have been added. Unfortunately, you also see that a master node needs more cpu resources than a worker node. It is best therefore to keep the worker nodes small (flavor c1m1) and the master node heavier (c8m8).


### Launching openstack machine instances via nova

It is important that in the topology of each test setup, the different openstack instances run on different physical machines. These instances include the various nodes of the system under test as well as the node(s) that run the YCSB benchmark.

To ensure that the topology meets this criteria, we have used the following nova commands to ensure that different kube-workers, kube-master and ycsb benchmark run on different hosts. These nova commands require admin rights or the administrator of the openstack cloud needs to associate user rights to these commands.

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

### Bootstrapping the master

```
sudo apt-get update
sudo apt-get dist-upgrade
sudo reboot

sudo su
cd /root
nano .bashrc 
```
Export the following environment variables in the .bashrc file

```
export K8S_VERSION=1.2.3
export FLANNEL_VERSION=0.5.5
export FLANNEL_IFACE=eth0
export FLANNEL_IPMASQ=false
export MASTER_IP=<IP of master node>
```

Then add the following line to `/etc/hosts`:

```
IP of master node kube-master
```

Then execute the following commands to install docker 
```
exit (from root)
cd (/home/ubuntu)
sudo apt-get install git
git clone https://github.com/kubernetes/kubernetes
git clone https://github.com/eddytruyen/kubernetes_on_openstack
cd kubernetes_on_openstack
./dockerinstall
```

Then execute the following commands to set up a master

```
cd /home/ubuntu/
git clone https://github.com/kubernetes/kubernetes
cd kubernetes/docs/getting-started-guides/docker-multi-nodesudo 
sudo su
./master.sh
```

Finally download the kubectl tool

```
cd /home/ubuntu
wget http://storage.googleapis.com/kubernetes-release/release/v${K8S_VERSION}/bin/linux/amd64/kubectl
chmod 755 kubectl
PATH=$PATH:`pwd`
```
Master done!

### Adding a worker node

```
sudo apt-get update
sudo apt-get dist-upgrade
sudo reboot

sudo su
cd /root
nano .bashrc 
```
Copy the environment variables from the master node in the .bashrc file

```
export K8S_VERSION=1.2.3
export FLANNEL_VERSION=0.5.5
export FLANNEL_IFACE=eth0
export FLANNEL_IPMASQ=false
export MASTER_IP=<IP of master node>
```

Then add the following line to `/etc/hosts`:

```
IP of worker node kube-worker-1
```

Then execute the following commands to install docker 
```
exit (from root)
cd (/home/ubuntu)
sudo apt-get install git
git clone https://github.com/eddytruyen/kubernetes_on_openstack
cd kubernetes_on_openstack
./dockerinstall
```

Then execute the following commands to set up a worker

```
cd /home/ubuntu/
git clone https://github.com/kubernetes/kubernetes
cd kubernetes/docs/getting-started-guides/docker-multi-node
sudo su
./worker.sh
```
Worker done!

### Issues

There are some very specific issues with this way of deploying a kubernetes cluster

#### Routing issues towards cluster IP of pods

Each pod is assigned a cluster-internal unique IP address and is deployed on a specific Node (i.e. kube-master or kube-worker-1,2,3,4).  
Fore example, the cluster IP of the Mongo pod can be obtained via the following command: `kubectl describe pod -l name=mongo | grep IP:`. The Node IP of the Mongo pod can be obtained as follows: `kubectl describe pod -l name=mongo | grep Node:`

Package routing towards the cluster IP does not work when the Node IP of the package sender is different from the Node IP of the Mongo pod

**Simple workaround:**
The way to solve this is to open one time a telnet connection to the cluster IP of a pod. This will return that the connection is refused by the server. As a side-effect, the entire subnet CIDR  to which that cluster IP belongs is from now on reachable. See https://github.com/kubernetes/kubernetes/wiki/Debugging-FAQ  and scroll down to `Cannot connect to the container` for more information.


#### Routing issues towards cluster IPs of services

The above workaround does not work for cluster IP of services.

The underlying network setup of the kubernetes cluster has some more complex bug that causes the package routing to internal cluster IPs of services to fail in another way. See http://stackoverflow.com/questions/37169278/kubernetes-problems-with-reaching-service-cluster-ips for more details.

**Workaround:**
The way to solve this is to create each service of type NodePort so it is reachable across all nodes of the cluster via a unique Port number.  I ve run several tests to see if there is is a performance overhead involved in relying on the service proxy of kubernetes in this way. It doesn't. 

I have ran the same benchmark from the kube-master machine. The results are that there is no difference between connecting to the mongo service via a Node port or directly to the cluster IP of the mongoPod from the same machine. 

Test from kube-master to NodePort of Mongo service

```
kube-master# docker run -it decomads/ycsb bash
root@d1f784e125e9:~/YCSB# ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.44:30266/ycsb

[OVERALL], RunTime(ms), 101648.0
[OVERALL], Throughput(ops/sec), 983.7871871556745
[TOTAL_GCS_PS_Scavenge], Count, 43.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 98.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.0964111443412561
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 43.0
[TOTAL_GC_TIME], Time(ms), 98.0
[TOTAL_GC_TIME_%], Time(%), 0.0964111443412561
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 5014.0
[CLEANUP], MinLatency(us), 5012.0
[CLEANUP], MaxLatency(us), 5015.0
[CLEANUP], 95thPercentileLatency(us), 5015.0
[CLEANUP], 99thPercentileLatency(us), 5015.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 1008.45995
[INSERT], MinLatency(us), 525.0
[INSERT], MaxLatency(us), 201855.0
[INSERT], 95thPercentileLatency(us), 1420.0
[INSERT], 99thPercentileLatency(us), 2577.0
[INSERT], Return=OK, 100000
```

Test from kube-master to cluster IP of mongo pod

```
kube-master# docker run -it decomads/ycsb bash
root@963ed4f19ee4:~/YCSB# ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000
-p operationcount=1000 -p mongodb.url=mongodb://10.1.95.2:27017/ycsb

OVERALL], RunTime(ms), 101874.0
[OVERALL], Throughput(ops/sec), 981.6047274083672
[TOTAL_GCS_PS_Scavenge], Count, 43.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 107.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.10503170583269529
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 43.0
[TOTAL_GC_TIME], Time(ms), 107.0
[TOTAL_GC_TIME_%], Time(%), 0.10503170583269529
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 17000.0
[CLEANUP], MinLatency(us), 16992.0
[CLEANUP], MaxLatency(us), 17007.0
[CLEANUP], 95thPercentileLatency(us), 17007.0
[CLEANUP], 99thPercentileLatency(us), 17007.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 1010.49871
[INSERT], MinLatency(us), 414.0
[INSERT], MaxLatency(us), 205695.0
[INSERT], 95thPercentileLatency(us), 1419.0
[INSERT], 99thPercentileLatency(us), 2765.0
[INSERT], Return=OK, 100000
```


 





 