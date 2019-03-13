When using docker within council network you are likely to run into multiple DNS issues.This is because the council uses it's own DNS server and blocks the use of public DNS servers.

docker in it's default configuration will not work and will constantly get errors like the following when attempting to download images or packages.
`Err:1 http://archive.ubuntu.com/ubuntu bionic InRelease
  Temporary failure resolving 'archive.ubuntu.com'`
