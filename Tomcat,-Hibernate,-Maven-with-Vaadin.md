# Tomcat, Hibernate, Maven with Vaadin

## Tomcat

project was used with external Tomcat

* download tomcat
* unzip tomcat
* in tomcat path use **bin/startup.sh** or **bin/startup.bat** You need Tomcat running. Than you can use maven in your project.
* in tomcat path use **bin/shutdown.sh** or **bin/shutdown.bat**



### conf/tomcat-users.xml

add

```xml
  <role rolename="manager-script"/>
  <role rolename="manager-gui"/>
  <user username="tomcat" password="tomcat" roles="manager-gui,manager-script"/>
```



### webapps/manager/WEB-INF/web.xml 
    
If application size is too big exceed maximum uploaded file size with maximizing value of 

```xml  
<max-file-size>524288000</max-file-size>
<max-request-size>524288000</max-request-size> 
```

### How to build and deploy application to external Tomcat 

```
mvn clean install tomcat7:deploy
```

From pom.xml

```xml
        <tomcat.version>8.0.32</tomcat.version>
        <tomcat.user>tomcat</tomcat.user>
        <tomcat.password>tomcat</tomcat.password>
        <tomcat.url>http://localhost:8080/manager/text</tomcat.url>

        <plugin>
                <groupId>org.apache.tomcat.maven</groupId>
                <artifactId>tomcat7-maven-plugin</artifactId>
                <version>2.2</version>
                <configuration>
                    <url>${tomcat.url}</url>
                    <username>${tomcat.user}</username>
                    <password>${tomcat.password}</password>
                    <update>true</update>
                    <path>/${project.build.finalName}</path>
                </configuration>
            </plugin>
        </plugins>
```

After deploy is app deployed to your external Tomcat instance.

You can see

```
[INFO] --- tomcat7-maven-plugin:2.2:deploy (default-cli) @ Evidence ---
[INFO] Deploying war to http://localhost:8080/Evidence-0.0.1-SNAPSHOT  
Uploading: http://localhost:8080/manager/text/deploy?path=%2FEvidence-0.0.1-SNAPSHOT&update=true
Uploaded: http://localhost:8080/manager/text/deploy?path=%2FEvidence-0.0.1-SNAPSHOT&update=true (53885 KB at 45781.3 KB/sec)

[INFO] tomcatManager status code:200, ReasonPhrase:OK
[INFO] OK - Deployed application at context path /Evidence-0.0.1-SNAPSHOT
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 46.692s
[INFO] Finished at: Mon Mar 14 21:00:44 CET 2016
[INFO] Final Memory: 20M/240M
[INFO] ------------------------------------------------------------------------
```

## Hibernate

### HibernateUtils.java


```java
public class HibernateUtil {

	private static final SessionFactory sessionFactory;
	//private static final ServiceRegistry serviceRegistry;

	static {
		try {
			sessionFactory = new Configuration()
					.configure("/hbnt/hibernate.cfg.xml")
					.buildSessionFactory();
		} catch (Exception e) {
			System.err.println("Initial SessionFactory creation failed." + e);
			throw new ExceptionInInitializerError(e);
		}
	}

	public static SessionFactory getSessionFactory() {
		return sessionFactory;
	}
}
```

### src/main/resources/hibernate.cfg.xml



```xml
<?xml version="1.0" encoding="UTF-8"?>  
  
<hibernate-configuration>  
    <session-factory>  
        <property name="hibernate.connection.driver_class">com.mysql.jdbc.Driver</property>  
        <property name="hibernate.connection.username">root</property>  
        <property name="hibernate.connection.password">pass</property>
        <property name="hibernate.connection.url">jdbc:mysql://localhost:3306/evidence_db</property>
        <property name="hibernate.dialect">org.hibernate.dialect.MySQLDialect</property>  
        <property name="show_sql">true</property>   
        <property name="connection.pool_size">5</property>
        <property name="hibernate.current_session_context_class">thread</property>
        <property name="hibernate.id.new_generator_mappings">false</property>
        <property name="hibernate.hbm2ddl.auto">create-drop</property>

        <!-- here all entities will come -->
        <mapping class="core.db.entity.Office"/>
        <mapping class="core.db.entity.User"/>
        <mapping class="core.db.entity.Project"/>
         
    </session-factory>  
</hibernate-configuration> 
```

For project was used MySQL. Also downloaded and installed. Than hibernate.connection.password and hibernate.connection.user were set. 

Database should be created manually. Tables are created automatically when application starts with **hibernate.hbm2ddl.auto** property in hibernate.cfg.xml.



If you like to use Vagrant here is wiki page [how run Mysql with Vagrant for this application](https://github.com/peterszatmary/vaadin-hibernate-tomcat-maven-demo/wiki/Mysql-with-Vagrant).



## Testing

Tests are made with H2 in memory with Hibernate. Database schema is created automatically from JPA entities before test run.

### TestHibernateUtils.java

```java
package core;

import org.hibernate.SessionFactory;
import org.hibernate.cfg.Configuration;

public class TestHibernateUtil {

	private static final SessionFactory sessionFactory;
	//private static final ServiceRegistry serviceRegistry;

	static {
		try {
			sessionFactory = new Configuration()
					.configure("test-hibernate.cfg.xml")
					.buildSessionFactory();
		} catch (Exception e) {
			System.err.println("Initial SessionFactory creation failed." + e);
			throw new ExceptionInInitializerError(e);
		}
	}

	public static SessionFactory getSessionFactory() {
		return sessionFactory;
	}
}
```

### src/test/resources/test-hibernate.cfg.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>  
  
<hibernate-configuration>  
    <session-factory>  
        <property name="hibernate.connection.driver_class">org.h2.Driver</property>
        <property name="hibernate.connection.username">sa</property>
        <property name="hibernate.connection.password"></property>
        <property name="hibernate.connection.url">jdbc:h2:mem:test</property>
        <property name="hibernate.dialect">org.hibernate.dialect.H2Dialect</property>
        <property name="show_sql">true</property>   
        <property name="connection.pool_size">5</property>
        <property name="hibernate.current_session_context_class">thread</property>
        <property name="hibernate.id.new_generator_mappings">false</property>
        <property name="hibernate.hbm2ddl.auto">create</property><!-- creates schema every time from entities -->

        <!-- here all entities will come -->
        <mapping class="core.db.entity.Office"/>
        <mapping class="core.db.entity.User"/>
        <mapping class="core.db.entity.Project"/>
    </session-factory>  
</hibernate-configuration> 
```

### UserDaoImplTest.java

```java
public class UserDaoImplTest {

	private static final Logger logger = Logger.getLogger(UserDaoImplTest.class.getCanonicalName());
	private static SessionFactory sessionFactory;
	private UserDao userDao;

	@After
	public void after() {
		logger.info("Cleaning started");
		userDao.deleteAll();
	}

	@Before
	public void before() {
		sessionFactory = TestHibernateUtil.getSessionFactory();
		userDao = new UserDaoImpl(sessionFactory);
	}

	@Test
	public void testCreate() {
		Long countBefore = userDao.countAll();
		userDao.create(getUser(1));
		Long countAfter = userDao.countAll();
		Assert.assertThat(countBefore + 1, IsEqual.equalTo(countAfter));
	}
}
```