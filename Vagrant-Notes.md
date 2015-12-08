### Spin up Centos 7 with vargrant
```sh
mkdir workspace
cd workspace
vagrant box add https://github.com/tommy-muehle/puppet-vagrant-boxes/releases/download/1.1.0/centos-7.0-x86_64.box --name centos7
vagrant init centos7
vagrant up
```