If you'd like to use a Dependency Injection container, you'll need to correctly register concrete types for `IDbConnectionFactory`, `IAmbientDbContextFactory` and `IAmbientDbContextLocator` interfaces. The example below is using SimpleInjector, however it applies to all major DI containers.

```csharp
Container container = new Container();

container.RegisterSingleton<IDbConnectionFactory>(() => new DbConnectionFactory("your connection string"));
container.RegisterSingleton<IAmbientDbContextFactory, AmbientDbContextFactory>();
container.Register<IAmbientDbContextLocator, AmbientDbContextLocator>();
```