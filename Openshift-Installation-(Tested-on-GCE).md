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
./openshift start --public-master=https://prod.i63.io:8443
```

> To go another terminal


```sh
 chmod +x osadm
./osadm registry --config=openshift.local.config/master/admin.kubeconfig \
--credentials=openshift.local.config/master/openshift-registry.kubeconfig
```
 