[home](https://github.com/DABarreiro/DAW-1920v-LI61D-G08/wiki/Web-API-Documentation/)

/users/projects represents the Project List of all users on the platform. 

Related:

List of projects for a indiviaul user: [/{user_id}/projects](https://github.com/DABarreiro/DAW-1920v-LI61D-G08/wiki/\{user_id}\projects)

Individual Project: [/{user_id}/{project_id}](https://github.com/DABarreiro/DAW-1920v-LI61D-G08/wiki/\{user_id}\{project_id})

## Get list of Projects
- **Request:**
	- **Method:** GET
	- **Path:** /users/projects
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
            "class": [
                "projects",
                "collection"
            ],
            "properties": {
                "totalNumberOfProjects": <integer>,
                "pageNumber": <integer>,
                "numberOfProjects": <integer>
            },
            "entities": [
                {
                    "class": [
                        "user",
                        "project",
                        "info"
                    ],
                    "rel": [
                        "projects"
                    ],
                    "properties": {
                        "id": <integer:project_id>,
                        "userId": <integer:user_id>,
                        "name": "<string:username>"
                    },
                    "links": [
                        {
                            "rel": [
                                "self"
                            ],
                            "href": "/api/<integer:user_id>/<integer:project_id>"
                        }
                    ]
                },
                
                ...
                
            ],
            "links": [
                {
                    "rel": [
                        "self"
                    ],
                    "href": "/api/users/projects?page=<integer:page_num>"
                }
            ]
        }
			```
