### Swarm master: consul container crashes.

Reinstall was problematic because container could not connect with daemon
The problem was that the install script should sleep 5 seconds so the daemon is completely ready
Now it is running again

Consul Crashed aqain.

Log container:
2 errors: 
* panic: Timeout starting MDB transaction, potential deadlock 
* WARNING: It is highly recommended to set GOMAXPROCS higher than 1

Helpful links 
* panic: https://github.com/hashicorp/consul/issues/1239
* GOMAXPROCS warning: https://groups.google.com/forum/#!msg/consul-tool/qewFEqgAoF8/b9hxhmy1v6gJ

Cause of error:
* panic: bug in consul in version 0.4; this bug is removed in version 0.6
   
Resolution:
* run docker consul image of version 0.6
* problem: official docker image of consul does not support versions higher than 0.4
* I used another docker image: https://hub.docker.com/r/gliderlabs/consul/
* Docker run command to start consul: The agent command must be explicitly added to docker, -data-dir option is mandatory and -client=0.0.0.0 fixes the problem that consul docker container accepts connections from localhost or OpenStack IP address:

```
docker run -d -p 8500:8500 --name=consul gliderlabs/consul:0.6  agent -server -bootstrap -data-dir=/data/consul -client=0.0.0.0 
```  

## Old container images may cause the scheduler to not matching nodes while all nodes are empty

`docker  -H ${MASTER_IP}:4000 ps --filter status=exited` shows all stopped containers.


