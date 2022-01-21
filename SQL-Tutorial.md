### 1. select syntax:

* `select * from {table_name};`
* `select col1,col2,.. from {tablename};`

### 2. select distinct statement:

* `select distinct col1,col2.. from {table_name};`
* `select count(distinct col_name) from {table_name};`
* `select Count(*) AS distinctelement from(select distinct col_name from table_name);`