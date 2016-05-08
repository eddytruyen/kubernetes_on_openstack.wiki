I installed mongodb version 3.2.4 on Ubuntu trusty 14.04 using the official Mongodb documentation

I created a mongo service based on a mongodb 3.2.4 Pod in kubernetes. See: https://github.com/eddytruyen/kubernetes_on_openstack#mongo

Specific configuration options of baseline version:

```
eddy@dnetcloudssh:~$ ssh -A ubuntu@172.17.13.201
Welcome to Ubuntu 14.04.3 LTS (GNU/Linux 3.13.0-62-generic x86_64)

 * Documentation:  https://help.ubuntu.com/

  System information as of Tue Apr 12 15:02:04 UTC 2016

  System load:  0.0               Processes:           70
  Usage of /:   2.9% of 49.18GB   Users logged in:     0
  Memory usage: 12%               IP address for eth0: 172.17.13.201
  Swap usage:   0%

  Graph this data and manage this system at:
    https://landscape.canonical.com/

  Get cloud support with Ubuntu Advantage Cloud Guest:
    http://www.ubuntu.com/business/services/cloud


Last login: Tue Apr 12 15:02:04 2016 from 172.16.0.8
ubuntu@mongod:~$ more /etc/mongod.conf
# mongod.conf

# for documentation of all options, see:
#   http://docs.mongodb.org/manual/reference/configuration-options/

# Where and how to store data.
storage:
  dbPath: /var/lib/mongodb
  journal:
    enabled: true
#  engine:
#  mmapv1:
#  wiredTiger:

# where to write logging data.
systemLog:
  destination: file
  logAppend: true
  path: /var/log/mongodb/mongod.log

# network interfaces
net:
  port: 27017
  bindIp: 0.0.0.0


#processManagement:

#security:

#operationProfiling:

#replication:

#sharding:

## Enterprise-Only Options:

#auditLog:

#snmp:
ubuntu@mongod:~$
```

The same configuration is used by the mongodb docker container instance:

```
eddy@dnetcloudssh:~$ ssh -A ubuntu@172.17.13.187
Welcome to Ubuntu 14.04.3 LTS (GNU/Linux 3.13.0-62-generic x86_64)

 * Documentation:  https://help.ubuntu.com/

  System information as of Tue Apr 12 15:18:49 UTC 2016

  System load:  0.0               Processes:             72
  Usage of /:   3.3% of 49.18GB   Users logged in:       0
  Memory usage: 11%               IP address for eth0:   172.17.13.187
  Swap usage:   0%                IP address for lxcbr0: 10.0.3.1

  Graph this data and manage this system at:
    https://landscape.canonical.com/

  Get cloud support with Ubuntu Advantage Cloud Guest:
    http://www.ubuntu.com/business/services/cloud

131 packages can be updated.
65 updates are security updates.


Last login: Tue Apr 12 15:18:49 2016 from 172.16.0.8
ubuntu@juju-deployer:~$ ssh ubuntu@172.17.13.198
Welcome to Ubuntu 14.04.4 LTS (GNU/Linux 3.13.0-83-generic x86_64)

 * Documentation:  https://help.ubuntu.com/

  System information as of Tue Apr 12 15:18:55 UTC 2016

  System load:  1.43               Processes:           85
  Usage of /:   11.8% of 49.18GB   Users logged in:     0
  Memory usage: 8%                 IP address for eth0: 172.17.13.198
  Swap usage:   0%

  Graph this data and manage this system at:
    https://landscape.canonical.com/

  Get cloud support with Ubuntu Advantage Cloud Guest:
    http://www.ubuntu.com/business/services/cloud

16 packages can be updated.
11 updates are security updates.


Last login: Tue Apr 12 15:18:57 2016 from host-172-17-13-187.openstacklocal
ubuntu@juju-openstack-machine-6:~$ kubectl get pods -l name=mongo
NAME                     READY     STATUS    RESTARTS   AGE
mongo-controller-lby9k   1/1       Running   1          30m
ubuntu@juju-openstack-machine-6:~$ kubectl describe pods -l name=mongo | grep Node
Node:                           172.17.13.198/172.17.13.198
  29m           29m             4       {scheduler }                           FailedScheduling Failed for reason MatchNodeSelector and possibly others
  30m           29m             7       {scheduler }                           FailedScheduling Failed for reason MatchNodeSelector and possibly others
  17m           16m             7       {scheduler }                           FailedScheduling Failed for reason MatchNodeSelector and possibly others
ubuntu@juju-openstack-machine-6:~$ kubectl describe pods -l name=mongo | grep Node:
Node:                           172.17.13.198/172.17.13.198
ubuntu@juju-openstack-machine-6:~$
ubuntu@juju-openstack-machine-6:~$ docker ps | grep mongo
µ14cf3328138b        mongo                                       "/entrypoint.sh mongo"   5 minutes ago       Up 5 minutes                                   k8s_mongo.a52a19e0_mongo-controller-lby9k_default_6a1b3519-00be-11e6-bd70-fa163e1bb692_7644f047
1c8252040981        gcr.io/google_containers/pause:0.8.0        "/pause"                 6 minutes ago       Up 5 minutes        0.0.0.0:27017->27017/tcp   k8s_POD.9de0045b_mongo-controller-lby9k_default_6a1b3519-00be-11e6-bd70-fa163e1bb692_aaa6504d
ubuntu@juju-openstack-machine-6:~$ docker exec -it µ14cf3328138b bash
Error response from daemon: No such container: µ14cf3328138b
ubuntu@juju-openstack-machine-6:~$ docker exec -it 14cf3328138b bash
root@mongo-controller-lby9k:/# more /etc/mongod.conf.orig
# mongod.conf

# for documentation of all options, see:
#   http://docs.mongodb.org/manual/reference/configuration-options/

# Where and how to store data.
storage:
  dbPath: /var/lib/mongodb
  journal:
    enabled: true
#  engine:
#  mmapv1:
#  wiredTiger:

# where to write logging data.
systemLog:
  destination: file
  logAppend: true
  path: /var/log/mongodb/mongod.log

# network interfaces
net:
  port: 27017
  bindIp: 127.0.0.1


#processManagement:

#security:

#operationProfiling:

#replication:

#sharding:

## Enterprise-Only Options:

#auditLog:

#snmp:
root@mongo-controller-lby9k:/#
```
I noticed three diffences:

1. kubernetes instance runs on ubuntu 14.04.4 while native mongodb runs on 14.04.3. Solution: Perform `sudo apt-get update` and `sudo apt-get dist-upgrade`. Also reboot the instance when this is requested after login

2. There are more processes running on the machine with the kubernetes instance. This is normal because kubernetes is not running on the machine with the native mongodb instance

3. The official mongodb docker image was not based on the ubuntu:14.04.4 base but on debian:weizy. After experiments with a mongod docker image based on ubuntu:14:04.4, it seems that the performance of the official mongo docker image the most optimized, so we continued the experiments with the official mongod docker image.
 
## Installing resource consumption metrics suite at the machines

This was done using sysstat package:

```
sudo apt-get install sysstat
```
How to configure this package can be found here: http://www.leonardoborda.com/blog/how-to-configure-sysstatsar-on-ubuntudebian/

`sar -r ` and `sar`

## Installing and running the YCSB benchmark

```
git clone https://github.com/brianfrankcooper/YCSB.git
sudo apt-get install default-jre default-jdk
sudo apt-get install maven
cd YCSB
mvn clean install
# Kubernetes
./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://192.168.104.109:31745/ycsb

# Mongo native
./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://192.168.104.159:27017/ycsb
```
Thus simple test inserts 100K records on both instances  beide instances. Before running the tests, you have to make sure that you wipe the databases, otherwise you will have errors.
```
1) mongo -host 192.168.104.109:31745
2) show dbs
3) use ycsb
4) db.dropDatabase()
5) exit
``` 

The performance results were showing a surprisingly high performance overhead for the Kubernetes cluster

### Kubernetes

