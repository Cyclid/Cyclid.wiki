# The full API
```
/users
      /:username
/organizations
              /:organization
                            /members
                                    /:member
                            /stages
                                   /:stage
                                          /:version
                            /jobs
                                 /:job_id
                                         /status
                                         /log
```
The API can be thought of as two main parts

* The "global" users & organizations API
* The "local" Organization specific API

## The global API

The top level `/users` & `/organizations` APIs are global to the server and accessible only to server administrators (Super Admins). These APIs allow admins to manage users and organizations on the server but are not normally accessible (or even useful) to normal users.

## The Users API

Each user can access and modify their own user details with the `/users/:username` API.

## The Organizations API

The majority of the functionality of the Cyclid API is found under the `/organization/:organization` API. This provides separation of configuration & data for each organization.

# Request & response objects

The API can accept requests in either JSON or YAML format, and response bodies are always in JSON format.

The API returns a standard response body for POST, PUT & DELETE operations, or when an error is returned. The standard response body format is:
```json
{"id": <response ID>, "message": "<response message>"}
```
The ID indicates the error type, and the message will be a human readable string which provides more information about the error. The standard response body is returned in addition to the HTTP error code; for example the API can return an HTTP 404 error with the standard response body of `{"id": 11, "message": "organization does not exist"}`