## oracle_placeholder
````
Build a oracle placeholders set.
````
### Using:
<b>return</b>: `Array`
````
Return an oracle placeholders set.
````
<details>
  <summary>Only KEY and VALUE</summary>

  oracle_placeholder(`KEY`, `VALUE`)
  ````
  Only set KEY and VALUE, maximum length will be using, type will be SQLT_CHR.
  ````
  <details>
    <summary>Example 1</summary>

   ```php
   $ssql->oracle_placeholder(":key", "value");
   ```
  </details>

  <details>
    <summary>Example 2</summary>

   ```php
   $ssql->oracle_placeholder(":id", 3);
   ```
  </details>

  <details>
    <summary>Example 3</summary>

   ```php
   $ssql->oracle_placeholder(":data", "data3");
   ```
  </details>
</details>

<details>
  <summary>Full settings</summary>

  oracle_placeholder(`KEY`, `VALUE`, `MAXLENGTH`, `TYPE`)
  ````
  Set KEY, VALUE, MAXLENGTH, and TYPE.
  ````
  <details>
    <summary>Example 1</summary>

   ```php
   $ssql->oracle_placeholder(":data", "data5", 5, SQLT_CHR);
   ```
  </details>
  <details>
    <summary>Example 2</summary>

   ```php
   $ssql->oracle_placeholder(":id", 12, 2, SQLT_INT);
   ```
  </details>