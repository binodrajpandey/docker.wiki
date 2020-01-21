Welcome to the docker wiki!
## Copy volume
```
docker cp /file/gram.txt 2b8f8989d6c6:/file/gram.txt
```
where /file/file.csv is host(local) file path and 2b8f8989d6c6:/file/file.csv is the container file path, shown by container id and path

## Import file to cassandra
```
use gmagent_test;
copy gram from 'gram.txt';
```