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
* Remove docker container after exiting container : ** docker run -it --rm --name dev ubuntu **
* Find out IP of docker container : **docker inspect dev | grep IP**
* -w option used to set working directory for container : **docker run -td --rm --name dev -w /home ubuntu**
* ADD command is similar to COPY but with more capability:
1) It can take source(file/picture) as URL
2) If the source is a tar file then it would untar it at the destination
* Instruction format : 

* Instruction format:
1) Shell form
   <instruction> <command>
   CMD echo "This is shell form"
2) Exec form
   <instruction> ["executable", "param1", "param2", ...]
   CMD ["/bin/echo", "This is exec form"]

* Instruction can be classified into 2 groups
1) Build time instructions
   FROM, MAINTAINER, RUN, ADD, COPY, USER, EXPOSE, WORKDIR ..etc
2) Runtime instructions
   CMD, ENTRYPOINT

* CMD: This is a runtime instruction means that it would be executed when the container is started from the resulting image.
    There can be only 1 CMD instruction in a Dockerfile.
    If you specify more than 1 CMD instruction then only the last one would be taken into consideration.

* CMD vs ENTRYPOINT: The difference between CMD and ENTRYPOINT is that the default command is not changed and anything passed while instantiating the image with ENTRYPOINT command is taken as an argument.

* Dangling Images: DI are the images who has REPOSITORY or TAG is <none>
  Dangling images are created due to using same image name in the build command.
  Find out dangling images: **docker images --filter=dangling=true**
  Deleting dangling images: **docker rmi $(docker images -q --filter=dangling=true)**

* WORKDIR: The WORKDIR instruction sets the working directory for any RUN, CMD, ENTRYPOINT, COPY and ADD instructions that follow it in the Dockerfile. If the WORKDIR doesn't exist, it will be created even if it's not used in any subsequent Dockerfile instruction.

* ENV: With ENV instruction we set environment variables which would be available inside the container for future reference.
  ENV key value
  ENV key=value key=value

* container stats: **docker stats container-name**
* docker container commands:
a. Create a new image from container changes: **docker container commit container-name sagar/image-name:image-tag**
