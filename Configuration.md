## Database Connection Factory

Dapper.AmbientContext is database engine agnostic and requires that the consumer implements a custom database connection factory which creates a database connection for a particular database engine. The implementation below is for SQL Server. 

Note, the connection will be handled by the library and you will receive a run-time exception if you open it inside the `Create` before passing it on.

```csharp
public class SqlServerConnectionFactory : IDbConnectionFactory
{
    private readonly string _connectionString;

    public DbConnectionFactory(string connectionString)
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

You have to specify which storage strategy to use for the ambient context. The default storage strategy is `LogicalCallContextStorage`, which as the name suggests stores ambient database context in the logical CallContext. This storage type should be compatible with Web and Native applications.  

```csharp
AmbientDbContextStorageProvider.SetStorage(new LogicalCallContextStorage());
```

Implement the `IContextualStorage` interface if you want to use another storage strategy.

## Configure Repositories

Once created, the ambient context can be accessed by virtually any component via `IAmbientDbContextLocator`. Keeping this in mind we'll create a simple abstract repository.

```csharp
public abstract class AbstractRepository
{
    private readonly IAmbientDbContextLocator _ambientDbContextLocator;

    protected AmbientRepository(IAmbientDbContextLocator ambientDbContextLocator)
    {
        _ambientDbContextLocator = ambientDbContextLocator;
    }

    protected IAmbientDbContextQueryProxy Context
    {
        get { return _ambientDbContextLocator.Get(); }
    }
}
```

We'll now derive a simple repository.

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

This is by design as that logic should be higher up in the service layer that stitches data access calls together. However, if you really need this functionality at this level you can simply cast `Context` like so

```csharp
((IAmbientDbContext)Context).Commit();
```

You are now able to inject and consume repositories in a service. Note, you would probably use your favorite dependency injection container here. More on that later.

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
using (var parentContext = new AmbientDbContextFactory(connectionFactory).Create(join: true, suppress: true))
{
  // Do Work

  parentContext.Commit(); // Does nothing since transaction wasn't used
}
```

When enabling transaction, you can also specify the isolation level by using the `isolationLevel` parameter. The default isolation level is `ReadCommitted`.

```csharp
using (var parentContext = new AmbientDbContextFactory(connectionFactory).Create(join: true, suppress: false, isolationLevel: IsolationLevel.Chaos))
{
  // Do Work

  parentContext.Commit(); // Commits
}
```