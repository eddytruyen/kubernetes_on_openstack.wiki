flavor c2m2

Configuration of mongodb

Configuration of replication set

```
rs.initiate({
     "_id" : "rs0",
     "version" : 1,
     "members" : [
          {
               "_id" : 0,
               "host" : "172.17.13.46:30155",
               "priority" : 1,
               "arbiterOnly" : false,
               "buildIndexes" : true,
               "hidden" : false,
               "slaveDelay" : NumberLong(0),
               "votes" : 1
          },
          {
               "_id" : 1,
               "host" : "172.17.13.44:30839",
               "priority" : 1,
               "arbiterOnly" : false,
               "buildIndexes" : true,
               "hidden" : false,
               "slaveDelay" : NumberLong(0),
               "votes" : 1

          },
          {
               "_id" : 2,
               "host" : "172.17.13.45:31954",
               "priority" : 1,
               "arbiterOnly" : false,
               "buildIndexes" : true,
               "hidden" : false,
               "slaveDelay" : NumberLong(0),
               "votes" : 1
          }
     ],
     "settings" : {
              "chainingAllowed" : true,
              "heartbeatIntervalMillis" : 2000,
              "heartbeatTimeoutSecs" : 10,
              "electionTimeoutMillis" : 10000
        }

});
```

Replication set via container port (27017)

```
INFO: Opened connection [connectionId{localValue:2, serverValue:19}] to kube-worker-3:27017
May 13, 2016 10:32:10 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Closed connection [connectionId{localValue:2, serverValue:19}] to kube-worker-3:27017 because the pool has been closed.
[OVERALL], RunTime(ms), 87337.0
[OVERALL], Throughput(ops/sec), 1144.9900958356711
[TOTAL_GCS_PS_Scavenge], Count, 48.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 151.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.17289350447118632
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 48.0
[TOTAL_GC_TIME], Time(ms), 151.0
[TOTAL_GC_TIME_%], Time(%), 0.17289350447118632
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 9068.0
[CLEANUP], MinLatency(us), 9064.0
[CLEANUP], MaxLatency(us), 9071.0
[CLEANUP], 95thPercentileLatency(us), 9071.0
[CLEANUP], 99thPercentileLatency(us), 9071.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 858.28265
[INSERT], MinLatency(us), 417.0
[INSERT], MaxLatency(us), 788479.0
[INSERT], 95thPercentileLatency(us), 1137.0
[INSERT], 99thPercentileLatency(us), 1879.0
[INSERT], Return=OK, 100000
``` 

Replication set via Node port

```
INFO: Opened connection [connectionId{localValue:2, serverValue:21}] to kube-worker-1:30155
May 13, 2016 10:45:27 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Closed connection [connectionId{localValue:2, serverValue:21}] to kube-worker-1:30155 because the pool has been closed.
[OVERALL], RunTime(ms), 150548.0
[OVERALL], Throughput(ops/sec), 664.2399766187528
[TOTAL_GCS_PS_Scavenge], Count, 48.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 158.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.10494991630576295
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 48.0
[TOTAL_GC_TIME], Time(ms), 158.0
[TOTAL_GC_TIME_%], Time(%), 0.10494991630576295
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 10940.0
[CLEANUP], MinLatency(us), 10936.0
[CLEANUP], MaxLatency(us), 10943.0
[CLEANUP], 95thPercentileLatency(us), 10943.0
[CLEANUP], 99thPercentileLatency(us), 10943.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 1491.43487
[INSERT], MinLatency(us), 749.0
[INSERT], MaxLatency(us), 230655.0
[INSERT], 95thPercentileLatency(us), 2331.0
[INSERT], 99thPercentileLatency(us), 4099.0
[INSERT], Return=OK, 100000
```
Replication set via POD IPs

