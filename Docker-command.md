### Some Docker Commands
1. `docker pull jenkins `</br>
-This command will downloads the jenkins image from docker hub.
2. `docker run -i jenkins sleep 2000 ` <br>
   -This command will firts search jenkins in local system, if not found will download from the docker registry. -i indicates that it will interact with standard input system of the host. when the image runs, it will hold 2000 seconds.
3. `docker run -it centos bash` </br>
  -It will run centos with interactive mode ie. open bash of centos, you can use cat /etc/*release* to verify the system
4. `docker run -d centos `
 - It will run centos in detach mode.
5. `docker attach centosImageId`
 - This will again attach container
6. ` docker exec conatainerId cat /etc/*release* `</br>
-run command  cat inside running container
7. `docker ps `</br>
list all the container currently running on the system
8.  `docker ps -a ` </br>
-a tells all lhe containers (exited too) on the system
9. `docker stop <image_name>`</br>
 stop docker container 
10.  `docker run -p 8080:8080 jenkins`</br>
 here first port value is for your docker host and second is for docker container.
11.  `docker run -v /opt/datadir:/var/lib/mysql mysql` </br>
 - used to map volume
12. `docker images -q` </br>
 where -q is used to ists ids only of images
13. `docker rm containerId1 containerid2 containerid3`
14. `docker rmi imageId`
15. `docker inspect jenkins`
16. `docker history centos` </br>
 -see all the command that we gave against given image
17. `ocker stats containerId` </br>
 -provide the statistics of container like cpu and memory utilization of the container
18.`docker pause containerId `
 -pause the processes in the container
19. `dokcer unpause containerId`</br>
20. `docker kill containerId`
-kill the process in docker container
21. `docker restart containerId`
22. `service docker stop`</br>
-stop the docker daemon
23.`service docker start`
24. `docker build -t acc_namem/imagename:tagname dir`
-In order to build your own image you have to create docker file with instructions on how to build your images.

25. `docker login`</br>
26.`docker push imagename`</br>
27. docker rename oldname newname</br>
-Rename container name from oldname to newname