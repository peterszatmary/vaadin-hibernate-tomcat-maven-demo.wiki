# Data representation


## ER model
```sql
     
                           +-------------+
                           | project     |
                           +-------------+
                                  |
                                  |
                                  | N:N
                                  |
                                  |
+-------------+     1:N    +-------------+
| office      |------------| user        |
+-------------+            +-------------+

```

##  Tables
```sql
mysql> show tables;
+-----------------------+
| Tables_in_evidence_db |
+-----------------------+
| office                |
| project               |
| user                  |
| user_project          |
+-----------------------+

```



## Table office
```sql
mysql> describe office;
+-------+--------------+------+-----+---------+----------------+
| Field | Type         | Null | Key | Default | Extra          |
+-------+--------------+------+-----+---------+----------------+
| id    | bigint(20)   | NO   | PRI | NULL    | auto_increment |
| name  | varchar(255) | YES  |     | NULL    |                |
+-------+--------------+------+-----+---------+----------------+
```

## Table project
```sql
mysql> describe project;
+---------------+--------------+------+-----+---------+----------------+
| Field         | Type         | Null | Key | Default | Extra          |
+---------------+--------------+------+-----+---------+----------------+
| discriminator | varchar(31)  | NO   |     | NULL    |                |
| id            | bigint(20)   | NO   | PRI | NULL    | auto_increment |
| description   | varchar(255) | YES  |     | NULL    |                |
| name          | varchar(255) | YES  |     | NULL    |                |
| project_end   | datetime     | YES  |     | NULL    |                |
| project_start | datetime     | YES  |     | NULL    |                |
| successful    | bit(1)       | YES  |     | NULL    |                |
| forExternal   | varchar(255) | YES  |     | NULL    |                |
| forInternal   | varchar(255) | YES  |     | NULL    |                |
+---------------+--------------+------+-----+---------+----------------+

```

## Table user_project
```sql
mysql> describe user_project;
+------------+------------+------+-----+---------+-------+
| Field      | Type       | Null | Key | Default | Extra |
+------------+------------+------+-----+---------+-------+
| user_fk    | bigint(20) | NO   | PRI | NULL    |       |
| project_fk | bigint(20) | NO   | PRI | NULL    |       |
+------------+------------+------+-----+---------+-------+

```

