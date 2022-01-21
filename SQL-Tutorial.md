### 1. select syntax:

* `select * from {table_name};`
* `select col1,col2,.. from {tablename};`

### 2. select distinct statement:

* `select distinct col1,col2.. from {table_name};`
* `select count(distinct col_name) from {table_name};`
* `select Count(*) AS distinctelement from(select distinct col_name from table_name);`

### 3. where clasue:

* `select col_name,col_name2 from table_name where {condition};`
* `select * from table_name where {condition};`
* NOTE: single or double quote in text values and no quote in numeric values.
* NOTE: where clause used in select, delete, update etc. statements.
* NOTE: used symobl are <,>,=,>=,<=,<> or ! (not equal),BETWEEN,LIKE,IN.
