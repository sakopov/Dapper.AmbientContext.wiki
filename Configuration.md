## Database Connection Factory

Dapper.AmbientContext is database engine agnostic and requires that the consumer implements a custom database connection factory which creates a database connection for a particular database engine. The implementation below is for SQL Server. 

Note, the connection will be handled by the library and you will receive a run-time exception if you open it inside the `Create` before passing it on.

```csharp
public class SqlServerConnectionFactory : IDbConnectionFactory
{
    private readonly string _connectionString;

    public SqlServerConnectionFactory(string connectionString)
    {
        _connectionString = connectionString;
    }

    public IDbConnection Create()
    {
        return new SqlConnection(_connectionString);
    }
}
```

## Configure Storage

Ambient Context requires a storage strategy to persist database context while it is being actively consumed. The default strategy for .NET Classic is `LogicalCallContextStorage` which, as the name suggests, is an abstraction on top of logical `CallContext`. Similarly, .NET Core uses `AsyncLocalContextStorage` which sits on top of `AsyncLocal`. This needs to be configured once during application start-up and should be done as shown below.

```csharp
// .NET Classic
AmbientDbContextStorageProvider.SetStorage(new LogicalCallContextStorage());
```

```csharp
// .NET Core
AmbientDbContextStorageProvider.SetStorage(new AsyncLocalContextStorage());
```

Note, it is also possible to create a custom storage strategy by implementing `IContextualStorage` interface.

## Configure Repositories

Once created, the ambient context can be accessed by any component via `IAmbientDbContextLocator`. We'll create an abstract repository as an example.

```csharp
public abstract class AbstractRepository
{
    private readonly IAmbientDbContextLocator _ambientDbContextLocator;

    protected AbstractRepository(IAmbientDbContextLocator ambientDbContextLocator)
    {
        _ambientDbContextLocator = ambientDbContextLocator;
    }

    protected IAmbientDbContextQueryProxy Context
    {
        get { return _ambientDbContextLocator.Get(); }
    }
}
```

And now derive a simple repository.

```csharp
public class MyRepository : AbstractRepository
{
    public MyRepository(IAmbientDbContextLocator ambientDbContextLocator) : base(ambientDbContextLocator)
    {
    }

    public void DoSomething()
    {
        Context.Execute("SELECT ...");
    }
}
```

Notice that the `Context` property gives you access to all Dapper extensions (sync or async). However, you are unable to commit or rollback any work done on the ambient context from the repository. 

This is by design as that logic should be higher up in the service layer that stitches data access calls together. However, if you really need this functionality at this level you can simply cast `Context` like so (not recommended)

```csharp
((IAmbientDbContext)Context).Commit();
```

You are now able to inject and consume repositories in a service or some other layer higher in the stack. Note, you should  probably use your favorite dependency injection container here. This example below is just for demonstration purposes. More on DI later.

```csharp
public class MyService 
{
    public void DoSomeWork()
    {
        var connectionFactory = new SqlServerConnectionFactory("connection-string");

        using (var context = new AmbientDbContextFactory(connectionFactory).Create())
        {
            new MyRepository(new AmbientDbContextLocator()).DoSomething();

            context.Commit();
        }
    }
}
```

## Context Nesting

You could nest ambient database contexts within each other, which would inherit the parent context by default.

```csharp
using (var parentContext = new AmbientDbContextFactory(connectionFactory).Create(join: true))
{
    // Do Work

    using (var childContext = new AmbientDbContextFactory(connectionFactory).Create(join: true))
    {
        // Do work

        childContext.Commit(); // Does nothing
    }

    parentContext.Commit(); // Commits itself and all joined scopes
}
```

In a join scenario shown above committing child context would do nothing until the parent context is committed. However, if the inner context decides not to join the parent, both contexts can operate autonomously.

```csharp
using (var parentContext = new AmbientDbContextFactory(connectionFactory).Create(join: true))
{
    // Do Work

    using (var childContext = new AmbientDbContextFactory(connectionFactory).Create(join: false))
    {
        // Do work

        childContext.Commit(); // Commits
    }

    parentContext.Commit(); // Commits 
}
```

## Transactions

You can disable/enable the use of transaction by using the `suppress` parameter in the factory's `Create` method. The transaction will always be used by default.

```csharp
using (var context = new AmbientDbContextFactory(connectionFactory).Create(join: true, suppress: true))
{
    // Do Work

    context.Commit(); // Does nothing since transaction wasn't used
}
```

When enabling transaction, you can also specify the isolation level by using the `isolationLevel` parameter. The default isolation level is `ReadCommitted`.

```csharp
using (var context = new AmbientDbContextFactory(connectionFactory).Create(join: true, suppress: false, isolationLevel: IsolationLevel.Chaos))
{
    // Do Work

    context.Commit(); // Commits
}
```