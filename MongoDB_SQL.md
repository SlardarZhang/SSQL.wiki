# MongoDB SQL Mode Supporting
Example:
```sql
INSERT INTO table_a(a) VALUES(SELECT a FROM table_b WHERE b=(SELECT b FROM table_C WHERE c=1));
SELECT * FROM table_a WHERE a=(SELECT a FROM table_b WHERE b=(SELECT b FROM table_C WHERE c=1));
UPDATE table_a SET a = 1, b=2 WHERE a=(SELECT a FROM table_b WHERE b=(SELECT b FROM table_C WHERE c=1));
DELETE FROM table_a WHERE a=(SELECT a FROM table_b WHERE b=(SELECT b FROM table_C WHERE c=1));
```

SSQL is support run SQL on MongoDB, just set the conifgure `mongodb_sql_mode` be `TRUE`.
<br>
Although SSQL support SQL, but there is some limitation.
<br>
`INSERT`, `UPDATE`, `DELETE` is fully support, but only can run <b>one</b> statement in a query.
<br>
`INSERT`, `UPDATE`, `DELETE` can working with `SELECT`, such as the example;
<br>
Complex `SELECT` statement is supported, such as the example;
<br>
Sub `SELECT` statment must have parentheses, same as the example;
<br>
Alias is <b>NOT</b> supported.
<br>
Only the key words in the table is supported.
<br>
<details>
  <summary>Key words table</summary>

  Key word
  :---
  JOIN
  LEFT JOIN
  RIGHT JOIN
  INNER JOIN
  FULL JOIN
  FULL OUTER JOIN
  SELECT
  UPDATE
  DELETE
  FROM
  WHERE
  AND
  OR
  NOT
</details>