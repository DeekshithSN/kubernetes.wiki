# Init containers 

   A Pod can have multiple containers running apps within it, but it can also have one or more init containers, which are run before the app containers are started.

Init containers are exactly like regular containers, except:
- Init containers always run to completion.
- Each init container must complete successfully before the next one starts.

**Differences from regular containers**:

Init containers support all the fields and features of app containers, including resource limits, volumes, and security settings. However, the resource requests and limits for an init container are handled differently, as documented below

**Resources**```
```Given the ordering and execution for init containers, the following rules for resource usage apply:```

```The highest of any particular resource request or limit defined on all init containers is the effective init request/limit```
```The Pod's effective request/limit for a resource is the higher of:```
```the sum of all app containers request/limit for a resource```
```the effective init request/limit for a resource```
```Scheduling is done based on effective requests/limits, which means init containers can reserve resources for initialization that are not used during the life of the Pod.```
```The QoS (quality of service) tier of the Pod's effective QoS tier is the QoS tier for init containers and app containers alike.```
```Quota and limits are applied based on the effective Pod request and limit.```

Also, init containers do not support lifecycle, livenessProbe, readinessProbe, or startupProbe because they must run to completion before the Pod can be ready.

If you specify multiple init containers for a Pod, kubelet runs each init container sequentially. Each init container must succeed before the next can run. When all of the init containers have run to completion, kubelet initializes the application containers for the Pod and runs them as usual.