LostAndFoundRegistryService - exposes operations like 
* uploading file to create lost items
* retrieve lost item details
* claim lost item details
* retrieve claimed item details

**Setup:**

Following API which has the user details(mock api),service needs to be started so that LostAndFoundRegistryService can consume the api to fetch user details

https://github.com/sandhya-paramasivan/user-details-service

once the API is up and running

Following API which has the lostitemsregistry ,service needs to be started so that above operations can be performed

https://github.com/sandhya-paramasivan/lost-found-registry-service

user creation API has to be invoked first to have users with roles(ADMIN/USER), based on that subsequent operations in lost-found-registry-service can be invoked (url http://localhost:8082/user/createUser)

The input for the API like csv file , state model, class diagram , postman collections are available in the below repo

https://github.com/sandhya-paramasivan/API_documentation/tree/main/documentation

**Design Decision:**
Mongo DB for scalability.
I have made the design decision to have file format as csv. since in many of the real-time business use cases , csv format will be used rather than PDF
I have decided to use Basic authentication instead of JWT authentication, due to time constraints

