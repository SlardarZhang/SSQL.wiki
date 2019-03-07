````
Get all errors.
````
### Using
```php
get_errors($detial, $json)
```
`detial` should be `Boolean` type, only return `error code` or full detials.
<br>
`json` should be `Boolean` type, too. Return value should be json format or an array.
<br>
<b>return</b>: `Array` or `String` or `NULL`
````
If no errors, will return `NULL`.
````
More details please check [Error data structure](https://github.com/SlardarZhang/SSQL/wiki/Error-data-structure)