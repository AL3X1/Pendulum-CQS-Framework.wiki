### Creating commands and commands contexts.

For example, let's create command which will print "Hello Pendulum" to console.

You need to create class. It must implement ICommand interface.

```c#
    public class PrintHelloCommand : ICommand<PrintHelloCommandContext>
    {        
        public async Task ExecuteAsync(PrintHelloCommandContext context)
        {
            Console.WriteLine("Hello Pendulum");
            await Task.Delay(10000);
        }
    }
```

**Every** command must implement ICommand interface to load from IoC Container and should have command context for data sharing.

```c#
    public class PrintHelloCommandContext : CommandContext
    {
        public string Message { get; set; }
    }
```

Every command context must inherit from CommandContext base class.

More often, commands are not returns the values, but you can create command with return type.

```c#
    public class PrintHelloCommand : ICommand<PrintHelloCommandContext, string>
    {
        public async Task<string> ExecuteAsync(PrintHelloCommandContext context)
        {
            string message = "Hello Pendulum";
            Console.WriteLine(message);

            await Task.Delay(10000);
            return message;
        }
    }
```

You can use this to test the success of a command.