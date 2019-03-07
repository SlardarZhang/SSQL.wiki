## mssql_auth
#### Microsoft SQL Server(MSSQL) authentication mode.
Value: `u` or `windows`
<br>
Required: :heavy_multiplication_x:
<br>
Default value is `u`.
<br>
`u`: Use username and password for authentication.
<br>
`windows`: Use current windows account for authentication.
````
Case insensitive.
For [windows] mode with IIS or some others, the service account will be use.
If use [windows] mode, [username] and [password] can be empty or unset.
````