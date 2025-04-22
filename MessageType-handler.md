```CSharp
// response only on Sticker message type
bot.On(MessageType.Sticker, async ctx => { await ctx.ReplyAsync($"What a nice sticker!"); });

// response only on Text message type
bot.On(MessageType.Text, async ctx => { await ctx.ReplyAsync("Echo: " + ctx.Message.Text); });

// response to any message
bot.On(async ctx => { await ctx.ReplyAsync("Type: " + ctx.Message.Type); });
```