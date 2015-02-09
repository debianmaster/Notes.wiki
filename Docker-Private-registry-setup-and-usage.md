>  If  sv2lxrmp14   is the server name

## Running registry
`sudo docker run -p 5000:5000 registry`  


## Pushing to registry
`sudo docker tag widget:latest sv2lxrmp14:5000/widget:latest`    
`sudo docker push sv2lxrmp14:5000/widget:latest`  

## Pulling from registry
`sudo docker pull sv2lxrmp14:5000/widget:latest`  

## To rename image name
`sudo docker tag sv2lxrmp14:5000/widget:latest widget:latest`  
