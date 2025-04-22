Inspired by `ASP.NET`

## Error handler example

Same logic as in `ASP.NET` every middleware have next delegate, so we can process `MessageContext`.

```CSharp
var serviceCollection = new ServiceCollection();
serviceCollection.AddTelegamiBot("BOT_TOKEN_FROM_BOT_FATHER");

var serviceProvider = serviceCollection.BuildServiceProvider();

var botsManager = serviceProvider.GetRequiredService<TelegamiBotsManager>();

var bot = botsManager.Get();
bot.Use<GlobalErrorHandlerMiddleware>();

//.. other code

await bot.LaunchAsync();

class GlobalErrorHandlerMiddleware : ITelegamiMiddleware
{
    public async Task InvokeAsync(MessageContext ctx, MessageContextDelegate next)
    {
        try
        {
            await next(ctx);
        }
        catch (Exception e)
        {
            System.Console.WriteLine(e);
            await ctx.ReplyAsync("error: " + e.Message);
        }
    }
}
```