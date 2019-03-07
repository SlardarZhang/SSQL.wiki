````
Delete MongoDB document.
Only use for without SQL mode.
````
### Using
```php
mongodb_delete($collection, $filter, $deleteOptions)
```
`collection`: `string`
<br>
A fully qualified namespace (e.g. "databaseName.collectionName").
<br>
`filter`: `array` or `object`
<br>
An empty predicate will match all documents in the collection.
<br>
`deleteOptions`: `array` _[Optional]_
<br>
Get <a href="https://secure.php.net/manual/en/mongodb-driver-bulkwrite.update.php" target="_blank">More details</a>.
<details>
  <summary>deleteOptions</summary>

  Option | Type | Description | Default
  :---|:---|:-----|:---
  collation | `array` or `object` | » Collation allows users to specify language-specific rules for string comparison, such as rules for lettercase and accent marks. When specifying collation, the "locale" field is mandatory; all other collation fields are optional. For descriptions of the fields, see » Collation Document. <br> If the collation is unspecified but the collection has a default collation, the operation uses the collation specified for the collection. If no collation is specified for the collection or for the operation, MongoDB uses the simple binary comparison used in prior versions for string comparisons. <br> This option is available in MongoDB 3.4+ and will result in an exception at execution time if specified for an older server version.
  limit | `boolean` | Delete all matching documents (FALSE), or only the first matching document (TRUE) | FALSE

</details>

<b>return</b>: `Boolean`

````
Delete successful or not.
````