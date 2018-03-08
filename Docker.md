### Docker commands:
* Create docker container in background : **docker run -td ubuntu**
* List down all running container : **docker ps -a**
* Get last running container : **docker ps -l**
* List down docker images : **docker images**
* Get name of container : **docker ps**
* Execute command in docker container : **docker exec -it <container name> <command>**
* Login into docker container : **docker exec -it <container name> /bin/bash**
* Removing docker container : **docker rm <container id>**
* Stop docker container : **docker stop <container id>**
* Forcefully kill docker container : **docker kill <container id>**
* Mount local folder into docket container : **docker run -tdv $HOSTDIR:$DOCKERDIR <docker image name> **
* Start docker container: **docker start <container id>**
* Restart docker container: **docker restart <container id>**
* Pauses a running container, "freezing" it in place: **docket pause <container id>**
* Connect to running container : **docker attach <container id>**
* Get logs of running container : **docker logs <container id>**
* Get info on a container (including IP address) : **docker inspect <container id>**
* Get running process inside container : **docker top <container id>**
* Shows containers' resource usage statistics : **docker stats <container id>**
* Shows all container resource usage statistics : **docker stats --all**
* Start docker container interactivly : **docker run -it ubuntu**
* Search docker images : **docker search ubuntu**
* Pull docker images : **docker pull ubuntu:<version/tag>** (By default tag considered as latest)
* Compare your updated container with base container : **docker diff <container id>** (Docker images are read only but we can make changes into docker container.)
* Commit changes made into docker images: **docker commit <container id>**
* Above command just create docker image with empty name. For adding name to image : **docker tag image-id given-name**
* Copy file from source machine directory to docker container : **docker cp source-file docker-id:container-dir**
* Remove docker image : **docker rmi image-name**
* Steps to create docker image from Dockerfile
1. Create file : **Dockerfile**
2. Add commands in file created by step-1
3. Execute command in same directory : **docker build -t tag-name . **
* check/see image history (commands to be executed while creating docker image) : **docker history image-name**
* Publish docker container to all : **docker run -d -P(publish all) image-name**
* Expose port to outside: **docker run -td -p 80:8080(host-machine-port:container-port) image-name**
* Remove all docker container : **docker rm $(docker ps -aq)**
* Sharing folder between container : 
1. Create first container with name as dev with folder (/var/myvolume) : **docker run -it --name dev -v /var/myvolume ubuntu**
2. Create second container with name as qa and mounting first container volume : **docker run -it --name qa --volumes-from dev ubuntu**
* Linking 2 container like server + db : 
1. Create database container of name db : **docker run -it --name db ubuntu**
2. Link API container to db container : **docker run -it --name api --link db:mydb ubuntu**