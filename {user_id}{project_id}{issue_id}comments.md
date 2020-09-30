[home](https://github.com/DABarreiro/DAW-1920v-LI61D-G08/wiki/Web-API-Documentation/)

/{user_id}/{project_id}/{issue_id}/comments represents the comments list of an individual issue. Operations regarding the comments as an whole are done from this base path.

Related:

Individual comment: [/{user_id}/{project_id}/{issue_id}/{comment_id}](https://github.com/DABarreiro/DAW-1920v-LI61D-G08/wiki/\\{user_id}\\{projects_id}\\{issue_id}\\{comment_id})

---
## Get list of issue comments
- **Request:**
	- **Method:** GET
	- **Path:** /{user_id}/{project_id}/{issue_id}/comments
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
			    "class": ["comment", "collection"],
			    "properties": {
			        "pageNumber": "<integer:page_num>",
			        "numberOfAccounts": "<integer:acc_count>"
			    },
			    "entities": [
			        {
			            "class": [ "comment" ],
			            "properties": {
			            	"id": "<integer:comment_id>",
			            	"project_id": "<integer:project_id>",
			            	"user_id": "<integer:user_id>",
			            	"issue_id": "<integer:issue_id>",
			            	"creator_id": "<integer:creator_id>",
			            	"createdOn": "<date:createdOn>",
			            	"text": "<text>",
			            },
			            "links": [
			                {
			                	"rel": [ "self" ],
			                    	"href": "/api/<user_id>/<project_id>/<issue_id>/<comment_id>"
			                }
			            ],
			            "rel": [ "issue" ]
			        },

			        ...

			    ],
			    "links": [
			        {
			            "rel": ["previous"],
			            "href": "/api/<user_id>/<project_id>/<issue_id>?page=<integer:page_num_prev>"
			        },
			        {
			            "rel": ["self"],
			            "href": "/api/<user_id>/<project_id>/<issue_id>issues?page=<integer:page_num>"
			        },
			        {
			            "rel": ["next"],
			            "href": "/api/<user_id>/<project_id>/<issue_id>?page=<integer:page_num_next>"
			        },
			    ]
			
			}
			```

---
## Create new comment on the issue
- **Request:**
	- **Method:** POST
	- **Path:** /{user_id}/{project_id}/{issue_id}/comments
	- **Headers:**       
		- **Content-Type:** application/json
	- **Body:**
		```json
		{
			"text": "<text>",                   	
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
			    "class": [ "comment" ],
			    "properties": {
			    	"id": "<integer:comment_id>",
				"project_id": "<integer:project_id>",
				"user_id": "<integer:user_id>",
				"issue_id": "<integer:issue_id>",
				"creator_id": "<integer:creator_id>",
				"createdOn": "<date:createdOn>",
				"text": "<text>",
			    },
			    "links": [
			        {
					"rel": [ "self" ],
					"href": "/api/<user_id>/<project_id>/<issue_id>/<comment_id>"
			        },
			        {
			        	"rel": [ "previous" ],
					"href": "/api/<user_id>/<project_id>/<issue_id>/<comment_id_prev>"
			        },
			        {
			        	"rel": [ "next" ],
			        	"href": "/api/<user_id>/<project_id>/<issue_id_next>/<comment_id_next>"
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
                "type": "/errors/user/project/issue/commentsList#body",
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
                "type": "/errors/user/project/issue/commentsList#body",
                "title": "Invalid Body Parameter || Parameters",
                "detail": "The following parameter <parameter> is empty || parameters: <parameters> are empty",
                "status": 400
            }
            ```

