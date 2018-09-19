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

- List containers

`$ docker container ls -l`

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

