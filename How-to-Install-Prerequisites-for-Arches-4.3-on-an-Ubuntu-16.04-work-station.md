**Note:** Before following this how-to, please follow the how-to for [setting up a local Ubuntu 16.04 work-station](https://github.com/akl-open/chi-arches/wiki/How-to-Create-an-Ubuntu-16.04-work-station)

## [1] starting from a fresh install of 16.04 into a Virtual Box install all the prerequisites 

 

sudo  apt-get update 

sudo apt-get upgrade 

 

sudo apt autoremove 

 

* python 2.7.12 is installed on Ubuntu 16.04 so no need to install python 

 

sudo apt install build-essential 

 

## then install Vritual Box guest additions if running in Virtual Box. Either way, build-essential package is required by Arches. 

 

sudo apt-get install -y libxml2-dev 

 

sudo apt-get install -y libproj-dev 

 

sudo apt-get install -y libjson0-dev 

 

sudo apt-get install -y xsltproc 

 

sudo apt-get install -y docbook-xsl 

 

sudo apt-get install -y docbook-mathml 

 

sudo apt-get install -y libgdal1-dev 

 

sudo apt-get install -y libpq-dev 

 

 

*  needed for some additional qgis or similar functionality 

 

sudo apt-get install -y make python-software-properties 

 

sudo add-apt-repository -y ppa:ubuntugis/ubuntugis-unstable 

 

 

sudo apt-get install python-pip -y 

 

pip install virtualenv==13.1.2 

 

### install Java 

 

sudo apt-get install openjdk-8-jre-headless -y 

 

### install postgres and postgis 

 

sudo add-apt-repository "deb http://apt.postgresql.org/pub/repos/apt/ xenial-pgdg main" 

 

wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add - 

 

sudo apt-get update 

 

sudo apt-get install postgresql-9.6 postgresql-contrib-9.6 -y 

 

sudo apt-get install postgresql-9.6-postgis-2.3 -y 

 

sudo -u postgres psql -d postgres -c "ALTER USER postgres with encrypted password '`<insert password here>`';" 

 

sudo echo "*:*:*:postgres:postgis" >> ~/.pgpass 

 

sudo chmod 600 ~/.pgpass 

 

sudo chmod 666 /etc/postgresql/9.6/main/postgresql.conf 

 

sudo chmod 666 /etc/postgresql/9.6/main/pg_hba.conf 

 

sudo echo "standard_conforming_strings = off" >> /etc/postgresql/9.6/main/postgresql.conf 

 

sudo echo "listen_addresses = '*'" >> /etc/postgresql/9.6/main/postgresql.conf 

 

sudo echo "#TYPE   DATABASE  USER  CIDR-ADDRESS  METHOD" > /etc/postgresql/9.6/main/pg_hba.conf 

 

sudo echo "local   all       all                 trust" >> /etc/postgresql/9.6/main/pg_hba.conf 

 

sudo echo "host    all       all   127.0.0.1/32  trust" >> /etc/postgresql/9.6/main/pg_hba.conf 

 

sudo echo "host    all       all   ::1/128       trust" >> /etc/postgresql/9.6/main/pg_hba.conf 

 

sudo echo "host    all       all   0.0.0.0/0     md5" >> /etc/postgresql/9.6/main/pg_hba.conf 

 

sudo service postgresql restart 

 

 

### set up postgis 

 

sudo -u postgres psql -d postgres -c "CREATE EXTENSION postgis;" 

 

sudo -u postgres createdb -E UTF8 -T template0 --locale=en_US.utf8 template_postgis_20 

 

sudo -u postgres psql -d postgres -c "UPDATE pg_database SET datistemplate='true' WHERE datname='template_postgis_20'" 

 

sudo -u postgres psql -d template_postgis_20 -c "CREATE EXTENSION postgis;" 

 

sudo -u postgres psql -d template_postgis_20 -c "GRANT ALL ON geometry_columns TO PUBLIC;" 

 

sudo -u postgres psql -d template_postgis_20 -c "GRANT ALL ON geography_columns TO PUBLIC;" 

 

sudo -u postgres psql -d template_postgis_20 -c "GRANT ALL ON spatial_ref_sys TO PUBLIC;" 

 

sudo -u postgres createdb training -T template_postgis_20 

 

### install couchdb 

 

sudo add-apt-repository "deb https://apache.bintray.com/couchdb-deb xenial main" 

 

sudo apt-get update 

 

sudo apt-get install couchdb 

 

* just hit enter and select all the defaults for couch db: standalone, no admin password 
* revise this for production use

 

### install node and yarn 

 

sudo apt-get update -y 

 

* this will install nodejs v 4.2 

sudo apt-get install nodejs-legacy -y 

 

* this will install npm v 3.5 

sudo apt-get install npm -y 

 

sudo npm install -g yarn 

 

### upgrade pip 

python -m pip install --upgrade pip 

 

### To test your postgres database connection using psql, run the following command: 

 

psql -U postgres -W 

 

* and enter your password of 'postgis' which we configured above when prompted. You should be able to access the psql console. 

* type \q to quit 

 

### Install pgAdmin (optional) 

sudo apt-get install pgadmin3 

 

* if you don't upgrade nodejs then when you use yarn to try and install an arches project later you will get version error messages 

* see below 

 

yarn install v1.9.2 

warning You are using Node "4.2.6" which is not supported and may encounter bugs or unexpected behavior. Yarn supports the following semver range: "^4.8.0 || ^5.7.0 || ^6.2.2 || >=8.0.0" 

warning package.json: No license field 

warning arches: No license field 

[1/4] Resolving packages... 

[2/4] Fetching packages... 

error mapbox-gl@0.45.0: The engine "node" is incompatible with this module. Expected version ">=6.4.0". 

error Found incompatible module 

info Visit https://yarnpkg.com/en/docs/cli/install for documentation about this command. 

 

 

###  Install latest LTS node.js 

* Step 1 – Add Node.js PPA 

 

sudo apt-get install curl python-software-properties 

curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash - 

 

* Step 2 – Install Node.js on Ubuntu 

sudo apt-get install nodejs 

 

* Step 3 – Test Node.js and NPM Version 

node -v  

npm -v 

 

### optional remove old packages 

sudo apt autoremove 