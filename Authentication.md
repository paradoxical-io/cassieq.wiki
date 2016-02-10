CassieQ has three forms of authentication
 
- Global account access via key
- Endpoint signing by key
- Granular access via permission claims by account

All configuration is done via the CassieQ admin port API
 
### Claims

Claims by account is the *preferred* method. To generate a claim for a user, you can create a named account key for that group (such as "ui-members") and create
permission based url params for them. This may look of the form:

```
?auth=puag&sig=NygRs9GBh9n_i2s7KTMof0us-RXm5nt3RnlWKb3N15A
```

Which can be appended to any API url.  The auth is of a simple form (concatenation of single character based permissions) which in this scenario indicates

```
PutMessage (p)
UpdateMessage (u)
AckMessage (a)
GetQueueInformation (g)
```

For a full list of granular permissions go to the admin panel permissions api.  

The advantage to transparent signature based auth is that you can pass the url to multiple teams and share common auth without leaking secrets.  To revoke access,  delete the key that was used to generate the signature.

#### Example 

For example, first we can create an account

```
curl -X POST --header 'Content-Type: application/json' --header 'Accept: application/json' -d '"test"' 'http://localhost:8081/admin/api/v1/accounts'

{
  "accountName": "test",
  "keys": {
    "primary": "Ez_2IXF07tmBA0a93YEXEqglPX-BbY6bXMrq594dixuYh7NyAY5AP0tDH-gn5xweOx88fuJV4XtPMK0DjTINOA",
    "secondary": "zLhMSpyExx8XYTLS1y8LW6gdp6maCbD90mkFacyNWfdamM2pYAq45HEN4yLaVx0jQslbkNZrJQcAjUs-IrS7DQ"
  }
}
```

Now we can create granular permissions for just "update" and "ack":

```
curl -X POST --header 'Content-Type: application/json' --header 'Accept: application/json' -d '{ 
  "accountName": "test", 
  "keyName": "primary",
  "levels": ["u", "a" ] 
}' 'http://localhost:8081/admin/api/v1/permissions'

{
  "queryParam": "auth=ua&sig=cXMI49mULx0Abi0CU2kTQtZ1edzuP_gxtNJ6hcBrVXg"
}
```

Any user who appends this query param to the end of an API will be authenticated to do update and ack actions ONLY on the test account.  

### Global

This generates global access by account.

Global account access is via header parameters. Add your account key as the authorization header with the value

```
Key: <your key>
```

This is not the recommended authentication case but is supported and is currently the only way to experiment with the 
swagger API.  Put your access key into the swagger api key section for access.

### Endpoint singing by key

This also provides global access by account but doesn't expose your access key publicly.  

Generate auth tokens by signing using Hmac256 the following (newlines using `\n`)

```
AccountName
RequestMethod
/RequestPath
```

For example

```
TestAccount
GET
/api/v1/accounts/TestAccount/queues/foo/messages/next
```

And taking this signed value and putting it in the auth header as 

```
Signed: <signature>
```

## Key rotation

CassieQ supports multiple keys per account, so you can safely rotate keys without breaking current consumers. To rotate keys, create a new key and re-generate permissions. Leave the old key intact.  Distribute the new permissions query params to all your clients. When you are satisfied that the expected clients have the new credentials, you can delete the old key.