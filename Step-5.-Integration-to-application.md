### Using Commands and Queries together and integrate it to app.

To create gun, you need to create command.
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
        }
    }
```

with CommandContext
```c#
    public class CreateGunCommandContext : CommandContext
    {
        public Gun Gun { get; set; }
    }
```


To get gun, you need to create query.

```c#
    public class GetGunQuery : IQuery<GetGunQueryContext, Gun>
    {
        private IRuntimeRepository _runtimeRepository;

        public GetGunQuery(IRuntimeRepository runtimeRepository)
        {
            _runtimeRepository = runtimeRepository;
        }
        
        public async Task<Gun> QueryAsync(GetGunQueryContext context)
        {
            return _runtimeRepository.Query<Gun>().FirstOrDefault(e => e.Name == context.Name);
        }
    }
```

with QueryContext
```c#
    public class GetGunQueryContext : QueryContext
    {
        public string Name { get; set; }
    }
```


Before using, you need to declare ICommandBuilder and IQueryBuilder properties in your controller.
Then, you need to realize IoC.

```c#
    public class HomeController : Controller
    {
        private readonly ICommandBuilder _commandBuilder;

        private readonly IQueryBuilder _queryBuilder;

        public HomeController(ICommandBuilder commandBuilder, IQueryBuilder queryBuilder)
        {
            _commandBuilder = commandBuilder;
            _queryBuilder = queryBuilder;
        }
    }
```

Now, let's create some controller action and create new gun with gun receiving.

```c#
        public async Task<IActionResult> Index()
        {
            // Creating gun
            await _commandBuilder.ExecuteAsync(new CreateGunCommandContext()
            {
                Gun = new Gun()
                {
                    Name = "Colt 1911 .45",
                    Price = 9000
                }
            });

            
            // Getting gun

            // We will get Colt 1911 .45 caliber.
            var gun = await _queryBuilder.QueryAsync<GetGunQueryContext, Gun>(new GetGunQueryContext()
            {
                Name = "Colt 1911 .45"
            });
            
            return View();
        }
```