```
version: '3'
services:
 batch:
  build: ./
  container_name: batch
  depends_on:
  - mysqlhost
  - cassandra
  networks:
  - mynet
 mysqlhost:
  image: mysql
  container_name: mysqlhost
  volumes: 
  - ~/datadir:/var/lib/mysql
  ports:
  - "3306:3306"
  restart: always
  environment:
   MYSQL_ROOT_PASSWORD: root
   MYSQL_ROOT_HOST: '%'
  networks:
  - mynet
 cassandra:
  image: cassandra
  container_name: cassandra
  ports:
  - 9042:9042
  volumes:
  - ~/project/cassandra/datadir:/var/lib/cassandra
  networks:
  - mynet
 start_dependencies:
    image: dadarek/wait-for-dependencies
    depends_on:
      - mysqlhost
      - cassandra
    networks:
    - mynet
    command: mysqlhost:3306 cassandra:9042
   
networks:
  mynet:
    driver: bridge
```