> You need to have cluster adimin privilages  

### edit scc
```sh
oc edit scc restricted 
or
oc edit scc restricted --config=/openshift.local.config/master/admin.kubeconfig  
```

> Change runAsUser  type  to RunAsAny

```sh
- SETGID
runAsUser:
  type: RunAsAny
seLinuxContext:
  type: MustRunAs
supplementalGroups:
  type: RunAsAny
```


