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

- TODO - set up git / arches - do not do this yet - Use git to clone the repo akl-open/chi-arches into Projects/chi_arches


- then use arches to install elasticsearch

`$ cd chi_arches`

`$ python manage.py es install`

***
