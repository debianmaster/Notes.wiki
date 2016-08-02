## To clear all projects for all users with specific username pattern


```sh
for i in {10..20} ; 
do 
oc login --insecure-skip-tls-verify=true https://openshift.workshop.ck.osecloud.com:8443 -u user$i -p supersecret
sleep 1
oc delete all --all
done;
```

> Create oc web shell for users
```sh
for i in {10..20} ; 
do 
oc new-app debianmaster/ose-client:v4 --name=user$i
oc expose svc/user$i
sleep 1
done;
```

> If you see privileges related errors

`oadm policy add-scc-to-group anyuid system:authenticated`
`oc edit scc privileged`
`oc edit scc restricted` 



