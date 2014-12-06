find all files of size greater than 50mb  
`find / -type f -size +50000k -exec ls -lh {} \; | awk '{ print $9 ": " $5 }'`