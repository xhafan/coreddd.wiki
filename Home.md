Welcome to the CoreDdd documentation!

CoreDdd is a set of open-source .NET libraries helping with [domain-driven design](https://stackoverflow.com/questions/1222392/can-someone-explain-domain-driven-design-ddd-in-plain-english-please/) (DDD) and [CQRS](https://martinfowler.com/bliki/CQRS.html). The intention of CoreDdd libraries is to provide basic DDD and CQRS infrastructure, so a developer can concentrate on building the business features, and not on re-inventing the DDD/CQRS infrastructure code. Domain entity database persistence is currently supported only via [NHibernate](http://nhibernate.info) into a SQL database. CoreDdd supports .NET Core and full .NET framework. CoreDdd libraries were tested on Windows and Linux with databases SQL Server, PostgreSQL and SQLite. All [SQL databases supported by NHibernate](https://nhibernate.info/doc/nhibernate-features) are supported by CoreDdd.

There are following CoreDdd libraries available on nuget:  
https://www.nuget.org/packages/CoreDdd  
https://www.nuget.org/packages/CoreDdd.Nhibernate  
https://www.nuget.org/packages/CoreDdd.AspNetCore  
https://www.nuget.org/packages/CoreDdd.AspNet  
https://www.nuget.org/packages/CoreDdd.Nhibernate.Register.Castle  
https://www.nuget.org/packages/CoreDdd.Nhibernate.Register.DependencyInjection  
https://www.nuget.org/packages/CoreDdd.Nhibernate.Register.Ninject  
https://www.nuget.org/packages/CoreDdd.Register.Castle  
https://www.nuget.org/packages/CoreDdd.Register.DependencyInjection  
https://www.nuget.org/packages/CoreDdd.Register.Ninject  

To start using CoreDdd on your project, add [CoreDdd](https://www.nuget.org/packages/CoreDdd) package into your project, and create a domain entity derived from [Entity](https://github.com/xhafan/coreddd/blob/master/src/CoreDdd/Domain/Entity.cs) and implementing [IAggregateRoot](https://github.com/xhafan/coreddd/blob/master/src/CoreDdd/Domain/IAggregateRoot.cs) interface, example:
```c#
public class Ship : Entity, IAggregateRoot
{
}
```
By deriving from `Entity` class the domain entity gets `Id` of type `int`. You can also derive from [Entity&lt;TId&gt;](https://github.com/xhafan/coreddd/blob/master/src/CoreDdd/Domain/Entity%5BTId%5D.cs) to get custom `Id` type, e.g. by deriving from `Entity<long>` or `Entity<string>`). By implementing `IAggregateRoot` interface the domain entity is marked as an [aggregate root](https://stackoverflow.com/questions/1958621/whats-an-aggregate-root) domain entity, which is available to be persisted and retrieved from a database using a  [repository](https://github.com/xhafan/coreddd-sample/blob/master/src/CoreDddSampleConsoleApp/Samples/PersistNewEntity/PersistNewEntitySample.cs#L17). Non-aggregate root entities (those derived from `Entity` but not implementing `IAggregateRoot` interface) is not possible to directly load from a database using a repository. Non-aggregate root entities belong to and are managed by an aggregate root domain entity.

Once an entity is [persisted into a database](https://github.com/xhafan/coreddd/wiki/Entity-database-persistence), it can be [queried](https://github.com/xhafan/coreddd/wiki/Queries). To modify an application state using aggregate root domain entities, use [Commands](https://github.com/xhafan/coreddd/wiki/Commands). There is a more complex DDD code sample available [here](https://github.com/xhafan/coreddd/wiki/DDD-sample). To announce that some domain activity has happened, and to defer some application processing to a later time, use [domain events](https://github.com/xhafan/coreddd/wiki/Domain-events).

Found an issue with CoreDdd libraries? Please create a [new issue](https://github.com/xhafan/coreddd/issues).