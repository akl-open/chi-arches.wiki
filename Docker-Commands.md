# Basics

## Checking version
`$ docker -v`

- should output something like (depending on the build of docker you installed)

`Docker version 18.06.1-ce, build e68fc7a`

## Command Structure

> `the tool` `the context` `the command` `the container image` `the process to run inside container`

- Example

> `$ docker` `container` `run` `alpine` `echo "Hello World"`

- The process to run inside the container can be any valid Linux commands

## Container Commands

- List last exited containers

`$ docker container ls -l`

- List all containers

`$ docker container ls -a`

- run a container named 'cont1' interactively and open its shell

`$ docker container run --name cont1 -it --rm alpine:latest /bin/sh`

- see an output of all the information about a container named 'cont1'

`docker container inspect cont1'

- see an output of just the IP Address of a container named 'cont1'

`$ docker container inspect --format "{{.NetworkSettings.IPAddress}}" cont1`

- execute an interactive shell in a running container named cont-a, so you can run commands inside the container

`$ docker container exec -it cont-a /bin/sh`

- remove all containers than are not in a running status, you can append the flag -f to force prune without prompting to ask if you are sure

`$ docker container prune`

- remove all containers from your system including the running ones (WARNING this can't be undone)

`$ docker container rm -f $(docker container ls -aq)`

- pull down and run an nginx web server container built using Alpine Linux. The flag -P will tell it to map the open port in the container to a free port in the 32xxx range. The flag -d says to run the container in the background.

`$ docker container run --name web -P -d nginx:alpine`

- to find out the actual running port for the container named 'web'

>`$ docker container port web`

>`80/tcp -> 0.0.0.0:32768`

- you can then use that port and open a browser and go to localhost:32768 and see the 'Welcome to nginx' web page.
- to get the port number you could also use the inspect cmd

`$ docker container inspect web | grep HostPort`

- pull down and run an nginx web server container built using Alpine Linux and assign the name 'websvr' with a visible port 8888, the flag -p will tell it to map the open port in the container to the specified port. The flag -d says to run the container in the background.

`$ docker container run --name websvr -p 8888:80 -d nginx:alpine`


## Image commands

- prune orphaned image layers (which could have built up over time), you can append the flag -f to force prune without prompting to ask if you are sure

`$ docker image prune`

## System / status commands

- find out all about the underlying OS, available RAM, CPU's, version of Docker, etc.

`$ docker system info`

- find out about container / image resource consumption

`$ docker system df`

- See a detailed view of container / image resource consumption

`$ docker system df -v`

- We can output docker system events

`$ docker system events`

- nothing displays until something is run. open another term and run a command like the following to see event output

`$ docker container run --rm alpine echo "Hello World"`

- the docker event output can be formatted to make it easier to see the container lifecycle

`$ docker system events --format 'Type={{.Type}} Image={{.Actor.Attributes.image}} Action={{.Action}}'`

## Network commands

- list docker networks (should return bridge in the list which runs on a single host)

`$ docker network ls`

- get more details about a network (e.g. bridge)

`$ docker inspect bridge`

- to create a custom bridge adapter network named 'sample-net' use this cmd

`$ docker network create --driver bridge sample-net`

- find out the subnet for sample-net

`$ docker network inspect sample-net | grep Subnet`

- create a network called 'test-net' using the bridge adapter with a specific subnet

`$ docker network create --driver bridge --subnet "10.1.0.0/16" test-net`

- create 2 containers named cont-a and cont-b on the network called test-net 

`$ docker container run --name cont-a -d --network test-net alpine:latest ping 127.0.0.1`

`$ docker container run --name cont-b -d --network test-net alpine:latest ping 127.0.0.1`

- run a network cmd to see which containers are on the network called test-net

`$ docker network inspect test-net`

Note: docker containers can be attached to more than one docker network. This allows for a secure DMZ style docker network config with public facing web / api containers and 'private' or database connecting type containers

- delete a network (note containers must be removed first)

`$ docker network rm test-net`

## Docker Compose

### Install Docker Compose

- browse to the [compose GitHub repo](https://github.com/docker/compose/releases) and get the latest release version number to use for the install as follows

`$ sudo curl -L "https://github.com/docker/compose/releases/download/1.22.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`

- Apply executable permissions to the binary:

`$ sudo chmod +x /usr/local/bin/docker-compose`

- check the install

`$ docker-compose --version`

### Basic Docker Compose Commands

- run an application (assumes a valid docker-compose.yml file exists in current directory)

`$ docker-compose up`

- run an application in the background (assumes a valid docker-compose.yml file exists in current directory)

`$ docker-compose up -d`

- list the services that the application is made up of

`$ docker-compose ps`

- tear down the application and clean up

`$ docker-compose down`

- delete any volumes created for the application. Docker compose will prefix the volumes with the parent folder and an underscore. So if the docker-compose.yml file was in a folder named my_project and you created a volume named app-data for the application the following command would work:

`$ docker volume rm my_project_app-data`
