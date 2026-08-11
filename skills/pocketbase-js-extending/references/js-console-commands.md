# Console commands

> Source: https://pocketbase.io/docs/js-console-commands/ (PocketBase JSVM / "Extend with JavaScript" docs)

You can register custom console commands using `app.rootCmd.addCommand(cmd)`, where `cmd` is a <a href="/jsvm/classes/Command.html" target="_blank" rel="noopener noreferrer">Command</a> instance.

Here is an example:

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`$app.rootCmd.addCommand(new Command({     use: "hello",     run: (cmd, args) => {         console.log("Hello world!")     }, }))`

</div>

To run the command you can execute:

<div class="code-wrapper m-b-sm prism-light svelte-1qrji6i">

`./pocketbase hello`

</div>

<div class="alert alert-info m-t-sm m-b-sm" svelte-h="svelte-9mf1tg">

<div class="icon">

</div>

<div class="content">

Keep in mind that the console commands execute in their own separate app process and run independently from the main `serve` command (aka. hook and realtime events between different processes are not shared with one another).
