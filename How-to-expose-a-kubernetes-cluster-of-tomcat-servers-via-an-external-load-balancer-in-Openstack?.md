I used juju to deploy kubernetes on Openstack: see [here](https://github.com/eddytruyen/kubernetes_on_openstack/wiki/Deploying-a-multinode-kubernetes-cluster-on-openstack-via-juju).

Normally to expose services to the public Internet you configure the service type as 'loadBalancer'. However, the juju bundle doesn't come with support for integrating with Openstack's networking service to setup a load balancer in automated way. 

So I have to do this manually. The solution is to configure the service type as `nodePort` type. This exposes on each node the service on physical port, in this case `30001`. 


```
apiVersion: v1
kind: Service
metadata:
  name: tomcat-service
spec:
  ports:
  - port: 80
    # the port that this service should serve on
    # the container on each pod to connect to, can be a name
    # (e.g. 'www') or a number (e.g. 80)
    targetPort: 8080
    protocol: TCP
    nodePort: 30001
  # just like the selector in the replication controller,
  # but this time it identifies the set of pods to load balance
  # traffic to.
  selector:
    app: tomcat
  type: NodePort
```

```
apiVersion: v1
kind: ReplicationController
metadata:
  name: tomcat-controller
spec:
  replicas: 2
  # selector identifies the set of Pods that this
  # replication controller is responsible for managing
  selector:
    app: tomcat
  # podTemplate defines the 'cookie cutter' used for creating
  # new pods when necessary
  template:
    metadata:
      labels:
        # Important: these labels need to match the selector above
        # The api server enforces this constraint.
        app: tomcat
    spec:
      containers:
      - name: tomcat
        image: tomcat:8.0-jre7
        ports:
        - containerPort: 8080
```

I created in the openstack dashboard a load balancer pool using the above `nodePort`, i.e `30001`.

