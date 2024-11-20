LostAndFoundRegistryService - exposes operations like 
* uploading file to create lost items
* retrieve lost item details
* claim lost item details
* retrieve claimed item details

Setup:

Following API which has the user details(mock api),service needs to be started so that LostAndFoundRegistryService can consume the api to fetch user details

https://github.com/sandhya-paramasivan/user-details-service

once the API is up and running

Following API which has the lostitemsregistry ,service needs to be started so that above operations can be performed

https://github.com/sandhya-paramasivan/lost-found-registry-service