```
1str run via floating IP
[OVERALL], RunTime(ms), 138091.0
[OVERALL], Throughput(ops/sec), 724.1601552599373
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 3855.0
[CLEANUP], MinLatency(us), 3854.0
[CLEANUP], MaxLatency(us), 3855.0
[CLEANUP], 95thPercentileLatency(us), 3855.0
[CLEANUP], 99thPercentileLatency(us), 3855.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 1373.41302
[INSERT], MinLatency(us), 645.0
[INSERT], MaxLatency(us), 680447.0
[INSERT], 95thPercentileLatency(us), 2115.0
[INSERT], 99thPercentileLatency(us), 11431.0
[INSERT], Return=OK, 100000

2nd run via dnetcloud IP:

[OVERALL], RunTime(ms), 86749.0
[OVERALL], Throughput(ops/sec), 1152.751040357814
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 3077.0
[CLEANUP], MinLatency(us), 3076.0
[CLEANUP], MaxLatency(us), 3077.0
[CLEANUP], 95thPercentileLatency(us), 3077.0
[CLEANUP], 99thPercentileLatency(us), 3077.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 860.15053
[INSERT], MinLatency(us), 489.0
[INSERT], MaxLatency(us), 350463.0
[INSERT], 95thPercentileLatency(us), 1422.0
[INSERT], 99thPercentileLatency(us), 3755.0
[INSERT], Return=OK, 100000

3rd run via dnetcloudIP

[OVERALL], RunTime(ms), 81820.0
[OVERALL], Throughput(ops/sec), 1222.195062331948
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 4710.0
[CLEANUP], MinLatency(us), 4708.0
[CLEANUP], MaxLatency(us), 4711.0
[CLEANUP], 95thPercentileLatency(us), 4711.0
[CLEANUP], 99thPercentileLatency(us), 4711.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 810.78707
[INSERT], MinLatency(us), 487.0
[INSERT], MaxLatency(us), 111935.0
[INSERT], 95thPercentileLatency(us), 1419.0
[INSERT], 99thPercentileLatency(us), 2573.0
[INSERT], Return=OK, 100000

4rd run

[OVERALL], RunTime(ms), 89276.0
[OVERALL], Throughput(ops/sec), 1120.1218692593754
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 3781.0
[CLEANUP], MinLatency(us), 3780.0
[CLEANUP], MaxLatency(us), 3781.0
[CLEANUP], 95thPercentileLatency(us), 3781.0
[CLEANUP], 99thPercentileLatency(us), 3781.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 884.95491
[INSERT], MinLatency(us), 484.0
[INSERT], MaxLatency(us), 204799.0
[INSERT], 95thPercentileLatency(us), 1534.0
[INSERT], 99thPercentileLatency(us), 3507.0
[INSERT], Return=OK, 100000

5ft run
[OVERALL], RunTime(ms), 108862.0
[OVERALL], Throughput(ops/sec), 918.5941834616303
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 5158.0
[CLEANUP], MinLatency(us), 5156.0
[CLEANUP], MaxLatency(us), 5159.0
[CLEANUP], 95thPercentileLatency(us), 5159.0
[CLEANUP], 99thPercentileLatency(us), 5159.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 1080.4988
[INSERT], MinLatency(us), 483.0
[INSERT], MaxLatency(us), 550399.0
[INSERT], 95thPercentileLatency(us), 1795.0
[INSERT], 99thPercentileLatency(us), 5539.0
[INSERT], Return=OK, 100000

CPU utilisation

                CPU     %user     %nice   %system   %iowait    %steal     %idle

03:14:01 PM     all      5.56      0.02      4.10      0.07      0.00     90.26
03:15:01 PM     all      6.48      0.02      4.47      0.13      0.00     88.90
03:16:01 PM     all      6.07      0.02      4.05      0.29      0.00     89.58
03:17:02 PM     all      9.74      0.00     13.88      1.82      0.00     74.56
03:18:01 PM     all     17.73      0.02     52.15      6.08      0.00     24.02
03:19:01 PM     all     21.96      0.07     36.66      5.99      0.00     35.31
03:20:01 PM     all      6.42      0.02      6.40      1.11      0.00     86.05
03:21:01 PM     all      6.08      0.03      3.66      0.20      0.00     90.03
```

### Mongo Native:

```
1st run via floating IP

[OVERALL], RunTime(ms), 67641.0
[OVERALL], Throughput(ops/sec), 1478.3932821809258
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 3179.0
[CLEANUP], MinLatency(us), 3178.0
[CLEANUP], MaxLatency(us), 3179.0
[CLEANUP], 95thPercentileLatency(us), 3179.0
[CLEANUP], 99thPercentileLatency(us), 3179.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 668.92699
[INSERT], MinLatency(us), 437.0
[INSERT], MaxLatency(us), 833023.0
[INSERT], 95thPercentileLatency(us), 877.0
[INSERT], 99thPercentileLatency(us), 1171.0
[INSERT], Return=OK, 100000

2nd run via dnetcloud  IP

[OVERALL], RunTime(ms), 23398.0
[OVERALL], Throughput(ops/sec), 4273.869561500983
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 3077.0
[CLEANUP], MinLatency(us), 3076.0
[CLEANUP], MaxLatency(us), 3077.0
[CLEANUP], 95thPercentileLatency(us), 3077.0
[CLEANUP], 99thPercentileLatency(us), 3077.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 227.39933
[INSERT], MinLatency(us), 142.0
[INSERT], MaxLatency(us), 97535.0
[INSERT], 95thPercentileLatency(us), 457.0
[INSERT], 99thPercentileLatency(us), 726.0
[INSERT], Return=OK, 100000

3rd run:

[OVERALL], RunTime(ms), 23482.0
[OVERALL], Throughput(ops/sec), 4258.581040797207
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 3247.0
[CLEANUP], MinLatency(us), 3246.0
[CLEANUP], MaxLatency(us), 3247.0
[CLEANUP], 95thPercentileLatency(us), 3247.0
[CLEANUP], 99thPercentileLatency(us), 3247.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 228.66076
[INSERT], MinLatency(us), 141.0
[INSERT], MaxLatency(us), 222207.0
[INSERT], 95thPercentileLatency(us), 449.0
[INSERT], 99thPercentileLatency(us), 733.0
[INSERT], Return=OK, 100000

4rd run via dnetcloud IP

[OVERALL], RunTime(ms), 75378.0
[OVERALL], Throughput(ops/sec), 1326.6470322905889
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 5098.0
[CLEANUP], MinLatency(us), 5096.0
[CLEANUP], MaxLatency(us), 5099.0
[CLEANUP], 95thPercentileLatency(us), 5099.0
[CLEANUP], 99thPercentileLatency(us), 5099.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 746.85722
[INSERT], MinLatency(us), 143.0
[INSERT], MaxLatency(us), 1131519.0
[INSERT], 95thPercentileLatency(us), 748.0
[INSERT], 99thPercentileLatency(us), 9999.0
[INSERT], Return=OK, 100000

5th run

[OVERALL], RunTime(ms), 25159.0
[OVERALL], Throughput(ops/sec), 3974.7207758654954
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 8484.0
[CLEANUP], MinLatency(us), 8480.0
[CLEANUP], MaxLatency(us), 8487.0
[CLEANUP], 95thPercentileLatency(us), 8487.0
[CLEANUP], 99thPercentileLatency(us), 8487.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 244.58484
[INSERT], MinLatency(us), 137.0
[INSERT], MaxLatency(us), 505087.0
[INSERT], 95thPercentileLatency(us), 451.0
[INSERT], 99thPercentileLatency(us), 779.0
[INSERT], Return=OK, 100000


03:24:01 PM     CPU     %user     %nice   %system   %iowait    %steal     %idle
03:20:01 PM     all      0.52      0.00      0.58      0.13      0.00     98.77
03:21:01 PM     all      0.53      0.00      0.50      0.08      0.00     98.88
03:22:01 PM     all      7.22      0.00      4.73      8.52      0.00     79.53
03:23:01 PM     all      6.91      0.00     13.55      7.36      0.00     72.18
03:24:01 PM     all      0.50      0.00      0.84      0.18      0.00     98.48
```

# Evaluating Docker without and with Kubernetes

To determine whether the overhead really comes from Kubernetes I ran the same test with only a docker container instance

I created the mongod docker instance using the following command

```
sudo docker run -p 27017:27017 --name some-mongo -v /my/own/datadir:/data/db -d mongo:3.2.4 --storageEngine wiredTiger
```

The results of the test on ubuntu 14:04.4 machines are shown below. We can conclude that the largest part of the overhead comes from the docker container and not from kubernetes. The additional overhead of Kubernetes on runtime is 12% and latency is 14% when compared with a mongodb docker instance running on a machine with an idle kubernetes master process. 

### Machine with only docker installed and no kubernetes

**Experiment number 1**

1st run:
```
ubuntu@yscb-machine:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.253:27017/ycsb
[OVERALL], RunTime(ms), 69753.0
[OVERALL], Throughput(ops/sec), 1433.6300947629493
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 4942.0
[CLEANUP], MinLatency(us), 4940.0
[CLEANUP], MaxLatency(us), 4943.0
[CLEANUP], 95thPercentileLatency(us), 4943.0
[CLEANUP], 99thPercentileLatency(us), 4943.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 690.11952
[INSERT], MinLatency(us), 389.0
[INSERT], MaxLatency(us), 203007.0
[INSERT], 95thPercentileLatency(us), 1094.0
[INSERT], 99thPercentileLatency(us), 2099.0
[INSERT], Return=OK, 100000
```
2nd run:

