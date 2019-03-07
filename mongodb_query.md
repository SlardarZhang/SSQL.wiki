````
Query data from MongoDB.
Only use for without SQL mode.
````
### Using
```php
mongodb_query($collection, $filter, $queryOptions)
```
`collection`: `string`
<br>
A fully qualified namespace (e.g. "databaseName.collectionName").
<br>
`filter`: `array` or `object`
<br>
An empty predicate will match all documents in the collection.
<br>
`queryOptions`: `array` _[Optional]_
<br>
Get <a href="https://secure.php.net/manual/en/mongodb-driver-query.construct.php" target="_blank">More details</a>.
<br>
<details>
  <summary>Query options</summary>

  Option | Type | Description
  :---|:---|:---
  allowPartialResults | `boolean` | For queries against a sharded collection, returns partial results from the mongos if some shards are unavailable instead of throwing an error.<br>Falls back to the deprecated "partial" option if not specified.
  awaitData | `boolean` | Use in conjunction with the "tailable" option to block a getMore operation on the cursor temporarily if at the end of data rather than returning no data. After a timeout period, the query returns as normal.
  batchSize | `integer` | The number of documents to return in the first batch. Defaults to 101. A batch size of 0 means that the cursor will be established, but no documents will be returned in the first batch.<br>In versions of MongoDB before 3.2, where queries use the legacy wire protocol OP_QUERY, a batch size of 1 will close the cursor irrespective of the number of matched documents.
  collation | `array` or `object` | Collation allows users to specify language-specific rules for string comparison, such as rules for lettercase and accent marks. When specifying collation, the "locale" field is mandatory; all other collation fields are optional. For descriptions of the fields, see » Collation Document. <br> If the collation is unspecified but the collection has a default collation, the operation uses the collation specified for the collection. If no collation is specified for the collection or for the operation, MongoDB uses the simple binary comparison used in prior versions for string comparisons. <br> This option is available in MongoDB 3.4+ and will result in an exception at execution time if specified for an older server version.
  comment | `string` | A comment to attach to the query to help interpret and trace query profile data. <br> Falls back to the deprecated "$comment" modifier if not specified.
  exhaust | `boolean` | Stream the data down full blast in multiple "more" packages, on the assumption that the client will fully read all data queried. Faster when you are pulling a lot of data and know you want to pull it all down. Note: the client is not allowed to not read all the data unless it closes the connection. <br> This option is not supported by the find command in MongoDB 3.2+ and will force the driver to use the legacy wire protocol version (i.e. OP_QUERY).
  explain | `boolean` | If TRUE, the returned MongoDB\Driver\Cursor will contain a single document that describes the process and indexes used to return the query. <br> Falls back to the deprecated "$explain" modifier if not specified. <br> This option is not supported by the find command in MongoDB 3.2+ and will only be respected when using the legacy wire protocol version (i.e. OP_QUERY). The » explain command should be used on MongoDB 3.0+.
  hint | `string` or `array` or `object` | Index specification. Specify either the index name as a string or the index key pattern. If specified, then the query system will only consider plans using the hinted index. <br> Falls back to the deprecated "hint" option if not specified.
  limit | `integer` | The maximum number of documents to return. If unspecified, then defaults to no limit. A limit of 0 is equivalent to setting no limit. <br> A negative limit is will be interpreted as a positive limit with the "singleBatch" option set to TRUE. This behavior is supported for backwards compatibility, but should be considered deprecated.
  max | `array` or `object` | The exclusive upper bound for a specific index. <br> Falls back to the deprecated "$max" modifier if not specified.
  maxAwaitTimeMS | `integer` | Positive integer denoting the time limit in milliseconds for the server to block a getMore operation if no data is available. This option should only be used in conjunction with the "tailable" and "awaitData" options.
  maxScan | `integer` | <b>Warning:</b>This option is deprecated and should not be used.<br>Positive integer denoting the maximum number of documents or index keys to scan when executing the query. <br> Falls back to the deprecated "$maxScan" modifier if not specified.
  maxTimeMS | `integer` | The cumulative time limit in milliseconds for processing operations on the cursor. MongoDB aborts the operation at the earliest following interrupt point. <br> Falls back to the deprecated "$maxTimeMS" modifier if not specified.
  min | `array` or `object` | The inclusive lower bound for a specific index. <br> Falls back to the deprecated "$min" modifier if not specified.
  modifiers | `array` | Meta operators modifying the output or behavior of a query. Use of these operators is deprecated in favor of named options.
  noCursorTimeout | `boolean` | Prevents the server from timing out idle cursors after an inactivity period (10 minutes).
  oplogReplay | `boolean` | Internal use for replica sets. To use oplogReplay, you must include the following condition in the filter: <br> <b> [ 'ts' => [ '$gte' => <timestamp> ] ]</b>
  projection | `array` or `object` | The » projection specification to determine which fields to include in the returned documents. <br>If you are using the ODM functionality to deserialise documents as their original PHP class, make sure that you include the __pclass field in the projection. This is required for the deserialization to work and without it, the driver will return (by default) a stdClass object instead.
  readConcern | `MongoDB\Driver\ReadConcern` | A read concern to apply to the operation. By default, the read concern from the MongoDB Connection URI will be used. <br> This option is available in MongoDB 3.2+ and will result in an exception at execution time if specified for an older server version.
  returnKey | `boolean` | If TRUE, returns only the index keys in the resulting documents. Default value is FALSE. If TRUE and the find command does not use an index, the returned documents will be empty. <br> Falls back to the deprecated "$returnKey" modifier if not specified.
  showRecordId | `boolean` | Determines whether to return the record identifier for each document. If TRUE, adds a top-level "$recordId" field to the returned documents. <br> Falls back to the deprecated "$showDiskLoc" modifier if not specified.
  singleBatch | `boolean` | Determines whether to close the cursor after the first batch. Defaults to FALSE.
  skip | `integer` | Number of documents to skip. Defaults to 0.
  slaveOk | `boolean` | Allow query of replica set secondaries
  snapshot | `boolean` | <b>Warning:</b> This option is deprecated and should not be used.<br>Prevents the cursor from returning a document more than once because of an intervening write operation. <br> Falls back to the deprecated "$snapshot" modifier if not specified.
  sort | `array` or `object` | The sort specification for the ordering of the results. <br>Falls back to the deprecated "$orderby" modifier if not specified.
  tailable | `boolean` | Returns a tailable cursor for a capped collection.

</details>

<b>return</b>: `Boolean`
````
Execute successful or not.
````