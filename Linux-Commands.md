### find all files of size greater than 50mb  
`find / -type f -size +50000k -exec ls -lh {} \; | awk '{ print $9 ": " $5 }'`

### article on uptime
http://www.howtogeek.com/194642/understanding-the-load-average-on-linux-and-other-unix-like-systems/


### convert json to yml 
```sh
for i in $(find . -name '*.json');do  python -c 'import sys,json,yaml;print(yaml.safe_dump(json.loads(sys.stdin.read()), default_flow_style=False))' < $i > ${i/json/yaml};done
```