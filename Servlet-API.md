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
`GET /domains/list` return all the domains in a JSON format.

```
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
...
```