Welcome to the CoreDdd documentation wiki! 

CoreDdd is a set of open-source .NET libraries helping with [DDD](https://en.wikipedia.org/wiki/Domain-driven_design) and [CQRS](https://martinfowler.com/bliki/CQRS.html). The intention of CoreDdd libraries is to provide basic DDD and CQRS infrastructure, so a developer can concentrate on building the business features, and not on re-inventing the DDD/CQRS infrastructure code. Domain entity database persistence is currently supported only via [NHibernate](http://nhibernate.info). Supports both full .NET framework and .NET Core.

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

    public class Product : Entity, IAggregateRoot
    {
    }

By deriving from `Entity` class the domain entity gets `Id` of type `int`, and by implementing `IAggregateRoot` interface the domain entity is marked as an [aggregate root](https://stackoverflow.com/questions/1958621/whats-an-aggregate-root) domain entity, which is available to be persisted and retrieved from a repository/database.

To persist `Product` entity into a database, follow these steps:
1. Add [CoreDdd.Nhibernate](https://www.nuget.org/packages/CoreDdd.Nhibernate) package into the project.
