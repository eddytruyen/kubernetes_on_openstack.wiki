## Mongod installed on Ubuntu 14.04.4 instance:

```
eddy@dnetcloudssh:~$ ssh -A ubuntu@172.17.13.201
Welcome to Ubuntu 14.04.4 LTS (GNU/Linux 3.13.0-85-generic x86_64)

 * Documentation:  https://help.ubuntu.com/

  System information as of Tue Apr 12 22:40:17 UTC 2016

  System load: 0.08              Memory usage: 5%   Processes:       55
  Usage of /:  3.2% of 49.18GB   Swap usage:   0%   Users logged in: 0

  Graph this data and manage this system at:
    https://landscape.canonical.com/

  Get cloud support with Ubuntu Advantage Cloud Guest:
    http://www.ubuntu.com/business/services/cloud

Last login: Tue Apr 12 22:18:59 2016 from 172.16.0.8
ubuntu@mongod:~$ mongo
MongoDB shell version: 3.2.4
connecting to: test
Server has startup warnings:
2016-04-12T22:40:26.313+0000 I CONTROL  [initandlisten]
2016-04-12T22:40:26.313+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/enabled is 'always'.
2016-04-12T22:40:26.313+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-04-12T22:40:26.313+0000 I CONTROL  [initandlisten]
2016-04-12T22:40:26.313+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/defrag is 'always'.
2016-04-12T22:40:26.313+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-04-12T22:40:26.313+0000 I CONTROL  [initandlisten]
> exit
bye
ubuntu@mongod:~$ cd /var/log/mongodb/
ubuntu@mongod:/var/log/mongodb$ more mongod.log
2016-04-12T18:43:27.457+0000 I CONTROL  [initandlisten] MongoDB starting : pid=2
923 port=27017 dbpath=/var/lib/mongodb 64-bit host=mongod
2016-04-12T18:43:27.457+0000 I CONTROL  [initandlisten] db version v3.2.4
2016-04-12T18:43:27.457+0000 I CONTROL  [initandlisten] git version: e2ee9ffcf9f
5a94fad76802e28cc978718bb7a30
2016-04-12T18:43:27.457+0000 I CONTROL  [initandlisten] OpenSSL version: OpenSSL
 1.0.1f 6 Jan 2014
2016-04-12T18:43:27.457+0000 I CONTROL  [initandlisten] allocator: tcmalloc
2016-04-12T18:43:27.457+0000 I CONTROL  [initandlisten] modules: none
2016-04-12T18:43:27.457+0000 I CONTROL  [initandlisten] build environment:
2016-04-12T18:43:27.457+0000 I CONTROL  [initandlisten]     distmod: ubuntu1404
2016-04-12T18:43:27.457+0000 I CONTROL  [initandlisten]     distarch: x86_64
2016-04-12T18:43:27.457+0000 I CONTROL  [initandlisten]     target_arch: x86_64
2016-04-12T18:43:27.457+0000 I CONTROL  [initandlisten] options: { config: "/etc
/mongod.conf", net: { bindIp: "0.0.0.0", port: 27017 }, storage: { dbPath: "/var
/lib/mongodb", journal: { enabled: true } }, systemLog: { destination: "file", l
ogAppend: true, path: "/var/log/mongodb/mongod.log" } }
2016-04-12T18:43:27.476+0000 I -        [initandlisten] Detected data files in /
var/lib/mongodb created by the 'wiredTiger' storage engine, so setting the activ
e storage engine to 'wiredTiger'.
2016-04-12T18:43:27.476+0000 I STORAGE  [initandlisten] wiredtiger_open config:
create,cache_size=1G,session_max=20000,eviction=(threads_max=4),config_base=fals
e,statistics=(fast),log=(enabled=true,archive=true,path=journal,compressor=snapp
y),file_manager=(close_idle_time=100000),checkpoint=(wait=60,log_size=2GB),stati
stics_log=(wait=0),
2016-04-12T18:43:28.882+0000 I CONTROL  [initandlisten]
2016-04-12T18:43:28.882+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/
mm/transparent_hugepage/enabled is 'always'.
2016-04-12T18:43:28.882+0000 I CONTROL  [initandlisten] **        We suggest set
ting it to 'never'
2016-04-12T18:43:28.882+0000 I CONTROL  [initandlisten]
2016-04-12T18:43:28.882+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/
mm/transparent_hugepage/defrag is 'always'.
2016-04-12T18:43:28.882+0000 I CONTROL  [initandlisten] **        We suggest set
ting it to 'never'
2016-04-12T18:43:28.882+0000 I CONTROL  [initandlisten]
2016-04-12T18:43:28.883+0000 I FTDC     [initandlisten] Initializing full-time d
iagnostic data capture with directory '/var/lib/mongodb/diagnostic.data'
2016-04-12T18:43:28.884+0000 I NETWORK  [initandlisten] waiting for connections
on port 27017
```

