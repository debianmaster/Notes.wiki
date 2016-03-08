
## To setup a internal registry 
```sh
npm install -g reggie
reggie-server -d ~/.reggie
```

## To publish a priv package
> cd to the folder which has package.json  
  
```sh
npm --registry=http://reggie-url/ publish
```
## To use private package that is published
```sh
npm --registry=http://reggie-url/ install my-private-pkg
```




