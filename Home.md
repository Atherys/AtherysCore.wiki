# Basic Installation

1. Drag & Drop AtherysCore into your mods folder. An h2 database will be generated within the `config/atheryscore` folder which will be used to persist all Atherys plugin data.

## Advanced Setup

For more serious, production-ready setups, it is recommended to use something other than h2. `AtherysCore` includes within it the PostgreSQL driver, and that is also the database engine we recommend. Refer to below configuration after having set up your PostgreSQL instance on how to proceed:

```
jpa {
    hibernate {
        "hibernate.connection.driver_class"="org.postgresql.Driver"
        "hibernate.connection.password"="<postgre password>"
        "hibernate.connection.pool_size"="50" # it may be necessary to increase this, depending on the load being put on the database
        "hibernate.connection.url"="jdbc:postgresql://<database-ip>:5432/<database>"
        "hibernate.connection.username"=<postgre username>
        "hibernate.dialect"="org.hibernate.dialect.PostgreSQL9Dialect"
        "hibernate.show_sql"="false"
        "hibernate.default_schema"=minecraft
        "hibernate.hbm2ddl.auto"=update
    }
}
```

### MySQL

```
jpa {
    hibernate {
        "hibernate.connection.driver_class"="com.mysql.jdbc.Driver"
        "hibernate.connection.password"="<mysql password>"
        "hibernate.connection.pool_size"="50" # it may be necessary to increase this, depending on the load being put on the database
        "hibernate.connection.url"="jdbc:mysql://<database-ip>:3306/<database>"
        "hibernate.connection.username"=<postgre username>
        "hibernate.dialect"="org.hibernate.dialect.MySQLDialect"
        "hibernate.show_sql"="false"
        "hibernate.default_schema"=minecraft
        "hibernate.hbm2ddl.auto"=update
    }
}
```