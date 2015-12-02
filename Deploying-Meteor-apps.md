
## Inside meteor project
`meteor build --architecture=os.linux.x86_64 ./`  
`meteor bundle out.tar.gz`  
`mv out.tar.gz temp/out.tar.gz`  

```sh
docker run -d \
    -e ROOT_URL=http://yourapp.com \
    -e MONGO_URL=mongodb://localhost:27017 \
    -e MONGO_OPLOG_URL=mongodb://oplog_url \
    -v `pwd`/temp/out.tar.gz:/bundle \
    -p 8088:80 \
    meteorhacks/meteord:base
```

##publishing to playstore

`meteor build ~/out --server http:/myserver:8088 `  
`cd ~/out/`   
`keytool -genkey -alias i63-shop-admin -keyalg RSA -keysize 2048 -validity 10000`  
`jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 release-unsigned.apk i63-shop-admin`    
`/Users/yc04535/android-sdk/build-tools/22.0.1/zipalign 4 release-unsigned.apk shop-admin-prod-1.apk`    
 