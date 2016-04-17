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

3. The mongodb docker image was not based on the ubunty:14.04.4 base but on debian:weizy. 
 
## Installing resource consumption metrics suite at the machines

This was done using sysstat package:

```
sudo apt-get install sysstat
```
How to configure this package can be found here:   http://sebastien.godard.pagesperso-orange.fr/documentation.html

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

# Evaluating Docker without Kubernetes

To determine whether the overhead really comes from Kubernetes I ran the same test with only a docker container instance

I created the mongod docker instance using the following command

```
sudo docker run -p 27017:27017 --name some-mongo -v /my/own/datadir:/data/db -d mongo:3.2.4 --storageEngine wiredTiger
```

The results of the test on different ubuntu 14:04.4 configurations


### Machine with only docker installed and no kubernetes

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

1st run:
```
ubuntu@yscb-machine:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.238:27018/ycsb
[OVERALL], RunTime(ms), 107335.0
[OVERALL], Throughput(ops/sec), 931.6625518237295
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 6246.0
[CLEANUP], MinLatency(us), 6244.0
[CLEANUP], MaxLatency(us), 6247.0
[CLEANUP], 95thPercentileLatency(us), 6247.0
[CLEANUP], 99thPercentileLatency(us), 6247.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 1066.21249
[INSERT], MinLatency(us), 395.0
[INSERT], MaxLatency(us), 748031.0
[INSERT], 95thPercentileLatency(us), 1986.0
[INSERT], 99thPercentileLatency(us), 5383.0
[INSERT], Return=OK, 100000
```
2nd run:

```
ubuntu@yscb-machine:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.238:27018/ycsb
[OVERALL], RunTime(ms), 102332.0
[OVERALL], Throughput(ops/sec), 977.2114294648791
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 4142.0
[CLEANUP], MinLatency(us), 4140.0
[CLEANUP], MaxLatency(us), 4143.0
[CLEANUP], 95thPercentileLatency(us), 4143.0
[CLEANUP], 99thPercentileLatency(us), 4143.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 1016.21374
[INSERT], MinLatency(us), 387.0
[INSERT], MaxLatency(us), 173695.0
[INSERT], 95thPercentileLatency(us), 1837.0
[INSERT], 99thPercentileLatency(us), 4411.0
[INSERT], Return=OK, 100000
```
3rd run:

```
ubuntu@yscb-machine:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.238:27018/ycsb
[OVERALL], RunTime(ms), 103143.0
[OVERALL], Throughput(ops/sec), 969.527743036367
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 3541.0
[CLEANUP], MinLatency(us), 3540.0
[CLEANUP], MaxLatency(us), 3541.0
[CLEANUP], 95thPercentileLatency(us), 3541.0
[CLEANUP], 99thPercentileLatency(us), 3541.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 1023.7685
[INSERT], MinLatency(us), 384.0
[INSERT], MaxLatency(us), 459263.0
[INSERT], 95thPercentileLatency(us), 1873.0
[INSERT], 99thPercentileLatency(us), 4439.0
[INSERT], Return=OK, 100000
```

### Base line Comparison with mongod deployed on Kubernetes

```
ubuntu@yscb-machine:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.249:31815/ycsb
[OVERALL], RunTime(ms), 95557.0
[OVERALL], Throughput(ops/sec), 1046.4958087842858
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 4406.0
[CLEANUP], MinLatency(us), 4404.0
[CLEANUP], MaxLatency(us), 4407.0
[CLEANUP], 95thPercentileLatency(us), 4407.0
[CLEANUP], 99thPercentileLatency(us), 4407.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 947.69242
[INSERT], MinLatency(us), 475.0
[INSERT], MaxLatency(us), 418815.0
[INSERT], 95thPercentileLatency(us), 1584.0
[INSERT], 99thPercentileLatency(us), 4507.0
[INSERT], Return=OK, 100000
```

```
ubuntu@yscb-machine:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.249:31815/ycsb
[OVERALL], RunTime(ms), 94402.0
[OVERALL], Throughput(ops/sec), 1059.2995911103578
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 6094.0
[CLEANUP], MinLatency(us), 6092.0
[CLEANUP], MaxLatency(us), 6095.0
[CLEANUP], 95thPercentileLatency(us), 6095.0
[CLEANUP], 99thPercentileLatency(us), 6095.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 886.59495
[INSERT], MinLatency(us), 480.0
[INSERT], MaxLatency(us), 105343.0
[INSERT], 95thPercentileLatency(us), 1585.0
[INSERT], 99thPercentileLatency(us), 4055.0
[INSERT], Return=OK, 100000
```

```
ubuntu@yscb-machine:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://172.17.13.249:31815/ycsb
[OVERALL], RunTime(ms), 91554.0
[OVERALL], Throughput(ops/sec), 1092.2515673809992
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 2965.0
[CLEANUP], MinLatency(us), 2964.0
[CLEANUP], MaxLatency(us), 2965.0
[CLEANUP], 95thPercentileLatency(us), 2965.0
[CLEANUP], 99thPercentileLatency(us), 2965.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 907.8363
[INSERT], MinLatency(us), 469.0
[INSERT], MaxLatency(us), 203135.0
[INSERT], 95thPercentileLatency(us), 1570.0
[INSERT], 99thPercentileLatency(us), 3945.0
[INSERT], Return=OK, 100000
```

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