## Basic Commands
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
3. Stop machines and remove it.
```
$ docker-machine stop worker1
$ docker-machine stop worker2
$ docker-machine stop manager
$ docker-machine rm worker1
$ docker-machine rm worker2
$ docker-machine rm manager
```
4. Start machine
```
docker-machine start node-1
```