```
[OVERALL], RunTime(ms), 157311.0
[OVERALL], Throughput(ops/sec), 635.6834550667149
[TOTAL_GCS_PS_Scavenge], Count, 49.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 170.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.10806618736134155
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 49.0
[TOTAL_GC_TIME], Time(ms), 170.0
[TOTAL_GC_TIME_%], Time(%), 0.10806618736134155
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 9228.0
[CLEANUP], MinLatency(us), 9224.0
[CLEANUP], MaxLatency(us), 9231.0
[CLEANUP], 95thPercentileLatency(us), 9231.0
[CLEANUP], 99thPercentileLatency(us), 9231.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 1558.67683
[INSERT], MinLatency(us), 809.0
[INSERT], MaxLatency(us), 261503.0
[INSERT], 95thPercentileLatency(us), 2473.0
[INSERT], 99thPercentileLatency(us), 4487.0
[INSERT], Return=OK, 100000
```
```
ubuntu@ycsb-2:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://kube-worker-2/ycsb
[WARN]  Running against a source checkout. In order to get our runtime dependencies we'll have to invoke Maven. Depending on the state of your system, this may take ~30-45 seconds
[DEBUG]  Running 'mvn -pl com.yahoo.ycsb:mongodb-binding -am package -DskipTests dependency:build-classpath -DincludeScope=compile -Dmdep.outputFilterFile=true'
java -cp /home/ubuntu/YCSB/mongodb/conf:/home/ubuntu/YCSB/mongodb/target/mongodb-binding-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/com/allanbank/mongodb-async-driver/2.0.1/mongodb-async-driver-2.0.1.jar:/home/ubuntu/.m2/repository/org/apache/htrace/htrace-core4/4.1.0-incubating/htrace-core4-4.1.0-incubating.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-core-asl/1.9.4/jackson-core-asl-1.9.4.jar:/home/ubuntu/.m2/repository/org/hdrhistogram/HdrHistogram/2.1.4/HdrHistogram-2.1.4.jar:/home/ubuntu/YCSB/core/target/core-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/org/mongodb/mongo-java-driver/3.0.3/mongo-java-driver-3.0.3.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-mapper-asl/1.9.4/jackson-mapper-asl-1.9.4.jar com.yahoo.ycsb.Client -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://kube-worker-2/ycsb -load
YCSB Client 0.9.0-SNAPSHOT
Command line: -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://kube-worker-2/ycsb -load
Loading workload...
Starting test.
May 19, 2016 12:19:23 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: Cluster created with settings {hosts=[kube-worker-2:27017], mode=SINGLE, requiredClusterType=UNKNOWN, serverSelectionTimeout='30000 ms', maxWaitQueueSize=500}
mongo client connection created with mongodb://kube-worker-2/ycsb
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
May 19, 2016 12:19:23 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: No server chosen by PrimaryServerSelector from cluster description ClusterDescription{type=UNKNOWN, connectionMode=SINGLE, all=[ServerDescription{address=kube-worker-2:27017, type=UNKNOWN, state=CONNECTING}]}. Waiting for 30000 ms before timing out
May 19, 2016 12:19:23 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:1, serverValue:23}] to kube-worker-2:27017
May 19, 2016 12:19:23 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: Monitor thread successfully connected to server with description ServerDescription{address=kube-worker-2:27017, type=REPLICA_SET_PRIMARY, state=CONNECTED, ok=true, version=ServerVersion{versionList=[3, 2, 4]}, minWireVersion=0, maxWireVersion=4, electionId=7fffffff0000000000000001, maxDocumentSize=16777216, roundTripTimeNanos=2812633, setName='rs0', canonicalAddress=172.17.13.44:27017, hosts=[172.17.13.45:27017, 172.17.13.44:27017, 172.17.13.46:27017], passives=[], arbiters=[], primary='172.17.13.44:27017', tagSet=TagSet{[]}}
May 19, 2016 12:19:23 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:2, serverValue:24}] to kube-worker-2:27017
^CTraceback (most recent call last):
  File "./bin/ycsb", line 294, in <module>
    sys.exit(main())
  File "./bin/ycsb", line 285, in main
    return subprocess.call(ycsb_command)
  File "/usr/lib/python2.7/subprocess.py", line 522, in call
    return Popen(*popenargs, **kwargs).wait()
  File "/usr/lib/python2.7/subprocess.py", line 1376, in wait
    pid, sts = _eintr_retry_call(os.waitpid, self.pid, 0)
  File "/usr/lib/python2.7/subprocess.py", line 476, in _eintr_retry_call
    return func(*args)
KeyboardInterrupt
ubuntu@ycsb-2:~/YCSB$
ubuntu@ycsb-2:~/YCSB$
ubuntu@ycsb-2:~/YCSB$ mongo -host kube-worker-2                                 MongoDB shell version: 3.2.6
connecting to: kube-worker-2:27017/test
2016-05-19T00:20:25.571+0000 W NETWORK  [thread1] Failed to connect to 172.17.13.44:27017, reason: errno:111 Connection refused
2016-05-19T00:20:25.571+0000 E QUERY    [thread1] Error: couldn't connect to server kube-worker-2:27017, connection attempt failed :
connect@src/mongo/shell/mongo.js:231:14
@(connect):1:6

exception: connect failed
ubuntu@ycsb-2:~/YCSB$ mongo -host kube-worker-3
MongoDB shell version: 3.2.6
connecting to: kube-worker-3:27017/test
Server has startup warnings:
2016-05-19T00:11:58.832+0000 I CONTROL  [initandlisten] ** WARNING: You are running this process as the root user, which is not recommended.
2016-05-19T00:11:58.832+0000 I CONTROL  [initandlisten]
2016-05-19T00:11:58.832+0000 I CONTROL  [initandlisten]
2016-05-19T00:11:58.832+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/enabled is 'always'.
2016-05-19T00:11:58.832+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-19T00:11:58.832+0000 I CONTROL  [initandlisten]
2016-05-19T00:11:58.832+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/defrag is 'always'.
2016-05-19T00:11:58.832+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-19T00:11:58.832+0000 I CONTROL  [initandlisten]
rs0:PRIMARY>
rs0:PRIMARY>
rs0:PRIMARY> exit
bye
ubuntu@ycsb-2:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://kube-worker-3ycsb
[WARN]  Running against a source checkout. In order to get our runtime dependencies we'll have to invoke Maven. Depending on the state of your system, this may take ~30-45 seconds
[DEBUG]  Running 'mvn -pl com.yahoo.ycsb:mongodb-binding -am package -DskipTests dependency:build-classpath -DincludeScope=compile -Dmdep.outputFilterFile=true'
^CTraceback (most recent call last):
  File "./bin/ycsb", line 294, in <module>
    sys.exit(main())
  File "./bin/ycsb", line 267, in main
    maven_says = get_classpath_from_maven(project)
  File "./bin/ycsb", line 202, in get_classpath_from_maven
    "-Dmdep.outputFilterFile=true"])
  File "./bin/ycsb", line 152, in check_output
    output, unused_err = process.communicate()
  File "/usr/lib/python2.7/subprocess.py", line 791, in communicate
    stdout = _eintr_retry_call(self.stdout.read)
  File "/usr/lib/python2.7/subprocess.py", line 476, in _eintr_retry_call
    return func(*args)
KeyboardInterrupt
ubuntu@ycsb-2:~/YCSB$ mongo -host kube-worker-3                                 MongoDB shell version: 3.2.6
connecting to: kube-worker-3:27017/test
Server has startup warnings:
2016-05-19T00:11:58.832+0000 I CONTROL  [initandlisten] ** WARNING: You are running this process as the root user, which is not recommended.
2016-05-19T00:11:58.832+0000 I CONTROL  [initandlisten]
2016-05-19T00:11:58.832+0000 I CONTROL  [initandlisten]
2016-05-19T00:11:58.832+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/enabled is 'always'.
2016-05-19T00:11:58.832+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-19T00:11:58.832+0000 I CONTROL  [initandlisten]
2016-05-19T00:11:58.832+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/defrag is 'always'.
2016-05-19T00:11:58.832+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-19T00:11:58.832+0000 I CONTROL  [initandlisten]
rs0:PRIMARY> show dbs
local  0.113GB
ycsb   0.009GB
rs0:PRIMARY> use ycsb
switched to db ycsb
rs0:PRIMARY> db.dropDatabase()
{ "dropped" : "ycsb", "ok" : 1 }
rs0:PRIMARY> exit
bye
ubuntu@ycsb-2:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://kube-worker-3/ycsb
[WARN]  Running against a source checkout. In order to get our runtime dependencies we'll have to invoke Maven. Depending on the state of your system, this may take ~30-45 seconds
[DEBUG]  Running 'mvn -pl com.yahoo.ycsb:mongodb-binding -am package -DskipTests dependency:build-classpath -DincludeScope=compile -Dmdep.outputFilterFile=true'
java -cp /home/ubuntu/YCSB/mongodb/conf:/home/ubuntu/YCSB/mongodb/target/mongodb-binding-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/com/allanbank/mongodb-async-driver/2.0.1/mongodb-async-driver-2.0.1.jar:/home/ubuntu/.m2/repository/org/apache/htrace/htrace-core4/4.1.0-incubating/htrace-core4-4.1.0-incubating.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-core-asl/1.9.4/jackson-core-asl-1.9.4.jar:/home/ubuntu/.m2/repository/org/hdrhistogram/HdrHistogram/2.1.4/HdrHistogram-2.1.4.jar:/home/ubuntu/YCSB/core/target/core-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/org/mongodb/mongo-java-driver/3.0.3/mongo-java-driver-3.0.3.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-mapper-asl/1.9.4/jackson-mapper-asl-1.9.4.jar com.yahoo.ycsb.Client -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://kube-worker-3/ycsb -load
YCSB Client 0.9.0-SNAPSHOT
Command line: -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://kube-worker-3/ycsb -load
Loading workload...
Starting test.
May 19, 2016 12:23:04 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: Cluster created with settings {hosts=[kube-worker-3:27017], mode=SINGLE, requiredClusterType=UNKNOWN, serverSelectionTimeout='30000 ms', maxWaitQueueSize=500}
mongo client connection created with mongodb://kube-worker-3/ycsb
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
May 19, 2016 12:23:04 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: No server chosen by PrimaryServerSelector from cluster description ClusterDescription{type=UNKNOWN, connectionMode=SINGLE, all=[ServerDescription{address=kube-worker-3:27017, type=UNKNOWN, state=CONNECTING}]}. Waiting for 30000 ms before timing out
May 19, 2016 12:23:04 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:1, serverValue:20}] to kube-worker-3:27017
May 19, 2016 12:23:04 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: Monitor thread successfully connected to server with description ServerDescription{address=kube-worker-3:27017, type=REPLICA_SET_PRIMARY, state=CONNECTED, ok=true, version=ServerVersion{versionList=[3, 2, 4]}, minWireVersion=0, maxWireVersion=4, electionId=7fffffff0000000000000002, maxDocumentSize=16777216, roundTripTimeNanos=2311199, setName='rs0', canonicalAddress=172.17.13.45:27017, hosts=[172.17.13.45:27017, 172.17.13.44:27017, 172.17.13.46:27017], passives=[], arbiters=[], primary='172.17.13.45:27017', tagSet=TagSet{[]}}
May 19, 2016 12:23:04 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:2, serverValue:21}] to kube-worker-3:27017
May 19, 2016 12:24:31 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: Closed connection [connectionId{localValue:2, serverValue:21}] to kube-worker-3:27017 because the pool has been closed.
[OVERALL], RunTime(ms), 87316.0
[OVERALL], Throughput(ops/sec), 1145.265472536534
[TOTAL_GCS_PS_Scavenge], Count, 48.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 147.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.16835402446287048
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 48.0
[TOTAL_GC_TIME], Time(ms), 147.0
[TOTAL_GC_TIME_%], Time(%), 0.16835402446287048
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 10124.0
[CLEANUP], MinLatency(us), 10120.0
[CLEANUP], MaxLatency(us), 10127.0
[CLEANUP], 95thPercentileLatency(us), 10127.0
[CLEANUP], 99thPercentileLatency(us), 10127.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 858.59908
[INSERT], MinLatency(us), 447.0
[INSERT], MaxLatency(us), 3727359.0
[INSERT], 95thPercentileLatency(us), 1187.0
[INSERT], 99thPercentileLatency(us), 1881.0
[INSERT], Return=OK, 100000
ubuntu@ycsb-2:~/YCSB$ mongo -host mongodb-2
MongoDB shell version: 3.2.6
connecting to: mongodb-2:27017/test
Server has startup warnings:
2016-05-14T00:14:42.378+0000 I CONTROL  [initandlisten] ** WARNING: You are running this process as the root user, which is not recommended.
2016-05-14T00:14:42.378+0000 I CONTROL  [initandlisten]
2016-05-14T00:14:42.378+0000 I CONTROL  [initandlisten]
2016-05-14T00:14:42.379+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/enabled is 'always'.
2016-05-14T00:14:42.379+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-14T00:14:42.379+0000 I CONTROL  [initandlisten]
2016-05-14T00:14:42.379+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/defrag is 'always'.
2016-05-14T00:14:42.379+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-14T00:14:42.379+0000 I CONTROL  [initandlisten]
rs0:PRIMARY> show dbs
local  1.880GB
ycsb   0.114GB
rs0:PRIMARY> use ycsb
switched to db ycsb
rs0:PRIMARY> db.dropDatabase()
{ "dropped" : "ycsb", "ok" : 1 }
rs0:PRIMARY> exit
bye
ubuntu@ycsb-2:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://mongodb-2/ycsb
[WARN]  Running against a source checkout. In order to get our runtime dependencies we'll have to invoke Maven. Depending on the state of your system, this may take ~30-45 seconds
[DEBUG]  Running 'mvn -pl com.yahoo.ycsb:mongodb-binding -am package -DskipTests dependency:build-classpath -DincludeScope=compile -Dmdep.outputFilterFile=true'
java -cp /home/ubuntu/YCSB/mongodb/conf:/home/ubuntu/YCSB/mongodb/target/mongodb-binding-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/com/allanbank/mongodb-async-driver/2.0.1/mongodb-async-driver-2.0.1.jar:/home/ubuntu/.m2/repository/org/apache/htrace/htrace-core4/4.1.0-incubating/htrace-core4-4.1.0-incubating.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-core-asl/1.9.4/jackson-core-asl-1.9.4.jar:/home/ubuntu/.m2/repository/org/hdrhistogram/HdrHistogram/2.1.4/HdrHistogram-2.1.4.jar:/home/ubuntu/YCSB/core/target/core-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/org/mongodb/mongo-java-driver/3.0.3/mongo-java-driver-3.0.3.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-mapper-asl/1.9.4/jackson-mapper-asl-1.9.4.jar com.yahoo.ycsb.Client -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://mongodb-2/ycsb -load
YCSB Client 0.9.0-SNAPSHOT
Command line: -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://mongodb-2/ycsb -load
Loading workload...
Starting test.
May 19, 2016 12:25:39 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: Cluster created with settings {hosts=[mongodb-2:27017], mode=SINGLE, requiredClusterType=UNKNOWN, serverSelectionTimeout='30000 ms', maxWaitQueueSize=500}
mongo client connection created with mongodb://mongodb-2/ycsb
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
May 19, 2016 12:25:39 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: No server chosen by PrimaryServerSelector from cluster description ClusterDescription{type=UNKNOWN, connectionMode=SINGLE, all=[ServerDescription{address=mongodb-2:27017, type=UNKNOWN, state=CONNECTING}]}. Waiting for 30000 ms before timing out
May 19, 2016 12:25:39 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:1, serverValue:94}] to mongodb-2:27017
May 19, 2016 12:25:39 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: Monitor thread successfully connected to server with description ServerDescription{address=mongodb-2:27017, type=REPLICA_SET_PRIMARY, state=CONNECTED, ok=true, version=ServerVersion{versionList=[3, 2, 4]}, minWireVersion=0, maxWireVersion=4, electionId=7fffffff000000000000000c, maxDocumentSize=16777216, roundTripTimeNanos=2223219, setName='rs0', canonicalAddress=mongodb-2:27017, hosts=[mongodb-2:27017, mongodb-3:27017, mongodb-1:27017], passives=[], arbiters=[], primary='mongodb-2:27017', tagSet=TagSet{[]}}
May 19, 2016 12:25:39 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:2, serverValue:95}] to mongodb-2:27017
May 19, 2016 12:26:57 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: Closed connection [connectionId{localValue:2, serverValue:95}] to mongodb-2:27017 because the pool has been closed.
[OVERALL], RunTime(ms), 78921.0
[OVERALL], Throughput(ops/sec), 1267.0898746848113
[TOTAL_GCS_PS_Scavenge], Count, 48.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 160.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.20273437994956983
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 48.0
[TOTAL_GC_TIME], Time(ms), 160.0
[TOTAL_GC_TIME_%], Time(%), 0.20273437994956983
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 9196.0
[CLEANUP], MinLatency(us), 9192.0
[CLEANUP], MaxLatency(us), 9199.0
[CLEANUP], 95thPercentileLatency(us), 9199.0
[CLEANUP], 99thPercentileLatency(us), 9199.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 774.97134
[INSERT], MinLatency(us), 412.0
[INSERT], MaxLatency(us), 1495039.0
[INSERT], 95thPercentileLatency(us), 1091.0
[INSERT], 99thPercentileLatency(us), 1836.0
[INSERT], Return=OK, 100000
ubuntu@ycsb-2:~/YCSB$ ^C
ubuntu@ycsb-2:~/YCSB$ mongo -host docker-worker-2
MongoDB shell version: 3.2.6
connecting to: docker-worker-2:27017/test
Server has startup warnings:
2016-05-15T00:04:37.472+0000 I CONTROL  [initandlisten]
2016-05-15T00:04:37.472+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/enabled is 'always'.
2016-05-15T00:04:37.472+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-15T00:04:37.472+0000 I CONTROL  [initandlisten]
2016-05-15T00:04:37.472+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/defrag is 'always'.
2016-05-15T00:04:37.472+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-15T00:04:37.472+0000 I CONTROL  [initandlisten]
rs0:PRIMARY> show dbs
local  1.042GB
ycsb   0.116GB
rs0:PRIMARY> use ycsb
switched to db ycsb
rs0:PRIMARY> db.dropDatabase()
{ "dropped" : "ycsb", "ok" : 1 }
rs0:PRIMARY> exit
bye
ubuntu@ycsb-2:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://docker-worker-2/ycsb
[WARN]  Running against a source checkout. In order to get our runtime dependencies we'll have to invoke Maven. Depending on the state of your system, this may take ~30-45 seconds
[DEBUG]  Running 'mvn -pl com.yahoo.ycsb:mongodb-binding -am package -DskipTests dependency:build-classpath -DincludeScope=compile -Dmdep.outputFilterFile=true'
java -cp /home/ubuntu/YCSB/mongodb/conf:/home/ubuntu/YCSB/mongodb/target/mongodb-binding-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/com/allanbank/mongodb-async-driver/2.0.1/mongodb-async-driver-2.0.1.jar:/home/ubuntu/.m2/repository/org/apache/htrace/htrace-core4/4.1.0-incubating/htrace-core4-4.1.0-incubating.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-core-asl/1.9.4/jackson-core-asl-1.9.4.jar:/home/ubuntu/.m2/repository/org/hdrhistogram/HdrHistogram/2.1.4/HdrHistogram-2.1.4.jar:/home/ubuntu/YCSB/core/target/core-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/org/mongodb/mongo-java-driver/3.0.3/mongo-java-driver-3.0.3.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-mapper-asl/1.9.4/jackson-mapper-asl-1.9.4.jar com.yahoo.ycsb.Client -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://docker-worker-2/ycsb -load
YCSB Client 0.9.0-SNAPSHOT
Command line: -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://docker-worker-2/ycsb -load
Loading workload...
Starting test.
May 19, 2016 12:47:17 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: Cluster created with settings {hosts=[docker-worker-2:27017], mode=SINGLE, requiredClusterType=UNKNOWN, serverSelectionTimeout='30000 ms', maxWaitQueueSize=500}
mongo client connection created with mongodb://docker-worker-2/ycsb
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
May 19, 2016 12:47:17 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: No server chosen by PrimaryServerSelector from cluster description ClusterDescription{type=UNKNOWN, connectionMode=SINGLE, all=[ServerDescription{address=docker-worker-2:27017, type=UNKNOWN, state=CONNECTING}]}. Waiting for 30000 ms before timing out
May 19, 2016 12:47:17 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:1, serverValue:57}] to docker-worker-2:27017
May 19, 2016 12:47:17 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: Monitor thread successfully connected to server with description ServerDescription{address=docker-worker-2:27017, type=REPLICA_SET_PRIMARY, state=CONNECTED, ok=true, version=ServerVersion{versionList=[3, 2, 4]}, minWireVersion=0, maxWireVersion=4, electionId=7fffffff0000000000000006, maxDocumentSize=16777216, roundTripTimeNanos=2238457, setName='rs0', canonicalAddress=172.17.13.50:27017, hosts=[172.17.13.49:27017, 172.17.13.51:27017, 172.17.13.50:27017], passives=[], arbiters=[], primary='172.17.13.50:27017', tagSet=TagSet{[]}}
May 19, 2016 12:47:17 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:2, serverValue:58}] to docker-worker-2:27017
May 19, 2016 12:48:43 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: Closed connection [connectionId{localValue:2, serverValue:58}] to docker-worker-2:27017 because the pool has been closed.
[OVERALL], RunTime(ms), 86178.0
[OVERALL], Throughput(ops/sec), 1160.38896238019
[TOTAL_GCS_PS_Scavenge], Count, 49.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 139.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.16129406577084637
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 49.0
[TOTAL_GC_TIME], Time(ms), 139.0
[TOTAL_GC_TIME_%], Time(%), 0.16129406577084637
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 9268.0
[CLEANUP], MinLatency(us), 9264.0
[CLEANUP], MaxLatency(us), 9271.0
[CLEANUP], 95thPercentileLatency(us), 9271.0
[CLEANUP], 99thPercentileLatency(us), 9271.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 848.05981
[INSERT], MinLatency(us), 451.0
[INSERT], MaxLatency(us), 293631.0
[INSERT], 95thPercentileLatency(us), 1164.0
[INSERT], 99thPercentileLatency(us), 1981.0
[INSERT], Return=OK, 100000

ubuntu@ycsb-2:~$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://mongodb-docker-1/ycsb
-bash: ./bin/ycsb: No such file or directory
ubuntu@ycsb-2:~$ cd YCSB/
ubuntu@ycsb-2:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://mongodb-docker-1/ycsb
[WARN]  Running against a source checkout. In order to get our runtime dependencies we'll have to invoke Maven. Depending on the state of your system, this may take ~30-45 seconds
[DEBUG]  Running 'mvn -pl com.yahoo.ycsb:mongodb-binding -am package -DskipTests dependency:build-classpath -DincludeScope=compile -Dmdep.outputFilterFile=true'
java -cp /home/ubuntu/YCSB/mongodb/conf:/home/ubuntu/YCSB/mongodb/target/mongodb-binding-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/com/allanbank/mongodb-async-driver/2.0.1/mongodb-async-driver-2.0.1.jar:/home/ubuntu/.m2/repository/org/apache/htrace/htrace-core4/4.1.0-incubating/htrace-core4-4.1.0-incubating.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-core-asl/1.9.4/jackson-core-asl-1.9.4.jar:/home/ubuntu/.m2/repository/org/hdrhistogram/HdrHistogram/2.1.4/HdrHistogram-2.1.4.jar:/home/ubuntu/YCSB/core/target/core-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/org/mongodb/mongo-java-driver/3.0.3/mongo-java-driver-3.0.3.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-mapper-asl/1.9.4/jackson-mapper-asl-1.9.4.jar com.yahoo.ycsb.Client -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://mongodb-docker-1/ycsb -load
YCSB Client 0.9.0-SNAPSHOT
Command line: -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://mongodb-docker-1/ycsb -load
Loading workload...
Starting test.
May 19, 2016 12:53:57 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: Cluster created with settings {hosts=[mongodb-docker-1:27017], mode=SINGLE, requiredClusterType=UNKNOWN, serverSelectionTimeout='30000 ms', maxWaitQueueSize=500}
mongo client connection created with mongodb://mongodb-docker-1/ycsb
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
May 19, 2016 12:53:57 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: No server chosen by PrimaryServerSelector from cluster description ClusterDescription{type=UNKNOWN, connectionMode=SINGLE, all=[ServerDescription{address=mongodb-docker-1:27017, type=UNKNOWN, state=CONNECTING}]}. Waiting for 30000 ms before timing out
May 19, 2016 12:53:57 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:1, serverValue:46}] to mongodb-docker-1:27017
May 19, 2016 12:53:57 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: Monitor thread successfully connected to server with description ServerDescription{address=mongodb-docker-1:27017, type=REPLICA_SET_PRIMARY, state=CONNECTED, ok=true, version=ServerVersion{versionList=[3, 2, 4]}, minWireVersion=0, maxWireVersion=4, electionId=7fffffff0000000000000008, maxDocumentSize=16777216, roundTripTimeNanos=2291943, setName='rs0', canonicalAddress=172.17.13.122:27017, hosts=[172.17.13.123:27017, 172.17.13.11:27017, 172.17.13.122:27017], passives=[], arbiters=[], primary='172.17.13.122:27017', tagSet=TagSet{[]}}
May 19, 2016 12:53:57 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:2, serverValue:47}] to mongodb-docker-1:27017
May 19, 2016 12:55:20 AM com.mongodb.diagnostics.logging.JULLogger log
INFO: Closed connection [connectionId{localValue:2, serverValue:47}] to mongodb-docker-1:27017 because the pool has been closed.
[OVERALL], RunTime(ms), 83384.0
[OVERALL], Throughput(ops/sec), 1199.2708433272571
[TOTAL_GCS_PS_Scavenge], Count, 48.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 139.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.16669864722248873
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 48.0
[TOTAL_GC_TIME], Time(ms), 139.0
[TOTAL_GC_TIME_%], Time(%), 0.16669864722248873
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 9852.0
[CLEANUP], MinLatency(us), 9848.0
[CLEANUP], MaxLatency(us), 9855.0
[CLEANUP], 95thPercentileLatency(us), 9855.0
[CLEANUP], 99thPercentileLatency(us), 9855.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 820.15572
[INSERT], MinLatency(us), 424.0
[INSERT], MaxLatency(us), 262911.0
[INSERT], 95thPercentileLatency(us), 1141.0
[INSERT], 99thPercentileLatency(us), 1810.0
[INSERT], Return=OK, 100000
ubuntu@ycsb-2:~/YCSB$


```


