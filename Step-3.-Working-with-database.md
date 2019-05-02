### Working with database and using RuntimeRepository extension.

Framework have extensions. One of them - RuntimeRepository.
You don't need to create own repositories for each db table. You can use one repository for ALL tables. Solution - RuntimeRepository.

First, you need to provide your DbContext via container initializing.

```c#
            container.Populate<ExampleDbContext>(typeof(Startup).Assembly);
```

Also, you can configure scope, default is 
```c#
            container.Populate<ExampleDbContext>(typeof(Startup).Assembly, ServiceLifetime.Scoped);
```

Then you need to create entity. For example, let's create entity Gun.

```c#
    public class Gun
    {
        public int Id { get; set; }
        
        public string Name { get; set; }
        
        public int Price { get; set; }
    }
```

Usage example:
```c#
    public class CreateGunCommand : ICommand<CreateGunCommandContext>
    {
        private IRuntimeRepository _runtimeRepository;

        public CreateGunCommand(IRuntimeRepository runtimeRepository)
        {
            _runtimeRepository = runtimeRepository;
        }
        
        public async Task ExecuteAsync(CreateGunCommandContext context)
        {
            // Getting entity from database context.
            DbSet<Gun> entity = _runtimeRepository.Query<Gun>();
            
            // You can do with entity whatever you want, like in EntityFramework. Let's create new Gun.

            
            // Gun Creation
            entity.Add(new Gun()
            {
                Name = "Colt 1911 .45",
                Price = 9000
            });
            
            // Then you need to save changes.
            await _runtimeRepository.SaveAsync();
            
            // Gun Receiving
            Gun gun = entity.FirstOrDefault(e => e.Name == context.Gun.Name);
        }
    }
```