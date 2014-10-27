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

### Description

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