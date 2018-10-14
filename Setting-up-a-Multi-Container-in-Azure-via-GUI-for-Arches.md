1. Click "Create a resource"
2. Type "Web App for Containers" in the search box.  Click on "Web App for Containers"
3. Click "Create"
4. Type in an App name
5. Choose subscription
6. Use an existing Resource Group
7. Choose "Linux" in OS
8. Select an App Service Plan (create one if none)
9. Click on "Configure Container"
10.Click on "Docker Compose"

11.Choose either Azure Container Registry or Docker Hub (Depends on where your image is stored).
12.If Azure Container Registry, you need to select the Registry.  If Docker Hub, choose the Repository Access.
13.Choose the docker-compose file from your local. **Take note in Azure the formatting is different**
14.The contents will appear in "Configuration".  Click "Apply"
15.If all is good, click "Create"
16.It will start deployment.  It will indicate its results.

### Configuring the Web App
1. Go Application settings.  Click "On" for Always On. Click "Save"
2. Go Diagnostics logs.  Click on "File System". Type the days for data retention. Click "Save"
3. Monitor the Log stream. 

Notes:
1. The containers will take awhile to load up.  Monitor the Log stream.
2. If the containers share the same port on other Web Apps in the same Service Plan, it would not load up.  Best to stop those Web Apps first.