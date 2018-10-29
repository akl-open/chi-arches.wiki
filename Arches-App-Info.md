## Nginx
Azure Web App for Containers takes over its role.  Hence, there's no need for it.

## PIP Install Components
This is managed by the requirements.txt file.

## Setting up WhiteNoise
* Add `'whitenoise.middleware.WhiteNoiseMiddleware'` into the Middleware section of your settings.py file.  Add it above all other middleware apart of Django's SecurityMiddleware.
* Add `whitenoise==4.1` in the requirements.txt.
* STATIC_ROOT in settings.py is not necessary as it is already set up in the docker/settings_local.py file.

## Setting up Azure BLOB for user upload
* Add the following and edit if exists.
`# Azure File Storage
DEFAULT_FILE_STORAGE = 'storages.backends.azure_storage.AzureStorage'
AZURE_ACCOUNT_NAME = '<account_name>'
AZURE_ACCOUNT_KEY = '<account_key>'
AZURE_CONTAINER = '<blob_container_name>'

# Absolute filesystem path to the directory that will hold user-uploaded files.
#MEDIA_ROOT =  os.path.join(ROOT_DIR)
MEDIA_ROOT = '<blob_url>'`

## Miscellaneous Notes
* Changed the original fitted elasticsearch 5.2 to 5.6.
* Don't commit project folder into image.
