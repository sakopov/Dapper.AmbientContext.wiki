# Configuration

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

## Ambient Storage Strategy

You have to specify which storage strategy to use for the ambient context. The default storage strategy is `LogicalCallContextStorage`, which as the name suggests stores ambient database context in the logical CallContext. This storage type should be compatible with Web and Native applications.  

```csharp
AmbientDbContextStorageProvider.SetStorage(new LogicalCallContextStorage());
```

Implement the `IContextualStorage` interface if you want to use another storage strategy.

## Configuring Repositories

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
public class MyRepository : AbstractAmbientRepository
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

Notice that the `Context` property gives you access to all Dapper extensions (sync or async). However, you are unable to commit or rollback any work done on the ambient context from your repository. This is by design as that logic should be higher up in your service layer which stitches data access calls together. However, if you really need this functionality at this level you can simply cast `Context` like so

```csharp
((IAmbientDbContext)Context).Commit();
```