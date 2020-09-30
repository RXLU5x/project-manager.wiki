[home](https://github.com/DABarreiro/DAW-1920v-LI61D-G08/wiki/Web-API-Documentation/)

/{user_id}/{project_id}/{issue_id}/{comment_id} represents a comment. Operations regarding the comment are done from this base path.

---
### Get the individual comment
- **Request:**
	- **Method:** GET
	- **Path:** "/{user_id}/{project_id}/{issue_id}/{comment_id}"
- **Response:**
	- **Success:** 
		- **Status code:** 200
		- **Headers:**       
			- **Content-Type:** application/vnd.siren+json
		- **Body:** none
	- **Errors:**
		- **Bad Request:**
			- **Status Code:** 400 
			- **Headers:**    
				- **Content-Type:** application/problem+json
			- **Body:**
                ```json
                {
                    "id": "<integer:comment_id>",
                    "project_id": "<integer:project_id>",
                    "user_id": "<integer:user_id>",
                    "issue_id": "<integer:issue_id>",
                    "creator_id": "<integer:creator_id>",
                    "createdOn": "<date:createdOn>",
                    "text": "<text>"
                }
                ```
---
### Modify the individual comment
- **Request:**
	- **Method:** POST
	- **Path:** "/{user_id}/{project_id}/{issue_id}/{comment_id}"
	- **Headers:**       
		- **Content-Type:** application/json
	- **Body:**
                ```json
                {
                    "text": "text"            	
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
                    "id": "<integer:comment_id>",
                    "project_id": "<integer:project_id>",
                    "user_id": "<integer:user_id>",
                    "issue_id": "<integer:issue_id>",
                    "creator_id": "<integer:creator_id>",
                    "createdOn": "<date:createdOn>",
                    "text": "<text>"
			}
			````

---
### Delete the individual comment
- **Request:**
	- **Method:** DELETE
	- **Path:** /{user_id}/{project_id}/{issue_id}/{comment_id}
- **Response:**
	- **Success:** 
		- **Status code:** 200
		- **Headers:**       
			- **Content-Type:** application/vnd.siren+json
		- **Body:** none
---
