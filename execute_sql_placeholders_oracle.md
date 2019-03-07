# Oracle
query(`SQL statement`, `type`, `value1`, `value2` ...)
   <br>
   `type` should be a string of `"i"` or `"o"`
   <details>
     <summary>type "i"</summary>

   `i` means `index`.
   <br>
   The placeholders should be `colon`+`number`, such as `:0` `:1` and so on.
   <br>
   The number should be start as `0`.
   <br>
   <details>
     <summary>Example 1</summary>

   ```php
   $ssql->query("SELECT * FROM test_table WHERE id=:0", "i", 1);
   ```
   </details>
   <details>
     <summary>Example 2</summary>

   ```php
   $ssql->query("INSERT INTO test_table(id) VALUES(:0, :1)", "i", 1, "data1");
   ```
   </details>
   </details>
   <details>
     <summary>type "o"</summary>

   `o` means `oracle`.
   <br>
   The `placeholders` should be `colon`+`string`, such as `:id` `:data` and so on.
   <br>
   The value should be an array.
   <br>
   The value array should be as the table, you also can use [oracle_placeholder](#oracle_placeholder) function to build the array
   #### oracle value structure
   ```php
   array("key" => key, 
      "value" => value,
      "maxlength" => maxlength,
      "type" => type);
   ```
   Key|Value|Description
   :---|:---|:---
   key|`placeholder`|The placeholder name, such as `:id`.
   value|`value`|The value for binding.
   maxlength|`maximum`|Sets the maximum length for the data. If you set it to -1, this function will use the current length of variable to set the maximum length.

   `type` list

   Type|Description
   :---|:-----
   SQLT_BFILEE|for BFILEs
   SQLT_CFILEE|for CFILEs
   SQLT_CLOB|for CLOBs
   SQLT_BLOB|for BLOBs
   SQLT_RDD|for ROWIDs
   SQLT_NTY|for named datatypes
   SQLT_INT|for integers
   SQLT_CHR|for VARCHARs
   SQLT_BIN|for RAW columns
   SQLT_LNG|for LONG columns
   SQLT_LBI|for LONG RAW columns
   SQLT_RSET|for cursors created with oci_new_cursor()
   SQLT_BOL|for PL/SQL BOOLEANs (Requires OCI8 2.0.7 and Oracle Database 12c)

   <a href="https://secure.php.net/manual/en/function.oci-bind-by-name.php" target="_blank">Get more details</a>
   <details>
     <summary>Example 1</summary>

   ```php
   $ssql->query("SELECT * FROM test_table WHERE id=:id", "o", array("key" => ":id", "value" => 1, "maxlength" => -1, "type" => SQLT_INT));
   ```
   </details>
   <details>
     <summary>Example 2</summary>

   ```php
   $ssql->query("SELECT * FROM test_table WHERE id=:id", "o", $ssql->oracle_placeholder(":id", 1, -1, SQLT_INT));
   ```
   </details>
   <details>
     <summary>Example 3</summary>

   ```php
   $ssql->query("SELECT * FROM test_table WHERE id=:id", "o", $ssql->oracle_placeholder(":id", 1));
   ```
   </details>
   </details>