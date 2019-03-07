## mongodb_auth
#### MongoDB authentication mode.
Value: `none` or `u` or `u256` or `ldap` or `x509`
<br>
Required: :heavy_check_mark:(If using MongoDB)

Value|Authentication Mechanisms
:----|:----
`none`|No Login need.
`u`|SCRAM-SHA-1
`u256`|SCRAM-SHA-256 for authentication.
`ldap`|LDAP for authentication.
`x509`|x.509 for authentication.

````
Case insensitive.
````