```
ubuntu@yscb-machine:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.253:27017/ycsb
[OVERALL], RunTime(ms), 77255.0
[OVERALL], Throughput(ops/sec), 1294.4146009966992
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 3405.0
[CLEANUP], MinLatency(us), 3404.0
[CLEANUP], MaxLatency(us), 3405.0
[CLEANUP], 95thPercentileLatency(us), 3405.0
[CLEANUP], 99thPercentileLatency(us), 3405.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 765.04559
[INSERT], MinLatency(us), 376.0
[INSERT], MaxLatency(us), 202623.0
[INSERT], 95thPercentileLatency(us), 1155.0
[INSERT], 99thPercentileLatency(us), 2339.0
[INSERT], Return=OK, 100000
```

3rd run:
```
ubuntu@yscb-machine:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.253:27017/ycsb
[OVERALL], RunTime(ms), 67639.0
[OVERALL], Throughput(ops/sec), 1478.436996407398
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 3287.0
[CLEANUP], MinLatency(us), 3286.0
[CLEANUP], MaxLatency(us), 3287.0
[CLEANUP], 95thPercentileLatency(us), 3287.0
[CLEANUP], 99thPercentileLatency(us), 3287.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 668.64482
[INSERT], MinLatency(us), 384.0
[INSERT], MaxLatency(us), 202751.0
[INSERT], 95thPercentileLatency(us), 1081.0
[INSERT], 99thPercentileLatency(us), 2016.0
[INSERT], Return=OK, 100000
```

4rd run 
```
ubuntu@yscb-machine:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.253:27017/ycsb
[OVERALL], RunTime(ms), 89936.0
[OVERALL], Throughput(ops/sec), 1111.9017968333037
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 4410.0
[CLEANUP], MinLatency(us), 4408.0
[CLEANUP], MaxLatency(us), 4411.0
[CLEANUP], 95thPercentileLatency(us), 4411.0
[CLEANUP], 99thPercentileLatency(us), 4411.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 892.283
[INSERT], MinLatency(us), 384.0
[INSERT], MaxLatency(us), 471039.0
[INSERT], 95thPercentileLatency(us), 1206.0
[INSERT], 99thPercentileLatency(us), 5775.0
[INSERT], Return=OK, 100000
```
**Experiment number 2**

5th run:
```
ubuntu@yscb-machine:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.253:27017/ycsb
[OVERALL], RunTime(ms), 77236.0
[OVERALL], Throughput(ops/sec), 1294.7330260500285
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 6558.0
[CLEANUP], MinLatency(us), 6556.0
[CLEANUP], MaxLatency(us), 6559.0
[CLEANUP], 95thPercentileLatency(us), 6559.0
[CLEANUP], 99thPercentileLatency(us), 6559.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 764.9302
[INSERT], MinLatency(us), 384.0
[INSERT], MaxLatency(us), 408831.0
[INSERT], 95thPercentileLatency(us), 1152.0
[INSERT], 99thPercentileLatency(us), 2265.0
[INSERT], Return=OK, 100000
```

6th run:

```
ubuntu@yscb-machine:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.253:27017/ycsb
[OVERALL], RunTime(ms), 73354.0
[OVERALL], Throughput(ops/sec), 1363.2521743872182
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 3957.0
[CLEANUP], MinLatency(us), 3956.0
[CLEANUP], MaxLatency(us), 3957.0
[CLEANUP], 95thPercentileLatency(us), 3957.0
[CLEANUP], 99thPercentileLatency(us), 3957.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 726.77226
[INSERT], MinLatency(us), 384.0
[INSERT], MaxLatency(us), 101567.0
[INSERT], 95thPercentileLatency(us), 1147.0
[INSERT], 99thPercentileLatency(us), 2193.0
[INSERT], Return=OK, 100000
ubuntu@yscb-machine:~/YCSB$
```

### Machine with docker-engine and idle kubernetes cluster installed 

**Experiment number 2**

1st run:
```
ubuntu@yscb-machine:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.249:27018/ycsb
[OVERALL], RunTime(ms), 77172.0
[OVERALL], Throughput(ops/sec), 1295.8067692945629
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 3237.0
[CLEANUP], MinLatency(us), 3236.0
[CLEANUP], MaxLatency(us), 3237.0
[CLEANUP], 95thPercentileLatency(us), 3237.0
[CLEANUP], 99thPercentileLatency(us), 3237.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 764.3117
[INSERT], MinLatency(us), 377.0
[INSERT], MaxLatency(us), 89983.0
[INSERT], 95thPercentileLatency(us), 1294.0
[INSERT], 99thPercentileLatency(us), 3387.0
[INSERT], Return=OK, 100000
```
2nd run:

```
ubuntu@yscb-machine:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.249:27018/ycsb
[OVERALL], RunTime(ms), 76892.0
[OVERALL], Throughput(ops/sec), 1300.5254122665556
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 3289.0
[CLEANUP], MinLatency(us), 3288.0
[CLEANUP], MaxLatency(us), 3289.0
[CLEANUP], 95thPercentileLatency(us), 3289.0
[CLEANUP], 99thPercentileLatency(us), 3289.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 762.1037
[INSERT], MinLatency(us), 382.0
[INSERT], MaxLatency(us), 94143.0
[INSERT], 95thPercentileLatency(us), 1309.0
[INSERT], 99thPercentileLatency(us), 3297.0
[INSERT], Return=OK, 100000
```


### Machine with mongod deployed as pod on Kubernetes

**Experiment number 1**

Data from experiment 1 deviated more than 60 procent from previous measurements of mongodb pods (see top of this page). 
So there was something wrong with the kubernetes setup. 

Experiment 1 aboorted

**Experiment number 2**

```
[OVERALL], RunTime(ms), 85665.0
[OVERALL], Throughput(ops/sec), 1167.3378859510885
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 3743.0
[CLEANUP], MinLatency(us), 3742.0
[CLEANUP], MaxLatency(us), 3743.0
[CLEANUP], 95thPercentileLatency(us), 3743.0
[CLEANUP], 99thPercentileLatency(us), 3743.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 849.45982
[INSERT], MinLatency(us), 480.0
[INSERT], MaxLatency(us), 226559.0
[INSERT], 95thPercentileLatency(us), 1478.0
[INSERT], 99thPercentileLatency(us), 3305.0
[INSERT], Return=OK, 100000
```

```
[OVERALL], RunTime(ms), 86551.0
[OVERALL], Throughput(ops/sec), 1155.3881526498828
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 4430.0
[CLEANUP], MinLatency(us), 4428.0
[CLEANUP], MaxLatency(us), 4431.0
[CLEANUP], 95thPercentileLatency(us), 4431.0
[CLEANUP], 99thPercentileLatency(us), 4431.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 858.08913
[INSERT], MinLatency(us), 484.0
[INSERT], MaxLatency(us), 106239.0
[INSERT], 95thPercentileLatency(us), 1453.0
[INSERT], 99thPercentileLatency(us), 3475.0
[INSERT], Return=OK, 100000
```



### Base line comparison mongodb native

**Experiment number 1**

```
ubuntu@yscb-machine:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.201:27017/ycsb
[OVERALL], RunTime(ms), 27438.0
[OVERALL], Throughput(ops/sec), 3644.580508783439
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 3103.0
[CLEANUP], MinLatency(us), 3102.0
[CLEANUP], MaxLatency(us), 3103.0
[CLEANUP], 95thPercentileLatency(us), 3103.0
[CLEANUP], 99thPercentileLatency(us), 3103.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 267.51313
[INSERT], MinLatency(us), 139.0
[INSERT], MaxLatency(us), 817663.0
[INSERT], 95thPercentileLatency(us), 455.0
[INSERT], 99thPercentileLatency(us), 770.0
[INSERT], Return=OK, 100000
```

**Experiment number 2**

2nd run:

```
ubuntu@yscb-machine:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.201:27017/ycsb
[OVERALL], RunTime(ms), 23423.0
[OVERALL], Throughput(ops/sec), 4269.307945182086
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 2781.0
[CLEANUP], MinLatency(us), 2780.0
[CLEANUP], MaxLatency(us), 2781.0
[CLEANUP], 95thPercentileLatency(us), 2781.0
[CLEANUP], 99thPercentileLatency(us), 2781.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 227.68798
[INSERT], MinLatency(us), 140.0
[INSERT], MaxLatency(us), 99263.0
[INSERT], 95thPercentileLatency(us), 453.0
[INSERT], 99thPercentileLatency(us), 741.0
[INSERT], Return=OK, 100000
```
3rd run:

```
ubuntu@yscb-machine:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.201:27017/ycsb
[OVERALL], RunTime(ms), 24439.0
[OVERALL], Throughput(ops/sec), 4091.820450918614
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 3221.0
[CLEANUP], MinLatency(us), 3220.0
[CLEANUP], MaxLatency(us), 3221.0
[CLEANUP], 95thPercentileLatency(us), 3221.0
[CLEANUP], 99thPercentileLatency(us), 3221.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 237.59814
[INSERT], MinLatency(us), 141.0
[INSERT], MaxLatency(us), 276735.0
[INSERT], 95thPercentileLatency(us), 461.0
[INSERT], 99thPercentileLatency(us), 757.0
[INSERT], Return=OK, 100000
```

