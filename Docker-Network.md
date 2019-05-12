### Docker Network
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
$docker network inspect 84c4c043daa1
"Containers": {
            "8afd44d04e23f7a77f1e55c56feabf9dbbab1eb11624efa53cfd9bde1d3225b6": {
                "Name": "cassandra",
                "EndpointID": "0dce6d05db2e97a0a509b89034d7ff4d770fe7e73a66f6daa387f2872225d554",
                "MacAddress": "02:42:ac:11:00:03",
                "IPv4Address": "172.17.0.3/16",
                "IPv6Address": ""
            },
            "d698142e63d8a24f6e467089c6b1de2e25455a9ddeec22a5d453f5097e1be215": {
                "Name": "mysqlbatch",
                "EndpointID": "c4a8df0f62e9251aee82dee064fd6d2e2c4372e7f02d0c1dc736223f48a38623",
                "MacAddress": "02:42:ac:11:00:02",
                "IPv4Address": "172.17.0.2/16",
                "IPv6Address": ""
            }
        }
```
Where 84c4c043daa1 is the Network ID of bridge network.Here we can see, cassandra and mysqlbatch containers are running with bridge network.

3. Go to the machine running cassandra and ping the machine running mysqlbatch both by ip address and container name.
```


