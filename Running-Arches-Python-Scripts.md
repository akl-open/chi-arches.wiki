1. Start up the image on your local.  `docker-compose up`
2. Access the Arches container `docker exec -it arches bash`
3. Traverse back to \web_root\.  There should be an ENV folder.
4. Start the virtual environment `source ENV/bin/activate`
5. Traverse up to \web_root\arches\.  There should be a manage.py file.
6. Run the needed scripts there. i.e. Elasticsearch Indexes Rebuilds, Import, Export etc.