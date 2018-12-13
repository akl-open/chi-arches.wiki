# Getting into Environment
1. Have your docker-compose file up and ready with the needed settings for either DEV or TEST.  Enter the folder with docker-compose file.
2. `docker-compose up`
3. Run following on a new terminal.
4. `docker exec -it arches bash`
5. `source ENV/bin/activate`
6. Make your designated folders for import/export.
7. `cd arches`
8. Run import/export commands.

# Copying from container
This will copy the file to the current folder
`docker cp <container_name>:<file path> .`

This will copy all files to current folder
`docker cp <container_name>:. .`

# Export
## Mapping file
`python manage.py packages -o create_mapping_file -d '<destination>' -g '<resource model uuid>'`  

Alternatively, you may create the mapping file from UI.

## Model
### Export UUID of specific graph
`python manage.py packages -o export_graphs -d '<destination>' -g <uuid>`

### Export all branches
`python manage.py packages -o export_graphs -d '<destination>' -g branches`

### Export all resource models
`python manage.py packages -o export_graphs -d '<destination>' -g resource_models`

### Export everything
`python manage.py packages -o export_graphs -d '<destination>' -g all`

## Reference Data
There's no command line yet.  It has to be exported via UI.  It will time out due to minimum stack.  Run on local and tweak gunicorn.

## Data
There will be 2 files (a csv/json, and relations).  Remember to change the value of the 'export' node in the mapping file to 'true'.

### Export business data in CSV
`python manage.py packages -o export_business_data -d '<destination>' -f 'csv' -c '<mapping file path>' -single_file`

### Export business data in JSON
`python manage.py packages -o export_business_data -d '<destination>' -f 'json' -g '<resource model uuid>' -single_file`

# Import
## Model
### Import graph
`python manage.py packages -o import_graphs -s '<model file path>'`

## Reference Data
### Import Thesauri/Collections
`python manage.py packages -o import_reference_data -s '<xml/rdf file path>'`

## Business Data
### Import Data
Use UUID for concepts with Macrons i.e. Waitematā
`python manage.py packages -o import_business_data -s '<source file path> -c '<mapping file path' -ow 'overwrite' --bulk_load`

Known issue where it involves file-list for CSV import.  Workaround JSON.
`python manage.py packages -o import_business_data -s '<source file_path> -ow 'overwrite' --bulk_load`

### Import Relations
`python manage.py packages -o import_business_data_relations -s '<source file path>`

