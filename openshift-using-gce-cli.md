```sh
gcloud auth login

export SSHKEY=`cat ~/.ssh/id_rsa.pub`

gcloud compute --project "neon-griffin-127116" instance-templates create "origin" \
--machine-type "n1-standard-1" \
--network "default" \
--metadata "ssh-keys=cjonagam:$SSHKEY" \
--maintenance-policy "MIGRATE" \
--scopes neon-griffin-127116@appspot.gserviceaccount.com="https://www.googleapis.com/auth/cloud-platform" \
--tags "http-server","https-server" \
--image "/centos-cloud/centos-7-v20160418" \
--boot-disk-size "30" --boot-disk-type "pd-ssd" \
--boot-disk-device-name "origin"


gcloud compute --project "neon-griffin-127116" \
instance-groups managed create "ose" \
--zone "us-central1-b" \
--base-instance-name "ose" \
--template "origin" --size "2"

ssh cjonagam@openshift.i63.io
sudo su -
htpasswd -c /etc/origin/htpasswd admin 
htpasswd -c /etc/origin/htpasswd user01 
```