## To clear all projects for all users with specific username pattern


```sh
for i in {10..20} ; 
do 
oc login --insecure-skip-tls-verify=true https://openshift.workshop.ck.osecloud.com:8443 -u user$i -p supersecret
sleep 1
oc delete all --all
done;
```
