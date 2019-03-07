## postgresql_ca_file
#### Specifies the name of the file containing the SSL server certificate authority (CA).
Value: `Certificate Authority File`
<br>
Required: :heavy_check_mark:(If mode is `verify-ca` or `verify-full`)
````
Specifies the name of the file containing the SSL server certificate authority (CA). 
The default is empty, meaning no CA file is loaded, and client certificate verification is not performed. (In previous releases of PostgreSQL, the name of this file was hard-coded as root.crt.) 
Relative paths are relative to the data directory. This parameter can only be set at server start.
````
<br>
More details, please check [SSL Settings(PostgreSQL)](https://github.com/SlardarZhang/SSQL/wiki/postgresql_ssl_detial)