# User Project

Represents a project. Operations regarding modification and deletion are allowed.

**Related:**

List the Project's issues: [Project Issues](Project-Issues)

---
### Get User Project
- **Request:**
	- **Method:** GET
	- **Path:** /{user_id}/{project_id}
- **Response:**
	- **Success:** 
		- **Status code:** 200
		- **Headers:**       
			- **Content-Type:** application/vnd.siren+json
		- **Body:**
			```json
			{
                "class": [ "project", "info" ],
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
                        ]
                },
                "entities": {
                        "class": [ "user", "owner" ],
                        "rel": [ "project-owener" ],
                        "href": "/api/<integer:user_id>"
                    }                
                },
                "links": [
                    {
                        "rel": [ "self" ],
                            "href": "/api/<integer:user_id>/<integer:project_id>"
                    }
                ],
                "rel": [ "project" ]
			}
			```
	- **Errors:** [list](#errors)

---
### Modify User Project Properties
- **Request:**
	- **Method:** POST
	- **Path:** /{user_id}/{project_id}
	- **Headers:**       
		- **Content-Type:** application/json
	- **Body:**
		```json
                {
                        "newName:" "<optional:newName>", 
                        "newDescription:" "<optional:newDescription>",
                        "newAllowedLabels:" "<optional:array:labels>"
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
                "class": [ "project", "info" ],
                "properties": {
                    "id": "<integer:project_id>",
                    "user_id": "<integer:user_id>",
                    "title": "<title>",
                    "description:" "<description>",
                    "allowedLabels": "<array:allowedLabels>",
                    "allowedStates": 
                        [
                            {
                                "name": "name",
                                "next": ["<next1>", "<next2>", "..."] 
                            }
                        ]
                },
                },
                "entities:"{
                        "class": [ "user", "owner" ],
                        "rel": [ "project-owener" ],
                        "href": "/api/<integer:user_id>"                
                },
                "links": [
                    {
                        "rel": [ "self" ],
                            "href": "/api/<integer:user_id>/<integer:project_id>"
                    }
                ],
                "rel": [ "project" ]
			}
	- **Errors:** [list](#errors)

---
### Delete User Project
- **Request:**
	- **Method:** DELETE
	- **Path:** /{user_id}/{project_id}
- **Response:**
	- **Success:** 
		- **Status code:** 200
		- **Headers:**       
			- **Content-Type:** application/vnd.siren+json
		- **Body:** none
	- **Errors:** [list](#errors)

---

### Errors <a name="errors"></a>

All the previous methods share this errors, alongside the common errors.

- **Not found:**
	- **Status Code:** 404 
	- **Headers:**    
		- **Content-Type:** application/problem+json
	- **Body:**
		```json
		{
			"type": "/errors/projects/get#id",
			"title": "Project Not Found",
			"detail": "The project with id <project_id> isn't associated to the user with id <user_id> account or it doesn't exists.",
			"status": 404
		}
		```
