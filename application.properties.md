https://howtodoinjava.com/spring-boot2/datasource-configuration/
# hibernate
[`spring.jpa.hibernate.ddl-auto`](https://stackoverflow.com/questions/42135114/how-does-spring-jpa-hibernate-ddl-auto-property-exactly-work-in-spring)
- `create-drop`: you create your schema, your test case adds some mock data, you run your tests, and then during the test case cleanup, the schema objects are dropped, leaving an empty database.
- `create`: 
- `validate`
- `update`
- `none`: default. It's common practice for DBAs to review migration scripts for database changes

