# User

Represents an individual User. Operations such as, modifying the user's details and it's deletion are allowed.

**Related:**

List the User's projects: [User Projects](User-Projects)

---
### Get User details
- **Request:**
	- **Method:** GET
	- **Path:** /{user_id} // "<integer:user_id>"
- **Response:**
	- **Success:** 
		- **Status code:** 200
		- **Headers:**       
			- **Content-Type:** application/vnd.siren+json
		- **Body:**
			```json
			{
			    "class": [ "user" ],
			    "properties": {
			        "id": "<integer:user_id>",
			        "username": "<username>",
			        "password": "<password>"
			    },
			    "links": [
			        {
					"rel": [ "self" ],
					"href": "/api/<integer:user_id>"
			        },
			        {
			        	"rel": [ "previous" ],
			        	"href": "/api/<integer:user_id_prev>"
			        },
			        {
			        	"rel": [ "next" ],
			        	"href": "/api/<integer:user_id_next>"
			        }
			    ]
			}
			```
	- **Errors:** 
---
### Change User details
- **Request:**
	- **Method:** POST
	- **Path:** /{user_id} // "<integer:user_id>"
- **Response:**
	- **Success:** 
		- **Status code:** 200
		- **Headers:**       
			- **Content-Type:** application/vnd.siren+json
		- **Body:**
			```json
			{
			    "class": [ "user" ],
			    "properties": {
			        "id": "<integer:user_id>",
			        "username": "<username>",
			        "password": "<password>"
			    },
			    "links": [
			        {
					"rel": [ "self" ],
					"href": "/api/<integer:user_id>"
			        },
			        {
			        	"rel": [ "previous" ],
			        	"href": "/api/<integer:user_id_prev>"
			        },
			        {
			        	"rel": [ "next" ],
			        	"href": "/api/<integer:user_id_next>"
			        }
			    ]
			}
			```
	- **Errors:** 
---

### Delete User
- **Request:**
	- **Method:** DELETE
	- **Path:** /{user_id} // "<integer:user_id>"
- **Response:**
	- **Success:** 
		- **Status code:** 200
		- **Headers:**       
			- **Content-Type:** application/vnd.siren+json
		- **Body:**
			none
	- **Errors:** 

