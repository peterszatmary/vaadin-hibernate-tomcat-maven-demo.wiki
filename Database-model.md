# Database model


```sql
mysql> show tables;
+-----------------------+
| Tables_in_evidence_db |
+-----------------------+
| office                |
| project               |
| user                  |
+-----------------------+
```

```sql
mysql> describe office;
+-------+--------------+------+-----+---------+----------------+
| Field | Type         | Null | Key | Default | Extra          |
+-------+--------------+------+-----+---------+----------------+
| id    | bigint(20)   | NO   | PRI | NULL    | auto_increment |
| name  | varchar(255) | YES  |     | NULL    |                |
+-------+--------------+------+-----+---------+----------------+
```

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


```sql
mysql> describe user;
+----------------+--------------+------+-----+---------+----------------+
| Field          | Type         | Null | Key | Default | Extra          |
+----------------+--------------+------+-----+---------+----------------+
| id             | bigint(20)   | NO   | PRI | NULL    | auto_increment |
| country        | varchar(255) | YES  |     | NULL    |                |
| street         | varchar(255) | YES  |     | NULL    |                |
| zipcode        | varchar(255) | YES  |     | NULL    |                |
| contract_end   | datetime     | YES  |     | NULL    |                |
| contract_start | datetime     | YES  |     | NULL    |                |
| contract_type  | varchar(255) | YES  |     | NULL    |                |
| email          | varchar(255) | YES  |     | NULL    |                |
| name           | varchar(255) | YES  |     | NULL    |                |
| password       | varchar(255) | YES  |     | NULL    |                |
| status         | int(11)      | YES  |     | NULL    |                |
+----------------+--------------+------+-----+---------+----------------+
```