In order to run the server successfully, ensure that PostgreSQL is installed on your computer.

Checkout the server branch and add the file `application.properties` to `server/src/main/resources` that contains the 
following:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/postgres
spring.datasource.username=postgres
spring.datasource.password=bondstone
spring.jpa.hibernate.ddl-auto=create-drop

# Optional, to see SQL in action.
spring.jpa.properties.hibernate.show_sql=true
spring.jpa.properties.hibernate.use_sql_comments=true;
spring.jpa.properties.hibernate.format_sql=true;
```

Where `spring.datasource.username` and `spring.datasource.password` are set to your own local username and password for 
the database. The project will not run otherwise.
