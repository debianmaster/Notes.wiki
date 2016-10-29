#!/bin/bash
yum update -y
subscription-manager register --username=cjonagam --password=Earth@1010 --force

subscription-manager attach --pool=$(subscription-manager list --available --matches "Red Hat OpenShift Container Platform" --pool-only)

subscription-manager repos --disable='*'

subscription-manager repos --enable="rhel-7-server-rpms" --enable="rhel-7-server-extras-rpms" --enable="rhel-7-server-ose-3.3-rpms"

yum install docker-1.10.3 -y

systemctl restart docker

yum install atomic-openshift-clients.x86_64 -y 

sed -i '/OPTIONS=.*/c\OPTIONS="--selinux-enabled --insecure-registry 172.30.0.0/16"' \
/etc/sysconfig/docker

echo "ssh-rsa t+Gi8gtmZatAMBRaWDki+YxnhVx80EJXQAvaiqn root@ip-172-31-20-175.ec2.internal" >> /root/.ssh/authorized_keys

