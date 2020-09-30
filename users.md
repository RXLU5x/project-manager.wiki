[home](https://github.com/DABarreiro/DAW-1920v-LI61D-G08/wiki/Web-API-Documentation/)

/users represents the User List, this is all users on the platform. Operations regarding the users as a all, including adding a new user are done from this base path.

Related:

List of all projects: [/users/projects](https://github.com/DABarreiro/DAW-1920v-LI61D-G08/wiki/\users\projects)

Individual user: [/{user_id}](https://github.com/DABarreiro/DAW-1920v-LI61D-G08/wiki/\{user_id})

---
### Get list of Users
- **Request:**
	- **Method:** GET
	- **Path:** /users
	- **Params:** 
		- **page:** <integer:page_num> Integer starting at 1
- **Response:**
	- **Success:** 
		- **Status code:** 200
		- **Headers:**       
			- **Content-Type:** application/vnd.siren+json
		- **Body:**
			```json
                {
                    "class": [
                        "user",
                        "collection"
                    ],
                    "properties": {
                        "totalNumberOfAccounts": "<integer>",
                        "pageNumber": "<integer>",
                        "numberOfAccounts": "<integer>"
                    },
                    "entities": [
                        {
                            "class": [
                                "info",
                                "user"
                            ],
                            "rel": [
                                "user"
                            ],
                            "properties": {
                                "id": "<integer:user_id>",
                                "username": "test"
                            },
                            "links": [
                                {
                                    "rel": [
                                        "self"
                                    ],
                                    "href": "/api/<integer:user_id>"
                                }
                            ]
                        }
                        
                        ...
                        
                    ],
                    "actions": [
                        {
                            "name": "register-account",
                            "title": "Register Account",
                            "method": "POST",
                            "href": "/api/users",
                            "type": "application/json",
                            "fields": [
                                {
                                    "name": "newUsername",
                                    "type": "text"
                                },
                                {
                                    "name": "newPassword",
                                    "type": "text"
                                }
                            ]
                        }
                    ],
                    "links": [
                        {
                            "rel": [
                                "self"
                            ],
                            "href": "/api/users?page=<integer:page_num>"
                        }
                    ]
                }
			```

---
### Create new User
- **Request:**
	- **Method:** POST
	- **Path:** /users
	- **Headers:**       
		- **Content-Type:** application/json
	- **Body:**
		```json
		{
			"username": "<username>",
			"password": "<user_password>"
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
                "class": [
                    "info",
                    "user"
                ],
                "properties": {
                    "id": <integer:user_id>,
                    "username": "<string:username>"
                },
                "entities": [
                    {
                        "class": [
                            "projects",
                            "collection"
                        ],
                        "rel": [
                            "user-projects"
                        ],
                        "href": "/api/<integer:user_id>/projects"
                    }
                ],
                "actions": [
                    {
                        "name": "delete-account",
                        "title": "Delete Account",
                        "method": "DELETE",
                        "href": "/api/<integer:user_id>"
                    },
                    {
                        "name": "update-account-information",
                        "title": "Update Account Information",
                        "method": "POST",
                        "href": "/api/<integer:user_id>/",
                        "type": "application/json",
                        "fields": [
                            {
                                "name": "user_id",
                                "type": "hidden",
                                "value": "<integer:user_id>/"
                            },
                            {
                                "name": "newUsername",
                                "type": "text"
                            },
                            {
                                "name": "newPassword",
                                "type": "text"
                            }
                        ]
                    }
                ],
                "links": [
                    {
                        "rel": [
                            "self"
                        ],
                        "href": "/api/<integer:user_id>/"
                    }
                ]
            }
			```
	- **Errors:**
		- **Conflict:**
			- **Status Code:** 409 
			- **Headers:**    
				- **Content-Type:** application/problem+json
			- **Body:**
				```json
				{
					"type": "/errors/users/create",
					"title": "Username Already Exists",
					"detail": "The username \"<username>\" already exists",
					"status": 409
				}
				```
		- **Bad Request:**
			- **Status Code:** 400 
			- **Headers:**    
				- **Content-Type:** application/problem+json
			- **Body:**
            ```json
            {
                "type": "/errors/usersList#body",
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
                "type": "/errors/usersList#body",
                "title": "Invalid Body Parameter || Parameters",
                "detail": "The following parameter <parameter> is empty || parameters: <parameters> are empty",
                "status": 400
            }
            ```

