Before following this how-to see how-to make an Ubuntu workstation and how-to install Arches pre-reqs.

# Install Arches and Create CHI-Arches

- Create folder structure

`$ mkdir Projects && cd Projects`

- Create a Python virtual environment 'ENV' to run Arches in

`$ virtualenv ENV`

- Activate the virtual environment

`$ source ENV/bin/activate`

- Install Latest Stable Release of Arches (v4.3.1 or later) 

`$ pip install arches --no-binary :all:`

- Create an Arches project (e.g. named chi_arches_base)

`$ arches-project create chi_arches_base`

- change local settings

`$ cd chi_arches_base/chi_arches_base`

- Open settings_local.py and uncomment (delete '#') database, elasticsearch and password settings
- change the database password to the one used when installing postgresql
- change number of password characters required and add any additional special characters permitted

- then use arches to install elasticsearch

`$ cd ..`

`$ python manage.py es install -d ~/Projects/`

- start elasticsearch running
- open a new term to run elasticsearch

`$ ~/Projects/elasticsearch-5.2.1/bin/elasticsearch`

- then create a new Arches postgresql database in your other term

`$ python manage.py packages -o setup_db`

- run the development web server

`$ python manage.py runserver`

- Open Chrome and enter localhost:8000 in the address bar

***
# Container Setup 

- TODO