### Running the YSCB benchmark local to Docker and Mongodb

The huge overhead of the docker container cannot be explained based on existing knowlegde of the state-of-the-art.
Therefore we conducted some experiments

```
ubuntu@yscb-machine:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://localhost:27018
[WARN]  Running against a source checkout. In order to get our runtime dependencies we'll have to invoke Maven. Depending on the state of your system, this may take ~30-45 seconds
[DEBUG]  Running 'mvn -pl com.yahoo.ycsb:mongodb-binding -am package -DskipTests dependency:build-classpath -DincludeScope=compile -Dmdep.outputFilterFile=true'
java -cp /home/ubuntu/YCSB/mongodb/conf:/home/ubuntu/YCSB/mongodb/target/mongodb-binding-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/com/allanbank/mongodb-async-driver/2.0.1/mongodb-async-driver-2.0.1.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-core-asl/1.9.4/jackson-core-asl-1.9.4.jar:/home/ubuntu/.m2/repository/org/hdrhistogram/HdrHistogram/2.1.4/HdrHistogram-2.1.4.jar:/home/ubuntu/YCSB/core/target/core-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/org/mongodb/mongo-java-driver/3.0.3/mongo-java-driver-3.0.3.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-mapper-asl/1.9.4/jackson-mapper-asl-1.9.4.jar com.yahoo.ycsb.Client -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://localhost:27018 -load
YCSB Client 0.9.0-SNAPSHOT
Command line: -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://localhost:27018 -load
Loading workload...
Starting test.
Apr 18, 2016 10:11:43 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Cluster created with settings {hosts=[localhost:27018], mode=SINGLE, requiredClusterType=UNKNOWN, serverSelectionTimeout='30000 ms', maxWaitQueueSize=500}
mongo client connection created with mongodb://localhost:27018
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
Apr 18, 2016 10:11:43 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: No server chosen by PrimaryServerSelector from cluster description ClusterDescription{type=UNKNOWN, connectionMode=SINGLE, all=[ServerDescription{address=localhost:27018, type=UNKNOWN, state=CONNECTING}]}. Waiting for 30000 ms before timing out
Apr 18, 2016 10:11:43 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:1, serverValue:2}] to localhost:27018
Apr 18, 2016 10:11:43 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Monitor thread successfully connected to server with description ServerDescription{address=localhost:27018, type=STANDALONE, state=CONNECTED, ok=true, version=ServerVersion{versionList=[3, 2, 4]}, minWireVersion=0, maxWireVersion=4, electionId=null, maxDocumentSize=16777216, roundTripTimeNanos=655700}
Apr 18, 2016 10:11:43 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:2, serverValue:3}] to localhost:27018
Apr 18, 2016 10:12:12 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Closed connection [connectionId{localValue:2, serverValue:3}] to localhost:27018 because the pool has been closed.
[OVERALL], RunTime(ms), 28753.0
[OVERALL], Throughput(ops/sec), 3477.8979584738986
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 4049.0
[CLEANUP], MinLatency(us), 4048.0
[CLEANUP], MaxLatency(us), 4049.0
[CLEANUP], 95thPercentileLatency(us), 4049.0
[CLEANUP], 99thPercentileLatency(us), 4049.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 280.52608
[INSERT], MinLatency(us), 149.0
[INSERT], MaxLatency(us), 94335.0
[INSERT], 95thPercentileLatency(us), 472.0
[INSERT], 99thPercentileLatency(us), 761.0
[INSERT], Return=OK, 100000
ubuntu@yscb-machine:~/YCSB$ sudo service mongod restart
sudo: unable to resolve host yscb-machine
mongod: unrecognized service
ubuntu@yscb-machine:~/YCSB$ sudo service mongo restart
sudo: unable to resolve host yscb-machine
mongo: unrecognized service
ubuntu@yscb-machine:~/YCSB$ sudo service mongodb restart
sudo: unable to resolve host yscb-machine
mongodb stop/waiting
mongodb start/running, process 13361
ubuntu@yscb-machine:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://localhost:27017
[WARN]  Running against a source checkout. In order to get our runtime dependencies we'll have to invoke Maven. Depending on the state of your system, this may take ~30-45 seconds
[DEBUG]  Running 'mvn -pl com.yahoo.ycsb:mongodb-binding -am package -DskipTests dependency:build-classpath -DincludeScope=compile -Dmdep.outputFilterFile=true'
java -cp /home/ubuntu/YCSB/mongodb/conf:/home/ubuntu/YCSB/mongodb/target/mongodb-binding-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/com/allanbank/mongodb-async-driver/2.0.1/mongodb-async-driver-2.0.1.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-core-asl/1.9.4/jackson-core-asl-1.9.4.jar:/home/ubuntu/.m2/repository/org/hdrhistogram/HdrHistogram/2.1.4/HdrHistogram-2.1.4.jar:/home/ubuntu/YCSB/core/target/core-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/org/mongodb/mongo-java-driver/3.0.3/mongo-java-driver-3.0.3.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-mapper-asl/1.9.4/jackson-mapper-asl-1.9.4.jar com.yahoo.ycsb.Client -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://localhost:27017 -load
YCSB Client 0.9.0-SNAPSHOT
Command line: -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://localhost:27017 -load
Loading workload...
Starting test.
Apr 18, 2016 10:13:14 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Cluster created with settings {hosts=[localhost:27017], mode=SINGLE, requiredClusterType=UNKNOWN, serverSelectionTimeout='30000 ms', maxWaitQueueSize=500}
mongo client connection created with mongodb://localhost:27017
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
Apr 18, 2016 10:13:14 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Exception in monitor thread while connecting to server localhost:27017
com.mongodb.MongoSocketOpenException: Exception opening socket
        at com.mongodb.connection.SocketStream.open(SocketStream.java:63)
        at com.mongodb.connection.InternalStreamConnection.open(InternalStreamConnection.java:114)
        at com.mongodb.connection.DefaultServerMonitor$ServerMonitorRunnable.run(DefaultServerMonitor.java:127)
        at java.lang.Thread.run(Thread.java:745)
Caused by: java.net.ConnectException: Connection refused
        at java.net.PlainSocketImpl.socketConnect(Native Method)
        at java.net.AbstractPlainSocketImpl.doConnect(AbstractPlainSocketImpl.java:339)
        at java.net.AbstractPlainSocketImpl.connectToAddress(AbstractPlainSocketImpl.java:200)
        at java.net.AbstractPlainSocketImpl.connect(AbstractPlainSocketImpl.java:182)
        at java.net.SocksSocketImpl.connect(SocksSocketImpl.java:392)
        at java.net.Socket.connect(Socket.java:579)
        at com.mongodb.connection.SocketStreamHelper.initialize(SocketStreamHelper.java:50)
        at com.mongodb.connection.SocketStream.open(SocketStream.java:58)
        ... 3 more

Apr 18, 2016 10:13:14 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: No server chosen by PrimaryServerSelector from cluster description ClusterDescription{type=UNKNOWN, connectionMode=SINGLE, all=[ServerDescription{address=localhost:27017, type=UNKNOWN, state=CONNECTING, exception={com.mongodb.MongoSocketOpenException: Exception opening socket}, caused by {java.net.ConnectException: Connection refused}}]}. Waiting for 30000 ms before timing out
Exception while trying bulk insert with 0
com.mongodb.MongoTimeoutException: Timed out after 30000 ms while waiting for a server that matches PrimaryServerSelector. Client view of cluster state is {type=UNKNOWN, servers=[{address=localhost:27017, type=UNKNOWN, state=CONNECTING, exception={com.mongodb.MongoSocketOpenException: Exception opening socket}, caused by {java.net.ConnectException: Connection refused}}]
        at com.mongodb.connection.BaseCluster.createTimeoutException(BaseCluster.java:370)
        at com.mongodb.connection.BaseCluster.selectServer(BaseCluster.java:101)
        at com.mongodb.binding.ClusterBinding$ClusterBindingConnectionSource.<init>(ClusterBinding.java:75)
        at com.mongodb.binding.ClusterBinding$ClusterBindingConnectionSource.<init>(ClusterBinding.java:71)
        at com.mongodb.binding.ClusterBinding.getWriteConnectionSource(ClusterBinding.java:68)
        at com.mongodb.operation.OperationHelper.withConnection(OperationHelper.java:175)
        at com.mongodb.operation.MixedBulkWriteOperation.execute(MixedBulkWriteOperation.java:141)
        at com.mongodb.operation.MixedBulkWriteOperation.execute(MixedBulkWriteOperation.java:72)
        at com.mongodb.Mongo.execute(Mongo.java:747)
        at com.mongodb.Mongo$2.execute(Mongo.java:730)
        at com.mongodb.MongoCollectionImpl.executeSingleWriteRequest(MongoCollectionImpl.java:482)
        at com.mongodb.MongoCollectionImpl.insertOne(MongoCollectionImpl.java:277)
        at com.yahoo.ycsb.db.MongoDbClient.insert(MongoDbClient.java:270)
        at com.yahoo.ycsb.DBWrapper.insert(DBWrapper.java:208)
        at com.yahoo.ycsb.workloads.CoreWorkload.doInsert(CoreWorkload.java:579)
        at com.yahoo.ycsb.ClientThread.run(Client.java:346)
Error inserting, not retrying any more. number of attempts: 1Insertion Retry Limit: 0
[OVERALL], RunTime(ms), 30229.0
[OVERALL], Throughput(ops/sec), 0.0
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 1056.0
[CLEANUP], MinLatency(us), 1056.0
[CLEANUP], MaxLatency(us), 1056.0
[CLEANUP], 95thPercentileLatency(us), 1056.0
[CLEANUP], 99thPercentileLatency(us), 1056.0
[INSERT-FAILED], Operations, 1.0
[INSERT-FAILED], AverageLatency(us), 3.002368E7
[INSERT-FAILED], MinLatency(us), 3.0015488E7
[INSERT-FAILED], MaxLatency(us), 3.0031871E7
[INSERT-FAILED], 95thPercentileLatency(us), 3.0031871E7
[INSERT-FAILED], 99thPercentileLatency(us), 3.0031871E7
[INSERT], Operations, 0.0
[INSERT], AverageLatency(us), NaN
[INSERT], MinLatency(us), 9.223372036854776E18
[INSERT], MaxLatency(us), 0.0
[INSERT], 95thPercentileLatency(us), 0.0
[INSERT], 99thPercentileLatency(us), 0.0
[INSERT], Return=ERROR, 1
ubuntu@yscb-machine:~/YCSB$ ^C
ubuntu@yscb-machine:~/YCSB$ mongo
MongoDB shell version: 2.4.9
connecting to: test
Mon Apr 18 22:13:47.511 Error: couldn't connect to server 127.0.0.1:27017 at src/mongo/shell/mongo.js:145
exception: connect failed
ubuntu@yscb-machine:~/YCSB$ sudo docker ps
sudo: unable to resolve host yscb-machine
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                      NAMES
f26fd1ea1d85        mongo:3.2.4         "/entrypoint.sh --sto"   3 minutes ago       Up 3 minutes        0.0.0.0:27018->27017/tcp   some-mongo
ubuntu@yscb-machine:~/YCSB$ sudo docker stop f26fd1ea1d85
sudo: unable to resolve host yscb-machine
f26fd1ea1d85
ubuntu@yscb-machine:~/YCSB$ sudo docker rm f26fd1ea1d85
sudo: unable to resolve host yscb-machine
f26fd1ea1d85
ubuntu@yscb-machine:~/YCSB$ ps -aux | grep mongodb
ubuntu   13494  0.0  0.0  10460   940 pts/0    S+   22:15   0:00 grep --color=auto mongodb
ubuntu@yscb-machine:~/YCSB$ ps -aux | grep mongo
ubuntu   13496  0.0  0.0  10460   936 pts/0    R+   22:15   0:00 grep --color=auto mongo
ubuntu@yscb-machine:~/YCSB$ sudo service mongodb restart
sudo: unable to resolve host yscb-machine
stop: Unknown instance:
mongodb start/running, process 13508
ubuntu@yscb-machine:~/YCSB$ mongo
MongoDB shell version: 2.4.9
connecting to: test
> show dbs
local   0.078125GB
> exit
bye
ubuntu@yscb-machine:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://localhost:27017
[WARN]  Running against a source checkout. In order to get our runtime dependencies we'll have to invoke Maven. Depending on the state of your system, this may take ~30-45 seconds
[DEBUG]  Running 'mvn -pl com.yahoo.ycsb:mongodb-binding -am package -DskipTests dependency:build-classpath -DincludeScope=compile -Dmdep.outputFilterFile=true'
java -cp /home/ubuntu/YCSB/mongodb/conf:/home/ubuntu/YCSB/mongodb/target/mongodb-binding-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/com/allanbank/mongodb-async-driver/2.0.1/mongodb-async-driver-2.0.1.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-core-asl/1.9.4/jackson-core-asl-1.9.4.jar:/home/ubuntu/.m2/repository/org/hdrhistogram/HdrHistogram/2.1.4/HdrHistogram-2.1.4.jar:/home/ubuntu/YCSB/core/target/core-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/org/mongodb/mongo-java-driver/3.0.3/mongo-java-driver-3.0.3.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-mapper-asl/1.9.4/jackson-mapper-asl-1.9.4.jar com.yahoo.ycsb.Client -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://localhost:27017 -load
YCSB Client 0.9.0-SNAPSHOT
Command line: -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://localhost:27017 -load
Loading workload...
Starting test.
Apr 18, 2016 10:16:42 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Cluster created with settings {hosts=[localhost:27017], mode=SINGLE, requiredClusterType=UNKNOWN, serverSelectionTimeout='30000 ms', maxWaitQueueSize=500}
mongo client connection created with mongodb://localhost:27017
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
Apr 18, 2016 10:16:42 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: No server chosen by PrimaryServerSelector from cluster description ClusterDescription{type=UNKNOWN, connectionMode=SINGLE, all=[ServerDescription{address=localhost:27017, type=UNKNOWN, state=CONNECTING}]}. Waiting for 30000 ms before timing out
Apr 18, 2016 10:16:42 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:1, serverValue:2}] to localhost:27017
Apr 18, 2016 10:16:42 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Monitor thread successfully connected to server with description ServerDescription{address=localhost:27017, type=STANDALONE, state=CONNECTED, ok=true, version=ServerVersion{versionList=[2, 4, 9]}, minWireVersion=0, maxWireVersion=0, electionId=null, maxDocumentSize=16777216, roundTripTimeNanos=505482}
Apr 18, 2016 10:16:42 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:2, serverValue:3}] to localhost:27017
Apr 18, 2016 10:17:01 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Closed connection [connectionId{localValue:2, serverValue:3}] to localhost:27017 because the pool has been closed.
[OVERALL], RunTime(ms), 19156.0
[OVERALL], Throughput(ops/sec), 5220.296512841929
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 4318.0
[CLEANUP], MinLatency(us), 4316.0
[CLEANUP], MaxLatency(us), 4319.0
[CLEANUP], 95thPercentileLatency(us), 4319.0
[CLEANUP], 99thPercentileLatency(us), 4319.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 184.56279
[INSERT], MinLatency(us), 81.0
[INSERT], MaxLatency(us), 443135.0
[INSERT], 95thPercentileLatency(us), 267.0
[INSERT], 99thPercentileLatency(us), 564.0
[INSERT], Return=OK, 100000
ubuntu@yscb-machine:~/YCSB$ sudo docker run -p 27018:27017 --name some-mongo -v /my/own/datadir:/data/db -d mongo:3.2.4 --storageEngine wiredTiger
sudo: unable to resolve host yscb-machine
07dc5ad78673dd3d0f4a9c877c615a30687d735a558d046aceeedc7a7faca352
ubuntu@yscb-machine:~/YCSB$ mongo -host localhost:27018
MongoDB shell version: 2.4.9
connecting to: localhost:27018/test
Server has startup warnings:
2016-04-18T22:17:37.704+0000 I CONTROL  [initandlisten]
2016-04-18T22:17:37.704+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/enabled is 'always'.
2016-04-18T22:17:37.704+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-04-18T22:17:37.704+0000 I CONTROL  [initandlisten]
2016-04-18T22:17:37.704+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/defrag is 'always'.
2016-04-18T22:17:37.705+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-04-18T22:17:37.705+0000 I CONTROL  [initandlisten]
> show dbs
local   0.000030517578125GB
ycsb    0.11359024047851562GB
> use ycsb
switched to db ycsb
> db.dropDatabase()
{ "dropped" : "ycsb", "ok" : 1 }
> exit
bye
ubuntu@yscb-machine:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://localhost:27018
[WARN]  Running against a source checkout. In order to get our runtime dependencies we'll have to invoke Maven. Depending on the state of your system, this may take ~30-45 seconds
[DEBUG]  Running 'mvn -pl com.yahoo.ycsb:mongodb-binding -am package -DskipTests dependency:build-classpath -DincludeScope=compile -Dmdep.outputFilterFile=true'
java -cp /home/ubuntu/YCSB/mongodb/conf:/home/ubuntu/YCSB/mongodb/target/mongodb-binding-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/com/allanbank/mongodb-async-driver/2.0.1/mongodb-async-driver-2.0.1.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-core-asl/1.9.4/jackson-core-asl-1.9.4.jar:/home/ubuntu/.m2/repository/org/hdrhistogram/HdrHistogram/2.1.4/HdrHistogram-2.1.4.jar:/home/ubuntu/YCSB/core/target/core-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/org/mongodb/mongo-java-driver/3.0.3/mongo-java-driver-3.0.3.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-mapper-asl/1.9.4/jackson-mapper-asl-1.9.4.jar com.yahoo.ycsb.Client -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://localhost:27018 -load
YCSB Client 0.9.0-SNAPSHOT
Command line: -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://localhost:27018 -load
Loading workload...
Starting test.
Apr 18, 2016 10:19:24 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Cluster created with settings {hosts=[localhost:27018], mode=SINGLE, requiredClusterType=UNKNOWN, serverSelectionTimeout='30000 ms', maxWaitQueueSize=500}
mongo client connection created with mongodb://localhost:27018
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
Apr 18, 2016 10:19:24 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: No server chosen by PrimaryServerSelector from cluster description ClusterDescription{type=UNKNOWN, connectionMode=SINGLE, all=[ServerDescription{address=localhost:27018, type=UNKNOWN, state=CONNECTING}]}. Waiting for 30000 ms before timing out
Apr 18, 2016 10:19:24 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:1, serverValue:2}] to localhost:27018
Apr 18, 2016 10:19:24 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Monitor thread successfully connected to server with description ServerDescription{address=localhost:27018, type=STANDALONE, state=CONNECTED, ok=true, version=ServerVersion{versionList=[3, 2, 4]}, minWireVersion=0, maxWireVersion=4, electionId=null, maxDocumentSize=16777216, roundTripTimeNanos=792594}
Apr 18, 2016 10:19:24 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:2, serverValue:3}] to localhost:27018
Apr 18, 2016 10:19:52 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Closed connection [connectionId{localValue:2, serverValue:3}] to localhost:27018 because the pool has been closed.
[OVERALL], RunTime(ms), 28361.0
[OVERALL], Throughput(ops/sec), 3525.9687599167873
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 4850.0
[CLEANUP], MinLatency(us), 4848.0
[CLEANUP], MaxLatency(us), 4851.0
[CLEANUP], 95thPercentileLatency(us), 4851.0
[CLEANUP], 99thPercentileLatency(us), 4851.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 276.69879
[INSERT], MinLatency(us), 146.0
[INSERT], MaxLatency(us), 113535.0
[INSERT], 95thPercentileLatency(us), 456.0
[INSERT], 99thPercentileLatency(us), 761.0
[INSERT], Return=OK, 100000
ubuntu@yscb-machine:~/YCSB$ mongo
MongoDB shell version: 2.4.9
connecting to: test
> show dbs
local   0.078125GB
ycsb    0.453125GB
> use ycsb
switched to db ycsb
> db.dropDatabase()
e{ "dropped" : "ycsb", "ok" : 1 }
> exit
bye
ubuntu@yscb-machine:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://localhost:27017
[WARN]  Running against a source checkout. In order to get our runtime dependencies we'll have to invoke Maven. Depending on the state of your system, this may take ~30-45 seconds
[DEBUG]  Running 'mvn -pl com.yahoo.ycsb:mongodb-binding -am package -DskipTests dependency:build-classpath -DincludeScope=compile -Dmdep.outputFilterFile=true'
java -cp /home/ubuntu/YCSB/mongodb/conf:/home/ubuntu/YCSB/mongodb/target/mongodb-binding-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/com/allanbank/mongodb-async-driver/2.0.1/mongodb-async-driver-2.0.1.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-core-asl/1.9.4/jackson-core-asl-1.9.4.jar:/home/ubuntu/.m2/repository/org/hdrhistogram/HdrHistogram/2.1.4/HdrHistogram-2.1.4.jar:/home/ubuntu/YCSB/core/target/core-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/org/mongodb/mongo-java-driver/3.0.3/mongo-java-driver-3.0.3.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-mapper-asl/1.9.4/jackson-mapper-asl-1.9.4.jar com.yahoo.ycsb.Client -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://localhost:27017 -load
YCSB Client 0.9.0-SNAPSHOT
Command line: -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://localhost:27017 -load
Loading workload...
Starting test.
Apr 18, 2016 10:21:11 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Cluster created with settings {hosts=[localhost:27017], mode=SINGLE, requiredClusterType=UNKNOWN, serverSelectionTimeout='30000 ms', maxWaitQueueSize=500}
mongo client connection created with mongodb://localhost:27017
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
Apr 18, 2016 10:21:11 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: No server chosen by PrimaryServerSelector from cluster description ClusterDescription{type=UNKNOWN, connectionMode=SINGLE, all=[ServerDescription{address=localhost:27017, type=UNKNOWN, state=CONNECTING}]}. Waiting for 30000 ms before timing out
Apr 18, 2016 10:21:11 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:1, serverValue:5}] to localhost:27017
Apr 18, 2016 10:21:11 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Monitor thread successfully connected to server with description ServerDescription{address=localhost:27017, type=STANDALONE, state=CONNECTED, ok=true, version=ServerVersion{versionList=[2, 4, 9]}, minWireVersion=0, maxWireVersion=0, electionId=null, maxDocumentSize=16777216, roundTripTimeNanos=484265}
Apr 18, 2016 10:21:11 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:2, serverValue:6}] to localhost:27017
Apr 18, 2016 10:21:30 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Closed connection [connectionId{localValue:2, serverValue:6}] to localhost:27017 because the pool has been closed.
[OVERALL], RunTime(ms), 18731.0
[OVERALL], Throughput(ops/sec), 5338.743259836634
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 4514.0
[CLEANUP], MinLatency(us), 4512.0
[CLEANUP], MaxLatency(us), 4515.0
[CLEANUP], 95thPercentileLatency(us), 4515.0
[CLEANUP], 99thPercentileLatency(us), 4515.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 179.96029
[INSERT], MinLatency(us), 81.0
[INSERT], MaxLatency(us), 660991.0
[INSERT], 95thPercentileLatency(us), 261.0
[INSERT], 99thPercentileLatency(us), 515.0
[INSERT], Return=OK, 100000
```


