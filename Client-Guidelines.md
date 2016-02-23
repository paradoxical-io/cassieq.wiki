# Guidelines for implementing a community client

### Authentication
Clients should only support the following authentication mechanisms:

- Signed Requests
- Signed Querystring (aka "claims")

###### Clients should not support Key based authentication, as that should be used by the swagger ui only.

Clients should refer to the [Authentication](Authentication) page for details on implementing authentication.

Please file issues if there is anything missing in the documentation.
