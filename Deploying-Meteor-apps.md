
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

