# Introduction
We are defining here the complete set of the actions allowed by the API of the engineManageDomains Servlet.

# Available actions:

| Actions          | Description                                         |
| -----------------|-----------------------------------------------------|
| `/domains/list`  | list all the domains                                |
| `/domains/add`   | add a new domain                                    |
| `/domains/{domain-name}/delete`   | delete the domain `{domain-name}`  |
| `/domains/{domain-name}/edit`     | edit the domain `{domain-name}`    |

## List

`GET /domains/list` return a list of JSON object containing the basic information about the domains. The information are coming from the commands: `list` and `validate` (cf. [CLI Documentation](https://github.com/eayun/UIPlugin-Engine-Manage-Domains/wiki/CLI-Documentation#available-actions)).

### Response
| HTTP Status Code             | Meaning                                             |
| -----------------------------|-----------------------------------------------------|
| `200 OK`                     | Everything went well and a JSON collection is describing the domain <br> (cf. [Description of a Successful Response](https://github.com/eayun/UIPlugin-Engine-Manage-Domains/wiki/Servlet-API#description-of-a-successful-response)) |
| `204 No Content`             | Everything went well but there is no domain to return.            |
| `500 Internal Server Error`  | An error occurs and the command was not able to complete properly.|

### Description of a Successful Response

| Field        | Description                                         |
| -------------|-----------------------------------------------------|
| `domain`     | Name of the domain (from `list`)                    |
| `username`   | User assigned to the domain (from `list`)           |
| `status`     | status of the domain (from `validate`)              |

### Example

```
----Request----
GET /domains/list

----Answer----
200 OK
{
   "domain": domain1,
   "username": usename@domain1,
   "status": true
},
{
   "domain": domain2,
   "username": usename@domain2,
   "status": true
}
```

## Delete

`DELETE /domains/{domain}/delete` delete the domain called `{domain}`. This function uses the commands `delete` from the CLI (cf. [CLI Documentation](https://github.com/eayun/UIPlugin-Engine-Manage-Domains/wiki/CLI-Documentation#available-actions)).

### Response
| HTTP Status Code             | Meaning                                                           |
| -----------------------------|-------------------------------------------------------------------|
| `204 No Content`             | Everything went well and the domain has been delete successfully. |
| `404 Not Found`              | The domain `{domain}` doesn't exist in the current configuration. |
| `500 Internal Server Error`  | An error occurs and the command was not able to complete properly.|

## Add

`PUT /domains/add` add a new domain according to the information given in the JSON object coming with the request. This function uses the commands `add` from the CLI (cf. [CLI Documentation](https://github.com/eayun/UIPlugin-Engine-Manage-Domains/wiki/CLI-Documentation#available-actions)).

### Creating a Request
This is the minimal configuration you can use to send a request to the API.
```
PUT /domains/add
{
  "domain": "DOMAIN",
  "provider": "PROVIDER",
  "user": "USER",
  "addPermissions": false,
  "configFile": "",
  "ldapServers": "",
  "resolveKdc": false,
  "passwordFile": "PASSWORD_FILE"
}
```
To be completed...

### Response
| HTTP Status Code             | Meaning                                                           |
| -----------------------------|-------------------------------------------------------------------|
| `204 No Content`             | Everything went well and the domain has been delete successfully. |
| `404 Not Found`              | The domain `{domain}` doesn't exist in the current configuration. |
| `500 Internal Server Error`  | An error occurs and the command was not able to complete properly.|