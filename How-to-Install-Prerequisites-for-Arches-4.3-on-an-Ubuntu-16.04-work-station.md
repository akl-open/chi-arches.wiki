**Note:** Before following this how-to, please follow the how-to for [setting up a local Ubuntu 16.04 work-station](https://github.com/akl-open/chi-arches/wiki/How-to-Create-an-Ubuntu-16.04-work-station)

## Check Ubuntu repo's are up to date 

`$ sudo apt update`

`$ sudo apt upgrade`

`$ sudo apt autoremove`

## Install Ubuntu packages that Arches depends on

`$ sudo apt-get install -y make python-software-properties`

`$ sudo add-apt-repository -y ppa:ubuntugis/ubuntugis-unstable`

`$ sudo apt update`

`$ sudo apt install -y libxml2-dev`

`$ sudo apt install -y libproj-dev`

`$ sudo apt install -y libjson0-dev`

`$ sudo apt install -y xsltproc`

`$ sudo apt install -y docbook-xsl`

`$ sudo apt install -y docbook-mathml`

`$ sudo apt install -y libgdal1-dev`

`$ sudo apt install -y libpq-dev`

- needed for some additional qgis or similar functionality 

### install the yarn package manager

`$ sudo npm install -g yarn`
 
### install Java 

`$ sudo apt install openjdk-8-jre-headless -y`

## install postgres and postgis 

`$ sudo add-apt-repository "deb http://apt.postgresql.org/pub/repos/apt/ xenial-pgdg main"`

`$ wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -`

`$ sudo apt-get update`

`$ sudo apt-get install postgresql-9.6 postgresql-contrib-9.6 -y`

`$ sudo apt-get install postgresql-9.6-postgis-2.3 -y`

`$ sudo -u postgres psql -d postgres -c "ALTER USER postgres with encrypted password '<insert password here>';"`

`$ sudo echo "*:*:*:postgres:<insert password here>" >> ~/.pgpass`

`$ sudo chmod 600 ~/.pgpass`

`$ sudo chmod 666 /etc/postgresql/9.6/main/postgresql.conf`

`$ sudo chmod 666 /etc/postgresql/9.6/main/pg_hba.conf`

`$ sudo echo "standard_conforming_strings = off" >> /etc/postgresql/9.6/main/postgresql.conf`

`$ sudo echo "listen_addresses = '*'" >> /etc/postgresql/9.6/main/postgresql.conf`

`$ sudo echo "#TYPE   DATABASE  USER  CIDR-ADDRESS  METHOD" > /etc/postgresql/9.6/main/pg_hba.conf` 

`$ sudo echo "local   all       all                 trust" >> /etc/postgresql/9.6/main/pg_hba.conf`

`$ sudo echo "host    all       all   127.0.0.1/32  trust" >> /etc/postgresql/9.6/main/pg_hba.conf`

`$ sudo echo "host    all       all   ::1/128       trust" >> /etc/postgresql/9.6/main/pg_hba.conf`

`$ sudo echo "host    all       all   0.0.0.0/0     md5" >> /etc/postgresql/9.6/main/pg_hba.conf`

`$ sudo service postgresql restart`

### set up postgis 

`$ sudo -u postgres psql -d postgres -c "CREATE EXTENSION postgis;"`

`$ sudo -u postgres createdb -E UTF8 -T template0 --locale=en_US.utf8 template_postgis_20`

`$ sudo -u postgres psql -d postgres -c "UPDATE pg_database SET datistemplate='true' WHERE datname='template_postgis_20'"`

`$ sudo -u postgres psql -d template_postgis_20 -c "CREATE EXTENSION postgis;"`

`$ sudo -u postgres psql -d template_postgis_20 -c "GRANT ALL ON geometry_columns TO PUBLIC;"`

`$ sudo -u postgres psql -d template_postgis_20 -c "GRANT ALL ON geography_columns TO PUBLIC;"`

`$ sudo -u postgres psql -d template_postgis_20 -c "GRANT ALL ON spatial_ref_sys TO PUBLIC;"`

`$ sudo -u postgres createdb training -T template_postgis_20`


### To test your postgres database connection using psql, run the following command: 

`$ psql -U postgres -W`

- enter your password of '<insert password here>' which we configured above when prompted. You should be able to access the psql console. 

- type \q to quit 

### Install pgAdmin (optional) 

`$ sudo apt install pgadmin3`

## install couchdb 

`$ sudo add-apt-repository "deb https://apache.bintray.com/couchdb-deb xenial main"`

`$ sudo apt update`

`$ sudo apt install couchdb`

## Finally remove old packages (optional)

`$ sudo apt autoremove`