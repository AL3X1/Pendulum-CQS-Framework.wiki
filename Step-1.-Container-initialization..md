### Initialize IoC Container with framework's services.
You can do it in Startup.cs

```c#
        public void ConfigureServices(IServiceCollection services)
        {            
            Container container = new Container(services);
            container.Populate(typeof(Startup).Assembly);
        } 
```

This example register CQS services without database context. If you need to register DbContext, you can do it like this

```c#
        public void ConfigureServices(IServiceCollection services)
        {            
            Container container = new Container(services);
            container.Populate<AnyDbContext>(typeof(Startup).Assembly, ServiceLifetime.Transient);
        }
```