```
ck for latency are: []
May 18, 2016 9:03:14 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: No server chosen by PrimaryServerSelector from cluster description ClusterDescription{type=UNKNOWN, connectionMode=SINGLE, all=[ServerDescription{address=mongodb-2:27017, type=UNKNOWN, state=CONNECTING}]}. Waiting for 30000 ms before timing out
May 18, 2016 9:03:14 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:1, serverValue:60}] to mongodb-2:27017
May 18, 2016 9:03:14 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Monitor thread successfully connected to server with description ServerDescription{address=mongodb-2:27017, type=REPLICA_SET_PRIMARY, state=CONNECTED, ok=true, version=ServerVersion{versionList=[3, 2, 4]}, minWireVersion=0, maxWireVersion=4, electionId=7fffffff000000000000000c, maxDocumentSize=16777216, roundTripTimeNanos=2091229, setName='rs0', canonicalAddress=mongodb-2:27017, hosts=[mongodb-2:27017, mongodb-3:27017, mongodb-1:27017], passives=[], arbiters=[], primary='mongodb-2:27017', tagSet=TagSet{[]}}
May 18, 2016 9:03:14 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:2, serverValue:61}] to mongodb-2:27017
May 18, 2016 9:06:38 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Closed connection [connectionId{localValue:2, serverValue:61}] to mongodb-2:27017 because the pool has been closed.
[OVERALL], RunTime(ms), 204870.0
[OVERALL], Throughput(ops/sec), 488.11441401864596
[TOTAL_GCS_PS_Scavenge], Count, 49.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 172.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.08395567921120711
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 49.0
[TOTAL_GC_TIME], Time(ms), 172.0
[TOTAL_GC_TIME_%], Time(%), 0.08395567921120711
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 10852.0
[CLEANUP], MinLatency(us), 10848.0
[CLEANUP], MaxLatency(us), 10855.0
[CLEANUP], 95thPercentileLatency(us), 10855.0
[CLEANUP], 99thPercentileLatency(us), 10855.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 2030.99431
[INSERT], MinLatency(us), 412.0
[INSERT], MaxLatency(us), 5439487.0
[INSERT], 95thPercentileLatency(us), 2589.0
[INSERT], 99thPercentileLatency(us), 25679.0
[INSERT], Return=OK, 100000
ubuntu@ycsb-2:~/YCSB$ cd YCSB/
-bash: cd: YCSB/: No such file or directory
ubuntu@ycsb-2:~/YCSB$ mongo -host mongodb-2                                     MongoDB shell version: 3.2.6
connecting to: mongodb-2:27017/test
Server has startup warnings:
2016-05-14T00:14:42.378+0000 I CONTROL  [initandlisten] ** WARNING: You are running this process as the root user, which is not recommended.
2016-05-14T00:14:42.378+0000 I CONTROL  [initandlisten]
2016-05-14T00:14:42.378+0000 I CONTROL  [initandlisten]
2016-05-14T00:14:42.379+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/enabled is 'always'.
2016-05-14T00:14:42.379+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-14T00:14:42.379+0000 I CONTROL  [initandlisten]
2016-05-14T00:14:42.379+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/defrag is 'always'.
2016-05-14T00:14:42.379+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-14T00:14:42.379+0000 I CONTROL  [initandlisten]
rs0:PRIMARY> use ycsb
switched to db ycsb
rs0:PRIMARY> db.dropDatabase()
{ "dropped" : "ycsb", "ok" : 1 }
rs0:PRIMARY> exit
bye
ubuntu@ycsb-2:~/YCSB$ mongo -host mongodb-2
MongoDB shell version: 3.2.6
connecting to: mongodb-2:27017/test
Server has startup warnings:
2016-05-14T00:14:42.378+0000 I CONTROL  [initandlisten] ** WARNING: You are running this process as the root user, which is not recommended.
2016-05-14T00:14:42.378+0000 I CONTROL  [initandlisten]
2016-05-14T00:14:42.378+0000 I CONTROL  [initandlisten]
2016-05-14T00:14:42.379+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/enabled is 'always'.
2016-05-14T00:14:42.379+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-14T00:14:42.379+0000 I CONTROL  [initandlisten]
2016-05-14T00:14:42.379+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/defrag is 'always'.
2016-05-14T00:14:42.379+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-14T00:14:42.379+0000 I CONTROL  [initandlisten]
rs0:PRIMARY> exit
bye
ubuntu@ycsb-2:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://mongodb-2/ycsb
[WARN]  Running against a source checkout. In order to get our runtime dependencies we'll have to invoke Maven. Depending on the state of your system, this may take ~30-45 seconds
[DEBUG]  Running 'mvn -pl com.yahoo.ycsb:mongodb-binding -am package -DskipTests dependency:build-classpath -DincludeScope=compile -Dmdep.outputFilterFile=true'
java -cp /home/ubuntu/YCSB/mongodb/conf:/home/ubuntu/YCSB/mongodb/target/mongodb-binding-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/com/allanbank/mongodb-async-driver/2.0.1/mongodb-async-driver-2.0.1.jar:/home/ubuntu/.m2/repository/org/apache/htrace/htrace-core4/4.1.0-incubating/htrace-core4-4.1.0-incubating.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-core-asl/1.9.4/jackson-core-asl-1.9.4.jar:/home/ubuntu/.m2/repository/org/hdrhistogram/HdrHistogram/2.1.4/HdrHistogram-2.1.4.jar:/home/ubuntu/YCSB/core/target/core-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/org/mongodb/mongo-java-driver/3.0.3/mongo-java-driver-3.0.3.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-mapper-asl/1.9.4/jackson-mapper-asl-1.9.4.jar com.yahoo.ycsb.Client -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://mongodb-2/ycsb -load
YCSB Client 0.9.0-SNAPSHOT
Command line: -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://mongodb-2/ycsb -load
Loading workload...
Starting test.
May 18, 2016 9:07:51 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Cluster created with settings {hosts=[mongodb-2:27017], mode=SINGLE, requiredClusterType=UNKNOWN, serverSelectionTimeout='30000 ms', maxWaitQueueSize=500}
mongo client connection created with mongodb://mongodb-2/ycsb
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
May 18, 2016 9:07:51 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: No server chosen by PrimaryServerSelector from cluster description ClusterDescription{type=UNKNOWN, connectionMode=SINGLE, all=[ServerDescription{address=mongodb-2:27017, type=UNKNOWN, state=CONNECTING}]}. Waiting for 30000 ms before timing out
May 18, 2016 9:07:51 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:1, serverValue:68}] to mongodb-2:27017
May 18, 2016 9:07:51 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Monitor thread successfully connected to server with description ServerDescription{address=mongodb-2:27017, type=REPLICA_SET_PRIMARY, state=CONNECTED, ok=true, version=ServerVersion{versionList=[3, 2, 4]}, minWireVersion=0, maxWireVersion=4, electionId=7fffffff000000000000000c, maxDocumentSize=16777216, roundTripTimeNanos=2447782, setName='rs0', canonicalAddress=mongodb-2:27017, hosts=[mongodb-2:27017, mongodb-3:27017, mongodb-1:27017], passives=[], arbiters=[], primary='mongodb-2:27017', tagSet=TagSet{[]}}
May 18, 2016 9:07:51 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:2, serverValue:69}] to mongodb-2:27017
May 18, 2016 9:09:24 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Closed connection [connectionId{localValue:2, serverValue:69}] to mongodb-2:27017 because the pool has been closed.
[OVERALL], RunTime(ms), 93881.0
[OVERALL], Throughput(ops/sec), 1065.1782575814063
[TOTAL_GCS_PS_Scavenge], Count, 48.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 147.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.15658120386446672
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 48.0
[TOTAL_GC_TIME], Time(ms), 147.0
[TOTAL_GC_TIME_%], Time(%), 0.15658120386446672
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 10052.0
[CLEANUP], MinLatency(us), 10048.0
[CLEANUP], MaxLatency(us), 10055.0
[CLEANUP], 95thPercentileLatency(us), 10055.0
[CLEANUP], 99thPercentileLatency(us), 10055.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 923.36144
[INSERT], MinLatency(us), 377.0
[INSERT], MaxLatency(us), 3762175.0
[INSERT], 95thPercentileLatency(us), 1102.0
[INSERT], 99thPercentileLatency(us), 2213.0
[INSERT], Return=OK, 100000
ubuntu@ycsb-2:~/YCSB$ mongo -host mongodb-2                                     MongoDB shell version: 3.2.6
connecting to: mongodb-2:27017/test
Server has startup warnings:
2016-05-14T00:14:42.378+0000 I CONTROL  [initandlisten] ** WARNING: You are running this process as the root user, which is not recommended.
2016-05-14T00:14:42.378+0000 I CONTROL  [initandlisten]
2016-05-14T00:14:42.378+0000 I CONTROL  [initandlisten]
2016-05-14T00:14:42.379+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/enabled is 'always'.
2016-05-14T00:14:42.379+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-14T00:14:42.379+0000 I CONTROL  [initandlisten]
2016-05-14T00:14:42.379+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/defrag is 'always'.
2016-05-14T00:14:42.379+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-14T00:14:42.379+0000 I CONTROL  [initandlisten]
rs0:PRIMARY> use ycsb
switched to db ycsb
rs0:PRIMARY> db.dropDatabase()
{ "dropped" : "ycsb", "ok" : 1 }
rs0:PRIMARY> exit
bye
ubuntu@ycsb-2:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://mongodb-2/ycsb
[WARN]  Running against a source checkout. In order to get our runtime dependencies we'll have to invoke Maven. Depending on the state of your system, this may take ~30-45 seconds
[DEBUG]  Running 'mvn -pl com.yahoo.ycsb:mongodb-binding -am package -DskipTests dependency:build-classpath -DincludeScope=compile -Dmdep.outputFilterFile=true'
java -cp /home/ubuntu/YCSB/mongodb/conf:/home/ubuntu/YCSB/mongodb/target/mongodb-binding-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/com/allanbank/mongodb-async-driver/2.0.1/mongodb-async-driver-2.0.1.jar:/home/ubuntu/.m2/repository/org/apache/htrace/htrace-core4/4.1.0-incubating/htrace-core4-4.1.0-incubating.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-core-asl/1.9.4/jackson-core-asl-1.9.4.jar:/home/ubuntu/.m2/repository/org/hdrhistogram/HdrHistogram/2.1.4/HdrHistogram-2.1.4.jar:/home/ubuntu/YCSB/core/target/core-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/org/mongodb/mongo-java-driver/3.0.3/mongo-java-driver-3.0.3.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-mapper-asl/1.9.4/jackson-mapper-asl-1.9.4.jar com.yahoo.ycsb.Client -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://mongodb-2/ycsb -load
YCSB Client 0.9.0-SNAPSHOT
Command line: -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://mongodb-2/ycsb -load
Loading workload...
Starting test.
May 18, 2016 9:12:36 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Cluster created with settings {hosts=[mongodb-2:27017], mode=SINGLE, requiredClusterType=UNKNOWN, serverSelectionTimeout='30000 ms', maxWaitQueueSize=500}
mongo client connection created with mongodb://mongodb-2/ycsb
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
May 18, 2016 9:12:36 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: No server chosen by PrimaryServerSelector from cluster description ClusterDescription{type=UNKNOWN, connectionMode=SINGLE, all=[ServerDescription{address=mongodb-2:27017, type=UNKNOWN, state=CONNECTING}]}. Waiting for 30000 ms before timing out
May 18, 2016 9:12:36 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:1, serverValue:71}] to mongodb-2:27017
May 18, 2016 9:12:36 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Monitor thread successfully connected to server with description ServerDescription{address=mongodb-2:27017, type=REPLICA_SET_PRIMARY, state=CONNECTED, ok=true, version=ServerVersion{versionList=[3, 2, 4]}, minWireVersion=0, maxWireVersion=4, electionId=7fffffff000000000000000c, maxDocumentSize=16777216, roundTripTimeNanos=2506770, setName='rs0', canonicalAddress=mongodb-2:27017, hosts=[mongodb-2:27017, mongodb-3:27017, mongodb-1:27017], passives=[], arbiters=[], primary='mongodb-2:27017', tagSet=TagSet{[]}}
May 18, 2016 9:12:36 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:2, serverValue:72}] to mongodb-2:27017
May 18, 2016 9:13:52 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Closed connection [connectionId{localValue:2, serverValue:72}] to mongodb-2:27017 because the pool has been closed.
[OVERALL], RunTime(ms), 76026.0
[OVERALL], Throughput(ops/sec), 1315.3394891221424
[TOTAL_GCS_PS_Scavenge], Count, 48.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 174.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.2288690711072528
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 48.0
[TOTAL_GC_TIME], Time(ms), 174.0
[TOTAL_GC_TIME_%], Time(%), 0.2288690711072528
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 9236.0
[CLEANUP], MinLatency(us), 9232.0
[CLEANUP], MaxLatency(us), 9239.0
[CLEANUP], 95thPercentileLatency(us), 9239.0
[CLEANUP], 99thPercentileLatency(us), 9239.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 746.74621
[INSERT], MinLatency(us), 387.0
[INSERT], MaxLatency(us), 353023.0
[INSERT], 95thPercentileLatency(us), 1070.0
[INSERT], 99thPercentileLatency(us), 1706.0
[INSERT], Return=OK, 100000
ubuntu@ycsb-2:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://mongodb-2/ycsb
[WARN]  Running against a source checkout. In order to get our runtime dependencies we'll have to invoke Maven. Depending on the state of your system, this may take ~30-45 seconds
[DEBUG]  Running 'mvn -pl com.yahoo.ycsb:mongodb-binding -am package -DskipTests dependency:build-classpath -DincludeScope=compile -Dmdep.outputFilterFile=true'
^CTraceback (most recent call last):
  File "./bin/ycsb", line 294, in <module>
    sys.exit(main())
  File "./bin/ycsb", line 267, in main
    maven_says = get_classpath_from_maven(project)
  File "./bin/ycsb", line 202, in get_classpath_from_maven
    "-Dmdep.outputFilterFile=true"])
  File "./bin/ycsb", line 152, in check_output
    output, unused_err = process.communicate()
  File "/usr/lib/python2.7/subprocess.py", line 791, in communicate
    stdout = _eintr_retry_call(self.stdout.read)
  File "/usr/lib/python2.7/subprocess.py", line 476, in _eintr_retry_call
    return func(*args)
KeyboardInterrupt
ubuntu@ycsb-2:~/YCSB$ mongo -host mongodb-2                                     MongoDB shell version: 3.2.6
connecting to: mongodb-2:27017/test
Server has startup warnings:
2016-05-14T00:14:42.378+0000 I CONTROL  [initandlisten] ** WARNING: You are running this process as the root user, which is not recommended.
2016-05-14T00:14:42.378+0000 I CONTROL  [initandlisten]
2016-05-14T00:14:42.378+0000 I CONTROL  [initandlisten]
2016-05-14T00:14:42.379+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/enabled is 'always'.
2016-05-14T00:14:42.379+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-14T00:14:42.379+0000 I CONTROL  [initandlisten]
2016-05-14T00:14:42.379+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/defrag is 'always'.
2016-05-14T00:14:42.379+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-14T00:14:42.379+0000 I CONTROL  [initandlisten]
rs0:PRIMARY> use ycsb
switched to db ycsb
rs0:PRIMARY> db.dropDatabase()
{ "dropped" : "ycsb", "ok" : 1 }
rs0:PRIMARY> exit
bye
ubuntu@ycsb-2:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://mongodb-2/ycsb
[WARN]  Running against a source checkout. In order to get our runtime dependencies we'll have to invoke Maven. Depending on the state of your system, this may take ~30-45 seconds
[DEBUG]  Running 'mvn -pl com.yahoo.ycsb:mongodb-binding -am package -DskipTests dependency:build-classpath -DincludeScope=compile -Dmdep.outputFilterFile=true'
java -cp /home/ubuntu/YCSB/mongodb/conf:/home/ubuntu/YCSB/mongodb/target/mongodb-binding-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/com/allanbank/mongodb-async-driver/2.0.1/mongodb-async-driver-2.0.1.jar:/home/ubuntu/.m2/repository/org/apache/htrace/htrace-core4/4.1.0-incubating/htrace-core4-4.1.0-incubating.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-core-asl/1.9.4/jackson-core-asl-1.9.4.jar:/home/ubuntu/.m2/repository/org/hdrhistogram/HdrHistogram/2.1.4/HdrHistogram-2.1.4.jar:/home/ubuntu/YCSB/core/target/core-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/org/mongodb/mongo-java-driver/3.0.3/mongo-java-driver-3.0.3.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-mapper-asl/1.9.4/jackson-mapper-asl-1.9.4.jar com.yahoo.ycsb.Client -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://mongodb-2/ycsb -load
YCSB Client 0.9.0-SNAPSHOT
Command line: -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://mongodb-2/ycsb -load
Loading workload...
Starting test.
May 18, 2016 9:16:02 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Cluster created with settings {hosts=[mongodb-2:27017], mode=SINGLE, requiredClusterType=UNKNOWN, serverSelectionTimeout='30000 ms', maxWaitQueueSize=500}
mongo client connection created with mongodb://mongodb-2/ycsb
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
May 18, 2016 9:16:02 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: No server chosen by PrimaryServerSelector from cluster description ClusterDescription{type=UNKNOWN, connectionMode=SINGLE, all=[ServerDescription{address=mongodb-2:27017, type=UNKNOWN, state=CONNECTING}]}. Waiting for 30000 ms before timing out
May 18, 2016 9:16:02 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:1, serverValue:74}] to mongodb-2:27017
May 18, 2016 9:16:02 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Monitor thread successfully connected to server with description ServerDescription{address=mongodb-2:27017, type=REPLICA_SET_PRIMARY, state=CONNECTED, ok=true, version=ServerVersion{versionList=[3, 2, 4]}, minWireVersion=0, maxWireVersion=4, electionId=7fffffff000000000000000c, maxDocumentSize=16777216, roundTripTimeNanos=2462275, setName='rs0', canonicalAddress=mongodb-2:27017, hosts=[mongodb-2:27017, mongodb-3:27017, mongodb-1:27017], passives=[], arbiters=[], primary='mongodb-2:27017', tagSet=TagSet{[]}}
May 18, 2016 9:16:02 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:2, serverValue:75}] to mongodb-2:27017
May 18, 2016 9:17:18 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Closed connection [connectionId{localValue:2, serverValue:75}] to mongodb-2:27017 because the pool has been closed.
[OVERALL], RunTime(ms), 76098.0
[OVERALL], Throughput(ops/sec), 1314.0949827853558
[TOTAL_GCS_PS_Scavenge], Count, 48.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 141.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.18528739257273516
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 48.0
[TOTAL_GC_TIME], Time(ms), 141.0
[TOTAL_GC_TIME_%], Time(%), 0.18528739257273516
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 11012.0
[CLEANUP], MinLatency(us), 11008.0
[CLEANUP], MaxLatency(us), 11015.0
[CLEANUP], 95thPercentileLatency(us), 11015.0
[CLEANUP], 99thPercentileLatency(us), 11015.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 747.06458
[INSERT], MinLatency(us), 402.0
[INSERT], MaxLatency(us), 201599.0
[INSERT], 95thPercentileLatency(us), 1079.0
[INSERT], 99thPercentileLatency(us), 1782.0
[INSERT], Return=OK, 100000
ubuntu@ycsb-2:~/YCSB$ exit
logout
Connection to 172.17.13.212 closed.
eddy@dnetcloudssh:~$ ssh -A ubuntu@172.17.13.212                                Welcome to Ubuntu 14.04.3 LTS (GNU/Linux 3.13.0-62-generic x86_64)

 * Documentation:  https://help.ubuntu.com/

  System information as of Wed May 18 20:59:57 UTC 2016

  System load:  0.0               Processes:           94
  Usage of /:   3.2% of 49.18GB   Users logged in:     0
  Memory usage: 1%                IP address for eth0: 172.17.13.212
  Swap usage:   0%

  Graph this data and manage this system at:
    https://landscape.canonical.com/

  Get cloud support with Ubuntu Advantage Cloud Guest:
    http://www.ubuntu.com/business/services/cloud

144 packages can be updated.
78 updates are security updates.


Last login: Wed May 18 21:00:02 2016 from 172.16.0.8
ubuntu@ycsb-2:~$ mongo -host mongodb-2                                          MongoDB shell version: 3.2.6
connecting to: mongodb-2:27017/test
Server has startup warnings:
2016-05-14T00:14:42.378+0000 I CONTROL  [initandlisten] ** WARNING: You are running this process as the root user, which is not recommended.
2016-05-14T00:14:42.378+0000 I CONTROL  [initandlisten]
2016-05-14T00:14:42.378+0000 I CONTROL  [initandlisten]
2016-05-14T00:14:42.379+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/enabled is 'always'.
2016-05-14T00:14:42.379+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-14T00:14:42.379+0000 I CONTROL  [initandlisten]
2016-05-14T00:14:42.379+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/defrag is 'always'.
2016-05-14T00:14:42.379+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-14T00:14:42.379+0000 I CONTROL  [initandlisten]
rs0:PRIMARY> show dbs
local  1.463GB
ycsb   0.114GB
rs0:PRIMARY> use ycsb
switched to db ycsb
rs0:PRIMARY> db.dropDatabase()
{ "dropped" : "ycsb", "ok" : 1 }
rs0:PRIMARY> exit
bye
ubuntu@ycsb-2:~$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://mongodb-2/ycsb
-bash: ./bin/ycsb: No such file or directory
ubuntu@ycsb-2:~$ cd YCSB/
ubuntu@ycsb-2:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://mongodb-2/ycsb
[WARN]  Running against a source checkout. In order to get our runtime dependencies we'll have to invoke Maven. Depending on the state of your system, this may take ~30-45 seconds
[DEBUG]  Running 'mvn -pl com.yahoo.ycsb:mongodb-binding -am package -DskipTests dependency:build-classpath -DincludeScope=compile -Dmdep.outputFilterFile=true'
java -cp /home/ubuntu/YCSB/mongodb/conf:/home/ubuntu/YCSB/mongodb/target/mongodb-binding-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/com/allanbank/mongodb-async-driver/2.0.1/mongodb-async-driver-2.0.1.jar:/home/ubuntu/.m2/repository/org/apache/htrace/htrace-core4/4.1.0-incubating/htrace-core4-4.1.0-incubating.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-core-asl/1.9.4/jackson-core-asl-1.9.4.jar:/home/ubuntu/.m2/repository/org/hdrhistogram/HdrHistogram/2.1.4/HdrHistogram-2.1.4.jar:/home/ubuntu/YCSB/core/target/core-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/org/mongodb/mongo-java-driver/3.0.3/mongo-java-driver-3.0.3.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-mapper-asl/1.9.4/jackson-mapper-asl-1.9.4.jar com.yahoo.ycsb.Client -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://mongodb-2/ycsb -load
YCSB Client 0.9.0-SNAPSHOT
Command line: -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://mongodb-2/ycsb -load
Loading workload...
Starting test.
May 18, 2016 9:18:44 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Cluster created with settings {hosts=[mongodb-2:27017], mode=SINGLE, requiredClusterType=UNKNOWN, serverSelectionTimeout='30000 ms', maxWaitQueueSize=500}
mongo client connection created with mongodb://mongodb-2/ycsb
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
May 18, 2016 9:18:44 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: No server chosen by PrimaryServerSelector from cluster description ClusterDescription{type=UNKNOWN, connectionMode=SINGLE, all=[ServerDescription{address=mongodb-2:27017, type=UNKNOWN, state=CONNECTING}]}. Waiting for 30000 ms before timing out
May 18, 2016 9:18:44 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:1, serverValue:77}] to mongodb-2:27017
May 18, 2016 9:18:44 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Monitor thread successfully connected to server with description ServerDescription{address=mongodb-2:27017, type=REPLICA_SET_PRIMARY, state=CONNECTED, ok=true, version=ServerVersion{versionList=[3, 2, 4]}, minWireVersion=0, maxWireVersion=4, electionId=7fffffff000000000000000c, maxDocumentSize=16777216, roundTripTimeNanos=2274971, setName='rs0', canonicalAddress=mongodb-2:27017, hosts=[mongodb-2:27017, mongodb-3:27017, mongodb-1:27017], passives=[], arbiters=[], primary='mongodb-2:27017', tagSet=TagSet{[]}}
May 18, 2016 9:18:44 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:2, serverValue:78}] to mongodb-2:27017
May 18, 2016 9:20:01 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Closed connection [connectionId{localValue:2, serverValue:78}] to mongodb-2:27017 because the pool has been closed.
[OVERALL], RunTime(ms), 76727.0
[OVERALL], Throughput(ops/sec), 1303.322168206759
[TOTAL_GCS_PS_Scavenge], Count, 48.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 146.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.19028503655818682
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 48.0
[TOTAL_GC_TIME], Time(ms), 146.0
[TOTAL_GC_TIME_%], Time(%), 0.19028503655818682
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 9996.0
[CLEANUP], MinLatency(us), 9992.0
[CLEANUP], MaxLatency(us), 9999.0
[CLEANUP], 95thPercentileLatency(us), 9999.0
[CLEANUP], 99thPercentileLatency(us), 9999.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 753.24087
[INSERT], MinLatency(us), 409.0
[INSERT], MaxLatency(us), 204543.0
[INSERT], 95thPercentileLatency(us), 1093.0
[INSERT], 99thPercentileLatency(us), 1797.0
[INSERT], Return=OK, 100000
ubuntu@ycsb-2:~/YCSB$ mongo -host docker-mongodb-2
MongoDB shell version: 3.2.6
connecting to: docker-mongodb-2:27017/test
2016-05-18T21:20:35.914+0000 I NETWORK  [thread1] getaddrinfo("docker-mongodb-2") failed: Name or service not known
2016-05-18T21:20:35.975+0000 E QUERY    [thread1] Error: couldn't initialize connection to host docker-mongodb-2, address is invalid :
connect@src/mongo/shell/mongo.js:231:14
@(connect):1:6

exception: connect failed
ubuntu@ycsb-2:~/YCSB$ mongo -host mongodb-docker-2
MongoDB shell version: 3.2.6
connecting to: mongodb-docker-2:27017/test
Server has startup warnings:
2016-05-16T22:14:18.556+0000 I CONTROL  [initandlisten]
2016-05-16T22:14:18.556+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/enabled is 'always'.
2016-05-16T22:14:18.556+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-16T22:14:18.556+0000 I CONTROL  [initandlisten]
2016-05-16T22:14:18.556+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/defrag is 'always'.
2016-05-16T22:14:18.557+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-16T22:14:18.557+0000 I CONTROL  [initandlisten]
rs0:PRIMARY> use ycsb
switched to db ycsb
rs0:PRIMARY> db.dropDatabase()
{ "ok" : 1 }
rs0:PRIMARY> show dbs
local  0.000GB
rs0:PRIMARY> exit
bye
ubuntu@ycsb-2:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://mongodb-docker-2/ycsb
[WARN]  Running against a source checkout. In order to get our runtime dependencies we'll have to invoke Maven. Depending on the state of your system, this may take ~30-45 seconds
[DEBUG]  Running 'mvn -pl com.yahoo.ycsb:mongodb-binding -am package -DskipTests dependency:build-classpath -DincludeScope=compile -Dmdep.outputFilterFile=true'
java -cp /home/ubuntu/YCSB/mongodb/conf:/home/ubuntu/YCSB/mongodb/target/mongodb-binding-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/com/allanbank/mongodb-async-driver/2.0.1/mongodb-async-driver-2.0.1.jar:/home/ubuntu/.m2/repository/org/apache/htrace/htrace-core4/4.1.0-incubating/htrace-core4-4.1.0-incubating.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-core-asl/1.9.4/jackson-core-asl-1.9.4.jar:/home/ubuntu/.m2/repository/org/hdrhistogram/HdrHistogram/2.1.4/HdrHistogram-2.1.4.jar:/home/ubuntu/YCSB/core/target/core-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/org/mongodb/mongo-java-driver/3.0.3/mongo-java-driver-3.0.3.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-mapper-asl/1.9.4/jackson-mapper-asl-1.9.4.jar com.yahoo.ycsb.Client -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://mongodb-docker-2/ycsb -load
YCSB Client 0.9.0-SNAPSHOT
Command line: -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://mongodb-docker-2/ycsb -load
Loading workload...
Starting test.
May 18, 2016 9:21:36 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Cluster created with settings {hosts=[mongodb-docker-2:27017], mode=SINGLE, requiredClusterType=UNKNOWN, serverSelectionTimeout='30000 ms', maxWaitQueueSize=500}
mongo client connection created with mongodb://mongodb-docker-2/ycsb
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
May 18, 2016 9:21:36 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: No server chosen by PrimaryServerSelector from cluster description ClusterDescription{type=UNKNOWN, connectionMode=SINGLE, all=[ServerDescription{address=mongodb-docker-2:27017, type=UNKNOWN, state=CONNECTING}]}. Waiting for 30000 ms before timing out
May 18, 2016 9:21:36 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:1, serverValue:34}] to mongodb-docker-2:27017
May 18, 2016 9:21:36 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Monitor thread successfully connected to server with description ServerDescription{address=mongodb-docker-2:27017, type=REPLICA_SET_PRIMARY, state=CONNECTED, ok=true, version=ServerVersion{versionList=[3, 2, 4]}, minWireVersion=0, maxWireVersion=4, electionId=7fffffff0000000000000007, maxDocumentSize=16777216, roundTripTimeNanos=2680635, setName='rs0', canonicalAddress=172.17.13.123:27017, hosts=[172.17.13.123:27017, 172.17.13.11:27017, 172.17.13.122:27017], passives=[], arbiters=[], primary='172.17.13.123:27017', tagSet=TagSet{[]}}
May 18, 2016 9:21:36 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:2, serverValue:35}] to mongodb-docker-2:27017
May 18, 2016 9:24:26 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Closed connection [connectionId{localValue:2, serverValue:35}] to mongodb-docker-2:27017 because the pool has been closed.
[OVERALL], RunTime(ms), 171029.0
[OVERALL], Throughput(ops/sec), 584.6961626390846
[TOTAL_GCS_PS_Scavenge], Count, 48.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 154.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.09004320904641902
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 48.0
[TOTAL_GC_TIME], Time(ms), 154.0
[TOTAL_GC_TIME_%], Time(%), 0.09004320904641902
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 11948.0
[CLEANUP], MinLatency(us), 11944.0
[CLEANUP], MaxLatency(us), 11951.0
[CLEANUP], 95thPercentileLatency(us), 11951.0
[CLEANUP], 99thPercentileLatency(us), 11951.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 1695.73595
[INSERT], MinLatency(us), 800.0
[INSERT], MaxLatency(us), 662527.0
[INSERT], 95thPercentileLatency(us), 2825.0
[INSERT], 99thPercentileLatency(us), 7731.0
[INSERT], Return=OK, 100000
ubuntu@ycsb-2:~/YCSB$ mongo -host mongodb-docker-2                              MongoDB shell version: 3.2.6
connecting to: mongodb-docker-2:27017/test
Server has startup warnings:
2016-05-16T22:14:18.556+0000 I CONTROL  [initandlisten]
2016-05-16T22:14:18.556+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/enabled is 'always'.
2016-05-16T22:14:18.556+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-16T22:14:18.556+0000 I CONTROL  [initandlisten]
2016-05-16T22:14:18.556+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/defrag is 'always'.
2016-05-16T22:14:18.557+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-16T22:14:18.557+0000 I CONTROL  [initandlisten]
rs0:PRIMARY> show dbs
local  0.104GB
ycsb   0.115GB
rs0:PRIMARY> use ycsb
switched to db ycsb
rs0:PRIMARY> db.dropDatabase()
{ "dropped" : "ycsb", "ok" : 1 }
rs0:PRIMARY> exit
bye
ubuntu@ycsb-2:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://mongodb-docker-2/ycsb
[WARN]  Running against a source checkout. In order to get our runtime dependencies we'll have to invoke Maven. Depending on the state of your system, this may take ~30-45 seconds
[DEBUG]  Running 'mvn -pl com.yahoo.ycsb:mongodb-binding -am package -DskipTests dependency:build-classpath -DincludeScope=compile -Dmdep.outputFilterFile=true'
java -cp /home/ubuntu/YCSB/mongodb/conf:/home/ubuntu/YCSB/mongodb/target/mongodb-binding-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/com/allanbank/mongodb-async-driver/2.0.1/mongodb-async-driver-2.0.1.jar:/home/ubuntu/.m2/repository/org/apache/htrace/htrace-core4/4.1.0-incubating/htrace-core4-4.1.0-incubating.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-core-asl/1.9.4/jackson-core-asl-1.9.4.jar:/home/ubuntu/.m2/repository/org/hdrhistogram/HdrHistogram/2.1.4/HdrHistogram-2.1.4.jar:/home/ubuntu/YCSB/core/target/core-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/org/mongodb/mongo-java-driver/3.0.3/mongo-java-driver-3.0.3.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-mapper-asl/1.9.4/jackson-mapper-asl-1.9.4.jar com.yahoo.ycsb.Client -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://mongodb-docker-2/ycsb -load
YCSB Client 0.9.0-SNAPSHOT
Command line: -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://mongodb-docker-2/ycsb -load
Loading workload...
Starting test.
May 18, 2016 9:26:52 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Cluster created with settings {hosts=[mongodb-docker-2:27017], mode=SINGLE, requiredClusterType=UNKNOWN, serverSelectionTimeout='30000 ms', maxWaitQueueSize=500}
mongo client connection created with mongodb://mongodb-docker-2/ycsb
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
May 18, 2016 9:26:52 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: No server chosen by PrimaryServerSelector from cluster description ClusterDescription{type=UNKNOWN, connectionMode=SINGLE, all=[ServerDescription{address=mongodb-docker-2:27017, type=UNKNOWN, state=CONNECTING}]}. Waiting for 30000 ms before timing out
May 18, 2016 9:26:52 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:1, serverValue:41}] to mongodb-docker-2:27017
May 18, 2016 9:26:52 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Monitor thread successfully connected to server with description ServerDescription{address=mongodb-docker-2:27017, type=REPLICA_SET_PRIMARY, state=CONNECTED, ok=true, version=ServerVersion{versionList=[3, 2, 4]}, minWireVersion=0, maxWireVersion=4, electionId=7fffffff0000000000000007, maxDocumentSize=16777216, roundTripTimeNanos=2624670, setName='rs0', canonicalAddress=172.17.13.123:27017, hosts=[172.17.13.123:27017, 172.17.13.11:27017, 172.17.13.122:27017], passives=[], arbiters=[], primary='172.17.13.123:27017', tagSet=TagSet{[]}}
May 18, 2016 9:26:52 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:2, serverValue:42}] to mongodb-docker-2:27017
May 18, 2016 9:29:32 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Closed connection [connectionId{localValue:2, serverValue:42}] to mongodb-docker-2:27017 because the pool has been closed.
[OVERALL], RunTime(ms), 159911.0
[OVERALL], Throughput(ops/sec), 625.3478497414187
[TOTAL_GCS_PS_Scavenge], Count, 49.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 159.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.09943030810888556
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 49.0
[TOTAL_GC_TIME], Time(ms), 159.0
[TOTAL_GC_TIME_%], Time(%), 0.09943030810888556
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 9740.0
[CLEANUP], MinLatency(us), 9736.0
[CLEANUP], MaxLatency(us), 9743.0
[CLEANUP], 95thPercentileLatency(us), 9743.0
[CLEANUP], 99thPercentileLatency(us), 9743.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 1583.80584
[INSERT], MinLatency(us), 825.0
[INSERT], MaxLatency(us), 273919.0
[INSERT], 95thPercentileLatency(us), 2597.0
[INSERT], 99thPercentileLatency(us), 5035.0
[INSERT], Return=OK, 100000
ubuntu@ycsb-2:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://mongodb-docker-2/ycsb
[WARN]  Running against a source checkout. In order to get our runtime dependencies we'll have to invoke Maven. Depending on the state of your system, this may take ~30-45 seconds
[DEBUG]  Running 'mvn -pl com.yahoo.ycsb:mongodb-binding -am package -DskipTests dependency:build-classpath -DincludeScope=compile -Dmdep.outputFilterFile=true'
^CTraceback (most recent call last):
  File "./bin/ycsb", line 294, in <module>
    sys.exit(main())
  File "./bin/ycsb", line 267, in main
    maven_says = get_classpath_from_maven(project)
  File "./bin/ycsb", line 202, in get_classpath_from_maven
    "-Dmdep.outputFilterFile=true"])
  File "./bin/ycsb", line 152, in check_output
    output, unused_err = process.communicate()
  File "/usr/lib/python2.7/subprocess.py", line 791, in communicate
    stdout = _eintr_retry_call(self.stdout.read)
  File "/usr/lib/python2.7/subprocess.py", line 476, in _eintr_retry_call
    return func(*args)
KeyboardInterrupt
ubuntu@ycsb-2:~/YCSB$ mongo -host mongodb-docker-2                              MongoDB shell version: 3.2.6
connecting to: mongodb-docker-2:27017/test
Server has startup warnings:
2016-05-16T22:14:18.556+0000 I CONTROL  [initandlisten]
2016-05-16T22:14:18.556+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/enabled is 'always'.
2016-05-16T22:14:18.556+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-16T22:14:18.556+0000 I CONTROL  [initandlisten]
2016-05-16T22:14:18.556+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/defrag is 'always'.
2016-05-16T22:14:18.557+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-16T22:14:18.557+0000 I CONTROL  [initandlisten]
rs0:PRIMARY> use ycsb
switched to db ycsb
rs0:PRIMARY> db.dropDatabase()
{ "dropped" : "ycsb", "ok" : 1 }
rs0:PRIMARY> exit
bye
ubuntu@ycsb-2:~/YCSB$ mongo -host mongodb-docker-2
MongoDB shell version: 3.2.6
connecting to: mongodb-docker-2:27017/test
Server has startup warnings:
2016-05-16T22:14:18.556+0000 I CONTROL  [initandlisten]
2016-05-16T22:14:18.556+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/enabled is 'always'.
2016-05-16T22:14:18.556+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-16T22:14:18.556+0000 I CONTROL  [initandlisten]
2016-05-16T22:14:18.556+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/defrag is 'always'.
2016-05-16T22:14:18.557+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-16T22:14:18.557+0000 I CONTROL  [initandlisten]
rs0:PRIMARY> exut
2016-05-18T21:31:09.708+0000 E QUERY    [thread1] ReferenceError: exut is not defined :
@(shell):1:1

rs0:PRIMARY> exit
bye
ubuntu@ycsb-2:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://mongodb-docker-2/ycsb
[WARN]  Running against a source checkout. In order to get our runtime dependencies we'll have to invoke Maven. Depending on the state of your system, this may take ~30-45 seconds
[DEBUG]  Running 'mvn -pl com.yahoo.ycsb:mongodb-binding -am package -DskipTests dependency:build-classpath -DincludeScope=compile -Dmdep.outputFilterFile=true'
java -cp /home/ubuntu/YCSB/mongodb/conf:/home/ubuntu/YCSB/mongodb/target/mongodb-binding-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/com/allanbank/mongodb-async-driver/2.0.1/mongodb-async-driver-2.0.1.jar:/home/ubuntu/.m2/repository/org/apache/htrace/htrace-core4/4.1.0-incubating/htrace-core4-4.1.0-incubating.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-core-asl/1.9.4/jackson-core-asl-1.9.4.jar:/home/ubuntu/.m2/repository/org/hdrhistogram/HdrHistogram/2.1.4/HdrHistogram-2.1.4.jar:/home/ubuntu/YCSB/core/target/core-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/org/mongodb/mongo-java-driver/3.0.3/mongo-java-driver-3.0.3.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-mapper-asl/1.9.4/jackson-mapper-asl-1.9.4.jar com.yahoo.ycsb.Client -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://mongodb-docker-2/ycsb -load
YCSB Client 0.9.0-SNAPSHOT
Command line: -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://mongodb-docker-2/ycsb -load
Loading workload...
Starting test.
May 18, 2016 9:31:35 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Cluster created with settings {hosts=[mongodb-docker-2:27017], mode=SINGLE, requiredClusterType=UNKNOWN, serverSelectionTimeout='30000 ms', maxWaitQueueSize=500}
mongo client connection created with mongodb://mongodb-docker-2/ycsb
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
May 18, 2016 9:31:35 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: No server chosen by PrimaryServerSelector from cluster description ClusterDescription{type=UNKNOWN, connectionMode=SINGLE, all=[ServerDescription{address=mongodb-docker-2:27017, type=UNKNOWN, state=CONNECTING}]}. Waiting for 30000 ms before timing out
May 18, 2016 9:31:35 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:1, serverValue:45}] to mongodb-docker-2:27017
May 18, 2016 9:31:35 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Monitor thread successfully connected to server with description ServerDescription{address=mongodb-docker-2:27017, type=REPLICA_SET_PRIMARY, state=CONNECTED, ok=true, version=ServerVersion{versionList=[3, 2, 4]}, minWireVersion=0, maxWireVersion=4, electionId=7fffffff0000000000000007, maxDocumentSize=16777216, roundTripTimeNanos=2789584, setName='rs0', canonicalAddress=172.17.13.123:27017, hosts=[172.17.13.123:27017, 172.17.13.11:27017, 172.17.13.122:27017], passives=[], arbiters=[], primary='172.17.13.123:27017', tagSet=TagSet{[]}}
May 18, 2016 9:31:35 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:2, serverValue:46}] to mongodb-docker-2:27017
May 18, 2016 9:34:14 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Closed connection [connectionId{localValue:2, serverValue:46}] to mongodb-docker-2:27017 because the pool has been closed.
[OVERALL], RunTime(ms), 158720.0
[OVERALL], Throughput(ops/sec), 630.0403225806451
[TOTAL_GCS_PS_Scavenge], Count, 49.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 148.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.09324596774193548
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 49.0
[TOTAL_GC_TIME], Time(ms), 148.0
[TOTAL_GC_TIME_%], Time(%), 0.09324596774193548
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 9284.0
[CLEANUP], MinLatency(us), 9280.0
[CLEANUP], MaxLatency(us), 9287.0
[CLEANUP], 95thPercentileLatency(us), 9287.0
[CLEANUP], 99thPercentileLatency(us), 9287.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 1572.94411
[INSERT], MinLatency(us), 760.0
[INSERT], MaxLatency(us), 276735.0
[INSERT], 95thPercentileLatency(us), 2553.0
[INSERT], 99thPercentileLatency(us), 4631.0
[INSERT], Return=OK, 100000
ubuntu@ycsb-2:~/YCSB$ exit
logout
Connection to 172.17.13.212 closed.
eddy@dnetcloudssh:~$ ssh -A ubuntu@172.17.13.112
ssh: connect to host 172.17.13.112 port 22: No route to host
eddy@dnetcloudssh:~$ ssh -A ubuntu@172.17.13.112
ssh: connect to host 172.17.13.112 port 22: No route to host
eddy@dnetcloudssh:~$ ssh -A ubuntu@172.17.13.212
Welcome to Ubuntu 14.04.3 LTS (GNU/Linux 3.13.0-62-generic x86_64)

 * Documentation:  https://help.ubuntu.com/

  System information as of Wed May 18 21:28:56 UTC 2016

  System load:  0.33              Processes:           99
  Usage of /:   3.2% of 49.18GB   Users logged in:     1
  Memory usage: 2%                IP address for eth0: 172.17.13.212
  Swap usage:   0%

  Graph this data and manage this system at:
    https://landscape.canonical.com/

  Get cloud support with Ubuntu Advantage Cloud Guest:
    http://www.ubuntu.com/business/services/cloud

144 packages can be updated.
78 updates are security updates.


Last login: Wed May 18 21:28:56 2016 from 172.16.0.8
ubuntu@ycsb-2:~$ ls
kubernetes_on_openstack  YCSB
ubuntu@ycsb-2:~$ cd YCSB/
ubuntu@ycsb-2:~/YCSB$ ls
accumulo        couchbase        hbase094     memcached   README.md
aerospike       couchbase2       hbase098     mongodb     redis
asynchbase      distribution     hbase10      nosqldb     riak
bin             doc              hypertable   NOTICE.txt  s3
binding-parent  dynamodb         infinispan   orientdb    solr
cassandra       elasticsearch    jdbc         output      tarantool
cassandra2      geode            kudu         output2     target
checkstyle.xml  googlebigtable   LICENSE.txt  output3     voldemort
core            googledatastore  mapkeeper    pom.xml     workloads
ubuntu@ycsb-2:~/YCSB$ mongo -host mongodb-docker-2                              MongoDB shell version: 3.2.6
connecting to: mongodb-docker-2:27017/test
Server has startup warnings:
2016-05-16T22:14:18.556+0000 I CONTROL  [initandlisten]
2016-05-16T22:14:18.556+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/enabled is 'always'.
2016-05-16T22:14:18.556+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-16T22:14:18.556+0000 I CONTROL  [initandlisten]
2016-05-16T22:14:18.556+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/defrag is 'always'.
2016-05-16T22:14:18.557+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-16T22:14:18.557+0000 I CONTROL  [initandlisten]
rs0:PRIMARY> show dbs
local  0.313GB
ycsb   0.116GB
rs0:PRIMARY> use ycsb
switched to db ycsb
rs0:PRIMARY> db.dropDatabase()
{ "dropped" : "ycsb", "ok" : 1 }
rs0:PRIMARY> exit
bye
ubuntu@ycsb-2:~/YCSB$ cd YCSB/
-bash: cd: YCSB/: No such file or directory
ubuntu@ycsb-2:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://mongodb-docker-2/ycsb
[WARN]  Running against a source checkout. In order to get our runtime dependencies we'll have to invoke Maven. Depending on the state of your system, this may take ~30-45 seconds
[DEBUG]  Running 'mvn -pl com.yahoo.ycsb:mongodb-binding -am package -DskipTests dependency:build-classpath -DincludeScope=compile -Dmdep.outputFilterFile=true'
java -cp /home/ubuntu/YCSB/mongodb/conf:/home/ubuntu/YCSB/mongodb/target/mongodb-binding-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/com/allanbank/mongodb-async-driver/2.0.1/mongodb-async-driver-2.0.1.jar:/home/ubuntu/.m2/repository/org/apache/htrace/htrace-core4/4.1.0-incubating/htrace-core4-4.1.0-incubating.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-core-asl/1.9.4/jackson-core-asl-1.9.4.jar:/home/ubuntu/.m2/repository/org/hdrhistogram/HdrHistogram/2.1.4/HdrHistogram-2.1.4.jar:/home/ubuntu/YCSB/core/target/core-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/org/mongodb/mongo-java-driver/3.0.3/mongo-java-driver-3.0.3.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-mapper-asl/1.9.4/jackson-mapper-asl-1.9.4.jar com.yahoo.ycsb.Client -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://mongodb-docker-2/ycsb -load
YCSB Client 0.9.0-SNAPSHOT
Command line: -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://mongodb-docker-2/ycsb -load
Loading workload...
Starting test.
May 18, 2016 9:38:04 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Cluster created with settings {hosts=[mongodb-docker-2:27017], mode=SINGLE, requiredClusterType=UNKNOWN, serverSelectionTimeout='30000 ms', maxWaitQueueSize=500}
mongo client connection created with mongodb://mongodb-docker-2/ycsb
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
May 18, 2016 9:38:05 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: No server chosen by PrimaryServerSelector from cluster description ClusterDescription{type=UNKNOWN, connectionMode=SINGLE, all=[ServerDescription{address=mongodb-docker-2:27017, type=UNKNOWN, state=CONNECTING}]}. Waiting for 30000 ms before timing out
May 18, 2016 9:38:05 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:1, serverValue:48}] to mongodb-docker-2:27017
May 18, 2016 9:38:05 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Monitor thread successfully connected to server with description ServerDescription{address=mongodb-docker-2:27017, type=REPLICA_SET_PRIMARY, state=CONNECTED, ok=true, version=ServerVersion{versionList=[3, 2, 4]}, minWireVersion=0, maxWireVersion=4, electionId=7fffffff0000000000000007, maxDocumentSize=16777216, roundTripTimeNanos=2682514, setName='rs0', canonicalAddress=172.17.13.123:27017, hosts=[172.17.13.123:27017, 172.17.13.11:27017, 172.17.13.122:27017], passives=[], arbiters=[], primary='172.17.13.123:27017', tagSet=TagSet{[]}}
May 18, 2016 9:38:05 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:2, serverValue:49}] to mongodb-docker-2:27017
May 18, 2016 9:40:35 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Closed connection [connectionId{localValue:2, serverValue:49}] to mongodb-docker-2:27017 because the pool has been closed.
[OVERALL], RunTime(ms), 150979.0
[OVERALL], Throughput(ops/sec), 662.3437696633307
[TOTAL_GCS_PS_Scavenge], Count, 49.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 143.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.09471515906185629
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 49.0
[TOTAL_GC_TIME], Time(ms), 143.0
[TOTAL_GC_TIME_%], Time(%), 0.09471515906185629
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 8988.0
[CLEANUP], MinLatency(us), 8984.0
[CLEANUP], MaxLatency(us), 8991.0
[CLEANUP], 95thPercentileLatency(us), 8991.0
[CLEANUP], 99thPercentileLatency(us), 8991.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 1495.09991
[INSERT], MinLatency(us), 749.0
[INSERT], MaxLatency(us), 767487.0
[INSERT], 95thPercentileLatency(us), 2327.0
[INSERT], 99thPercentileLatency(us), 5035.0
[INSERT], Return=OK, 100000
ubuntu@ycsb-2:~/YCSB$ exit
logout
Connection to 172.17.13.212 closed.
eddy@dnetcloudssh:~$ ssh -A ubuntu@172.17.13.212
Welcome to Ubuntu 14.04.3 LTS (GNU/Linux 3.13.0-62-generic x86_64)

 * Documentation:  https://help.ubuntu.com/

  System information as of Wed May 18 21:38:15 UTC 2016

  System load:  0.69              Processes:           107
  Usage of /:   3.2% of 49.18GB   Users logged in:     1
  Memory usage: 2%                IP address for eth0: 172.17.13.212
  Swap usage:   0%

  Graph this data and manage this system at:
    https://landscape.canonical.com/

  Get cloud support with Ubuntu Advantage Cloud Guest:
    http://www.ubuntu.com/business/services/cloud


Last login: Wed May 18 21:38:15 2016 from 172.16.0.8
ubuntu@ycsb-2:~$ mongo -host docker-worker-3
MongoDB shell version: 3.2.6
connecting to: docker-worker-3:27017/test
Server has startup warnings:
2016-05-15T00:02:38.709+0000 I CONTROL  [initandlisten]
2016-05-15T00:02:38.709+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/enabled is 'always'.
2016-05-15T00:02:38.709+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-15T00:02:38.709+0000 I CONTROL  [initandlisten]
2016-05-15T00:02:38.709+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/defrag is 'always'.
2016-05-15T00:02:38.709+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-15T00:02:38.709+0000 I CONTROL  [initandlisten]
rs0:SECONDARY> exit
bye
ubuntu@ycsb-2:~$ mongo -host docker-worker-2
MongoDB shell version: 3.2.6
connecting to: docker-worker-2:27017/test
Server has startup warnings:
2016-05-15T00:04:37.472+0000 I CONTROL  [initandlisten]
2016-05-15T00:04:37.472+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/enabled is 'always'.
2016-05-15T00:04:37.472+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-15T00:04:37.472+0000 I CONTROL  [initandlisten]
2016-05-15T00:04:37.472+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/defrag is 'always'.
2016-05-15T00:04:37.472+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-15T00:04:37.472+0000 I CONTROL  [initandlisten]
rs0:PRIMARY> use ycsb
switched to db ycsb
rs0:PRIMARY> db.dropDatabase()
{ "dropped" : "ycsb", "ok" : 1 }
rs0:PRIMARY> exit
bye
ubuntu@ycsb-2:~$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://docker-worker-2/ycsb
-bash: ./bin/ycsb: No such file or directory
ubuntu@ycsb-2:~$ cd YCSB/
ubuntu@ycsb-2:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://docker-worker-2/ycsb
[WARN]  Running against a source checkout. In order to get our runtime dependencies we'll have to invoke Maven. Depending on the state of your system, this may take ~30-45 seconds
[DEBUG]  Running 'mvn -pl com.yahoo.ycsb:mongodb-binding -am package -DskipTests dependency:build-classpath -DincludeScope=compile -Dmdep.outputFilterFile=true'
java -cp /home/ubuntu/YCSB/mongodb/conf:/home/ubuntu/YCSB/mongodb/target/mongodb-binding-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/com/allanbank/mongodb-async-driver/2.0.1/mongodb-async-driver-2.0.1.jar:/home/ubuntu/.m2/repository/org/apache/htrace/htrace-core4/4.1.0-incubating/htrace-core4-4.1.0-incubating.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-core-asl/1.9.4/jackson-core-asl-1.9.4.jar:/home/ubuntu/.m2/repository/org/hdrhistogram/HdrHistogram/2.1.4/HdrHistogram-2.1.4.jar:/home/ubuntu/YCSB/core/target/core-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/org/mongodb/mongo-java-driver/3.0.3/mongo-java-driver-3.0.3.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-mapper-asl/1.9.4/jackson-mapper-asl-1.9.4.jar com.yahoo.ycsb.Client -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://docker-worker-2/ycsb -load
YCSB Client 0.9.0-SNAPSHOT
Command line: -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://docker-worker-2/ycsb -load
Loading workload...
Starting test.
May 18, 2016 9:44:53 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Cluster created with settings {hosts=[docker-worker-2:27017], mode=SINGLE, requiredClusterType=UNKNOWN, serverSelectionTimeout='30000 ms', maxWaitQueueSize=500}
mongo client connection created with mongodb://docker-worker-2/ycsb
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
May 18, 2016 9:44:53 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: No server chosen by PrimaryServerSelector from cluster description ClusterDescription{type=UNKNOWN, connectionMode=SINGLE, all=[ServerDescription{address=docker-worker-2:27017, type=UNKNOWN, state=CONNECTING}]}. Waiting for 30000 ms before timing out
May 18, 2016 9:44:54 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:1, serverValue:43}] to docker-worker-2:27017
May 18, 2016 9:44:54 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Monitor thread successfully connected to server with description ServerDescription{address=docker-worker-2:27017, type=REPLICA_SET_PRIMARY, state=CONNECTED, ok=true, version=ServerVersion{versionList=[3, 2, 4]}, minWireVersion=0, maxWireVersion=4, electionId=7fffffff0000000000000006, maxDocumentSize=16777216, roundTripTimeNanos=2483728, setName='rs0', canonicalAddress=172.17.13.50:27017, hosts=[172.17.13.49:27017, 172.17.13.51:27017, 172.17.13.50:27017], passives=[], arbiters=[], primary='172.17.13.50:27017', tagSet=TagSet{[]}}
May 18, 2016 9:44:54 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:2, serverValue:44}] to docker-worker-2:27017
May 18, 2016 9:47:40 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Closed connection [connectionId{localValue:2, serverValue:44}] to docker-worker-2:27017 because the pool has been closed.
[OVERALL], RunTime(ms), 167659.0
[OVERALL], Throughput(ops/sec), 596.4487441771691
[TOTAL_GCS_PS_Scavenge], Count, 49.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 170.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.10139628651011875
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 49.0
[TOTAL_GC_TIME], Time(ms), 170.0
[TOTAL_GC_TIME_%], Time(%), 0.10139628651011875
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 9908.0
[CLEANUP], MinLatency(us), 9904.0
[CLEANUP], MaxLatency(us), 9911.0
[CLEANUP], 95thPercentileLatency(us), 9911.0
[CLEANUP], 99thPercentileLatency(us), 9911.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 1662.6651
[INSERT], MinLatency(us), 433.0
[INSERT], MaxLatency(us), 2719743.0
[INSERT], 95thPercentileLatency(us), 1737.0
[INSERT], 99thPercentileLatency(us), 14863.0
[INSERT], Return=OK, 100000
ubuntu@ycsb-2:~/YCSB$ cd YCSB/
-bash: cd: YCSB/: No such file or directory
ubuntu@ycsb-2:~/YCSB$ mongo -host docker-worker-2                               MongoDB shell version: 3.2.6
connecting to: docker-worker-2:27017/test
Server has startup warnings:
2016-05-15T00:04:37.472+0000 I CONTROL  [initandlisten]
2016-05-15T00:04:37.472+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/enabled is 'always'.
2016-05-15T00:04:37.472+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-15T00:04:37.472+0000 I CONTROL  [initandlisten]
2016-05-15T00:04:37.472+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/defrag is 'always'.
2016-05-15T00:04:37.472+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-15T00:04:37.472+0000 I CONTROL  [initandlisten]
rs0:PRIMARY> use ycsb
switched to db ycsb
rs0:PRIMARY> db.dropDatabase()
{ "dropped" : "ycsb", "ok" : 1 }
rs0:PRIMARY> exit
bye
ubuntu@ycsb-2:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://docker-worker-2/ycsb
[WARN]  Running against a source checkout. In order to get our runtime dependencies we'll have to invoke Maven. Depending on the state of your system, this may take ~30-45 seconds
[DEBUG]  Running 'mvn -pl com.yahoo.ycsb:mongodb-binding -am package -DskipTests dependency:build-classpath -DincludeScope=compile -Dmdep.outputFilterFile=true'
java -cp /home/ubuntu/YCSB/mongodb/conf:/home/ubuntu/YCSB/mongodb/target/mongodb-binding-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/com/allanbank/mongodb-async-driver/2.0.1/mongodb-async-driver-2.0.1.jar:/home/ubuntu/.m2/repository/org/apache/htrace/htrace-core4/4.1.0-incubating/htrace-core4-4.1.0-incubating.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-core-asl/1.9.4/jackson-core-asl-1.9.4.jar:/home/ubuntu/.m2/repository/org/hdrhistogram/HdrHistogram/2.1.4/HdrHistogram-2.1.4.jar:/home/ubuntu/YCSB/core/target/core-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/org/mongodb/mongo-java-driver/3.0.3/mongo-java-driver-3.0.3.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-mapper-asl/1.9.4/jackson-mapper-asl-1.9.4.jar com.yahoo.ycsb.Client -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://docker-worker-2/ycsb -load
YCSB Client 0.9.0-SNAPSHOT
Command line: -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://docker-worker-2/ycsb -load
Loading workload...
Starting test.
May 18, 2016 9:49:58 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Cluster created with settings {hosts=[docker-worker-2:27017], mode=SINGLE, requiredClusterType=UNKNOWN, serverSelectionTimeout='30000 ms', maxWaitQueueSize=500}
mongo client connection created with mongodb://docker-worker-2/ycsb
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
May 18, 2016 9:49:58 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: No server chosen by PrimaryServerSelector from cluster description ClusterDescription{type=UNKNOWN, connectionMode=SINGLE, all=[ServerDescription{address=docker-worker-2:27017, type=UNKNOWN, state=CONNECTING}]}. Waiting for 30000 ms before timing out
May 18, 2016 9:49:58 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:1, serverValue:46}] to docker-worker-2:27017
May 18, 2016 9:49:58 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Monitor thread successfully connected to server with description ServerDescription{address=docker-worker-2:27017, type=REPLICA_SET_PRIMARY, state=CONNECTED, ok=true, version=ServerVersion{versionList=[3, 2, 4]}, minWireVersion=0, maxWireVersion=4, electionId=7fffffff0000000000000006, maxDocumentSize=16777216, roundTripTimeNanos=2524618, setName='rs0', canonicalAddress=172.17.13.50:27017, hosts=[172.17.13.49:27017, 172.17.13.51:27017, 172.17.13.50:27017], passives=[], arbiters=[], primary='172.17.13.50:27017', tagSet=TagSet{[]}}
May 18, 2016 9:49:58 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:2, serverValue:47}] to docker-worker-2:27017
May 18, 2016 9:51:38 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Closed connection [connectionId{localValue:2, serverValue:47}] to docker-worker-2:27017 because the pool has been closed.
[OVERALL], RunTime(ms), 100421.0
[OVERALL], Throughput(ops/sec), 995.8076497943657
[TOTAL_GCS_PS_Scavenge], Count, 49.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 168.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.16729568516545343
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 49.0
[TOTAL_GC_TIME], Time(ms), 168.0
[TOTAL_GC_TIME_%], Time(%), 0.16729568516545343
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 9076.0
[CLEANUP], MinLatency(us), 9072.0
[CLEANUP], MaxLatency(us), 9079.0
[CLEANUP], 95thPercentileLatency(us), 9079.0
[CLEANUP], 99thPercentileLatency(us), 9079.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 989.19279
[INSERT], MinLatency(us), 444.0
[INSERT], MaxLatency(us), 385279.0
[INSERT], 95thPercentileLatency(us), 1186.0
[INSERT], 99thPercentileLatency(us), 2181.0
[INSERT], Return=OK, 100000
ubuntu@ycsb-2:~/YCSB$ exit
logout
Connection to 172.17.13.212 closed.
eddy@dnetcloudssh:~$ ssh -A ubuntu@172.17.13.212
Welcome to Ubuntu 14.04.3 LTS (GNU/Linux 3.13.0-62-generic x86_64)

 * Documentation:  https://help.ubuntu.com/

  System information as of Wed May 18 21:43:40 UTC 2016

  System load:  0.07              Processes:           102
  Usage of /:   3.2% of 49.18GB   Users logged in:     1
  Memory usage: 1%                IP address for eth0: 172.17.13.212
  Swap usage:   0%

  Graph this data and manage this system at:
    https://landscape.canonical.com/

  Get cloud support with Ubuntu Advantage Cloud Guest:
    http://www.ubuntu.com/business/services/cloud


Last login: Wed May 18 21:43:40 2016 from 172.16.0.8
ubuntu@ycsb-2:~$ mongo -host docker-worker-2                                    MongoDB shell version: 3.2.6
connecting to: docker-worker-2:27017/test
Server has startup warnings:
2016-05-15T00:04:37.472+0000 I CONTROL  [initandlisten]
2016-05-15T00:04:37.472+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/enabled is 'always'.
2016-05-15T00:04:37.472+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-15T00:04:37.472+0000 I CONTROL  [initandlisten]
2016-05-15T00:04:37.472+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/defrag is 'always'.
2016-05-15T00:04:37.472+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-15T00:04:37.472+0000 I CONTROL  [initandlisten]
rs0:PRIMARY> show dbs
local  0.834GB
ycsb   0.116GB
rs0:PRIMARY> use ycsb
switched to db ycsb
rs0:PRIMARY> db.dropDatabase()
{ "dropped" : "ycsb", "ok" : 1 }
rs0:PRIMARY> exit
bye
ubuntu@ycsb-2:~$ cd YCSB/
ubuntu@ycsb-2:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://docker-worker-2/ycsb
[WARN]  Running against a source checkout. In order to get our runtime dependencies we'll have to invoke Maven. Depending on the state of your system, this may take ~30-45 seconds
[DEBUG]  Running 'mvn -pl com.yahoo.ycsb:mongodb-binding -am package -DskipTests dependency:build-classpath -DincludeScope=compile -Dmdep.outputFilterFile=true'
java -cp /home/ubuntu/YCSB/mongodb/conf:/home/ubuntu/YCSB/mongodb/target/mongodb-binding-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/com/allanbank/mongodb-async-driver/2.0.1/mongodb-async-driver-2.0.1.jar:/home/ubuntu/.m2/repository/org/apache/htrace/htrace-core4/4.1.0-incubating/htrace-core4-4.1.0-incubating.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-core-asl/1.9.4/jackson-core-asl-1.9.4.jar:/home/ubuntu/.m2/repository/org/hdrhistogram/HdrHistogram/2.1.4/HdrHistogram-2.1.4.jar:/home/ubuntu/YCSB/core/target/core-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/org/mongodb/mongo-java-driver/3.0.3/mongo-java-driver-3.0.3.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-mapper-asl/1.9.4/jackson-mapper-asl-1.9.4.jar com.yahoo.ycsb.Client -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://docker-worker-2/ycsb -load
YCSB Client 0.9.0-SNAPSHOT
Command line: -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://docker-worker-2/ycsb -load
Loading workload...
Starting test.
May 18, 2016 10:00:06 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Cluster created with settings {hosts=[docker-worker-2:27017], mode=SINGLE, requiredClusterType=UNKNOWN, serverSelectionTimeout='30000 ms', maxWaitQueueSize=500}
mongo client connection created with mongodb://docker-worker-2/ycsb
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
May 18, 2016 10:00:06 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: No server chosen by PrimaryServerSelector from cluster description ClusterDescription{type=UNKNOWN, connectionMode=SINGLE, all=[ServerDescription{address=docker-worker-2:27017, type=UNKNOWN, state=CONNECTING}]}. Waiting for 30000 ms before timing out
May 18, 2016 10:00:06 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:1, serverValue:49}] to docker-worker-2:27017
May 18, 2016 10:00:06 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Monitor thread successfully connected to server with description ServerDescription{address=docker-worker-2:27017, type=REPLICA_SET_PRIMARY, state=CONNECTED, ok=true, version=ServerVersion{versionList=[3, 2, 4]}, minWireVersion=0, maxWireVersion=4, electionId=7fffffff0000000000000006, maxDocumentSize=16777216, roundTripTimeNanos=2164214, setName='rs0', canonicalAddress=172.17.13.50:27017, hosts=[172.17.13.49:27017, 172.17.13.51:27017, 172.17.13.50:27017], passives=[], arbiters=[], primary='172.17.13.50:27017', tagSet=TagSet{[]}}
May 18, 2016 10:00:06 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:2, serverValue:50}] to docker-worker-2:27017
May 18, 2016 10:01:29 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Closed connection [connectionId{localValue:2, serverValue:50}] to docker-worker-2:27017 because the pool has been closed.
[OVERALL], RunTime(ms), 83331.0
[OVERALL], Throughput(ops/sec), 1200.0336009408263
[TOTAL_GCS_PS_Scavenge], Count, 49.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 142.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.17040477133359733
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 49.0
[TOTAL_GC_TIME], Time(ms), 142.0
[TOTAL_GC_TIME_%], Time(%), 0.17040477133359733
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 9916.0
[CLEANUP], MinLatency(us), 9912.0
[CLEANUP], MaxLatency(us), 9919.0
[CLEANUP], 95thPercentileLatency(us), 9919.0
[CLEANUP], 99thPercentileLatency(us), 9919.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 819.20322
[INSERT], MinLatency(us), 442.0
[INSERT], MaxLatency(us), 217215.0
[INSERT], 95thPercentileLatency(us), 1172.0
[INSERT], 99thPercentileLatency(us), 1890.0
[INSERT], Return=OK, 100000
ubuntu@ycsb-2:~/YCSB$ mongo -host docker-worker-2
MongoDB shell version: 3.2.6
connecting to: docker-worker-2:27017/test
Server has startup warnings:
2016-05-15T00:04:37.472+0000 I CONTROL  [initandlisten]
2016-05-15T00:04:37.472+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/enabled is 'always'.
2016-05-15T00:04:37.472+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-15T00:04:37.472+0000 I CONTROL  [initandlisten]
2016-05-15T00:04:37.472+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/defrag is 'always'.
2016-05-15T00:04:37.472+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-15T00:04:37.472+0000 I CONTROL  [initandlisten]
rs0:PRIMARY> show dbs
local  0.934GB
ycsb   0.110GB
rs0:PRIMARY> use ycsb
switched to db ycsb
rs0:PRIMARY> db.dropDatabase()
{ "dropped" : "ycsb", "ok" : 1 }
rs0:PRIMARY> exit
bye
ubuntu@ycsb-2:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://docker-worker-2/ycsb
[WARN]  Running against a source checkout. In order to get our runtime dependencies we'll have to invoke Maven. Depending on the state of your system, this may take ~30-45 seconds
[DEBUG]  Running 'mvn -pl com.yahoo.ycsb:mongodb-binding -am package -DskipTests dependency:build-classpath -DincludeScope=compile -Dmdep.outputFilterFile=true'
java -cp /home/ubuntu/YCSB/mongodb/conf:/home/ubuntu/YCSB/mongodb/target/mongodb-binding-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/com/allanbank/mongodb-async-driver/2.0.1/mongodb-async-driver-2.0.1.jar:/home/ubuntu/.m2/repository/org/apache/htrace/htrace-core4/4.1.0-incubating/htrace-core4-4.1.0-incubating.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-core-asl/1.9.4/jackson-core-asl-1.9.4.jar:/home/ubuntu/.m2/repository/org/hdrhistogram/HdrHistogram/2.1.4/HdrHistogram-2.1.4.jar:/home/ubuntu/YCSB/core/target/core-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/org/mongodb/mongo-java-driver/3.0.3/mongo-java-driver-3.0.3.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-mapper-asl/1.9.4/jackson-mapper-asl-1.9.4.jar com.yahoo.ycsb.Client -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://docker-worker-2/ycsb -load
YCSB Client 0.9.0-SNAPSHOT
Command line: -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://docker-worker-2/ycsb -load
Loading workload...
Starting test.
May 18, 2016 10:03:16 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Cluster created with settings {hosts=[docker-worker-2:27017], mode=SINGLE, requiredClusterType=UNKNOWN, serverSelectionTimeout='30000 ms', maxWaitQueueSize=500}
mongo client connection created with mongodb://docker-worker-2/ycsb
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
May 18, 2016 10:03:16 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: No server chosen by PrimaryServerSelector from cluster description ClusterDescription{type=UNKNOWN, connectionMode=SINGLE, all=[ServerDescription{address=docker-worker-2:27017, type=UNKNOWN, state=CONNECTING}]}. Waiting for 30000 ms before timing out
May 18, 2016 10:03:16 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:1, serverValue:54}] to docker-worker-2:27017
May 18, 2016 10:03:16 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Monitor thread successfully connected to server with description ServerDescription{address=docker-worker-2:27017, type=REPLICA_SET_PRIMARY, state=CONNECTED, ok=true, version=ServerVersion{versionList=[3, 2, 4]}, minWireVersion=0, maxWireVersion=4, electionId=7fffffff0000000000000006, maxDocumentSize=16777216, roundTripTimeNanos=2150001, setName='rs0', canonicalAddress=172.17.13.50:27017, hosts=[172.17.13.49:27017, 172.17.13.51:27017, 172.17.13.50:27017], passives=[], arbiters=[], primary='172.17.13.50:27017', tagSet=TagSet{[]}}
May 18, 2016 10:03:16 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:2, serverValue:55}] to docker-worker-2:27017
May 18, 2016 10:04:38 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Closed connection [connectionId{localValue:2, serverValue:55}] to docker-worker-2:27017 because the pool has been closed.
[OVERALL], RunTime(ms), 82751.0
[OVERALL], Throughput(ops/sec), 1208.4446109412575
[TOTAL_GCS_PS_Scavenge], Count, 48.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 149.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.18005824703024736
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 48.0
[TOTAL_GC_TIME], Time(ms), 149.0
[TOTAL_GC_TIME_%], Time(%), 0.18005824703024736
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 9252.0
[CLEANUP], MinLatency(us), 9248.0
[CLEANUP], MaxLatency(us), 9255.0
[CLEANUP], 95thPercentileLatency(us), 9255.0
[CLEANUP], 99thPercentileLatency(us), 9255.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 813.75635
[INSERT], MinLatency(us), 451.0
[INSERT], MaxLatency(us), 204543.0
[INSERT], 95thPercentileLatency(us), 1157.0
[INSERT], 99thPercentileLatency(us), 1798.0
[INSERT], Return=OK, 100000
ubuntu@ycsb-2:~/YCSB$ mongo -host mongodb-docker-2
MongoDB shell version: 3.2.6
connecting to: mongodb-docker-2:27017/test
Server has startup warnings:
2016-05-16T22:14:18.556+0000 I CONTROL  [initandlisten]
2016-05-16T22:14:18.556+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/enabled is 'always'.
2016-05-16T22:14:18.556+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-16T22:14:18.556+0000 I CONTROL  [initandlisten]
2016-05-16T22:14:18.556+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/defrag is 'always'.
2016-05-16T22:14:18.557+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-16T22:14:18.557+0000 I CONTROL  [initandlisten]
rs0:PRIMARY> use ycsb
switched to db ycsb
rs0:PRIMARY> db.dropDatabase()
{ "dropped" : "ycsb", "ok" : 1 }
rs0:PRIMARY> exit
bye
ubuntu@ycsb-2:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://mongodb-docker-2/ycsb
[WARN]  Running against a source checkout. In order to get our runtime dependencies we'll have to invoke Maven. Depending on the state of your system, this may take ~30-45 seconds
[DEBUG]  Running 'mvn -pl com.yahoo.ycsb:mongodb-binding -am package -DskipTests dependency:build-classpath -DincludeScope=compile -Dmdep.outputFilterFile=true'
java -cp /home/ubuntu/YCSB/mongodb/conf:/home/ubuntu/YCSB/mongodb/target/mongodb-binding-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/com/allanbank/mongodb-async-driver/2.0.1/mongodb-async-driver-2.0.1.jar:/home/ubuntu/.m2/repository/org/apache/htrace/htrace-core4/4.1.0-incubating/htrace-core4-4.1.0-incubating.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-core-asl/1.9.4/jackson-core-asl-1.9.4.jar:/home/ubuntu/.m2/repository/org/hdrhistogram/HdrHistogram/2.1.4/HdrHistogram-2.1.4.jar:/home/ubuntu/YCSB/core/target/core-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/org/mongodb/mongo-java-driver/3.0.3/mongo-java-driver-3.0.3.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-mapper-asl/1.9.4/jackson-mapper-asl-1.9.4.jar com.yahoo.ycsb.Client -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://mongodb-docker-2/ycsb -load
YCSB Client 0.9.0-SNAPSHOT
Command line: -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://mongodb-docker-2/ycsb -load
Loading workload...
Starting test.
May 18, 2016 10:08:35 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Cluster created with settings {hosts=[mongodb-docker-2:27017], mode=SINGLE, requiredClusterType=UNKNOWN, serverSelectionTimeout='30000 ms', maxWaitQueueSize=500}
mongo client connection created with mongodb://mongodb-docker-2/ycsb
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
May 18, 2016 10:08:36 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: No server chosen by PrimaryServerSelector from cluster description ClusterDescription{type=UNKNOWN, connectionMode=SINGLE, all=[ServerDescription{address=mongodb-docker-2:27017, type=UNKNOWN, state=CONNECTING}]}. Waiting for 30000 ms before timing out
May 18, 2016 10:08:36 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:1, serverValue:51}] to mongodb-docker-2:27017
May 18, 2016 10:08:36 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Monitor thread successfully connected to server with description ServerDescription{address=mongodb-docker-2:27017, type=REPLICA_SET_PRIMARY, state=CONNECTED, ok=true, version=ServerVersion{versionList=[3, 2, 4]}, minWireVersion=0, maxWireVersion=4, electionId=7fffffff0000000000000007, maxDocumentSize=16777216, roundTripTimeNanos=2833828, setName='rs0', canonicalAddress=172.17.13.123:27017, hosts=[172.17.13.123:27017, 172.17.13.11:27017, 172.17.13.122:27017], passives=[], arbiters=[], primary='172.17.13.123:27017', tagSet=TagSet{[]}}
May 18, 2016 10:08:36 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:2, serverValue:52}] to mongodb-docker-2:27017
May 18, 2016 10:11:21 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Closed connection [connectionId{localValue:2, serverValue:52}] to mongodb-docker-2:27017 because the pool has been closed.
[OVERALL], RunTime(ms), 165381.0
[OVERALL], Throughput(ops/sec), 604.6643810353064
[TOTAL_GCS_PS_Scavenge], Count, 49.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 176.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.10642093106221391
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 49.0
[TOTAL_GC_TIME], Time(ms), 176.0
[TOTAL_GC_TIME_%], Time(%), 0.10642093106221391
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 9700.0
[CLEANUP], MinLatency(us), 9696.0
[CLEANUP], MaxLatency(us), 9703.0
[CLEANUP], 95thPercentileLatency(us), 9703.0
[CLEANUP], 99thPercentileLatency(us), 9703.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 1638.42806
[INSERT], MinLatency(us), 736.0
[INSERT], MaxLatency(us), 307711.0
[INSERT], 95thPercentileLatency(us), 2685.0
[INSERT], 99thPercentileLatency(us), 5687.0
[INSERT], Return=OK, 100000
ubuntu@ycsb-2:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://mongodb-docker-2/ycsb
[WARN]  Running against a source checkout. In order to get our runtime dependencies we'll have to invoke Maven. Depending on the state of your system, this may take ~30-45 seconds
[DEBUG]  Running 'mvn -pl com.yahoo.ycsb:mongodb-binding -am package -DskipTests dependency:build-classpath -DincludeScope=compile -Dmdep.outputFilterFile=true'
^CTraceback (most recent call last):
  File "./bin/ycsb", line 294, in <module>
    sys.exit(main())
  File "./bin/ycsb", line 267, in main
    maven_says = get_classpath_from_maven(project)
  File "./bin/ycsb", line 202, in get_classpath_from_maven
    "-Dmdep.outputFilterFile=true"])
  File "./bin/ycsb", line 152, in check_output
    output, unused_err = process.communicate()
  File "/usr/lib/python2.7/subprocess.py", line 791, in communicate
    stdout = _eintr_retry_call(self.stdout.read)
  File "/usr/lib/python2.7/subprocess.py", line 476, in _eintr_retry_call
    return func(*args)
KeyboardInterrupt
ubuntu@ycsb-2:~/YCSB$ mongo -host kube-worker-2
MongoDB shell version: 3.2.6
connecting to: kube-worker-2:27017/test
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
rs0:SECONDARY> exit
bye
ubuntu@ycsb-2:~/YCSB$ mongo -host kube-worker-3
MongoDB shell version: 3.2.6
connecting to: kube-worker-3:27017/test
Server has startup warnings:
2016-05-14T12:43:41.371+0000 I CONTROL  [initandlisten] ** WARNING: You are running this process as the root user, which is not recommended.
2016-05-14T12:43:41.371+0000 I CONTROL  [initandlisten]
2016-05-14T12:43:41.372+0000 I CONTROL  [initandlisten]
2016-05-14T12:43:41.372+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/enabled is 'always'.
2016-05-14T12:43:41.372+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-14T12:43:41.372+0000 I CONTROL  [initandlisten]
2016-05-14T12:43:41.372+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/defrag is 'always'.
2016-05-14T12:43:41.372+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-14T12:43:41.372+0000 I CONTROL  [initandlisten]
rs0:SECONDARY> exit
bye
ubuntu@ycsb-2:~/YCSB$ mongo -host kube-worker-1
MongoDB shell version: 3.2.6
connecting to: kube-worker-1:27017/test
Server has startup warnings:
2016-05-14T12:44:30.761+0000 I CONTROL  [initandlisten] ** WARNING: You are running this process as the root user, which is not recommended.
2016-05-14T12:44:30.762+0000 I CONTROL  [initandlisten]
2016-05-14T12:44:30.762+0000 I CONTROL  [initandlisten]
2016-05-14T12:44:30.762+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/enabled is 'always'.
2016-05-14T12:44:30.762+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-14T12:44:30.763+0000 I CONTROL  [initandlisten]
2016-05-14T12:44:30.763+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/defrag is 'always'.
2016-05-14T12:44:30.763+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-14T12:44:30.763+0000 I CONTROL  [initandlisten]
rs0:PRIMARY> use ycsb
switched to db ycsb
rs0:PRIMARY> db.dropDatabase()
{ "ok" : 1 }
rs0:PRIMARY> show dbs
local  1.043GB
rs0:PRIMARY> exit
bye
ubuntu@ycsb-2:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://kube-worker-1/ycsb
[WARN]  Running against a source checkout. In order to get our runtime dependencies we'll have to invoke Maven. Depending on the state of your system, this may take ~30-45 seconds
[DEBUG]  Running 'mvn -pl com.yahoo.ycsb:mongodb-binding -am package -DskipTests dependency:build-classpath -DincludeScope=compile -Dmdep.outputFilterFile=true'
java -cp /home/ubuntu/YCSB/mongodb/conf:/home/ubuntu/YCSB/mongodb/target/mongodb-binding-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/com/allanbank/mongodb-async-driver/2.0.1/mongodb-async-driver-2.0.1.jar:/home/ubuntu/.m2/repository/org/apache/htrace/htrace-core4/4.1.0-incubating/htrace-core4-4.1.0-incubating.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-core-asl/1.9.4/jackson-core-asl-1.9.4.jar:/home/ubuntu/.m2/repository/org/hdrhistogram/HdrHistogram/2.1.4/HdrHistogram-2.1.4.jar:/home/ubuntu/YCSB/core/target/core-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/org/mongodb/mongo-java-driver/3.0.3/mongo-java-driver-3.0.3.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-mapper-asl/1.9.4/jackson-mapper-asl-1.9.4.jar com.yahoo.ycsb.Client -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://kube-worker-1/ycsb -load
YCSB Client 0.9.0-SNAPSHOT
Command line: -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://kube-worker-1/ycsb -load
Loading workload...
Starting test.
May 18, 2016 10:13:25 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Cluster created with settings {hosts=[kube-worker-1:27017], mode=SINGLE, requiredClusterType=UNKNOWN, serverSelectionTimeout='30000 ms', maxWaitQueueSize=500}
mongo client connection created with mongodb://kube-worker-1/ycsb
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
May 18, 2016 10:13:25 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: No server chosen by PrimaryServerSelector from cluster description ClusterDescription{type=UNKNOWN, connectionMode=SINGLE, all=[ServerDescription{address=kube-worker-1:27017, type=UNKNOWN, state=CONNECTING}]}. Waiting for 30000 ms before timing out
May 18, 2016 10:13:25 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:1, serverValue:28}] to kube-worker-1:27017
May 18, 2016 10:13:25 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Monitor thread successfully connected to server with description ServerDescription{address=kube-worker-1:27017, type=REPLICA_SET_PRIMARY, state=CONNECTED, ok=true, version=ServerVersion{versionList=[3, 2, 4]}, minWireVersion=0, maxWireVersion=4, electionId=7fffffff0000000000000009, maxDocumentSize=16777216, roundTripTimeNanos=2493925, setName='rs0', canonicalAddress=172.17.13.46:27017, hosts=[172.17.13.45:27017, 172.17.13.44:27017, 172.17.13.46:27017], passives=[], arbiters=[], primary='172.17.13.46:27017', tagSet=TagSet{[]}}
May 18, 2016 10:13:25 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:2, serverValue:29}] to kube-worker-1:27017
May 18, 2016 10:16:33 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Closed connection [connectionId{localValue:2, serverValue:29}] to kube-worker-1:27017 because the pool has been closed.
[OVERALL], RunTime(ms), 188408.0
[OVERALL], Throughput(ops/sec), 530.7630249246316
[TOTAL_GCS_PS_Scavenge], Count, 48.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 156.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.08279903188824253
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 48.0
[TOTAL_GC_TIME], Time(ms), 156.0
[TOTAL_GC_TIME_%], Time(%), 0.08279903188824253
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 11628.0
[CLEANUP], MinLatency(us), 11624.0
[CLEANUP], MaxLatency(us), 11631.0
[CLEANUP], 95thPercentileLatency(us), 11631.0
[CLEANUP], 99thPercentileLatency(us), 11631.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 1870.01027
[INSERT], MinLatency(us), 813.0
[INSERT], MaxLatency(us), 1034239.0
[INSERT], 95thPercentileLatency(us), 3219.0
[INSERT], 99thPercentileLatency(us), 10751.0
[INSERT], Return=OK, 100000
ubuntu@ycsb-2:~/YCSB$ mongo -host kube-worker-1                                 MongoDB shell version: 3.2.6
connecting to: kube-worker-1:27017/test
Server has startup warnings:
2016-05-14T12:44:30.761+0000 I CONTROL  [initandlisten] ** WARNING: You are running this process as the root user, which is not recommended.
2016-05-14T12:44:30.762+0000 I CONTROL  [initandlisten]
2016-05-14T12:44:30.762+0000 I CONTROL  [initandlisten]
2016-05-14T12:44:30.762+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/enabled is 'always'.
2016-05-14T12:44:30.762+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-14T12:44:30.763+0000 I CONTROL  [initandlisten]
2016-05-14T12:44:30.763+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/defrag is 'always'.
2016-05-14T12:44:30.763+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-14T12:44:30.763+0000 I CONTROL  [initandlisten]
rs0:PRIMARY> use ycsb
switched to db ycsb
rs0:PRIMARY> db.dropDatabase()
{ "dropped" : "ycsb", "ok" : 1 }
rs0:PRIMARY> show dbs
local  1.146GB
rs0:PRIMARY> exit
bye
ubuntu@ycsb-2:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://kube-worker-1/ycsb
[WARN]  Running against a source checkout. In order to get our runtime dependencies we'll have to invoke Maven. Depending on the state of your system, this may take ~30-45 seconds
[DEBUG]  Running 'mvn -pl com.yahoo.ycsb:mongodb-binding -am package -DskipTests dependency:build-classpath -DincludeScope=compile -Dmdep.outputFilterFile=true'
java -cp /home/ubuntu/YCSB/mongodb/conf:/home/ubuntu/YCSB/mongodb/target/mongodb-binding-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/com/allanbank/mongodb-async-driver/2.0.1/mongodb-async-driver-2.0.1.jar:/home/ubuntu/.m2/repository/org/apache/htrace/htrace-core4/4.1.0-incubating/htrace-core4-4.1.0-incubating.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-core-asl/1.9.4/jackson-core-asl-1.9.4.jar:/home/ubuntu/.m2/repository/org/hdrhistogram/HdrHistogram/2.1.4/HdrHistogram-2.1.4.jar:/home/ubuntu/YCSB/core/target/core-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/org/mongodb/mongo-java-driver/3.0.3/mongo-java-driver-3.0.3.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-mapper-asl/1.9.4/jackson-mapper-asl-1.9.4.jar com.yahoo.ycsb.Client -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://kube-worker-1/ycsb -load
YCSB Client 0.9.0-SNAPSHOT
Command line: -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://kube-worker-1/ycsb -load
Loading workload...
Starting test.
May 18, 2016 10:18:16 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Cluster created with settings {hosts=[kube-worker-1:27017], mode=SINGLE, requiredClusterType=UNKNOWN, serverSelectionTimeout='30000 ms', maxWaitQueueSize=500}
mongo client connection created with mongodb://kube-worker-1/ycsb
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
May 18, 2016 10:18:16 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: No server chosen by PrimaryServerSelector from cluster description ClusterDescription{type=UNKNOWN, connectionMode=SINGLE, all=[ServerDescription{address=kube-worker-1:27017, type=UNKNOWN, state=CONNECTING}]}. Waiting for 30000 ms before timing out
May 18, 2016 10:18:16 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:1, serverValue:35}] to kube-worker-1:27017
May 18, 2016 10:18:16 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Monitor thread successfully connected to server with description ServerDescription{address=kube-worker-1:27017, type=REPLICA_SET_PRIMARY, state=CONNECTED, ok=true, version=ServerVersion{versionList=[3, 2, 4]}, minWireVersion=0, maxWireVersion=4, electionId=7fffffff0000000000000009, maxDocumentSize=16777216, roundTripTimeNanos=5229017, setName='rs0', canonicalAddress=172.17.13.46:27017, hosts=[172.17.13.45:27017, 172.17.13.44:27017, 172.17.13.46:27017], passives=[], arbiters=[], primary='172.17.13.46:27017', tagSet=TagSet{[]}}
May 18, 2016 10:18:16 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:2, serverValue:36}] to kube-worker-1:27017
May 18, 2016 10:21:18 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Closed connection [connectionId{localValue:2, serverValue:36}] to kube-worker-1:27017 because the pool has been closed.
[OVERALL], RunTime(ms), 182348.0
[OVERALL], Throughput(ops/sec), 548.4019566981815
[TOTAL_GCS_PS_Scavenge], Count, 48.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 173.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.0948735385087854
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 48.0
[TOTAL_GC_TIME], Time(ms), 173.0
[TOTAL_GC_TIME_%], Time(%), 0.0948735385087854
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 11484.0
[CLEANUP], MinLatency(us), 11480.0
[CLEANUP], MaxLatency(us), 11487.0
[CLEANUP], 95thPercentileLatency(us), 11487.0
[CLEANUP], 99thPercentileLatency(us), 11487.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 1807.64482
[INSERT], MinLatency(us), 603.0
[INSERT], MaxLatency(us), 4032511.0
[INSERT], 95thPercentileLatency(us), 2769.0
[INSERT], 99thPercentileLatency(us), 5795.0
[INSERT], Return=OK, 100000
ubuntu@ycsb-2:~/YCSB$ exit
logout
Connection to 172.17.13.212 closed.
eddy@dnetcloudssh:~$ ssh -A ubuntu@172.17.13.212
Welcome to Ubuntu 14.04.3 LTS (GNU/Linux 3.13.0-62-generic x86_64)

 * Documentation:  https://help.ubuntu.com/

  System information as of Wed May 18 22:04:33 UTC 2016

  System load:  0.3               Processes:           107
  Usage of /:   3.2% of 49.18GB   Users logged in:     1
  Memory usage: 2%                IP address for eth0: 172.17.13.212
  Swap usage:   0%

  Graph this data and manage this system at:
    https://landscape.canonical.com/

  Get cloud support with Ubuntu Advantage Cloud Guest:
    http://www.ubuntu.com/business/services/cloud


Last login: Wed May 18 22:04:34 2016 from 172.16.0.8
ubuntu@ycsb-2:~$ mongo -host kube-worker-1                                      MongoDB shell version: 3.2.6
connecting to: kube-worker-1:27017/test
Server has startup warnings:
2016-05-14T12:44:30.761+0000 I CONTROL  [initandlisten] ** WARNING: You are running this process as the root user, which is not recommended.
2016-05-14T12:44:30.762+0000 I CONTROL  [initandlisten]
2016-05-14T12:44:30.762+0000 I CONTROL  [initandlisten]
2016-05-14T12:44:30.762+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/enabled is 'always'.
2016-05-14T12:44:30.762+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-14T12:44:30.763+0000 I CONTROL  [initandlisten]
2016-05-14T12:44:30.763+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/defrag is 'always'.
2016-05-14T12:44:30.763+0000 I CONTROL  [initandlisten] **        We suggest setting it to 'never'
2016-05-14T12:44:30.763+0000 I CONTROL  [initandlisten]
rs0:PRIMARY> show dbs
local  1.251GB
ycsb   0.116GB
rs0:PRIMARY> use ycsb
switched to db ycsb
rs0:PRIMARY> db.dropDatabase()
{ "dropped" : "ycsb", "ok" : 1 }
rs0:PRIMARY> exit
bye
ubuntu@ycsb-2:~$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://kube-worker-1/ycsb
-bash: ./bin/ycsb: No such file or directory
ubuntu@ycsb-2:~$ cd YCSB/
ubuntu@ycsb-2:~/YCSB$ ./bin/ycsb load mongodb -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://kube-worker-1/ycsb
[WARN]  Running against a source checkout. In order to get our runtime dependencies we'll have to invoke Maven. Depending on the state of your system, this may take ~30-45 seconds
[DEBUG]  Running 'mvn -pl com.yahoo.ycsb:mongodb-binding -am package -DskipTests dependency:build-classpath -DincludeScope=compile -Dmdep.outputFilterFile=true'
java -cp /home/ubuntu/YCSB/mongodb/conf:/home/ubuntu/YCSB/mongodb/target/mongodb-binding-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/com/allanbank/mongodb-async-driver/2.0.1/mongodb-async-driver-2.0.1.jar:/home/ubuntu/.m2/repository/org/apache/htrace/htrace-core4/4.1.0-incubating/htrace-core4-4.1.0-incubating.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-core-asl/1.9.4/jackson-core-asl-1.9.4.jar:/home/ubuntu/.m2/repository/org/hdrhistogram/HdrHistogram/2.1.4/HdrHistogram-2.1.4.jar:/home/ubuntu/YCSB/core/target/core-0.9.0-SNAPSHOT.jar:/home/ubuntu/.m2/repository/org/mongodb/mongo-java-driver/3.0.3/mongo-java-driver-3.0.3.jar:/home/ubuntu/.m2/repository/org/codehaus/jackson/jackson-mapper-asl/1.9.4/jackson-mapper-asl-1.9.4.jar com.yahoo.ycsb.Client -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://kube-worker-1/ycsb -load
YCSB Client 0.9.0-SNAPSHOT
Command line: -db com.yahoo.ycsb.db.MongoDbClient -P workloads/workloada -threads 1 -p recordcount=100000 -p operationcount=1000 -p mongodb.url=mongodb://kube-worker-1/ycsb -load
Loading workload...
Starting test.
May 18, 2016 10:24:07 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Cluster created with settings {hosts=[kube-worker-1:27017], mode=SINGLE, requiredClusterType=UNKNOWN, serverSelectionTimeout='30000 ms', maxWaitQueueSize=500}
mongo client connection created with mongodb://kube-worker-1/ycsb
DBWrapper: report latency for each error is false and specific error codes to track for latency are: []
May 18, 2016 10:24:07 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: No server chosen by PrimaryServerSelector from cluster description ClusterDescription{type=UNKNOWN, connectionMode=SINGLE, all=[ServerDescription{address=kube-worker-1:27017, type=UNKNOWN, state=CONNECTING}]}. Waiting for 30000 ms before timing out
May 18, 2016 10:24:07 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:1, serverValue:40}] to kube-worker-1:27017
May 18, 2016 10:24:07 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Monitor thread successfully connected to server with description ServerDescription{address=kube-worker-1:27017, type=REPLICA_SET_PRIMARY, state=CONNECTED, ok=true, version=ServerVersion{versionList=[3, 2, 4]}, minWireVersion=0, maxWireVersion=4, electionId=7fffffff0000000000000009, maxDocumentSize=16777216, roundTripTimeNanos=2700730, setName='rs0', canonicalAddress=172.17.13.46:27017, hosts=[172.17.13.45:27017, 172.17.13.44:27017, 172.17.13.46:27017], passives=[], arbiters=[], primary='172.17.13.46:27017', tagSet=TagSet{[]}}
May 18, 2016 10:24:07 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Opened connection [connectionId{localValue:2, serverValue:41}] to kube-worker-1:27017
May 18, 2016 10:26:56 PM com.mongodb.diagnostics.logging.JULLogger log
INFO: Closed connection [connectionId{localValue:2, serverValue:41}] to kube-worker-1:27017 because the pool has been closed.
[OVERALL], RunTime(ms), 169173.0
[OVERALL], Throughput(ops/sec), 591.1108746667612
[TOTAL_GCS_PS_Scavenge], Count, 48.0
[TOTAL_GC_TIME_PS_Scavenge], Time(ms), 198.0
[TOTAL_GC_TIME_%_PS_Scavenge], Time(%), 0.11703995318401872
[TOTAL_GCS_PS_MarkSweep], Count, 0.0
[TOTAL_GC_TIME_PS_MarkSweep], Time(ms), 0.0
[TOTAL_GC_TIME_%_PS_MarkSweep], Time(%), 0.0
[TOTAL_GCs], Count, 48.0
[TOTAL_GC_TIME], Time(ms), 198.0
[TOTAL_GC_TIME_%], Time(%), 0.11703995318401872
[CLEANUP], Operations, 1.0
[CLEANUP], AverageLatency(us), 9612.0
[CLEANUP], MinLatency(us), 9608.0
[CLEANUP], MaxLatency(us), 9615.0
[CLEANUP], 95thPercentileLatency(us), 9615.0
[CLEANUP], 99thPercentileLatency(us), 9615.0
[INSERT], Operations, 100000.0
[INSERT], AverageLatency(us), 1675.75186
[INSERT], MinLatency(us), 713.0
[INSERT], MaxLatency(us), 331519.0
[INSERT], 95thPercentileLatency(us), 2627.0
[INSERT], 99thPercentileLatency(us), 4291.0
[INSERT], Return=OK, 100000
```



