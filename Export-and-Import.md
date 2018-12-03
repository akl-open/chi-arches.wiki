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

## Data
### Export business data in CSV
`python manage.py packages -o export_business_data -d '<destination>' -f 'csv' -c '<mapping file path>' -single_file`

### Export business data in JSON
`python manage.py packages -o export_business_data -d '<destination>' -f 'json' -g '<resource model uuid>' -single_file`


