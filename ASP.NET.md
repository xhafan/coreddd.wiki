Follow these steps to use CoreDdd in ASP.NET MVC application (tested with Visual Studio 2017 and .NET Framework 4.6.1):

1. Create a new ASP.NET MVC project.
2. Install following nuget packages into the project:
* [CoreDdd](https://www.nuget.org/packages/CoreDdd)
* [CoreDdd.Nhibernate](https://www.nuget.org/packages/CoreDdd.Nhibernate)
* [CoreDdd.AspNet](https://www.nuget.org/packages/CoreDdd.AspNet)
3. Pick you favourite [IoC container](https://github.com/quozd/awesome-dotnet#ioc) to register CoreDdd services. CoreDdd supports [Castle Windsor](https://github.com/castleproject/Windsor) via following nuget packages:
* [CoreDdd.Register.Castle](https://www.nuget.org/packages/CoreDdd.Register.Castle)
* [CoreDdd.Nhibernate.Register.Castle](https://www.nuget.org/packages/CoreDdd.Nhibernate.Register.Castle)  

And [Ninject](https://github.com/ninject/ninject) via following nuget packages:
* [CoreDdd.Register.Ninject](https://www.nuget.org/packages/CoreDdd.Register.Ninject)
* [CoreDdd.Nhibernate.Register.Ninject](https://www.nuget.org/packages/CoreDdd.Nhibernate.Register.Ninject)  

For other IoC containers, manual registration of CoreDdd services into IoC container is needed.

4. Add a new empty NHibernate configurator class, example:
```c#
    public class CoreDddSampleNhibernateConfigurator : NhibernateConfigurator
    {
        protected override Assembly[] GetAssembliesToMap()
        {
            return new Assembly[0];
        }
    }
```
5. Add a new NHibernate config file `hibernate.cfg.xml` . Here is SQLite example:
```xml
<?xml version="1.0" encoding="utf-8" ?>
<hibernate-configuration xmlns="urn:nhibernate-configuration-2.2">
  <session-factory>

    <property name="connection.connection_string">Data Source=CoreDddSampleAspNetWebApp.db</property>
    <property name="dialect">NHibernate.Dialect.SQLiteDialect</property>
    <property name="connection.driver_class">NHibernate.Driver.SQLite20Driver</property>
    <property name="connection.release_mode">on_close</property>

    <property name="connection.provider">NHibernate.Connection.DriverConnectionProvider</property>
    <property name="show_sql">false</property>
    <property name="proxyfactory.factory_class">NHibernate.Bytecode.DefaultProxyFactoryFactory, NHibernate</property>
    <property name="transaction.use_connection_on_system_prepare">false</property> <!-- set transaction.use_connection_on_system_prepare to 'false' when using .NET 4.6.1+ or .NET Standard 2.0+, NHibernate 5.1.0+, more info here https://github.com/npgsql/npgsql/issues/1985#issuecomment-397266128 -->

  </session-factory>
</hibernate-configuration>
```
Set `hibernate.cfg.xml` *Build Action* to *Content*, and *Copy to Output Directory* to *Copy if newer*. 

6. Install [System.Data.SQLite.Core](https://www.nuget.org/packages/System.Data.SQLite.Core/) nuget package. Version 1.0.108 needs to be manually installed via command `Install-Package System.Data.SQLite.Core -Version 1.0.108` from *Package Manager Console* (Tools -> Nuget Package Manager -> Package Manager Console; current latest version 1.0.109.1 is broken). For different databases, please look at [Entity database persistence](https://github.com/xhafan/coreddd/wiki/Entity-database-persistence).

6. Add the following code into `MvcApplication.Application_Start()` in `Global.asax.cs` to register CoreDdd services:

Castle Windsor IoC container:
```c#
    var iocContainer = new WindsorContainer();

    CoreDddNhibernateInstaller.SetUnitOfWorkLifeStyle(x => x.PerWebRequest);

    iocContainer.Install(
        FromAssembly.Containing<CoreDddInstaller>(),
        FromAssembly.Containing<CoreDddNhibernateInstaller>()
    );
    iocContainer.Register(
        Component
            .For<INhibernateConfigurator>()
            .ImplementedBy<CoreDddSampleNhibernateConfigurator>()
            .LifestyleSingleton()
    );

```

Ninject IoC container (needs also [Ninject.Web.Common](https://www.nuget.org/packages/Ninject.Web.Common), [Ninject.MVC5](https://www.nuget.org/packages/Ninject.MVC5) nuget packages installed):
```c#
    var iocContainer = new StandardKernel();

    CoreDddNhibernateBindings.SetUnitOfWorkLifeStyle(x => x.InRequestScope());

    iocContainer.Load(
        typeof(CoreDddBindings).Assembly,
        typeof(CoreDddNhibernateBindings).Assembly
    );
    iocContainer
        .Bind<INhibernateConfigurator>()
        .To<CoreDddSampleNhibernateConfigurator>()
        .InSingletonScope();

```

For other IoC containers, check out the [CoreDdd services](https://github.com/xhafan/coreddd/blob/master/src/CoreDdd.Register.Castle/CoreDddInstaller.cs) and [CoreDdd.Nhibernate services](https://github.com/xhafan/coreddd/blob/master/src/CoreDdd.Nhibernate.Register.Castle/CoreDddNhibernateInstaller.cs) registrations for an inspiration how various CoreDdd services should be registered into an IoC container.


8.  To handle each web request within ADO.NET transaction:  

Add the following code into web.config (under system.webServer - modules):
```c#
      <add name="UnitOfWork" type="CoreDdd.AspNet.HttpModules.UnitOfWorkHttpModule, CoreDdd.AspNet" preCondition="managedHandler" />
```
and add the following code to `MvcApplication.Application_Start()` to initialize `UnitOfWorkHttpModule`:  

Castle Windsor IoC container example:
```c#
    UnitOfWorkHttpModule.Initialize(iocContainer.Resolve<IUnitOfWorkFactory>());
```
Ninject IoC container example:

```c#
    UnitOfWorkHttpModule.Initialize(iocContainer.Get<IUnitOfWorkFactory>());
```

To handle each web request within a transaction scope with ADO.NET connection enlisted in the `TransactionScope`,
add the following code into web.config (under system.webServer - modules) :
```c#
      <add name="TransactionScopeUnitOfWork" type="CoreDdd.AspNet.HttpModules.TransactionScopeUnitOfWorkHttpModule, CoreDdd.AspNet" preCondition="managedHandler" />
```
and add the following code to `MvcApplication.Application_Start()` to initialize `TransactionScopeUnitOfWorkHttpModule`:  

Castle Windsor IoC container example:
```c#
    Action<TransactionScope> transactionScopeEnlistmentAction = transactionScope =>
    {
        // enlist custom resource manager into the transaction scope
    };
    TransactionScopeUnitOfWorkHttpModule.Initialize(
        iocContainer.Resolve<IUnitOfWorkFactory>(),
        transactionScopeEnlistmentAction: transactionScopeEnlistmentAction
    );
```
Ninject IoC container example:
```c#
    Action<TransactionScope> transactionScopeEnlistmentAction = transactionScope =>
    {
        // enlist custom resource manager into the transaction scope
    };
    TransactionScopeUnitOfWorkHttpModule.Initialize(
        iocContainer.Get<IUnitOfWorkFactory>(),
        transactionScopeEnlistmentAction: transactionScopeEnlistmentAction
    );
```
9. Add a controller factory into the project:  

Castle Windsor IoC container example:
```c#
    public class IoCContainerCastleWindsorControllerFactory : DefaultControllerFactory
    {
        private readonly IWindsorContainer _iocContainer;

        public IoCContainerCastleWindsorControllerFactory(IWindsorContainer iocContainer)
        {
            _iocContainer = iocContainer;
        }

        protected override IController GetControllerInstance(RequestContext requestContext, Type controllerType)
        {
            if (controllerType == null)
            {
                return base.GetControllerInstance(requestContext, null);
            }

            var controller = (IController)_iocContainer.Resolve(controllerType);
            return controller;
        }

        public override void ReleaseController(IController controller)
        {
            _iocContainer.Release(controller);
            base.ReleaseController(controller);
        }
    }
```
Ninject IoC container example:
```c#
    public class IoCContainerNinjectControllerFactory : DefaultControllerFactory
    {
        private readonly IResolutionRoot _iocContainer;

        public IoCContainerNinjectControllerFactory(IResolutionRoot iocContainer)
        {
            _iocContainer = iocContainer;
        }

        protected override IController GetControllerInstance(RequestContext requestContext, Type controllerType)
        {
            if (controllerType == null)
            {
                return base.GetControllerInstance(requestContext, null);
            }

            var controller = (IController)_iocContainer.Get(controllerType);
            return controller;
        }

        public override void ReleaseController(IController controller)
        {
            _iocContainer.Release(controller);
            base.ReleaseController(controller);
        }
    }
```
And set the controller factory in `MvcApplication.Application_Start()`:  

Castle Windsor IoC container example:
```c#
    ControllerBuilder.Current.SetControllerFactory(new IoCContainerCastleWindsorControllerFactory(iocContainer));
```
Ninject IoC container example:
```c#
    ControllerBuilder.Current.SetControllerFactory(new IoCContainerNinjectControllerFactory(iocContainer));
```
The code above is available as a sample ASP.NET MVC application [here](https://github.com/xhafan/coreddd-sample/tree/master/src/CoreDddSampleAspNetWebApp). The sample application also contains [ShipController](https://github.com/xhafan/coreddd-sample/blob/master/src/CoreDddSampleAspNetWebApp/Controllers/ShipController.cs) with methods to create a new [Ship](https://github.com/xhafan/coreddd-sample/blob/master/src/CoreDddSampleCommon/Domain/Ship.cs) aggregate root domain entity, query ships by name and update ship data. Once controllers, command handlers, query handlers and domain event handlers are added to the application, they needs to be registered into the IoC container:  

Castle Windsor IoC container example:
```c#
    // register controllers
    iocContainer.Register(
        Classes
            .FromAssemblyContaining<HomeController>()
            .BasedOn<ControllerBase>()
            .Configure(x => x.LifestyleTransient())
    );
    // register command handlers
    iocContainer.Register(
        Classes
            .FromAssemblyContaining<CreateNewShipCommandHandler>()
            .BasedOn(typeof(ICommandHandler<>))
            .WithService.FirstInterface()
            .Configure(x => x.LifestyleTransient())
    );
    // register query handlers
    iocContainer.Register(
        Classes
            .FromAssemblyContaining<GetShipsByNameQueryHandler>()
            .BasedOn(typeof(IQueryHandler<>))
            .WithService.FirstInterface()
            .Configure(x => x.LifestyleTransient())
    );
    // register domain event handlers
    iocContainer.Register(
        Classes 
            .FromAssemblyContaining<ShipUpdatedDomainEventHandler>()
            .BasedOn(typeof(IDomainEventHandler<>))
            .WithService.FirstInterface()
            .Configure(x => x.LifestyleTransient())
    );

```
Ninject IoC container example:
```c#
    // register controllers
    iocContainer.Bind(x => x
        .FromAssemblyContaining<HomeController>()
        .SelectAllClasses()
        .InheritedFrom<ControllerBase>()
        .BindAllInterfaces()
        .Configure(y => y.InTransientScope()));
    // register command handlers
    iocContainer.Bind(x => x
        .FromAssemblyContaining<CreateNewShipCommandHandler>()
        .SelectAllClasses()
        .InheritedFrom(typeof(ICommandHandler<>))
        .BindAllInterfaces()
        .Configure(y => y.InTransientScope()));
    // register query handlers
    iocContainer.Bind(x => x
        .FromAssemblyContaining<GetShipsByNameQueryHandler>()
        .SelectAllClasses()
        .InheritedFrom(typeof(IQueryHandler<>))
        .BindAllInterfaces()
        .Configure(y => y.InTransientScope()));
    // register domain event handlers
    iocContainer.Bind(x => x
        .FromAssemblyContaining<ShipUpdatedDomainEventHandler>()
        .SelectAllClasses()
        .InheritedFrom(typeof(IDomainEventHandler<>))
        .BindAllInterfaces()
        .Configure(y => y.InTransientScope()));
```

You can check out other wiki pages how to [persist an entity](https://github.com/xhafan/coreddd/wiki/Entity-database-persistence), [query data](https://github.com/xhafan/coreddd/wiki/Queries), [modify an application state](https://github.com/xhafan/coreddd/wiki/Commands) or [create more complex DDD implementation](https://github.com/xhafan/coreddd/wiki/DDD-sample).