
```sh
oc project openshift-infra

oc create -f - <<API
apiVersion: v1
kind: ServiceAccount
metadata:
  name: metrics-deployer
secrets:
- name: metrics-deployer
API
```

```sh
oadm policy add-role-to-user edit system:serviceaccount:openshift-infra:metrics-deployer
oadm policy add-cluster-role-to-user cluster-reader system:serviceaccount:openshift-infra:heapster 
oc secrets new metrics-deployer nothing=/dev/null
```
```sh
oc process -f /etc/origin/examples/infrastructure-templates/enterprise/metrics-deployer.yaml -v HAWKULAR_METRICS_HOSTNAME=hawkular-metrics.openshift.ck.osecloud.com,USE_PERSISTENT_STORAGE=false,MASTER_URL=https://ec2-52-25-255-159.us-west-2.compute.amazonaws.com:8443 | oc create -f -
```

#### Edit /etc/origin/master/master-config.yaml
> Add    
metricsPublicURL: https://hawkular-metrics.openshift.ck.osecloud.com/hawkular/metrics

```sh
systemctl restart atomic-openshift-master
```




