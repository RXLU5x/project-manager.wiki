[home](https://github.com/DABarreiro/DAW-1920v-LI61D-G08/wiki/Web-API-Documentation/)

/{user_id}\projects represents the project list of an individual User. Operations regarding the projects of the user as an whole are done from this base path.

Related:

List the User's projects: [/{user_id}/projects](https://github.com/DABarreiro/DAW-1920v-LI61D-G08/wiki/\{user_id}\projects)

## Get list of User Projects
- **Request:**
	- **Method:** GET
	- **Path:** /{user_id}/projects
	- **Params:** 
		- **page:** Integer starting at 1
- **Response:**
	- **Success:** 
		- **Status code:** 200
		- **Headers:**       
			- **Content-Type:** application/vnd.siren+json
		- **Body:**
			```json
			{
			    "class": ["project", "collection"],
			    "properties": {
			        "pageNumber": "<integer:page_num>",
			        "numberOfAccounts": "<integer:acc_count>"
			    },
			    "entities": [
			        {
			            "class": [ "project" ],
			            "properties": {
			            	"id": "<integer:project_id>",
			            	"user_id": "<integer:user_id>",
			            	"title": "<title>",
                            "description": "<description>",
                            "allowedLabels": "<array:allowedLabels>",
                            "allowedStates": 
                                [
                                    {
                                        "name": "<name>",
                                        "next": ["<next1>", "<next2>", "..."] 
                                    }
                                ],
                        },
			            "links": [
			                {
			                	"rel": [ "self" ],
                                "href": "/api/<integer:user_id>/<integer:project_id>"
			                }
			            ],
			            "rel": [ "project" ]
			        },

			        ...

			    ],
			    "links": [
			        {
			            "rel": ["previous"],
			            "href": "/api/{user_id}/projects?page=<integer:page_num_prev>"
			        },
			        {
			            "rel": ["self"],
			            "href": "/api/{user_id}/projects?page=<integer:page_num>"
			        },
			        {
			            "rel": ["next"],
			            "href": "/api/{user_id}/projects?page=<integer:page_num_next>"
			        },
			    ]
			
			}
			```
	- **Errors:** 
		- **Bad Request:**
			- **Status Code:** 400 
			- **Headers:**    
				- **Content-Type:** application/problem+json
			- **Body:**
            ```json
            {
                "type": "/errors/user/projectsList#page",
                "title": "Invalid Page",
                "detail": "The request parameter page must be a number greater than 0.",
                "status": 400
            }
            ``

---
## Create User Project
- **Request:**
	- **Method:** POST
	- **Path:** /{id_user}/projects
	- **Headers:**       
		- **Content-Type:** application/json
	- **Body:**
		```json
		{
			"title": "<title>",
			"description": "<description>",
			"labels": "<array:labels>",
			"states": "<object:states>"                                	
		}
		```
- **Response:**
	- **Success:** 
		- **Status code:** 200
		- **Headers:**       
			- **Content-Type:** application/vnd.siren+json
		- **Body:**
			```json
			{
                "class": [ "project" ],
			    "properties": {
                    "id": "<integer:project_id>",
                    "user_id": "<integer:user_id>",
                    "title": "<title>",
                    "description": "<description>",
                    "allowedLabels": "<array:allowedLabels>",
                    "allowedStates": 
                        [
                            {
                                "name": "name",
                                "next": ["dead", "closed", "..."] 
                            }
                        ],
                },
			    "links": [
			        {
                        "rel": [ "self" ],
                        "href": "/api/<integer:user_id>/<integer:project_id>"
			        },
			        {
			        	"rel": [ "previous" ],
			        	"href": "/api/<integer:user_id>/<integer:project_id_prev>"
			        },
			        {
			        	"rel": [ "next" ],
			        	"href": "/api/<integer:user_id>/<integer:project_id_next>"
			        }
			    ]
			}
			```
	- **Errors:** 
		- **Bad Request:**
			- **Status Code:** 400 
			- **Headers:**    
				- **Content-Type:** application/problem+json
			- **Body:**
            ```json
            {
                "type": "/errors/user/projectsList#body",
                "title": "Missing Body Parameter || Parameters",
                "detail": "The following parameter <parameter> is missing || parameters: <parameters> are missing",
                "status": 400
            }
            ```
		- **Bad Request:**
			- **Status Code:** 400 
			- **Headers:**    
				- **Content-Type:** application/problem+json
			- **Body:**
            ```json
            {
                "type": "/errors/user/projectsList#body",
                "title": "Invalid Body Parameter || Parameters",
                "detail": "The following parameter <parameter> is empty || parameters: <parameters> are empty",
                "status": 400
            }
            ```
