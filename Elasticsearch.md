

## Elasticsearch Indices
* strings
* resource_relations
* resource

## Reindex Elasticsearch
Connect to the arches container as per [Instructions found here](https://github.com/akl-open/chi-arches/wiki/Running-Arches-Python-Scripts)

Ensure you are in the virtual environment before running this commands.
* `python manage.py es delete_indexes`
* `python manage.py es setup_indexes`
* `python manage.py es index_database`

## List All Indices
`<elasticsearch url>/_cat/indices?v`

e.g. [https://ak-arches-es-dev.azurewebsites.net/_cat/indices?v(DEV)](https://ak-arches-es-dev.azurewebsites.net/_cat/indices?v)