Docker run --host net 
```
[OVERALL], RunTime(ms), 62323.0
[OVERALL], Throughput(ops/sec), 1604.5440688028498
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 2671.0
[CLEANUP], MinLatency(us), 2670.0
[CLEANUP], MaxLatency(us), 2671.0
[CLEANUP], 95thPercentileLatency(us), 2671.0
[CLEANUP], 99thPercentileLatency(us), 2671.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 615.95027
[INSERT], MinLatency(us), 337.0
[INSERT], MaxLatency(us), 205055.0
[INSERT], 95thPercentileLatency(us), 937.0
[INSERT], 99thPercentileLatency(us), 1321.0
[INSERT], Return=OK, 100000
```
docker run -p 27017:27017

```
[OVERALL], RunTime(ms), 65773.0
[OVERALL], Throughput(ops/sec), 1520.3807033281134
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 3103.0
[CLEANUP], MinLatency(us), 3102.0
[CLEANUP], MaxLatency(us), 3103.0
[CLEANUP], 95thPercentileLatency(us), 3103.0
[CLEANUP], 99thPercentileLatency(us), 3103.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 650.82507
[INSERT], MinLatency(us), 363.0
[INSERT], MaxLatency(us), 205183.0
[INSERT], 95thPercentileLatency(us), 966.0
[INSERT], 99thPercentileLatency(us), 1254.0
[INSERT], Return=OK, 100000
```


