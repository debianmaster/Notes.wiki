> This is a single node installation for openshift origin
> Assuming prod.i63.io is your server  , ssh to prod.i63.io


### Install Dependencies and compile origin code

```sh
cd /usr/src/
yum install git
git clone https://github.com/openshift/origin.git
yum install go
cd origin/
make clean build
cd _output/local/bin/linux/amd64
```

### Install Docker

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

### Prepare executables
`chmod +x oadm`


### Generate master and node configurations
```sh
./openshift start   --public-master='https://prod.i63.io:8443' \
--master='https://prod.i63.io:8443' --cors-allowed-origins=['prod.i63.io'] \
--write-config=/openshift.local.config
```

### Set subdomain so requests can be accepted on *.prod.i63.io

```sh
vi /openshift.local.config/master/master-config.yaml
```

```yml
routingConfig:
  subdomain: prod.i63.io
```

`./oc edit scc privileged --config=/openshift.local.config/master/admin.kubeconfig`  
```yml
users:
- system:serviceaccount:openshift-infra:build-controller
- system:serviceaccount:default:router
```
> Add "system:serviceaccount:default:router" as shown above

### create router service account and create router
```sh
echo     '{"kind":"ServiceAccount","apiVersion":"v1","metadata":{"name":"router"}}' \
| ./oc create --config=/openshift.local.config/master/admin.kubeconfig -f -
```

```sh
./oadm router default --replicas=1 \
    --credentials='/openshift.local.config/master/openshift-router.kubeconfig' \
    --service-account=router --config=/openshift.local.config/master/admin.kubeconfig
```
> In command above   "default"  is the project name, if you want router on a different project then replace router   , this is a hack as of now, there might be more clean method


###  Start master and node services on prod.i63.io
```sh
./openshift start --master-config=/openshift.local.config/master/master-config.yaml \
--node-config=/openshift.local.config/node-prod-i63-io/node-config.yaml
```

### Enable registry
`./oadm registry --config=/openshift.local.config/master/admin.kubeconfig \
    --credentials=/openshift.local.config/master/openshift-registry.kubeconfig `

### Configure image streams

```sh
cd /usr/src
git clone https://github.com/openshift/openshift-ansible
IMAGESTREAMDIR="/usr/src/origin/_output/local/bin/linux/amd64/openshiftansible/roles/openshift_examples/files/examples/v1.1/image-streams"; \
DBTEMPLATES="/usr/src/origin/_output/local/bin/linux/amd64/openshiftansible/roles/openshift_examples/files/examples/v1.1/db-templates"; \
QSTEMPLATES="/usr/src/origin/_output/local/bin/linux/amd64/openshiftansible/roles/openshift_examples/files/examples/v1.1/quickstart-templates"

./oc create -f $IMAGESTREAMDIR/image-streams-rhel7.json -n openshift --config=/openshift.local.config/master/admin.kubeconfig

./oc create -f $DBTEMPLATES -n openshift --config=/openshift.local.config/master/admin.kubeconfig
```