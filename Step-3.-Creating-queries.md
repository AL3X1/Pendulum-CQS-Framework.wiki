### Creating queries and query contexts

This action very similar to creating commands.

You need to create Query class and implement it from **IQuery<in TContext, TReturnable>**, where **TContext** - is child of QueryContext and **TReturnable** - just return type.

For example:
```c#
    public class GetMessageQuery : IQuery<GetMessageQueryContext, string>
    {
        public async Task<string> QueryAsync(GetMessageQueryContext context)
        {
            return context.Message;
        }
    }
```
Context:
```c#
    public class GetMessageQueryContext : QueryContext
    {
        public string Message { get; set; }
    }
```
Query contexts uses as filtering for getting data from resource (database, file, .etc).