CoreDdd encourages [CQRS](https://martinfowler.com/bliki/CQRS.html) and application requests modifying an application state to be explicitly implemented as a commands and a command handlers. A command handler should be simple, and merely instantiate an [aggregate root](https://stackoverflow.com/questions/1958621/whats-an-aggregate-root) domain entity, and call a respective domain behaviour method on it.

A CoreDdd command implements [ICommand](https://github.com/xhafan/coreddd/blob/master/src/CoreDdd/Commands/ICommand.cs) interface, and a command handler implements [ICommandHandler&lt;TCommand&gt;](https://github.com/xhafan/coreddd/blob/master/src/CoreDdd/Commands/ICommandHandler.cs) interface. CoreDdd provides command handler base class [BaseCommandHandler](https://github.com/xhafan/coreddd/blob/master/src/CoreDdd/Commands/BaseCommandHandler.cs) to derive your command handlers from, giving you a helper method [RaiseCommandExecutedEvent](https://github.com/xhafan/coreddd/blob/master/src/CoreDdd/Commands/BaseCommandHandler.cs#L16) to raise a command executed event when you need to pass some data like generated Id to the caller of the command.

Create a new command, for instance _create a new ship command_:
```c#
    public class CreateNewShipCommand : ICommand
    {
        public string ShipName { get; set; }
        public decimal Tonnage { get; set; }
    }
```
Add a new command handler:
```c#
    public class CreateNewShipCommandHandler : BaseCommandHandler<CreateNewShipCommand>
    {
        private readonly IRepository<Ship> _shipRepository;

        public CreateNewShipCommandHandler(IRepository<Ship> shipRepository)
        {
            _shipRepository = shipRepository;
        }

        public override async Task ExecuteAsync(CreateNewShipCommand command)
        {
            var newShip = new Ship(command.ShipName, command.Tonnage);
            await _shipRepository.SaveAsync(newShip);

            RaiseCommandExecutedEvent(new CommandExecutedArgs { Args = newShip.Id });
        }
    }
```
Execute the command using the following code:
```c#
    using (var unitOfWork = new NhibernateUnitOfWork(nhibernateConfigurator))
    {
        unitOfWork.BeginTransaction();

        var shipRepository = new NhibernateRepository<Ship>(unitOfWork);
                
        try
        {
            var createNewShipCommand = new CreateNewShipCommand {ShipName = "lady", Tonnage = 10m };
            var createNewShipCommandHandler = new CreateNewShipCommandHandler(shipRepository);

            var generatedShipId = 0;
            createNewShipCommandHandler.CommandExecuted += args => generatedShipId = (int) args.Args;

            await createNewShipCommandHandler.ExecuteAsync(createNewShipCommand);

            Console.WriteLine($"Create new ship command was executed. Generated ship id: {generatedShipId}");

            unitOfWork.Commit();
        }
        catch
        {
            unitOfWork.Rollback();
            throw;
        }
    }
```
The code sample above is available [here](https://github.com/xhafan/coreddd-sample/blob/master/src/CoreDddSampleConsoleApp/Samples/Command/CommandSample.cs) as .NET Core console app.

Another way how to execute a command is to use CoreDdd [CommandExecutor](https://github.com/xhafan/coreddd/blob/master/src/CoreDdd/Commands/CommandExecutor.cs). Instead of instantiating and executing the command handler directly, `CommandExecutor` can be used to instantiate and execute the command handler based on the command type:

```c#
    var commandExecutor = new CommandExecutor(new FakeCommandHandlerFactory(unitOfWork));
    var createNewShipCommand = new CreateNewShipCommand {ShipName = "lady", Tonnage = 10m };
    await commandExecutor.ExecuteAsync(createNewShipCommand);
```
The code above uses `FakeCommandHandlerFactory` which is a command handler abstract factory implementation, which creates an instance of `CreateNewShipCommandHandler` based on the `CreateNewShipCommand` type.

The code sample above is available [here](https://github.com/xhafan/coreddd-sample/blob/master/src/CoreDddSampleConsoleApp/Samples/Command/CommandWithCommandExecutorSample.cs).