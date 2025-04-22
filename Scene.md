Easy to use and it's like bot inside bot with special handlers Enter and Leave.

```CSharp

// let's add command, so we can start scene
bot.Command("person", async ctx => { await ctx.EnterSceneAsync("person_scene"); });

// let's define scene, where we will collect all required information
var personCardScene = new Scene("person_scene");
// Enter will be executed when EnterSceneAsync is invoked with message context that was at that moment
personCardScene.Enter(async ctx => await ctx.SendAsync("Hi! What's your name?"));

// Leave will be executed when LeaveSceneAsync is invoked with message context that was at that moment
personCardScene.Leave(async ctx =>
{
    var person = ctx.Session.Get<Person>() ?? new Person();

    await ctx.ReplyAsync($"Your name is {person.Name} {person.LastName}, you are {person.Age} years old.");
});

// 
personCardScene.On(MessageType.Text, async ctx =>
{
    var person = ctx.Session.Get<Person>() ?? new Person();

    // get name
    if (string.IsNullOrEmpty(person.Name))
    {
        person.Name = ctx.Message.Text;
        ctx.Session.Set(person);
        await ctx.ReplyAsync($"What's your last name?");
        return;
    }

    // get last name
    if (string.IsNullOrEmpty(person.LastName))
    {
        person.LastName = ctx.Message.Text;
        ctx.Session.Set(person);
        await ctx.ReplyAsync($"What's your age?");
        return;
    }

    // age
    if (!int.TryParse(ctx.Message.Text, out var age))
    {
        await ctx.ReplyAsync($"Age should be a number!");
        return;
    }

    person.Age = age;
    // and leave!, so message handling is returned to regular bot
    await ctx.LeaveSceneAsync();
});

// also it's required to add scene to bot, so it knows about it
bot.AddScene(personCardScene);

```