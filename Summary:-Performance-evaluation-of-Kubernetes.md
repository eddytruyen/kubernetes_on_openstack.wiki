### Performance evaluation of a single mongod instance

Setup of experiment: See https://github.com/eddytruyen/kubernetes_on_openstack/wiki/Performance-evaluation-of-single-mongod-pod-vs-a-native-mongod-instance

The results of the test on ubuntu 14:04.4 machines are shown below. We can conclude that the largest part of the overhead comes from the docker container and not from kubernetes. 

The overhead of Kubernetes, when compared with the setup where the mongodb is deployed as a docker container, is 14% on runtime and throughput and 27% on latency.

The additional overhead of Kubernetes on runtime is 12% and on latency is 14% when compared with the setup where a mongodb docker instance is running on a machine with an idle kubernetes master process in the background. Comparing the 14% with the 27%, this means that a component from the kubernetes architecture introduces indirections in the stream of write requests to the docker instance. Why is this necessary?


![Data](https://people.cs.kuleuven.be/~eddy.truyen/IMAGES/Data1.PNG)

