### Docker network
- There are three types of network</br>
1. bridge -this is the default network  which is private internal network created by docker in a series of 172.17.x.x
2. host - same network of docker host
3. none 
### Some commands
1. List all the network
```
$ docker network ls
NETWORK ID          NAME                DRIVER              SCOPE
84c4c043daa1        bridge              bridge              local
4507c36acd3a        host                host                local
3102d9ce5906        none                null                local
```
2. Inspect bridge network
```
$ docker run -itd --name alpine1 alpine
$ docker run -itd --name alpine2 alpine
$docker network inspect 84c4c043daa1
"Containers": {
             "71d0cb05a697e35e887b44e968bf140d90b196ccd7b9124f17d7e2182164c394": {
                "Name": "alpine1",
                "EndpointID": "5a49654d593143cdb96784eefd67a532a88863a67cab1f60ea6e733632d1a85f",
                "MacAddress": "02:42:ac:11:00:04",
                "IPv4Address": "172.17.0.4/16",
                "IPv6Address": ""
            },
            "8ee3af174f6cff9eb348546e70ad51834c400821611ce64fd923882fdf07f3aa": {
                "Name": "alpine2",
                "EndpointID": "208f7a780444198e07639389758fbf4c1cb6e4e54fb90def2c4d2f812cd18b3c",
                "MacAddress": "02:42:ac:11:00:05",
                "IPv4Address": "172.17.0.5/16",
                "IPv6Address": ""
            }
        }
```
Where 84c4c043daa1 is the Network ID of bridge network.Here we can see, alpine1 and alpine2 containers are running with bridge network.

3. Go to the machine running alpine1 and ping the machine running alpine2 both by ip address and container name.
```
$ docker attach alpine1

# ping 172.17.0.5
PING 172.17.0.5 (172.17.0.5): 56 data bytes
64 bytes from 172.17.0.5: seq=0 ttl=64 time=0.323 ms
64 bytes from 172.17.0.5: seq=1 ttl=64 time=0.102 ms
64 bytes from 172.17.0.5: seq=2 ttl=64 time=0.191 ms

# ping alpine2
ping: bad address 'alpine2'
```
Not able to ping by container name.

4. Create custom bridge network
```
$ docker network create --driver=bridge javahome`
$ docker network ls
NETWORK ID          NAME                DRIVER              SCOPE
84c4c043daa1        bridge              bridge              local
4507c36acd3a        host                host                local
c935f957dc6c        javahome            bridge              local
3102d9ce5906        none                null                local
```
Now we have one more network in our network list.

5. Now run alpine1 and alpine2 with javahome network.
```
$ docker run -itd --name alpine1 --network=javahome alpine
$ docker run -itd --name alpine2 --network=javahome alpine
```
6. now ping each other by containers name
```
$ docker attach alpine1
/ # ping alpine2
PING alpine2 (172.18.0.3): 56 data bytes
64 bytes from 172.18.0.3: seq=0 ttl=64 time=0.187 ms
64 bytes from 172.18.0.3: seq=1 ttl=64 time=0.157 ms
```