### Kubernetes 1.2.2 tests and effects of increasing number of masters in cluster#

#### Cluster size: 4 masters

```
ubuntu@juju-openstack2-machine-6:~$ kubectl get nodes
NAME            STATUS    AGE
172.17.13.24    Ready     2d
172.17.13.240   Ready     2d
172.17.13.243   Ready     2d
172.17.13.247   Ready     2d
```

##### Mongo Pod deployed on c1m1 instance (as all above tests)



##### Mongo Pod deployed on c4m8 instance

```
10:46:01 AM     all     18.26      0.01     26.32      0.88      0.00     54.53
10:46:21 AM     all     19.10      0.00     25.92      0.95      0.00     54.03
10:46:41 AM     all     17.81      0.04     25.76      0.70      0.00     55.70
10:47:01 AM     all     18.69      0.00     25.23      0.79      0.00     55.29
10:47:21 AM     all     17.88      0.00     25.87      1.36      0.00     54.89
10:47:41 AM     all     17.60      0.01     27.98      0.58      0.00     53.82
10:48:01 AM     all     19.93      0.00     26.22      1.17      0.00     52.68
10:48:21 AM     all     20.93      0.00     28.87      3.16      0.00     47.05
10:48:41 AM     all     22.32      0.01     29.83      3.34      0.00     44.49
10:49:01 AM     all     22.10      0.01     30.48      4.40      0.00     43.00
10:49:21 AM     all     22.93      0.00     30.03      4.16      0.00     42.88
10:49:41 AM     all     23.11      0.00     29.27      2.67      0.00     44.95
10:50:01 AM     all     22.07      0.00     29.84      3.67      0.00     44.42
10:50:21 AM     all     23.00      0.01     30.92      3.32      0.00     42.75
10:50:41 AM     all     21.83      0.00     29.31      3.56      0.00     45.30
Average:        all     20.06      0.01     27.72      2.14      0.00     50.08
```

