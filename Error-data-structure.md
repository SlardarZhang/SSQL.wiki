````
Error data array have special structure.
There are 4 fields will beset, the table shows the detail of the structure.
````

Key | value | Description
:---|:---:|:-----
defined_error| `Boolean` | Is a defined error or not. Undefined error caused by exception.
error_code | `String` | The code marks where is the error happend.
error_string | `String` | The description of error.
original_error_code | `String` | This only use for Microsoft SQL Server(MSSQL), the original error code of MSSQL will be store here.