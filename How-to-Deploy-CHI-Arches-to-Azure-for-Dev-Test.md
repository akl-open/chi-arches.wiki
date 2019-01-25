1. Do the necessary changes in the source.
2. Go the path where the dockerfile is located.
3. `docker build <solution_path> -t <tag_name>`
4. Check `docker image ls` to verify the image has been created.
5. Go to the path where your docker-compose is.  Ensure the tag is updated within.
6. `docker-compose up`

> Ensure your source is coded with settings fitted for the appropriate environment 
