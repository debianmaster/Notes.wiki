```sh
mkdir ansible-scripts/
cd ansible-scripts/
git clone https://github.com/2015-Middleware-Keynote/demo-ansible.git
cd demo-ansible
git checkout demo-ansible-2.1.2
cd ..
git clone https://github.com/openshift/openshift-ansible.git
cd openshift-ansible
git fetch origin :remotes/origin/openshift-ansible-3.0.47-6
git checkout openshift-ansible-3.0.47-6
cd ../demo-ansible
```

#### Edit ./playbooks/subscriptions_and_repos.yml
Replace   
subscription-manager repos --enable=rhel-7-server-ose-3.1-rpms
With   
subscription-manager repos --enable=rhel-7-server-ose-3.2-rpms

#### Edit ./playbooks/openshift_setup.yml
Replace  
name: Install docker 1.8.2
With   
name: Install docker 1.9.1
  

#### Edit ./playbooks/openshift_setup.yml
Replace  
name: docker-1.8.2   
With   
name: docker-1.9.1  


## setup cluster
./run.py --no-confirm --verbose --cluster-id oseworkshop --num-nodes 1 --num-infra 1 --master-instance-type t2.large --infra-instance-type c3.xlarge --node-instance-type r3.large --run-smoke-tests --num-smoke-test-users 70 --keypair ck_workshop --r53-zone ck.osecloud.com --rhsm-user email@email.com --rhsm-pass pass --region us-west-2 --ami ami-775e4f16

