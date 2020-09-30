# Project issue

Represents a project. Operations regarding the project such as information modification and deletion are allowed.

**Related:**

List the Issue comments: [Issue Comments](Issue-Comments)

---
### Get project issue
- **Request:**
	- **Method:** GET
	- **Path:** /{user_id}/{project_id}/{issue_id}
- **Response:**
	- **Success:** 
		- **Status code:** 200
		- **Headers:**       
			- **Content-Type:** application/vnd.siren+json
		- **Body:**
			```json
			{
			    "class": [ "issue", "info" ],
			    "properties": {
			    	"id": "<integer:issue_id>",
                    "project_id": "<integer:project_id>",
                    "user_id": "<integer:user_id>",
                    "createdOn": "<date:createdOn>",
                    "closedOn": "<optional:date:closedOn>", 
                    "title": "<title>",
                    "description": "<description>",
                    "set_labels": "<array:set_labels>",
                    "state": "<state>"       
			    },
			    "links": [
			        {
                        "rel": [ "self" ],
                        "href": "/api/<integer:user_id>/<integer:project_id>/<integer:issue_id>"
			        },
			        {
                        "rel": [ "previous" ],
                        "href": "/api/<integer:user_id>/<integer:project_id>/<integer:issue_id_prev>"
			        },
			        {
                        "rel": [ "next" ],
                        "href": "/api/<integer:user_id>/<integer:project_id>/<integer:issue_id_next>"
			        }
			    ]
			}
			```
---
### Modify Project Issue
- **Request:**
	- **Method:** POST
	- **Path:** /{user_id}/{project_id}/{issue_id}
	- **Headers:**       
		- **Content-Type:** application/json
	- **Body:**
		```json
		{
			"title": "<title>",
			"description": "<description>",
			"set_labels": "<array:set_labels>",
			"state": "<state>"                         	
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
			    "class": [ "issue", "info" ],
			    "properties": {
			    	"id": "<integer:issue_id>",
                    "project_id": "<integer:project_id>",
                    "user_id": "<integer:user_id>",
                    "createdOn": "<date:createdOn>",
                    "closedOn": "<optional:date:closedOn>", 
                    "title": "<title>",
                    "description": "<description>",
                    "set_labels": "<array:set_labels>",
                    "state": "<state>"       
			    },
			    "links": [
			        {
                        "rel": [ "self" ],
                        "href": "/api/<integer:user_id>/<integer:project_id>/<integer:issue_id>"
			        },
			        {
                        "rel": [ "previous" ],
                        "href": "/api/<integer:user_id>/<integer:project_id>/<integer:issue_id_prev>"
			        },
			        {
                        "rel": [ "next" ],
                        "href": "/api/<integer:user_id>/<integer:project_id>/<integer:issue_id_next>"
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
                    "type": "/errors/user/issuesList#body",
                    "title": "Missing Body Parameter(s)",
                    "detail": "The request body parameter(s) are missing",
                    "status": 400
                }
                ``

---
### Delete Project Issue
- **Request:**
	- **Method:** DELETE
	- **Path:** /{user_id}/{project_id}/{issue_id}
- **Response:**
	- **Success:** 
		- **Status code:** 200
		- **Headers:**       
			- **Content-Type:** application/vnd.siren+json
		- **Body:** none

---
