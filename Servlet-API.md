# Introduction
We are defining here the complete set of the actions allowed by the API of the engineManageDomains Servlet. This API is based on the [engine-manage-domains CLI](https://github.com/eayun/UIPlugin-Engine-Manage-Domains/wiki/CLI-Documentation).

# Available actions:

| HTTP Methods | URI                           | Description                                         |
| -------------|-------------------------------|-----------------------------------------------------|
| `GET`        | `/domains`                    | list all the domains                                |
| `PUT`        | `/domains/{domain-name}`      | add the new domain `{domain-name}`                  |
| `DELETE`     | `/domains/{domain-name}`      | delete the domain `{domain-name}`                   |
| `PUT`        | `/domains/{domain-name}/edit` | edit the domain `{domain-name}`                     |

## List

| HTTP Methods | URI                           | Output                                              |
| -------------|-------------------------------|-----------------------------------------------------|
| `GET`        | `/domains`                    | return a collection of JSON objects containing the name and the user of each domains. |

This function uses the command `list` (cf. [CLI Documentation](https://github.com/eayun/UIPlugin-Engine-Manage-Domains/wiki/CLI-Documentation#list-configuration)).

### Response
| HTTP Status Code             | Description                                         |
| -----------------------------|-----------------------------------------------------|
| `200 OK`                     | Everything went well. <br> (cf. [Description of a Successful Response](https://github.com/eayun/UIPlugin-Engine-Manage-Domains/wiki/Servlet-API#description-of-a-successful-response)) |
| `204 No Content`             | Everything went well but there is no domain to return.            |
| `500 Internal Server Error`  | An error occurs and the command was not able to complete properly.|

### Description of a Successful Response

| Field        | Description                                         |
| -------------|-----------------------------------------------------|
| `domain`     | Name of the domain                                  |
| `username`   | User assigned to the domain                         |

### Example

```
----Request----
GET /domains/list

----Answer----
200 OK
{
   "domain": domain1,
   "username": usename@domain1
},
{
   "domain": domain2,
   "username": usename@domain2
}
```

## Delete

| HTTP Methods | URI                           | Output                                              |
| -------------|-------------------------------|-----------------------------------------------------|
| `DELETE`        | `/domains/{domain-name}`   | delete `{domain-name}` and return a 204 HTTP status code if it is successful. |

This function uses the command `delete` (cf. [CLI Documentation](https://github.com/eayun/UIPlugin-Engine-Manage-Domains/wiki/CLI-Documentation#delete-domain)).

### Response
| HTTP Status Code             | Meaning                                                            |
| -----------------------------|--------------------------------------------------------------------|
| `204 No Content`             | Everything went well and the domain has been deleted successfully. |
| `404 Not Found`              | The domain `{domain-name}` doesn't exist in the current configuration.  |
| `500 Internal Server Error`  | An error occurs and the command was not able to complete properly. |

### Example

```
----Request----
DELETE /domains/domain1

----Answer----
204 No Content
```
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