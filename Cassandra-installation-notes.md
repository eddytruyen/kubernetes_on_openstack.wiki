## Cassandra native
### Resource errors reported: cassandra runs in degraded mode

Most helpful links: 
http://docs.datastax.com/en/cassandra/2.0/cassandra/troubleshooting/trblshootInsufficientResources_r.html

http://stackoverflow.com/questions/9361816/maximum-number-of-processes-in-linux


First I changed `/etc/security/limits.d/cassandra` as follows
```
cassandra        -       memlock         unlimited
cassandra        -       nofile          100000
cassandra        -       as              unlimited
cassandra        -       nproc           32768
root             -       memlock         unlimited
root             -       nofile          100000
root             -       as              unlimited
root             -       nproc           32768
```

I also added a line to /etc/sysctl.conf: `vm.max_map_count = 131072`



Finally 
I added to `/etc/pam.d/common-session`
```
session required        pam_limits.so
```

Now when i restart the cassandra service the requested limits are applied.

However these limits are not applied to the service after a reboot. This is because during a boot the initscript for cassandra is executed and then the limits set by the linux kernel in fork.c apply. Generally the number of processes is computed in the source as `total ram/128`. It is defined in the source as `RLIMIT_PROC`.

So the best way to solve this problem is to run cassandra on a server with enough ram.


