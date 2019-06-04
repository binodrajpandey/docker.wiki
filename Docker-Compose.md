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
In this docker compose file, we have 4 services.
1. mysql
2. cassandra
3. batch 
4. start_dependencies

We have created an extra service called `start_dependencies` in order to verify that MySQL and Cassandra services are up and running. This service will ping to verify if the dependent services are running.
```
$docker-compose run --rm start_dependencies
Creating network "usergram-processor_mynet" with driver "bridge"
Creating mysqlhost ... done
Creating cassandra ... done
Waiting for mysqlhost to listen on 3306...
sleeping
sleeping
Waiting for cassandra to listen on 9042...
sleeping
sleeping
sleeping
sleeping
PCN-490:usergram-processor binodraj-pandey$
```
once these dependencies are up and running, hit the following command to run your actual service.
`docker-compose up batch`