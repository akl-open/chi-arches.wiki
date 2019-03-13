When using docker within council network you are likely to run into multiple DNS issues.This is because the council uses it's own DNS server and blocks the use of public DNS servers.

docker in it's default configuration will not work and will constantly get errors like the following when attempting to download images or packages.

`Err:1 http://archive.ubuntu.com/ubuntu bionic InRelease
  Temporary failure resolving 'archive.ubuntu.com'`

***

In order to get Docker to use the appropriate DNS server a new daemon.json needs to be created in `etc/docker` with the DNS address. Root access will be needed to open this folder location and to create the file.

The completed file should look like this
`{
"dns": ["<DNS Address>", "8.8.8.8"]  
}`

For more detailed information follow the instructions located here: https://development.robinwinslow.uk/2016/06/23/fix-docker-networking-dns/
or the slack overflow link here: https://stackoverflow.com/questions/24991136/docker-build-could-not-resolve-archive-ubuntu-com-apt-get-fails-to-install-a/40516974#40516974
