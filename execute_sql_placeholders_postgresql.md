# PostgreSQL
query(`SQL statement`, `NULL`, `value1`, `value2` ...)
   <br>
   The `placeholders` should be dollar+number, such as `$1` `$2` and so on.
   ````
   The number should be start as 1. 
   The second parameter must be supply, and it can be anything.
   It will not effect the SQL execute, it just a format.
   ````
   <details>
    <summary>Example 1</summary>

   ```php
   $ssql->query("SELECT * FROM test_table WHERE id=$1", NULL, 1);
   ```
   </details>
   <details>
    <summary>Example 2</summary>

   ```php
   $ssql->query("INSERT INTO test_table(id, data) VALUES($1, $2)", NULL, 1, "data");
   ```
   </details>
  </details>