# Installing General Dev Software on Ubuntu 16.04

## Remove libreoffice:

- Type the following in terminal:

`$ sudo apt-get remove --purge libreoffice*`

`$ sudo apt-get clean`

`$ sudo apt-get autoremove`


## Update all package repos
`$ sudo apt update`

`$ sudo apt upgrade`

- install curl

`$ sudo apt install  curl`

## Source Control with GIT

### Install git:

- Open term:

`$ sudo apt install git`

- It's useful to have some colour coding for git output in term. This is a git config option.

`$ git config --global --add color.ui true`

`$ sudo apt install git-gui`

- Check by launching git-gui

`$ git citool`

- Git-Gui should have launched.

## Python Libraries and PIP

- Check the version of Python already installed. By default Python 2.7 should be installed in Ubuntu 16.04

- Open term: press [ctrl+alt+t]:

`$ python -V`

`Python 2.7.12`

`$ python3 -V`

`Python 3.5.2`

### Add the deadsnakes package repo to install Python 3.7

`$ sudo add-apt-repository ppa:deadsnakes/ppa`

`$ sudo apt-get update`

`$ sudo apt install python3.7`

`$ python3.7 -V`

`Python 3.7.0`


- pip

`$ pip -V`

`The program 'pip' is currently not installed. You can install it by typing:
sudo apt install python-pip`

`$ sudo apt install python-pip`

`$ pip -V`

`pip 8.1.1 from /usr/lib/python2.7/dist-packages (python 2.7)`

- upgrade pip

`$ python -m pip install --upgrade pip`

### Install IDLE for default Python 2.7 on Ubuntu 16

`$ sudo apt install idle`

- run idle by typing the following cmd

`$ idle`

### virtual env

- virtualenv is a tool to create isolated Python environments

`$ sudo apt install python-virtualenv`

`$ virtualenv --version`

`15.0.1`

## Install .net core runtime and sdk

- Register Microsoft key and feed

`$ wget -q https://packages.microsoft.com/config/ubuntu/16.04/packages-microsoft-prod.deb`

`$ sudo dpkg -i packages-microsoft-prod.deb`

- install .net

`$ sudo apt-get install apt-transport-https`

`$ sudo apt-get update`

`$ sudo apt-get install dotnet-sdk-2.1`

- Note that the dotnet sdk includes the runtime. If only the run time is needed it can be installed as follows:

`$ sudo apt-get install aspnetcore-runtime-2.1`

## Install nvm (Node Version Manager)

- check package repos are up to date and  build essentials is installed

`$ sudo apt update`

`$ sudo apt install build-essential libssl-dev`

- Browse to the NVM github repo and get the current wget script file and run with bash.
https://github.com/creationix/nvm#install-script 

- At time of writing, it is the following command:

`$ wget -qO- https://raw.githubusercontent.com/creationix/nvm/v0.33.11/install.sh | bash`

- Close term and re-open in order to use nvm

`$ nvm --version`

`0.33.11`

- List the available LTS versions of NodeJs

`$ nvm ls-remote --lts`

### Install Node LTS v8.x

`$ nvm install --lts=carbon`

## Install Google Chrome on Ubuntu 16.04 the Graphical Way

- Go to https://www.google.com/chrome. Click the Download Chrome button
- Download 64 bit .deb (For Debian/Ubuntu) with package manager


## Install Docker CE

### Pre-reqs

- update packages

`$ sudo apt update`

- install packages to let apt use packages over HTTPS

`$ sudo apt install apt-transport-https ca-certificates curl software-properties-common`

- add the GPG key for the official Docker repo

`$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`

- add docker repo

`$ sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" `

- update package database with new repo

`$ sudo apt update`

- enure packages will be installed from docker repo not default ubuntu repo

`$ apt-cache policy docker-ce`

### Install docker

- install docker

`$ sudo apt install docker-ce`

- Check Docker is installed & the daemon started

`$ sudo systemctl status docker`

### Configure Docker to run without sudo

- It can get annoying to always prefix docker commands with sudo
- add your username to the docker group to avoid this inconvenience

`$ sudo usermod -aG docker ${USER}`

- To apply the new group membership, log out of the server and back in, or type the following:

`$ su - ${USER}`

- Confirm that your user is now added to the docker group by typing

`$ id -nG`

### Install docker compose

- check for the latest release of docker compose [https://github.com/docker/compose/releases](https://github.com/docker/compose/releases)

- run the cmds for downloading the release you want

`$ curl -L https://github.com/docker/compose/releases/download/1.22.0/docker-compose-\`uname -s\`-\`uname -m\` -o /usr/local/bin/docker-compose`

- set permission

`$ chmod +x /usr/local/bin/docker-compose`

- check it is ok

`$ docker-compose --version`

<pre><font color="#8AE234"><b>gf@gf-dev</b></font>:<font color="#729FCF"><b>~</b></font>$ sudo curl -L https://github.com/docker/compose/releases/download/1.22.0/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose
[sudo] password for gf: 
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100   617    0   617    0     0    648      0 --:--:-- --:--:-- --:--:--   648
100 11.2M  100 11.2M    0     0   542k      0  0:00:21  0:00:21 --:--:--  596k
<font color="#8AE234"><b>gf@gf-dev</b></font>:<font color="#729FCF"><b>~</b></font>$ chmod +x /usr/local/bin/docker-compose
chmod: changing permissions of &apos;/usr/local/bin/docker-compose&apos;: Operation not permitted
<font color="#8AE234"><b>gf@gf-dev</b></font>:<font color="#729FCF"><b>~</b></font>$ sudo chmod +x /usr/local/bin/docker-compose
<font color="#8AE234"><b>gf@gf-dev</b></font>:<font color="#729FCF"><b>~</b></font>$ docker-compose --versio</pre>

## Install the Azure Command Line Tools

- Follow the latest Azure CLI [install instructions for Ubuntu Linux from Microsoft](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli-apt?view=azure-cli-latest)

### Also Install PowerShell Core on Ubuntu 16.04 to help with docker and azure cmds (optional)
- Import the public repository GPG keys

`curl https://packages.microsoft.com/keys/microsoft.asc | sudo apt-key add -`

- Register the Microsoft Ubuntu repository

`curl https://packages.microsoft.com/config/ubuntu/16.04/prod.list | sudo tee /etc/apt/sources.list.d/microsoft.list`

- Update apt-get

`sudo apt-get update`

- Install PowerShell

`sudo apt-get install -y powershell`

- Start PowerShell

`$ pwsh`

## Install Visual Studio Code

- The easiest way to install Visual Studio Code for Debian/Ubuntu based distributions is to [download and install the .deb package (64-bit)](https://code.visualstudio.com/Download) through the graphical software center.

- or through the command line with:

`$ sudo dpkg -i <file>.deb`

-# Install dependencies

`$ sudo apt-get install -f `

### Install VS code extensions for:
- Python
- Eslint
- Docker
- C#
- Azure Tools
- Debugger for Chrome

- Note: pylint needs to be installed using pip per python virtual environment for python debugging

_**Follow the next How-to for installing Arches specific re-reqs.**_
