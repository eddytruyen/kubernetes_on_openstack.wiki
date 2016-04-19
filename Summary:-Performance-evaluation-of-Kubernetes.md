**Important remark:**

The setup of the juju provided cluster is not optimal for performance tests. The reason for this is that each node in the kubernetes cluster runs an entire kubernetes master with controller/scheduler components... It is not possible to configure only one node as master and the other nodes only with the essential components kubelet, cadvisor and proxy.

The juju-provided kubernetes project team chose to run all the kubernetes services on each node to increase availability of the master instance. Since the cluster runs in the cloud, any master node could be eliminated in theory. The project team designed the kubernetes cluster to survive the loss of any node and still have a master available. 

Kubernetes has detailed guidelines for high availability cluster setups: http://kubernetes.io/docs/admin/high-availability/. 

Finally, the benchmark tests are run on the openstack cloud itself. The disadvantage is that benchmark results are erroneous whenever the openstack instance of the benchmark is placed on one of the physical machines where the mongodb instances are placed. For example, the following data shows what happens when the benchmark instance and the native mongodb instance are placed on the same physical machine. It seems as if the absolute overhead of Kubernetes and docker when compared to a native mongodb instance is very high: 260% on runtime and throughput and 221% on latency. In fact we measured here the difference between a connection between 2 physical machines and a loopback interface within the same physical machine within our openstack cloud.

### Performance evaluation of a single mongod instance


The overhead of Kubernetes, compared with the setup where the mongodb is deployed as a docker container, is 14% on runtime and throughput and 27% on latency.

Compared with the setup where a mongodb docker instance is running on a machine with an idle kubernetes master process in the background, the additional overhead of Kubernetes on the runtime and throughput is 12% and on the latency is 14%. Comparing the 14% with the 27%, this means that a component from the kubernetes architecture introduces indirections in the stream of write requests to the docker instance. Why is this necessary?

The data of the native mongod instance can be ignored as explained above.

![Data](https://people.cs.kuleuven.be/~eddy.truyen/IMAGES/Data1.PNG)