```
10:45:41 AM   3386360   4790296     58.59    178944   3099840   3851960     47.11   3385316    885000       680
10:46:01 AM   3381088   4795568     58.65    178944   3100088   3849648     47.08   3390112    885248       564
10:46:21 AM   3381740   4794916     58.64    178944   3100312   3848656     47.07   3389324    885212       456
10:46:41 AM   3382828   4793828     58.63    178944   3100540   3847264     47.05   3388984    885028       336
10:47:01 AM   3384844   4791812     58.60    178944   3100756   3849872     47.08   3387664    885028       616
10:47:21 AM   3383436   4793220     58.62    178944   3100980   3859588     47.20   3388560    885036       468
10:47:41 AM   3509368   4667288     57.08    178944   2979600   3850844     47.10   3383220    767184       468
10:48:01 AM   3503744   4672912     57.15    178944   2980208   3859232     47.20   3387544    767456       264
10:48:21 AM   3483324   4693332     57.40    178944   3001316   3851424     47.10   3389400    786576       716
10:48:41 AM   3467712   4708944     57.59    178944   3017284   3851688     47.11   3390540    800452       388
10:49:01 AM   3452200   4724456     57.78    178944   3034244   3852140     47.11   3390316    815480       524
10:49:21 AM   3489912   4686744     57.32    178944   2995844   3855764     47.16   3380852    785820      1560
10:49:41 AM   3471980   4704676     57.54    178944   3011612   3851276     47.10   3386644    799280      1428
10:50:01 AM   3455412   4721244     57.74    178944   3026504   3855784     47.16   3389588    812388       492
10:50:21 AM   3397128   4779528     58.45    178948   3086896   3852976     47.12   3388640    870224       484
10:50:41 AM   3381580   4795076     58.64    178948   3101852   3854752     47.14   3392068    883168       592
10:51:01 AM   3377012   4799644     58.70    178948   3104912   3841832     46.99   3394692    885900       376
10:51:21 AM   3358388   4818268     58.93    178948   3126200   3850060     47.09   3391524    905844       648
10:51:41 AM   3354972   4821684     58.97    178948   3126440   3850532     47.09   3394812    905876       464
10:52:01 AM   3356016   4820640     58.96    178948   3126664   3846668     47.04   3394308    905868       380
10:52:21 AM   3356584   4820072     58.95    178948   3126884   3850276     47.09   3393320    905864       568
10:52:41 AM   3357448   4819208     58.94    178948   3127104   3846372     47.04   3393572    905860       352
10:53:01 AM   3354612   4822044     58.97    178948   3127344   3849572     47.08   3395600    906104       728
10:53:21 AM   3353320   4823336     58.99    178948   3127584   3852016     47.11   3397512    905896       508
10:53:41 AM   3355588   4821068     58.96    178948   3127804   3852324     47.11   3394856    905884       388
10:54:01 AM   3352528   4824128     59.00    178948   3128020   3846348     47.04   3397236    905884       572
10:54:21 AM   3350492   4826164     59.02    178948   3128240   3851244     47.10   3399676    905888       388
10:54:41 AM   3354584   4822072     58.97    178948   3128492   3856948     47.17   3395204    905924       524
10:55:01 AM   3352572   4824084     59.00    178948   3128708   3851936     47.11   3398176    905912       488

10:55:01 AM kbmemfree kbmemused  %memused kbbuffers  kbcached  kbcommit   %commit  kbactive   kbinact   kbdirty
10:55:21 AM   3354716   4821940     58.97    178948   3128936   3850064     47.09   3396020    905916       604
10:55:41 AM   3354108   4822548     58.98    178948   3129172   3846176     47.04   3395760    905932       500
```

```
[OVERALL], RunTime(ms), 166019.0
[OVERALL], Throughput(ops/sec), 602.3406959444401
[TOTAL_GCS_PS_Scavenge], Count, 43.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 145.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.08733940091194381
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 43.0
[TOTAL_GC_TIME], Time(ms), 145.0
[TOTAL_GC_TIME_%], Time(%), 0.08733940091194381
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 10268.0
[CLEANUP], MinLatency(us), 10264.0
[CLEANUP], MaxLatency(us), 10271.0
[CLEANUP], 95thPercentileLatency(us), 10271.0
[CLEANUP], 99thPercentileLatency(us), 10271.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 1644.54112
[INSERT], MinLatency(us), 540.0
[INSERT], MaxLatency(us), 478463.0
[INSERT], 95thPercentileLatency(us), 4115.0
[INSERT], 99thPercentileLatency(us), 7571.0
[INSERT], Return=OK, 100000
```

```
[OVERALL], RunTime(ms), 165349.0
[OVERALL], Throughput(ops/sec), 604.781401762333
[TOTAL_GCS_PS_Scavenge], Count, 43.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 161.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.09736980568373561
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 43.0
[TOTAL_GC_TIME], Time(ms), 161.0
[TOTAL_GC_TIME_%], Time(%), 0.09736980568373561
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 10556.0
[CLEANUP], MinLatency(us), 10552.0
[CLEANUP], MaxLatency(us), 10559.0
[CLEANUP], 95thPercentileLatency(us), 10559.0
[CLEANUP], 99thPercentileLatency(us), 10559.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 1638.42195
[INSERT], MinLatency(us), 496.0
[INSERT], MaxLatency(us), 579583.0
[INSERT], 95thPercentileLatency(us), 4111.0
[INSERT], 99thPercentileLatency(us), 7087.0
[INSERT], Return=OK, 100000
```

```
[OVERALL], RunTime(ms), 164118.0
[OVERALL], Throughput(ops/sec), 609.3176860551555
[TOTAL_GCS_PS_Scavenge], Count, 43.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 142.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.08652311141983207
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 43.0
[TOTAL_GC_TIME], Time(ms), 142.0
[TOTAL_GC_TIME_%], Time(%), 0.08652311141983207
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 11140.0
[CLEANUP], MinLatency(us), 11136.0
[CLEANUP], MaxLatency(us), 11143.0
[CLEANUP], 95thPercentileLatency(us), 11143.0
[CLEANUP], 99thPercentileLatency(us), 11143.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 1625.64134
[INSERT], MinLatency(us), 537.0
[INSERT], MaxLatency(us), 214655.0
[INSERT], 95thPercentileLatency(us), 4095.0
[INSERT], 99thPercentileLatency(us), 7607.0
[INSERT], Return=OK, 100000
```

```
[OVERALL], RunTime(ms), 171365.0
[OVERALL], Throughput(ops/sec), 583.5497330259972
[TOTAL_GCS_PS_Scavenge], Count, 43.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 143.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.0834476118227176
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 43.0
[TOTAL_GC_TIME], Time(ms), 143.0
[TOTAL_GC_TIME_%], Time(%), 0.0834476118227176
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 10180.0
[CLEANUP], MinLatency(us), 10176.0
[CLEANUP], MaxLatency(us), 10183.0
[CLEANUP], 95thPercentileLatency(us), 10183.0
[CLEANUP], 99thPercentileLatency(us), 10183.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 1699.18615
[INSERT], MinLatency(us), 534.0
[INSERT], MaxLatency(us), 540671.0
[INSERT], 95thPercentileLatency(us), 4171.0
[INSERT], 99thPercentileLatency(us), 7939.0
[INSERT], Return=OK, 100000
```
### Cluster size: 8 masters

```
NAME            STATUS    AGE
172.17.13.24    Ready     12h
172.17.13.240   Ready     5h
172.17.13.241   Ready     4h
172.17.13.242   Ready     3h
172.17.13.243   Ready     1h
172.17.13.246   Ready     2h
172.17.13.247   Ready     1h
172.17.13.249   Ready     3h
```


#### Mongopod test on c1m1

