### Install on Mac

###### Installing kubectl commandline tool 
http://kubernetes.io/docs/getting-started-guides/minikube/#download-kubectl


```sh
curl -Lo kubectl http://storage.googleapis.com/kubernetes-release/release/v1.3.0/bin/darwin/amd64/kubectl && chmod +x kubectl && sudo mv kubectl /usr/local/bin/
````

>  http://blog.kubernetes.io/2016/07/minikube-easily-run-kubernetes-locally.html 

###### Intalling minikube for Mac OSX 64

```sh
curl -Lo minikube https://storage.googleapis.com/minikube/releases/latest/minikube-darwin-amd64 && chmod +x minikube && sudo mv minikube /usr/local/bin/
```