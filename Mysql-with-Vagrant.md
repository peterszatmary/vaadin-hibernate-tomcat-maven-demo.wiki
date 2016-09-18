# Mysql with Vagrant

- for dev purposes

You need download Alex Dislers [Mysql-vagrant](https://github.com/AlexDisler/mysql-vagrant) and follow

```shell
- $ vagrant up
- $ vagrant ssh
- $$ mysql -u root -p
- $$ create database <name_of_your_db>
- $$ use <name_of_your_db>
```


Also change your hibernate.cfg.xml configuration.

Namely 

- **hibernate.connection.username** to `root`
- **hibernate.connection.password** to `root`
- **hibernate.connection.url** to `jdbc:mysql://33.33.33.1/<name_of_your_db>`


See whole configuration file.

```xml
<!--?xml version="1.0" encoding="UTF-8"?-->  
  
<hibernate-configuration>
	<session-factory>
		<property name="hibernate.connection.driver_class">com.mysql.jdbc.Driver</property>
		<property name="hibernate.connection.username">root</property>
		<property name="hibernate.connection.password">newlife</property>
		<property name="hibernate.connection.url">jdbc:mysql://33.33.33.1/evidence_db</property>
		<property name="hibernate.dialect">org.hibernate.dialect.MySQLDialect</property>
		<property name="show_sql">true</property>
		<property name="connection.pool_size">5</property>
		<property name="hibernate.id.new_generator_mappings">false</property>
		<property name="hibernate.hbm2ddl.auto">create-drop</property><!-- creates schema from entities each app deploy  -->

		<!-- here all entities will come -->
		<mapping class="core.db.entity.Office"/>
		<mapping class="core.db.entity.User"/>
		<mapping class="core.db.entity.Project"/>
</session-factory>
</hibernate-configuration> 
```