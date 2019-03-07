# MySQL
query(`SQL statement`, `type`, `value1`, `value2` ...)
````
A string that contains one or more characters which specify the types for the corresponding bind variables:
````
#### Type specification chars

Character|Description
:----|:----
i|corresponding variable has type integer.
d|corresponding variable has type double.
s|corresponding variable has type string.
b|corresponding variable is a blob and will be sent in packets.

<a href="https://secure.php.net/manual/en/mysqli-stmt.bind-param.php" target="_blank">More details</a>
<details>
  <summary>Example 1</summary>

```php
$ssql->query("SELECT * FROM test_table WHERE id=?", "i", 1);
```
</details>
<details>
  <summary>Example 2</summary>

```php
$ssql->query("SELECT * FROM test_table WHERE id=? AND data=?", "is", 1, "data1");
```
</details>
<details>
  <summary>Example 3</summary>

```php
$ssql->query("INSERT INTO test_table(id, data) VALUES(?, ?)", "is", 1, "data1");
```
</details>