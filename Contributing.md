# Kotlin-JDA

## Forword

The following instructions to create a command include good practices and made to fit with the centralised EventListener. Instructions on how to use JDA with Java is on their [GitHub](https://github.com/DV8FromTheWorld/JDA) main page and its wiki. Information on using Interactions can be found on the [JDA-Wiki](https://jda.wiki/using-jda/interactions/) for both Java and Kotlin (JDA is migrating GitHub-Wiki to jda.wiki). There are also [JDA-Docs](https://ci.dv8tion.net/job/JDA5/javadoc/) like this one, however they're only for Java. This project contains the dependencies of the [MinnDevelopment/jda-ktx JDA-Kotlin Interface](https://github.com/MinnDevelopment/jda-ktx) if you want to make use of it. Commands are commonly made in this project with the following instructions:

## Create the command-handling Class in a new kotlin class.

All command-classes are in the `commands` directory.

__For Example:__ This is in a fictional file (for demonstration) called "Example.kt" in the `commands` package

```kotlin
// this package is exclusively for commands
package commands
// here are all of your imports
import net.dv8tion.jda.api.events.interaction.command.SlashCommandInteractionEvent
// your CommandHandler-Class for the command
class ExampleHandler : CommandHandler
{
    override fun handle(event: SlashCommandInteractionEvent)
    {
        // Your Code here
    }
}
```

## Register Your Command in the `CommandHandler.kt` class

First, add your SlashCommand in this list. so that it can be added to your guilds:

```kotlin
val cmds: List<CommandData> = listOf(
    Commands.slash("info", "show statistics")
        .addOptions(
            OptionData(
                OptionType.STRING, "subcommand",
                "Pick an object to see its corresponding statistics",
                true, false)
                .addChoice("Server", "server")
                .addChoice("User", "user"),
            OptionData(
                OptionType.USER, "user", "pick a another user instead of yourself"
            )
        ),
    Commands.slash("help", "show all available commands"),
    Commands.slash("about", "show what the application is all about")
    // Your Command here:
    Commands.slash("example", "this is a github example")
)
```

Then we need to execute it's corresponding function, so that the function can be executed when the command is selected.
For that enter your CommandHandler as follows:

```kotlin
class AssignHandlersToInteraction(event: SlashCommandInteractionEvent)
{
    private val commandName: String = event.name
    private val commandHandlers: MutableMap<String, CommandHandler> = mutableMapOf(
        "help" to HelpCommandHandler(),
        "about" to AboutCommandHandler(),
        "info" to InfoCommandHandler(),
        "example" to ExampleHandler() // Your CommandHandler-Class in this Map
    )
    init
    {
        commandHandlers[commandName]?.handle(event)
    }
}
```

Don't forget to import your command like this:

```kotlin
// Your command CommandHandler here:
import commands.ExampleHandler
```

### If you have a SubCommand in your command:

It is planned to built subcommands (like the `info` command using a string-option with choices) If you want to implement such command, make a CommandHandler-Class as follows:

```kotlin
class InfoCommandHandler : CommandHandler
{
    private val subCommandHandlers: MutableMap<String, SubCommandHandler> = mutableMapOf(
        "User" to MemberInfoHandler(),
        "Server" to ServerInfoHandler()
    )
    override fun handle(event: SlashCommandInteractionEvent)
    {
        val subCommandName: String? = event.getOption("subcommand")?.name
        subCommandHandlers[subCommandName]?.handle(event)
    }
}
```

As commands with their subcommands are in their own package (as for every subcommand a own class is used, like for the `info` command, all subcommands are in the `infoSubcommands` directory) in the `commands` package you need to import them here into the `Info.kt` class like this:

```kotlin
// Your command functions here:
import commands.infoSubCommands.MemberInfoHandler
```

## Add your Command in the `Help.kt` class!

Now you can decide to add your command to the "Available Commands"-list with a short explanation about the command!

```kotlin
    val embedBuilder = EmbedBuilder()
        .setTitle("Available Commands")
                           // Add your command into the list of the description
        .setDescription("""
            • **/about**
              Explanation about a project
            • **/help**
              Shows Available Commands
            • **/statistics**
              Statistics about a user or the server
            • **/example**
              This is a github example
        """.trimIndent())
        .setColor(embedColor)
```

# Introducing a new language to the project
## Requirements
To contribute to the **FidelitasBot** Project in a new language, you can use any discord-api-warpper-library of your choice! The only requirement is, that it can connect to the custom gateway-provider, so with this url: `ws://localhost:3000/fidelitas/gate`. This is needed, as discord only allows one client to connect to a bot account. The gateway-provider is the only connection to discord and handles all other clients. 
## The first step of a new language-introduction
To introduce a new language to the project, you can make a new directory called after the language, like the `kotlin` directory. In that directory is your code structure.
## Adding SlashCommands
As far as I understand the Discord-API, all interaction-components that need to be registered on a guild (SlashCommands, ContextMenus, etc.) can be only be added with one request, meaning that only one client can register commands. Therefor to add such interaction-component, you have to rely on modifying the Kotlin-JDA source code, even though you are not familiar with kotlin or jda. But it is pretty straight forward:

First, you need to navigate to the `GuildCommandSetup.kt` class with the following code snippet:
```kotlin
val cmds: List<CommandData> = listOf(
    Commands.slash("info", "show statistics")
        .addOptions(
            OptionData(
                OptionType.STRING, "subcommand",
                "Pick an object to see its corresponding statistics",
                true, false)
                .addChoice("Server", "server")
                .addChoice("User", "user"),
            OptionData(
                OptionType.USER, "user", "pick a another user instead of yourself"
            )
        ),
    Commands.slash("help", "show all available commands"),
    Commands.slash("about", "show what the application is all about")
)
```
To create a SlashCommand, you need to add the following to such list:
```kotlin
Commands.slash("the slash-command-name", "slash-command-description")
```
To add an option, please rely on the following method:
```kotlin
Commands.slash("the slash-command-name", "slash-command-description")
    .addOptions(OptionData(
        OptionType.STRING/*OptionType-Name here, for example "STRING"*/, "option-name", "option-description",
        /*Boolean for is the option required, here yes*/ true,
        /*Boolean for if it should AutoFinish, here no, because that would conflict with choices*/ false)
        .addChoice("choice-name", "choice-description") // Add a choice like this
)
```