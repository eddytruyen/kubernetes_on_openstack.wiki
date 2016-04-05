The goal of my research is to compare the performance, cost-efficiency and scalability of a kubernetes clusters in comparison to a standard virtualization-based cloud computing environment, in this case, my base environment is an openstack private cloud: https://dnetcloud.cs.kuleuven.be

I used juju to setup a multi-node kubernetes cluster on a private openstack cloud. See [here](https://github.com/eddytruyen/kubernetes_on_openstack/wiki/Deploying-a-multinode-kubernetes-cluster-on-openstack-via-juju)


**Initial setup**
I used Kubernetes to deploy a cluster of tomcat 8.32-jre7 servers using he official docker image for tomcat 8.32-jre7

I also installed the same tomcat version on an openstack Ubuntu 14.04 instance using these [these instructions](https://www.digitalocean.com/community/tutorials/how-to-install-apache-tomcat-8-on-ubuntu-14-04)

I also compared this installation with the tomcat8.32-jre7  docker image. It showed that the Openstack tomcat server was started with several security and performance optimizations while the Docker tomcat server was not. 

Therefore I decided to restart the tomcat server in the openstack instance without these optimizations as follows:

``` 
/usr/lib/jvm/java-7-openjdk-amd64/jre//bin/java -Djava.util.logging.config.file=/opt/tomcat/conf/logging.properties -Djava.util.logging.manager=org.apache.juli.ClassLoaderLogManager -Djava.endorsed.dirs=/opt/tomcat/endorsed -classpath /opt/tomcat/bin/bootstrap.jar:/opt/tomcat/bin/tomcat-juli.jar -Dcatalina.base=/opt/tomcat -Dcatalina.home=/opt/tomcat -Djava.io.tmpdir=/opt/tomcat/temp org.apache.catalina.startup.Bootstrap start
```


