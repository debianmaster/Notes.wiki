For doing some activity after commit is done. create this file 

.git/hooks/post-commit
```sh
#!/bin/sh
open http://google.com
```

```sh
chmod +x .git/hooks/post-commit
```

commit something to git origin and you will see google will be opened.