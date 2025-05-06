
`WizardScene` has stages that can be invoked one by one. Let’s see the same example with this approach.  
For the wizard, we have a special class, `WizardContext`, to track the wizard's step, and `WizardContext<TState>` to track the step and provide a strongly-typed state.

Example of inline WizardScene
```CSharp
// let's add command, so we can start scene
bot.Command("person_wizard", async ctx => { await ctx.EnterSceneAsync("person_wizard_scene"); });

var wizardScene = new WizardScene(
    async (MessageContext ctx, WizardContext wiz) =>
    {
        // first step will be invoked on Enter
        await ctx.SendAsync("Hi! What's your name?");
        // now we change step and next message will be processed with it
        wiz.Next();
    },
    async (MessageContext ctx, WizardContext<Person> wiz) =>
    {
        if (string.IsNullOrEmpty(ctx.Message.Text))
        {
            // we didn't call Next(), so next message will be handled by this step again
            await ctx.SendAsync("Incorrect message, please send text");
            return;
        }
        // set name, that all, state will be saved automatically
        wiz.State.Name = ctx.Message.Text;

        await ctx.SendAsync("Hi! What's your last name?");
        wiz.Next();
    },
    async (MessageContext ctx, WizardContext<Person> wiz) =>
    {
        if (string.IsNullOrEmpty(ctx.Message.Text))
        {
            // we didn't call Next(), so next message will be handled by this step again
            await ctx.SendAsync("Incorrect message, please send text");
            return;
        }

        wiz.State.LastName = ctx.Message.Text;

        await ctx.SendAsync("Hi! What's your age?");
        wiz.Next();
    },
    async (MessageContext ctx, WizardContext<Person> wiz) =>
    {
        if (string.IsNullOrEmpty(ctx.Message.Text))
        {
            await ctx.SendAsync("Incorrect message, please send text");
            return;
        }

        if (!int.TryParse(ctx.Message.Text, out var age))
        {
            await ctx.SendAsync("Age should be a number!");
            return;
        }

        wiz.State.Age = age;

        await ctx.SendAsync($"Thank you! Your information is:\n{wiz.State}");
        // and leave scene at the end
        await ctx.LeaveSceneAsync();
    }
);

bot.AddScene("person_wizard_scene", wizardScene);
```