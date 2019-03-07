````
Adds an insert operation to the database.
Only use for without SQL mode.
````
### Using
```php
mongodb_insert($collection, $documents)
```
`collection`: `string`
<br>
A fully qualified namespace (e.g. "databaseName.collectionName").
<br>
`document`: `array` or `object`
<br>
A document to insert.
<br>
<b>return</b>: `Boolean`
````
Insert successful or not.
````