Installation

1. Setup a PostgreSQL Database
2. Drag & Drop AtherysCore into your mods folder
3. Start your server so a default configuration can be generated
4. Navigate to the `config/atheryscore/config.conf` file
5. Reference the example configuration below and configure yours appropriately

```
is-default=false
jpa {
    hibernate {
        "hibernate.connection.driver_class"="org.postgresql.Driver"
        "hibernate.connection.password"="<postgre password>"
        "hibernate.connection.pool_size"="50"
        "hibernate.connection.url"="jdbc:postgresql://<database-ip>:5432/<database>"
        "hibernate.connection.username"=<postgre username>
        "hibernate.dialect"="org.hibernate.dialect.PostgreSQL9Dialect"
        "hibernate.show_sql"="false"
        "hibernate.default_schema"=minecraft
        "hibernate.hbm2ddl.auto"=update
    }
}
```