**Configuration file**:

```
ubuntu@mongod:/etc$ more mongod.conf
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
```

## Mongod Kubernetes service on Ubuntu 14.04.4 instance:

```
ubuntu@juju-deployer:~$ juju ssh 2
Warning: Permanently added '192.168.104.127' (ECDSA) to the list of known hosts.
Warning: Permanently added '172.17.13.214' (ECDSA) to the list of known hosts.
Welcome to Ubuntu 14.04.4 LTS (GNU/Linux 3.13.0-85-generic x86_64)

 * Documentation:  https://help.ubuntu.com/

  System information as of Tue Apr 12 22:41:11 UTC 2016

  System load:  0.36              Processes:              93
  Usage of /:   4.9% of 49.18GB   Users logged in:        0
  Memory usage: 15%               IP address for eth0:    172.17.13.214
  Swap usage:   0%                IP address for docker0: 10.1.83.1

  Graph this data and manage this system at:
    https://landscape.canonical.com/

  Get cloud support with Ubuntu Advantage Cloud Guest:
    http://www.ubuntu.com/business/services/cloud


Last login: Tue Apr 12 22:41:11 2016 from host-172-17-13-212.openstacklocal
ubuntu@juju-openstack-machine-2:~$ logout
Connection to 172.17.13.214 closed.
ubuntu@juju-deployer:~$ juju ssh 5
Warning: Permanently added '192.168.104.127' (ECDSA) to the list of known hosts.
Warning: Permanently added '172.17.13.217' (ECDSA) to the list of known hosts.
Welcome to Ubuntu 14.04.4 LTS (GNU/Linux 3.13.0-85-generic x86_64)

 * Documentation:  https://help.ubuntu.com/

  System information as of Tue Apr 12 22:41:42 UTC 2016

  System load:  0.53              Processes:              94
  Usage of /:   6.6% of 49.18GB   Users logged in:        0
  Memory usage: 29%               IP address for eth0:    172.17.13.217
  Swap usage:   0%                IP address for docker0: 10.1.39.1

  Graph this data and manage this system at:
    https://landscape.canonical.com/

  Get cloud support with Ubuntu Advantage Cloud Guest:
    http://www.ubuntu.com/business/services/cloud


Last login: Tue Apr 12 22:41:42 2016 from host-172-17-13-212.openstacklocal
ubuntu@juju-openstack-machine-5:~$ kubectl describe pods -l name=mongo | grep Node:
Node:                           172.17.13.217/172.17.13.217
ubuntu@juju-openstack-machine-5:~$ kubectl get pods
NAME                       READY     STATUS    RESTARTS   AGE
k8s-master-172.17.13.214   3/3       Running   5          2h
k8s-master-172.17.13.217   3/3       Running   3          2h
mongo-controller-citjx     1/1       Running   1          12m
ubuntu@juju-openstack-machine-5:~$ kubectl logs mongo-controller-citjx
2016-04-12T22:40:42.683+0000 I CONTROL  [initandlisten] MongoDB starting : pid=1 port=27017 dbpath=/data/db 64-bit host=mongo-controller-citjx
2016-04-12T22:40:42.687+0000 I CONTROL  [initandlisten] db version v3.2.4
2016-04-12T22:40:42.687+0000 I CONTROL  [initandlisten] git version: e2ee9ffcf9f5a94fad76802e28cc978718bb7a30
2016-04-12T22:40:42.687+0000 I CONTROL  [initandlisten] OpenSSL version: OpenSSL 1.0.1e 11 Feb 2013
2016-04-12T22:40:42.687+0000 I CONTROL  [initandlisten] allocator: tcmalloc
2016-04-12T22:40:42.687+0000 I CONTROL  [initandlisten] modules: none
2016-04-12T22:40:42.687+0000 I CONTROL  [initandlisten] build environment:
2016-04-12T22:40:42.687+0000 I CONTROL  [initandlisten]     distmod: debian71
2016-04-12T22:40:42.687+0000 I CONTROL  [initandlisten]     distarch: x86_64
2016-04-12T22:40:42.687+0000 I CONTROL  [initandlisten]     target_arch: x86_64
2016-04-12T22:40:42.687+0000 I CONTROL  [initandlisten] options: {}
2016-04-12T22:40:42.708+0000 I -        [initandlisten] Detected data files in /data/db created by the 'wiredTiger' storage engine, so setting the active storage engine to 'wiredTiger'.
2016-04-12T22:40:42.709+0000 I STORAGE  [initandlisten] wiredtiger_open config: create,cache_size=1G,session_max=20000,eviction=(threads_max=4),config_base=false,statistics=(fast),log=(enabled=true,archive=true,path=journal,compressor=snappy),file_manager=(close_idle_time=100000),checkpoint=(wait=60,log_size=2GB),statistics_log=(wait=0),
2016-04-12T22:40:43.605+0000 I CONTROL  [initandlisten]
2016-04-12T22:40:43.605+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/enabled is 'always'.
2016-04-12T22:40:43.605+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-04-12T22:40:43.606+0000 I CONTROL  [initandlisten]
2016-04-12T22:40:43.606+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/defrag is 'always'.
2016-04-12T22:40:43.606+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-04-12T22:40:43.606+0000 I CONTROL  [initandlisten]
2016-04-12T22:40:43.619+0000 I FTDC     [initandlisten] Initializing full-time diagnostic data capture with directory '/data/db/diagnostic.data'
2016-04-12T22:40:43.621+0000 I NETWORK  [HostnameCanonicalizationWorker] Starting hostname canonicalization worker
2016-04-12T22:40:43.627+0000 I NETWORK  [initandlisten] waiting for connections on port 27017
ubuntu@juju-openstack-machine-5:~$
```
**Configuration file**:
```
Last login: Tue Apr 12 22:48:50 2016 from host-172-17-13-212.openstacklocal
ubuntu@juju-openstack-machine-5:~$ docker ps | grep mongo
ba531a809d8a        mongo                                       "/entrypoint.sh mongo"   24 minutes ago      Up 24 minutes                                  k8s mongo.a52a19e0_mongo-controller-citjx_default_23ccd7a2-00ff-11e6-99af-fa163e696631_0f56414e
d7b3cc86285c        gcr.io/google_containers/pause:0.8.0        "/pause"                 24 minutes ago      Up 24 minutes       0.0.0.0:27017->27017/tcp   k8s_POD.9de0045b_mongo-controller-citjx_default_23ccd7a2-00ff-11e6-99af-fa163e696631_c4e4f715
ubuntu@juju-openstack-machine-5:~$ docker exec -it ba531a809d8a bash
root@mongo-controller-citjx:/# cd /etc
root@mongo-controller-citjx:/etc# more mongod.conf.orig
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
root@mongo-controller-citjx:/etc#
```
