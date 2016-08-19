> This is available on Openshift >= 3.2 version of openshift
>  This use case is to run a specific docker container (veermuchandi/welcome) on all nodes (or a set nodes with specific label)

> Enable HostPorts expose on Openshift

```sh
oc edit scc restricted  #as system:admin user

# change allowHostPorts: true   and save
```

> myDaemonset.yaml   

```yml
apiVersion: extensions/v1beta1
kind: DaemonSet
metadata:
  name: welcome
spec:
  template:
    metadata:
      name: welcome
      labels:
        daemon: welcome
    spec:
      containers:
      - name: c
        image: veermuchandi/welcome
        ports:
        - containerPort: 8080
          hostPort: 8080
          name: serverport
```

```sh
oc create -f myDaemonset.yaml  #with system:admin user
```
