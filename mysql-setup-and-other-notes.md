### setup on mac
```sh
brew install mysql
sudo chown -R mysql:mysql /usr/local/var/mysql/
sudo -E /usr/local/Cellar/mysql/5.7.11/support-files/mysql.server start
```
##### Other steps that may be needed
`brew services start mysql`
