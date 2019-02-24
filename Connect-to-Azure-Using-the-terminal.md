**To following instructions are to connect to azure via the desktop**

1. Open up the terminal(linux)
2. type in `az login`. This will open up a page in the web browser for you to log into. Once done you will be logged into Azure
3. `az acr login --name <registry_name>` 

***

**To connect docker to Azure Container Registry**

1. Navigate to_ portal.azure.com_
2. Log in using your Auckland council credentials
3. Click on _All services_ on the left hand panel
4. search for _Container Registries_(ACR)
5. Select the required registry(aklopendev for Arches)
6. Click on Access Keys in order to display the username and passwords
7. In the terminal(linux)
8. type in `docker login`
9. when prompted type in the user name and password displayed in step 6
10. You will now be able to pull and push from ACR