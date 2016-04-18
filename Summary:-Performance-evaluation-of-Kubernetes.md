**Important remark:**

The setup of the juju provided cluster is not optimal for performance tests. The reason for this is that each node in the kubernetes cluster runs an entire kubernetes master with controller/scheduler components... It is not possible to configure only one node as master and the other nodes only with the essential components kubelet, cadvisor and proxy.

The juju-provided kubernetes project team chose to run all the kubernetes services on each node to increase availability of the master instance. Since the cluster runs in the cloud, any master node could be eliminated in theory. The project team designed the kubernetes cluster to survive the loss of any node and still have a master available. 

Kubernetes has detailed guidelines for high availability cluster setups: http://kubernetes.io/docs/admin/high-availability/. 

### Performance evaluation of a single mongod instance

Setup of experiment and raw experimental data: See https://github.com/eddytruyen/kubernetes_on_openstack/wiki/Performance-evaluation-of-single-mongod-pod-vs-a-native-mongod-instance

The results of the test on ubuntu 14:04.4 machines are shown below. We can conclude that the largest part of the overhead comes from the docker container and not from kubernetes. 

The overhead of Kubernetes, compared with the setup where the mongodb is deployed as a docker container, is 14% on runtime and throughput and 27% on latency.

Compared with the setup where a mongodb docker instance is running on a machine with an idle kubernetes master process in the background, the additional overhead of Kubernetes on the runtime and throughput is 12% and on the latency is 14%. Comparing the 14% with the 27%, this means that a component from the kubernetes architecture introduces indirections in the stream of write requests to the docker instance. Why is this necessary?

The absolute overhead of Docker+Kubernetes, when compared to a single mongodb instance is very high: 260% on runtime and throughput and 221% on latency. 

Finally, the jitter on latency can be measured by comparing the 99th percentile latency with the 95th percentile latency.
The native mongodb instance had a jitter of +/- 60%, while the kubernetes instance has a jitter of +/- 140 % 

![Data](https://people.cs.kuleuven.be/~eddy.truyen/IMAGES/Data1.PNG)

