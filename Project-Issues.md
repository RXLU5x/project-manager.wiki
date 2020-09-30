[home](https://github.com/DABarreiro/DAW-1920v-LI61D-G08/wiki/Web-API-Documentation/)

/{user_id}/{project_id}/issues represents the issues list of an individual project. Operations regarding the issues as an whole are done from this base path.

Related:

Individual issue : [/{user_id}/{projects_id}/{issue_id}](https://github.com/DABarreiro/DAW-1920v-LI61D-G08/wiki/\\{user_id}\\{projects_id}\\{issue_id})

List the Issue's comments: [/{user_id}/{projects_id}/{issue_id}/comments](https://github.com/DABarreiro/DAW-1920v-LI61D-G08/wiki//\\{user_id}\\{projects_id}\\{issue_id}\comments)

---
### Get list of Project issues
- **Request:**
	- **Method:** GET
	- **Path:** /{user_id}/{project_id}/issues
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
			    "class": ["issue", "collection"],
			    "properties": {
			        "pageNumber": "<integer:page_num>",
			        "numberOfAccounts": "<integer:acc_count>"
			    },
			    "entities": [
			        {
			            "class": [ "issue", "info" ],
			            "properties": {
			            	"id": "<integer:issue_id>",
			            	"project_id": "<integer:project_id>",
			            	"user_id": "<integer:user_id>",
			            	"createdOn": "<date:createdOn>",
			            	"closedOn": "<optional:date:closedOn>", 
			            	"title": "<title>",
			            	"set_labels": "<array:set_labels>",
			            	"state": "<state>"    
			            },
			            "links": [
			                {
                                "class": [ "user", "owner" ],
                                "rel": [ "project-owner" ],
                                "href": "/api/<integer:user_id>"
			                }
			            ],
			            "rel": [ "issue" ]
			        },

			        ...

			    ],
			    "links": [
			        {
			            "rel": ["previous"],
			            "href": "/api/<user_id>/<project_id>/issues?page=<integer:page_num_prev>"
			        },
			        {
			            "rel": ["self"],
			            "href": "/api/<user_id>/<project_id>/issues?page=<integer:page_num>"
			        },
			        {
			            "rel": ["next"],
			            "href": "/api/<user_id>/<project_id>/issues?page=<integer:page_num_next>"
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
                "type": "/errors/user/issuesList#page",
                "title": "Invalid Page",
                "detail": "The request parameter page must be a number greater than 0.",
                "status": 400
            }
            ``

---
### Create new issue
- **Request:**
	- **Method:** POST
	- **Path:** /{user_id}/{project_id}/issues
	- **Headers:**       
		- **Content-Type:** application/json
	- **Body:**
    ```json
        {
            "id": "<integer:issue_id>",
            "project_id": "<integer:project_id>",
            "user_id": "<integer:user_id>",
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
                "type": "/errors/user/project/issuesList#body",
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
                "type": "/errors/user/project/issuesList#body",
                "title": "Invalid Body Parameter || Parameters",
                "detail": "The following parameter <parameter> is empty || parameters: <parameters> are empty",
                "status": 400
            }
            ```