```
ubuntu@ycsb-2:~/YCSB$ mongo -host 172.17.13.247:27017
MongoDB shell version: 3.2.6
connecting to: 172.17.13.247:27017/test
Server has startup warnings:
2016-05-06T11:37:12.219+0000 I CONTROL  [initandlisten]
2016-05-06T11:37:12.226+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/enabled is 'always'.
2016-05-06T11:37:12.226+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-06T11:37:12.227+0000 I CONTROL  [initandlisten]
2016-05-06T11:37:12.227+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/defrag is 'always'.
2016-05-06T11:37:12.228+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-06T11:37:12.228+0000 I CONTROL  [initandlisten]
> show dbs
local  0.000GB
ycsb   0.109GB
> use ycsb
switched to db ycsb
> db.dropDatabase()
{ "dropped" : "ycsb", "ok" : 1 }
> exit
bye
ubuntu@ycsb-2:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.247:27017/yscb
[WARN]  Running against a source checkout. In order to get our runtime dependencies we'll have to invoke Maven. Depending on the state of your system, this may take ~30-45 seconds
[DEBUG]  Running 'mvn -pl com.yahoo.ycsb:mongodb-binding -am package -DskipTests dependency:build-classpath -DincludeScope=compile -Dmdep.outputFilterFile=true'
java -cp /home/ubuntu/YCSB/mongodb/conf:/home/ubuntu/YCSB/mongodb/target/mongodb-binding-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/com/allanbank/mongodb-async-driver/2.0.1/mongodb-async-driver-2.0.1.jar:/home/ubuntu/.m2/repository/org/apache/htrace/htrace-core4/4.1.0-incubating/htrace-core4-4.1.0-incubating.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-core-asl/1.9.4/jackson-core-asl-1.9.4.jar:/home/ubuntu/.m2/repository/org/hdrhistogram/HdrHistogram/2.1.4/HdrHistogram-2.1.4.jar:/home/ubuntu/YCSB/core/target/core-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/org/mongodb/mongo-java-driver/3.0.3/mongo-java-driver-3.0.3.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-mapper-asl/1.9.4/jackson-mapper-asl-1.9.4.jar com.yahoo.ycsb.Client -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.247:27017/yscb -load
YCSB Client 0.9.0-SNAPSHOT
Command line: -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.247:27017/yscb -load
Loading workload...
Starting test.
May 06, 2016 11:52:58 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: Cluster created with settings {hosts=[172.17.13.247:27017], mode=SINGLE, requiredClusterType=UNKNOWN, serverSelectionTimeout='30000 ms', maxWaitQueueSize=500}
mongo client connection created with mongodb://172.17.13.247:27017/yscb
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
May 06, 2016 11:52:58 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: No server chosen by PrimaryServerSelector from cluster description ClusterDescription{type=UNKNOWN, connectionMode=SINGLE, all=[ServerDescription{address=172.17.13.247:27017, type=UNKNOWN, state=CONNECTING}]}. Waiting for 30000 ms before timing out
May 06, 2016 11:53:02 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:1, serverValue:4}] to 172.17.13.247:27017
May 06, 2016 11:53:02 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: Monitor thread successfully connected to server with description ServerDescription{address=172.17.13.247:27017, type=STANDALONE, state=CONNECTED, ok=true, version=ServerVersion{versionList=[3, 2, 4]}, minWireVersion=0, maxWireVersion=4, electionId=null, maxDocumentSize=16777216, roundTripTimeNanos=598142193}
May 06, 2016 11:53:05 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:2, serverValue:5}] to 172.17.13.247:27017
May 06, 2016 11:59:34 AM com.mongodb.diagnostics.logging.JULLogger log
WARNING: Got socket exception on connection [connectionId{localValue:2, serverValue:5}] to 172.17.13.247:27017. All connections to 172.17.13.247:27017 will be closed.
May 06, 2016 11:59:34 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: Closed connection [connectionId{localValue:2, serverValue:5}] to 172.17.13.247:27017 because there was a socket exception raised on another connection from this pool.
Exception while trying bulk insert with 0
com.mongodb.MongoSocketReadException: Prematurely reached end of stream
        at com.mongodb.connection.SocketStream.read(SocketStream.java:88)
        at com.mongodb.connection.InternalStreamConnection.receiveResponseBuffers(InternalStreamConnection.java:491)
        at com.mongodb.connection.InternalStreamConnection.receiveMessage(InternalStreamConnection.java:221)
        at com.mongodb.connection.UsageTrackingInternalConnection.receiveMessage(UsageTrackingInternalConnection.java:102)
        at com.mongodb.connection.DefaultConnectionPool$PooledConnection.receiveMessage(DefaultConnectionPool.java:420)
        at com.mongodb.connection.WriteCommandProtocol.receiveMessage(WriteCommandProtocol.java:184)
        at com.mongodb.connection.WriteCommandProtocol.execute(WriteCommandProtocol.java:76)
        at com.mongodb.connection.InsertCommandProtocol.execute(InsertCommandProtocol.java:66)
        at com.mongodb.connection.InsertCommandProtocol.execute(InsertCommandProtocol.java:37)
        at com.mongodb.connection.DefaultServer$DefaultServerProtocolExecutor.execute(DefaultServer.java:155)
        at com.mongodb.connection.DefaultServerConnection.executeProtocol(DefaultServerConnection.java:219)
        at com.mongodb.connection.DefaultServerConnection.insertCommand(DefaultServerConnection.java:108)
        at com.mongodb.operation.MixedBulkWriteOperation$Run$2.executeWriteCommandProtocol(MixedBulkWriteOperation.java:416)
        at com.mongodb.operation.MixedBulkWriteOperation$Run$RunExecutor.execute(MixedBulkWriteOperation.java:604)
        at com.mongodb.operation.MixedBulkWriteOperation$Run.execute(MixedBulkWriteOperation.java:363)
        at com.mongodb.operation.MixedBulkWriteOperation$1.call(MixedBulkWriteOperation.java:148)
        at com.mongodb.operation.MixedBulkWriteOperation$1.call(MixedBulkWriteOperation.java:141)
        at com.mongodb.operation.OperationHelper.withConnectionSource(OperationHelper.java:186)
        at com.mongodb.operation.OperationHelper.withConnection(OperationHelper.java:177)
        at com.mongodb.operation.MixedBulkWriteOperation.execute(MixedBulkWriteOperation.java:141)
        at com.mongodb.operation.MixedBulkWriteOperation.execute(MixedBulkWriteOperation.java:72)
        at com.mongodb.Mongo.execute(Mongo.java:747)
        at com.mongodb.Mongo$2.execute(Mongo.java:730)
        at com.mongodb.MongoCollectionImpl.executeSingleWriteRequest(MongoCollectionImpl.java:482)
        at com.mongodb.MongoCollectionImpl.insertOne(MongoCollectionImpl.java:277)
        at com.yahoo.ycsb.db.MongoDbClient.insert(MongoDbClient.java:270)
        at com.yahoo.ycsb.DBWrapper.insert(DBWrapper.java:240)
        at com.yahoo.ycsb.workloads.CoreWorkload.doInsert(CoreWorkload.java:592)
        at com.yahoo.ycsb.ClientThread.run(Client.java:475)
        at java.lang.Thread.run(Thread.java:745)
Error inserting, not retrying any more. number of attempts: 1Insertion Retry Limit: 0
[OVERALL], RunTime(ms), 396316.0
[OVERALL], Throughput(ops/sec), 104.85067471411702
[TOTAL_GCS_PS_Scavenge], Count, 16.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 101.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.025484714217947294
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 16.0
[TOTAL_GC_TIME], Time(ms), 101.0
[TOTAL_GC_TIME_%], Time(%), 0.025484714217947294
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 2573.0
[CLEANUP], MinLatency(us), 2572.0
[CLEANUP], MaxLatency(us), 2573.0
[CLEANUP], 95thPercentileLatency(us), 2573.0
[CLEANUP], 99thPercentileLatency(us), 2573.0
[INSERT-FAILED], Operations, 1.0
[INSERT-FAILED], AverageLatency(us), 45360.0
[INSERT-FAILED], MinLatency(us), 45344.0
[INSERT-FAILED], MaxLatency(us), 45375.0
[INSERT-FAILED], 95thPercentileLatency(us), 45375.0
[INSERT-FAILED], 99thPercentileLatency(us), 45375.0
[INSERT], Operations, 41554.0
[INSERT], AverageLatency(us), 9510.066708379458
[INSERT], MinLatency(us), 706.0
[INSERT], MaxLatency(us), 1.7711103E7
[INSERT], 95thPercentileLatency(us), 4787.0
[INSERT], 99thPercentileLatency(us), 48895.0
[INSERT], Return=OK, 41554
[INSERT], Return=ERROR, 1
```

### Reference frame


Native mongodb test:
```
[OVERALL], RunTime(ms), 109258.0
[OVERALL], Throughput(ops/sec), 915.2647861026195
[TOTAL_GCS_PS_Scavenge], Count, 43.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 131.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.11989968697944314
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 43.0
[TOTAL_GC_TIME], Time(ms), 131.0
[TOTAL_GC_TIME_%], Time(%), 0.11989968697944314
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 9076.0
[CLEANUP], MinLatency(us), 9072.0
[CLEANUP], MaxLatency(us), 9079.0
[CLEANUP], 95thPercentileLatency(us), 9079.0
[CLEANUP], 99thPercentileLatency(us), 9079.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 1079.1023
[INSERT], MinLatency(us), 438.0
[INSERT], MaxLatency(us), 288255.0
[INSERT], 95thPercentileLatency(us), 1624.0
[INSERT], 99thPercentileLatency(us), 3367.0
[INSERT], Return=OK, 100000
``` 

