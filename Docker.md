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
* 