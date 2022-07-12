# Rules

1) The table name will always be the first word, unless a syntax { "=", "\~", ">", "<", "<=", ">=", "!=", "!~" } comes after it. . 
2) If you wish to select a column, just add the name of the column in the query. Even columns that are included in the condition can be selected. If you wish to hide a column, you should add ! in front of the column.

## Table of conversion

SQL | CTQL
----|-----
Col1 LIKE "%name%" | Col1 ~ "name"
Col1 NOT LIKE "%name%" | Col1 !~ "name"
Col1 = "name" | Col1 = "name"
Col1 <> "name" | Col1 != "name"
Col1 = "name" and Col2 <> "a" | Col1 = "name" and Col2 != "a"
Col1 = "name" or Col2 <> "a" | Col1 = "name" or Col2 != "a"
Col1 in ("name", "a") | Col1 ~ ("name", "a")
