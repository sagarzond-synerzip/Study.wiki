### Docker commands:
* Create docker container in background : **docker run -td ubuntu**
* List down all running container : **docker ps -a**
* List down docker images : **docker images**
* Get name of container : **docker ps**
* Execute command in docker container : **docker exec -it <container name> <command>**
* Login into docker container : **docker exec -it <container name> /bin/bash**
* Removing docker container : **docker rm <container id>**
* Stop docker container : **docker stop <container id>**
* Forcefully kill docker container : **docker kill <container id>**
* Mount local folder into docket container : docker run -tdv $HOSTDIR:$DOCKERDIR <docker image name> 
            * v: volume
* Start docker container: **docker start <container id>**
* Restart docker container: **docker restart <container id>**
* Pauses a running container, "freezing" it in place: **docket pause <container id>**
* Connect to running container : docker attach <container id>
* Get logs of running container : docker logs <container id>
* Get info on a container (including IP address) : docker inspect <container id>
* Get running process inside container : docker top <container id>
* Shows containers' resource usage statistics : docker stats <container id>
* Shows all container resource usage statistics : docker stats --all