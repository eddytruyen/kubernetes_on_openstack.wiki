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




