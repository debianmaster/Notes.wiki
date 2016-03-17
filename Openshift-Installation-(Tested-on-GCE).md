> This is a single node installation for openshift origin
> Assuming prod.i63.io is your server  , ssh to prod.i63.io

```sh
cd /usr/src/
yum install git
git clone https://github.com/openshift/origin.git
yum install go
cd origin/
make clean build
cd _output/local/bin/linux/amd64
```

```sh
$ tee /etc/yum.repos.d/docker.repo <<-'EOF'
[dockerrepo]
name=Docker Repository
baseurl=https://yum.dockerproject.org/repo/main/centos/$releasever/
enabled=1
gpgcheck=1
gpgkey=https://yum.dockerproject.org/gpg
EOF
```

```sh
yum install docker-engine
systemctl restart docker
```

> Method 1  
```sh
./openshift start --public-master=https://prod.i63.io:8443
chmod +x osadm
./osadm registry --config=openshift.local.config/master/admin.kubeconfig \
--credentials=openshift.local.config/master/openshift-registry.kubeconfig
```  


> Method 2
```sh
./openshift start   --public-master='https://prod.i63.io:8443'  --master='https://prod.i63.io:8443' --cors-allowed-origins=['prod.i63.io'] --write-config=/openshift.local.config
```
```sh
vi /openshift.local.config/master/master-config.yaml
```
```yml
routingConfig:
  subdomain: prod.i63.io
```


```sh
./openshift start --master-config=/openshift.local.config/master/master-config.yaml  --node-config=/openshift.local.config/node-prod-i63-io/node-config.yaml
```

```sh
oadm router default --replicas=1 \
    --credentials='/openshift.local.config/master/openshift-router.kubeconfig' \
    --service-account=router --config=/openshift.local.config/master/admin.kubeconfig
```
```sh
echo     '{"kind":"ServiceAccount","apiVersion":"v1","metadata":{"name":"router"}}'     | ./oc create --config=/openshift.local.config/master/admin.kubeconfig
 -f -
```