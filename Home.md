Welcome to the CoreDdd documentation wiki! 

CoreDdd is a set of open-source .NET libraries helping with [DDD](https://en.wikipedia.org/wiki/Domain-driven_design) and [CQRS](https://martinfowler.com/bliki/CQRS.html). The intention of CoreDdd libraries is to provide basic DDD and CQRS infrastructure, so a developer can concentrate on building the business features, and not on re-inventing the DDD/CQRS infrastructure code. Domain entity database persistence is currently supported only via [NHibernate](http://nhibernate.info). Supports both full .NET framework and .NET Core. The library was tested on Windows and Linux with databases SQL Server, PostgreSQL and SQLite.

There are following CoreDdd libraries available on nuget:  
https://www.nuget.org/packages/CoreDdd  
https://www.nuget.org/packages/CoreDdd.Nhibernate  
https://www.nuget.org/packages/CoreDdd.Nhibernate.Register.Castle  
https://www.nuget.org/packages/CoreDdd.Nhibernate.Register.Ninject  
https://www.nuget.org/packages/CoreDdd.Register.Castle  
https://www.nuget.org/packages/CoreDdd.Register.Ninject  
https://www.nuget.org/packages/CoreIoC  
https://www.nuget.org/packages/CoreIoC.Castle  
https://www.nuget.org/packages/CoreIoC.Ninject  
https://www.nuget.org/packages/CoreUtils  

To start using CoreDdd on your project, add [CoreDdd](https://www.nuget.org/packages/CoreDdd) package into your project, and create a domain entity derived from `Entity` and implementing `IAggregateRoot` interface, example:
```c#
    public class Product : Entity, IAggregateRoot
    {
    }
```
By deriving from `Entity` class the domain entity gets `Id` of type `int`, and by implementing `IAggregateRoot` interface the domain entity is marked as an [aggregate root](https://stackoverflow.com/questions/1958621/whats-an-aggregate-root) domain entity, which is available to be persisted and retrieved from a repository/database.

To persist an entity (e.g. `Product` entity) into a database, follow these steps:
1. Add [CoreDdd.Nhibernate](https://www.nuget.org/packages/CoreDdd.Nhibernate) package into the project.
2. Create a new NHibernate configurator class derived from `NhibernateConfigurator` to configure NHibernate and to let it know where to look for entities for persistence:

```c#
    public class CoreDddSampleNhibernateConfigurator : NhibernateConfigurator
    {
        public CoreDddSampleNhibernateConfigurator()
            : base(mapDtoAssembly: false)
        {
        }

        protected override Assembly[] GetAssembliesToMap(bool mapDtoAssembly)
        {
            return new[] { typeof(Product).Assembly };
        }
    }
```
3. Add a new file hibernate.cfg.xml into the solution to configure which database to persist the entities into. SQLite example:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<hibernate-configuration xmlns="urn:nhibernate-configuration-2.2">
  <session-factory>

    <property name="connection.connection_string">Data Source=CoreDddSampleConsoleApp.db</property>
    <property name="dialect">NHibernate.Dialect.SQLiteDialect</property>
    <property name="connection.driver_class">NHibernate.Driver.SQLite20Driver</property>
    <property name="connection.release_mode">on_close</property>

    <property name="connection.provider">NHibernate.Connection.DriverConnectionProvider</property>
    <property name="show_sql">false</property>
    <property name="proxyfactory.factory_class">NHibernate.Bytecode.DefaultProxyFactoryFactory, NHibernate</property>
    <property name="transaction.use_connection_on_system_prepare">false</property>

  </session-factory>
</hibernate-configuration>
```

SQL server example:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<hibernate-configuration xmlns="urn:nhibernate-configuration-2.2">
  <session-factory>

    <property name="connection.connection_string">Server=<server name>; User=<user name>;Password=<password>;Initial Catalog=CoreDddSampleConsoleApp;</property>
    <property name="dialect">NHibernate.Dialect.MsSql2008Dialect</property>
    <property name="connection.driver_class">NHibernate.Driver.SqlClientDriver</property>

    <property name="connection.provider">NHibernate.Connection.DriverConnectionProvider</property>
    <property name="show_sql">false</property>
    <property name="proxyfactory.factory_class">NHibernate.Bytecode.DefaultProxyFactoryFactory, NHibernate</property>
    <property name="transaction.use_connection_on_system_prepare">false</property>

  </session-factory>
</hibernate-configuration>
```
PostgreSQL example:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<hibernate-configuration xmlns="urn:nhibernate-configuration-2.2">
  <session-factory>

    <property name="connection.connection_string">Server=<server name>;Port=5432;Database=CoreDddSampleConsoleApp;User Id=<user name>;Password=<password>;Enlist=true</property>
    <property name="dialect">NHibernate.Dialect.PostgreSQL82Dialect</property>
    <property name="connection.driver_class">NHibernate.Driver.NpgsqlDriver</property>

    <property name="connection.provider">NHibernate.Connection.DriverConnectionProvider</property>
    <property name="show_sql">false</property>
    <property name="proxyfactory.factory_class">NHibernate.Bytecode.DefaultProxyFactoryFactory, NHibernate</property>
    <property name="transaction.use_connection_on_system_prepare">false</property>

  </session-factory>
</hibernate-configuration>
```


In hibernate.cfg.xml properties, set 'Build Action' to 'Content' and 'Copy to Output Directory' to 'Copy if newer' - this will copy hibernate.cfg.xml into the build output folder (e.g. bin\Debug\netcoreapp2.1).

4. Add your data provider package into the project, e.g. [System.Data.SQLite.Core](https://www.nuget.org/packages/System.Data.SQLite.Core/) for SQLite, [System.Data.SqlClient](https://www.nuget.org/packages/System.Data.SqlClient/) for SQL Server, [Npgsql](https://www.nuget.org/packages/Npgsql/) for PostgreSQL.

5. Add a method to create a database, SQLite example:

```c#
        private static void _CreateDatabase(INhibernateConfigurator nhibernateConfigurator)
        {
            var configuration = nhibernateConfigurator.GetConfiguration();
            var connectionString = configuration.Properties["connection.connection_string"];

            using (var connection = new SQLiteConnection(connectionString))
            {
                connection.Open();
                new SchemaExport(configuration).Execute(
                        useStdOut: true,
                        execute: true,
                        justDrop: false,
                        connection: connection,
                        exportOutput: Console.Out)
                    ;
            }
        }
```

You can replace `SQLiteConnection` by `SqlConnection` for SQL Server or `NpgsqlConnection` for PostgreSQL.

6. Persist a `Product` entity using the following code:

```c#
            var nhibernateConfigurator = new CoreDddSampleNhibernateConfigurator();
            _CreateDatabase(nhibernateConfigurator);

            using (var unitOfWork = new NhibernateUnitOfWork(nhibernateConfigurator))
            {
                unitOfWork.BeginTransaction();

                var productRepository = new NhibernateRepository<Product>(unitOfWork);

                try
                {
                    var product = new Product();

                    productRepository.Save(product);

                    unitOfWork.Commit();
                }
                catch
                {
                    unitOfWork.Rollback();
                    throw;
                }
            }
```

The entity persistence sample above is available [here](https://github.com/xhafan/coreddd-sample/tree/master/src/CoreDddSampleConsoleApp) as .NET Core console app.