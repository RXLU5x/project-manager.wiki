
This is the base page for documentation relating to the API.

The present web application follows a RESTful and Hypermedia (RMM Level 3) oriented design [[1](#ch2)], based on the Siren [[2](#siren)] standard for general responses and Problem JSON [[3](#siren)] object for error responses and the JSON Home [[4](#home)] specification as the start point of the API.
The base part of the URI path for the API is "/api".

#### Table of Contents
1. [Overview](#Overview)
2. [Authorization and Authentication](#Authorization-and-Authentication)
3. [Common Errors](#Common-Errors)
4. [API Endpoints](#api-endpoints)
5. [References](#References)

## Overview
Please consider the below navigation model as a high level overview of the Web API, describing the relationships of the different paths. Straight lines describe an additions to the path ("/api/users" => "/api/projects"), while dotted lines describe a substitution of the corresponding path section ("/api/users" => "/api/0" ).


<img src="https://raw.githubusercontent.com/DABarreiro/DAW-1920v-LI61D-G08/master/wiki/Navigation%20Model/Navigation_Model.png?token=AHCKELD65XZHY2GJJ6ZMUZS6VXBDS" alt="image" width="400"/>


## Authorization and Authentication
All API endpoints, except those related to user creation and those otherwise noted require that the user provides authentication. For simplicity (and following the project evaluation requirements) this is provided through the HTTP Basic
Authentication, as specified in the HTTP/1.1 standard [[4](#rfc7235)]. As such each request should include an "Authorization" header as displayed below:

- **Authorization:** Basic Base64-Encode(username:password)

## Common Errors
The following error messages may be returned by the application as an answer for any request.

- **Bad Request:**
	- **Status Code:** 400 
	- **Headers:**    
		- **Content-Type:** application/problem+json
	- **Body:**
		```json
		{
			"type": "<String - Identifier of the error. Should point to more extensive documentation if available.>",
			"title": "Bad Request. <Sub-title if any>",
			"detail": "<String - Explanation of the error. Human readable and as specific as possible.>",
			"status": 400
		}
		```

- **Internal Server Error:**
	- **Status Code:** 500
	- **Headers:**    
		- **Content-Type:** application/problem+json
	- **Body:**
		```json
		{
			"type": "about:none",
			"title": "Internal Server Error",
			"detail": "An unexpected error occurred, for which no more specific information is available. Please try again later",
			"status": 500
		}
		```

- **Not found:**
	- **Status Code:** 404 
	- **Headers:**    
		- **Content-Type:** application/problem+json
	- **Body:**
		```json
		{
			"type": "/errors/users/get#id",
			"title": "User Account Not Found",
			"detail": "The account with that username and password wasn't found.",
			"status": 404
		}
		```

- **Forbidden:**
	- **Status Code:** 403 
	- **Headers:**    
		- **Content-Type:** application/problem+json
	- **Body:**
		```json
		{
			"type": "/errors/users/get#credentials",
			"title": "Access Denied",
			"detail": "The account with id <user_id> doesn't match your credentials.",
			"status": 403
		}
		```

Additional errors may be returned by the Spring MVC if the internal Application error handling also fails.

## API Endpoints
The following pages describe each API endpoint and its methods. Follow the links for the details.

#### / (Home)
Representing the API in general, uses a JSON Home Object: [/](https://github.com/DABarreiro/DAW-1920v-LI61D-G08/wiki)

#### /users
Representing the User List in general: [/users](https://github.com/DABarreiro/DAW-1920v-LI61D-G08/wiki/\users)

#### /users/projects
Representing the Project List in general: [/users/projects](https://github.com/DABarreiro/DAW-1920v-LI61D-G08/wiki/\users\projects)

#### /{user_id}
Representing an individual user: [/{user_id}](https://github.com/DABarreiro/DAW-1920v-LI61D-G08/wiki/\\{user_id})

#### /{user_id}/projects
Representing the User's Project List: [/{user_id}/projects](https://github.com/DABarreiro/DAW-1920v-LI61D-G08/wiki/\\{user_id}\projects)

#### /{user_id}/{project_id}
Representing an individual project: [/{user_id}/{project_id}](https://github.com/DABarreiro/DAW-1920v-LI61D-G08/wiki/\\{user_id}\\{project_id})

#### /{user_id}/{project_id}/issues
Representing the Project's Issue List: [/{user_id}/{project_id}/issues](https://github.com/DABarreiro/DAW-1920v-LI61D-G08/wiki/\\{user_id}\\{project_id}\issues)

#### /{user_id}/{project_id}/{issue_id}
Representing an individual Issue: [/{user_id}/{project_id}/{issue_id}](https://github.com/DABarreiro/DAW-1920v-LI61D-G08/wiki/\\{user_id}\\{project_id}\\{issue_id})

#### /{user_id}/{project_id}/{issue_id}/comments
Representing the Issue's comment list: [/{user_id}/{project_id}/{issue_id}/comments](https://github.com/DABarreiro/DAW-1920v-LI61D-G08/wiki/\\{user_id}\\{project_id}\\{issue_id}\comments)

#### /{user_id}/{project_id}/{issue_id}/{comment_id}
Representing the Issue's comment list: [/{user_id}/{project_id}/{issue_id}/{comment_id}](https://github.com/DABarreiro/DAW-1920v-LI61D-G08/wiki/\\{user_id}\\{project_id}\\{issue_id}\\{comment_id})

## References

<a name="siren"></a>[Siren: Structured Interface for Representing Entities, super-rad hypermedia ](https://github.com/kevinswiber/siren)

<a name="rfc7235"></a>[Hypertext Transfer Protocol (HTTP/1.1): Authentication](https://tools.ietf.org/html/rfc7235)

<a name="refc7807"></a>[RFC 7807: Problem Details for HTTP APIs](https://tools.ietf.org/html/rfc7807)

<a name="home"></a>[Home Documents for HTTP APIs](https://mnot.github.io/I-D/json-home/)

<a name="ch2"></a>[Designing Evolvable Web APIs with ASP.NET - Chapter 2: Web APIs](https://www.oreilly.com/library/view/designing-evolvable-web/9781449337919/ch02.html)
