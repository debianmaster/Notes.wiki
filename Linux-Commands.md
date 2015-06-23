find all files of size greater than 50mb  
`find / -type f -size +50000k -exec ls -lh {} \; | awk '{ print $9 ": " $5 }'`

articlet on uptime
http://www.howtogeek.com/194642/understanding-the-load-average-on-linux-and-other-unix-like-systems/
