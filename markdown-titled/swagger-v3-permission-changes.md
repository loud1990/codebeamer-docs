# Swagger V3 Permission Changes

_Source HTML: 11133793.html_

Swagger V3 Permission Changes

Account admin permission is needed to list all users in the system

Since Codebeamer 10.1 new restrictions were introduced on the GET /v3/users endpoint.

As this endpoint provides information about all users in the system, it now requires Account admin permission for the authenticated caller.

In order to avoid this restriction an application configuration entry or an environment variable can be used.

Application configuration:

``` Preformatted
"swagger" : {
    "checkAccountAdminPermissions" : false
  },
```

Environment variable:

CB_swagger_checkAccountAdminPermissions=false.

Was this helpful?
