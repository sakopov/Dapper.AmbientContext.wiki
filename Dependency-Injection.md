If you'd like to use a Dependency Injection container, you'll need to correctly register the concrete types for `IDbConnectionFactory`, `IAmbientDbContextFactory` and `IAmbientDbContextLocator` interfaces. 

The example below is using [SimpleInjector](https://simpleinjector.org/index.html), however you can easily apply the same pattern to all major DI containers.

```csharp
Container container = new Container();

container.RegisterSingleton<IDbConnectionFactory>(() => new SqlServerConnectionFactory("your connection string"));
container.RegisterSingleton<IAmbientDbContextFactory, AmbientDbContextFactory>();
container.Register<IAmbientDbContextLocator, AmbientDbContextLocator>();
```