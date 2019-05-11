1. Create a manager machine and 2 worker machines.
```
$docker-machine create --driver virtualbox manager
$docker-machine create --driver virtualbox worker1
$docker-machine create --driver virtualbox worker2

$docker-machine env manager
the output looks like:
export DOCKER_HOST="tcp://192.168.99.103:2376"
export DOCKER_CERT_PATH="/Users/binodraj-pandey/.docker/machine/machines/manager"
export DOCKER_MACHINE_NAME="manager"
# Run this command to configure your shell: 
# eval $(docker-machine env manager)

$docker-machine ls
NAME      ACTIVE   DRIVER       STATE     URL                         SWARM   DOCKER     ERRORS
manager   -        virtualbox   Running   tcp://192.168.99.103:2376           v18.09.6   
worker1   -        virtualbox   Running   tcp://192.168.99.104:2376           v18.09.6   
worker2   -        virtualbox   Running   tcp://192.168.99.105:2376           v18.09.6 

$docker-machine ip manager
192.168.99.103  
```
2. SSH into the manager, worker1 and worker2.
```
In New Terminal for the manager:
$docker-machine ssh manager

In another terminal for worker1
$docker-machine ssh worker1

In another new terminal for worker2
$docker-machine ssh worker2
```
3. Initialize the docker swarm 

`docker@manager:~$ docker swarm init --advertise-addr 192.168.99.103`

where `192.168.99.103` is the ip address of the manager.

4. So far we have created only one node (manager) to view the result.</br>
`docker@manager:~$ docker node ls`

5. In order to add workers to this swarm, hit the following command in manager machine.
```
docker@manager:~$docker swarm join-token worker 
copy the command produced and hit in to the worker1 and worker2.
docker@worker1:~$ docker swarm join --token SWMTKN-1-27sjbvuiwgojuklnddadfxs5hq5a1kpwkx0i2nzxcc2d339d3f-28btg9bjl3j5h1g7zsfqcsa3j 192.168.99.103:2377
docker@worker2:~$ docker swarm join --token SWMTKN-1-27sjbvuiwgojuklnddadfxs5hq5a1kpwkx0i2nzxcc2d339d3f-28btg9bjl3j5h1g7zsfqcsa3j 192.168.99.103:2377
```

