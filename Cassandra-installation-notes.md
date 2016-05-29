## Cassandra native
### Resource errors reported: cassandra runs in degraded mode

Most helpful links: 
http://docs.datastax.com/en/cassandra/2.0/cassandra/troubleshooting/trblshootInsufficientResources_r.html

http://stackoverflow.com/questions/9361816/maximum-number-of-processes-in-linux


First I changed `/etc/security/limits.d/cassandra` as follows
```
cassandra  -  memlock  unlimited
cassandra  -  nofile   100000
cassandra  -  as       unlimited
cassandra  -  nproc    32768
```

Didn't work

Then I copied these lines also in /etc/security/limits.conf

I also added 
```
root  -  memlock  unlimited
root  -  nofile   100000
root  -  as       unlimited
root  -  nproc    32768
```
Didn't work

I also added a line to /etc/sysctl.conf: `vm.max_map_count = 131072`

Didn't work

When I looked up the limits of the cassandra process it showed that the nproc was overridden by another limit:

```
$ sudo more /proc/<PiD of cassandra>limits
....
number of open processes 31743

```
This limit was set by ulimit

```
$ ulimit -u
31743
```

I tried setting the limit to 32768 but this operation was not permitted. `sudo ulimit -u 32768` didn't work. So I `sudo su`ed and than was able to set the limit sucessfully: `ulimit -u 32768`

The degraded mode error disappeared.

Can I solve this problem more permanently because when I log out of the root session the ulimit limit is reset to 31748. Also can I solve it without running cassandra as root?

I tried to add `kernel.pid_max = 32768` to /etc/sysctl.conf as described by http://stackoverflow.com/questions/9361816/maximum-number-of-processes-in-linux.
But this didn't work





