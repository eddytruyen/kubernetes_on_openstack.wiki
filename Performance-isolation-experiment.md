### Installing glassfish into a container

Baseimage: debian:jessie or ubuntu:trusty

Install Java oracle 7 using these instructions: http://www.webupd8.org/2012/06/how-to-install-oracle-java-7-in-debian.html

Download and unzip java_ee: http://www.oracle.com/technetwork/java/javaee/downloads/java-ee-sdk-7-web-downloads-1956240.html

create start file in /usr/local/bin:
```
 #!/bin/bash

/glassfish4/glassfish/bin/asadmin start-domain
tail -f /dev/null
```
The last tail instruction is necessary to prevent the container from exiting, even when it runs in detached mode.
More info over this issue: http://stackoverflow.com/questions/30209776/docker-container-will-automatically-stop-after-docker-run-d

Running a container: run -d decomads/glassfish:debian start-glassfish.sh