# Info for Running Docker CE 18.x on Ubuntu 18.x

## Installing Docker

### Pre-reqs

- update packages

`$ sudo apt update`

- install packages to let apt use packages over HTTPS

`$ sudo apt install apt-transport-https ca-certificates curl software-properties-common`

- add the GPG key for the official Docker repo

`$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`

- add docker repo

`$ sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable"`

- update package database with new repo

`$ sudo apt update`

- enure packages will be installed from docker repo not default ubuntu repo

`$ apt-cache policy docker-ce`

### Install docker

- install docker

`$ sudo apt install docker-ce`

- Check Docker is installed & the daemon started

`$ sudo systemctl status docker`

## Configure Docker to run without sudo

- It can get annoying to always prefix docker commands with sudo
- add your username to the docker group to avoid this inconvenience

`$ sudo usermod -aG docker ${USER}`

- To apply the new group membership, log out of the server and back in, or type the following:

`$ su - ${USER}`

- Confirm that your user is now added to the docker group by typing

`$ id -nG`
