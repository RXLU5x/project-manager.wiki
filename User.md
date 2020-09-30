[home](https://github.com/DABarreiro/DAW-1920v-LI61D-G08/wiki/Web-API-Documentation/)

/{user_id} represents an individual User. Operations regarding the user are done from this base path.

Related:

List the User's projects: [/{user_id}/projects](https://github.com/DABarreiro/DAW-1920v-LI61D-G08/wiki/\{user_id}\projects)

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

