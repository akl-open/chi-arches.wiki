1. `az login`
2. `az acr login --name <registry_name>`
3. `docker push <image name>`
4. Stop the azure container service.
5. Ensure the container settings in the 'Container for Web Apps' is configured with the updated docker compose settings.
6. Start the service back.


