1. Create manager and worker machines and login to them using [docker-machine](https://github.com/binodrajpandey/docker/wiki/docker-machine)
2. Initialize the docker swarm in manager node

```
docker@manager:~$ docker swarm init --advertise-addr 192.168.99.103
```

where `192.168.99.103` is the ip address of the manager.

3. So far we have created only one node (manager) to view the result.

```
docker@manager:~$ docker node ls
```

4. In order to add workers to this swarm, hit the following command in the manager.
```
docker@manager:~$docker swarm join-token worker 
```
Now, copy above command produced and hit in to the worker1 and worker2.
```
docker@worker1:~$ docker swarm join --token SWMTKN-1-27sjbvuiwgojuklnddadfxs5hq5a1kpwkx0i2nzxcc2d339d3f-28btg9bjl3j5h1g7zsfqcsa3j 192.168.99.103:2377

docker@worker2:~$ docker swarm join --token SWMTKN-1-27sjbvuiwgojuklnddadfxs5hq5a1kpwkx0i2nzxcc2d339d3f-28btg9bjl3j5h1g7zsfqcsa3j 192.168.99.103:2377

docker@manager:~$ docker node ls
```
5. Run Container on docker swarm
```
docker@manager:~$ docker service create --replicas 3 -p 80:80 --name web nginx
docker@manager:~$ docker service ls
ID                  NAME                MODE                REPLICAS            IMAGE               PORTS
0l5zvrjwuduq        web                 replicated          3/3                 nginx:latest        *:80->80/tcp
```
6. Now check in the browser: for example
```
http://192.168.99.103/
http://192.168.99.104/
http://192.168.99.105/
```
Those are the IPs of manager, worker1 and worker2 respectively. So, now nginx server is running in all the machine with port 80.

7. scale up/down 
```
docker@manager:~$ docker service scale web=4
docker@manager:~$ docker service ls
ID                  NAME                MODE                REPLICAS            IMAGE               PORTS
0l5zvrjwuduq        web                 replicated          4/4                 nginx:latest        *:80->80/tcp
docker@manager:~$ docker service ps web
ID                  NAME                IMAGE               NODE                DESIRED STATE       CURRENT STATE            ERROR               PORTS
u4110pi1v0x7        web.1               nginx:latest        manager             Running             Running 6 minutes ago                        
hytg13u8weeq        web.2               nginx:latest        worker1             Running             Running 6 minutes ago                        
pti21npm4joh        web.3               nginx:latest        worker2             Running             Running 6 minutes ago                        
bvb4apo4i99v        web.4               nginx:latest        manager             Running             Running 53 seconds ago 
``` 
8. Inspect docker node:
```
docker@manager:~$ docker node inspect worker1
docker@manager:~$ docker node inspect self
```
9. Update service like update image:
```
docker@manager:~$ docker service update --image nginx:1.14.0 web

docker@manager:~$ docker service ps web
ID                  NAME                IMAGE               NODE                DESIRED STATE       CURRENT STATE                 ERROR               PORTS
bebf0y0ommr7        web.1               nginx:1.14.0        manager             Running             Running 30 seconds ago                            
u4110pi1v0x7         \_ web.1           nginx:latest        manager             Shutdown            Shutdown 53 seconds ago                           
naxu111rv9ll        web.2               nginx:1.14.0        worker1             Running             Running about a minute ago                        
hytg13u8weeq         \_ web.2           nginx:latest        worker1             Shutdown            Shutdown about a minute ago                       
jnsoguum72al        web.3               nginx:1.14.0        worker2             Running             Running 57 seconds ago                            
pti21npm4joh         \_ web.3           nginx:latest        worker2             Shutdown            Shutdown about a minute ago                       
bzfym1qiuv9m        web.4               nginx:1.14.0        worker2             Running             Running 27 seconds ago                            
bvb4apo4i99v         \_ web.4           nginx:latest        manager             Shutdown            Shutdown 27 seconds ago
```
10. Shut down particular node
```
docker@manager:~$ docker node update --availability drain worker1
docker@manager:~$ docker node ls
ID                            HOSTNAME            STATUS              AVAILABILITY        MANAGER STATUS      ENGINE VERSION
jf3yeamuh9xx9d4kiur27cmzj *   manager             Ready               Active              Leader              18.09.6
cexb6lwfsg3jvc8y5csincaf9     worker1             Ready               Drain                                   18.09.6
0uwd3ncw4dfw88g954su6pes5     worker2             Ready               Active                                  18.09.6
```
11. Deploy multiple services
```
docker stack deploy -c gram-agent.yml gram-agent
```
12. remove docker service
```
docker@manager:~$ docker service rm web
docker@manager:~$ docker service ps web
no such service: web
```
13. Leave the swarm

`docker@manager:~$ docker swarm leave -f`

14. stop machines and remove it. It should be done from the main terminal.
```
$ docker-machine stop worker1
$ docker-machine stop worker2
$ docker-machine stop manager
$ docker-machine rm worker1
$ docker-machine rm worker2
$ docker-machine rm manager
```




