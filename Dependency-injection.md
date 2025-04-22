```CSharp
class MyCustomService{}

var serviceCollection = new ServiceCollection();
serviceCollection.AddTelegamiBot("BOT_TOKEN_FROM_BOT_FATHER");

// register service
serviceCollection.AddScoped<MyCustomService>();

var serviceProvider = serviceCollection.BuildServiceProvider();

var botsManager = serviceProvider.GetRequiredService<TelegamiBotsManager>();
var bot = botsManager.Get();

// ask for it!
bot.Command("dependency", async (MessageContext ctx, MyCustomService myCustomService)  =>
{
    await ctx.ReplyAsync($"This is a dependency injection handler for service: " + myCustomService.GetType().Name);
});

// .. other code
```