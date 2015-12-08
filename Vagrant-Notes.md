### Spin up Ubuntu with vagrant
```sh
vagrant init ubuntu https://cloud-images.ubuntu.com/vagrant/trusty/current/trusty-server-cloudimg-i386-vagrant-disk1.box
```

### Spin up Centos 7 with vargrant
> Assuming you already have vagrant installed
```sh
vagrant box add https://github.com/tommy-muehle/puppet-vagrant-boxes/releases/download/1.1.0/centos-7.0-x86_64.box --name centos7
vagrant init centos7
vagrant up
vagrant ssh
```