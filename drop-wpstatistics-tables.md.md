# Drop WP Statistics Tables

August 3, 2016

Had to remove the [WP Statistics](https://wordpress.org/plugins/wp-statistics/) plugin from WordPress for various reasons. Problem was, it didn't offer to clean up the tables it had created on uninstall (the latest version claims it can/will do this).

So I had to drop the tables manually. On a 60 blog multisite (7 tables per site).

Here's a MySQL script to get the job done:

```sql
SET @tables = NULL;
SELECT GROUP_CONCAT(table_schema, '.`', table_name, '`') INTO @tables FROM
(select * from
 information_schema.tables 
  WHERE table_schema = 'oursites' AND table_name LIKE 'wp_%_statistics_%'
  LIMIT 10) TT;

SET @tables = CONCAT('DROP TABLE ', @tables);
select @tables;
PREPARE stmt1 FROM @tables;
EXECUTE stmt1;
DEALLOCATE PREPARE stmt1;
```
NOTE: Slight modification to table name definition for the main site tables, which would be 'wp_statistics_%'.

To finish the job I had to run the script several times due to the script's having to accomodate the [1024 character limit](http://dev.mysql.com/doc/refman/5.0/en/group-by-functions.html#function_group-concat) for GROUP_CONCAT.

Full credit (and thanks) to [Ron Klien](http://stackoverflow.com/users/17772/ron-klein) for posting [the answer](http://stackoverflow.com/questions/11053116/mysql-bulk-drop-table-where-table-like#comment38102177_18299972) on [Stackoverflow](http://stackoverflow.com).


Copyright 2004-2019 Philip Lembo
