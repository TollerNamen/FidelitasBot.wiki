# Kotlin

## Forword

The following instructions to create a command include good practices and made to fit with the centralised EventListener. JDA is not uniformly documented, but instructions on how to use it with Java are on their [GitHub](https://github.com/DV8FromTheWorld/JDA) page. Information on using Interactions can be found on the [JDA-Wiki](https://jda.wiki/using-jda/interactions/) for both Java and Kotlin. There are also [JDA-Docs](https://ci.dv8tion.net/job/JDA5/javadoc/) like this one, however they're only for Java. This project contains the dependencies of the [MinnDevelopment/jda-ktx JDA-Kotlin Interface](https://github.com/MinnDevelopment/jda-ktx) if you want to make use of it. Commands are commonly made in this project with the following instructions:

## Create the command-handling function in a new kotlin class.

All command-classes are in the `commands` directory.

__For Example:__ This is in a fictional file (for demonstration) called "Example.kt" in the `commands` package

```kotlin
// this package is exclusively for commands
package commands
// here are all of your imports
import net.dv8tion.jda.api.events.interaction.command.SlashCommandInteractionEvent
// your function for the command
fun example(event: SlashCommandInteractionEvent)
{
    // Your code for the command here
}
```

## Register Your Command in the `CommandHandler.kt` class

First, add your SlashCommand in this list. so that it can be added to your guilds:

```kotlin
val cmds: List<CommandData> = listOf(
    Commands.slash("statistics", "show statistics")
        .addOptions(
            OptionData(
                OptionType.STRING, "subcommand",
                "Pick an object to see its corresponding statistics",
                true, false)
                .addChoice("Server", "server")
                .addChoice("User", "user")),
    Commands.slash("help", "show all available commands"),
    Commands.slash("about", "show what the application is all about")
    // Your Command here:
    Commands.slash("example", "this is a github example")
)
```

Then we need to execute it's corresponding function, so that the function can be executed when the command is selected.
For that enter your function as follows:

```kotlin
    fun commandHandler()
    {
        when (commandName)
        {
            "about" -> {about(event)}
            "help" -> {help(event)}
            "statistics" -> {statisticSubCommand()}
            // Your command here:
            "example" -> {example(event)} // Preferably in this syntax
            else -> {errorMessage("Error: This Command does not exist in this FidelitasClient")}
        }
    }
```

Don't forget to import your command like this:

```kotlin
// Your command function here:
import commands.example
```

### If you have a SubCommand in your command:

It is planned to built subcommands. (like the `statistics` command using a string-option with choices) If you want to implement such command, feel free to create create a function like the statistics function:

```kotlin
    private fun statisticSubCommand()
    {   // the subCommandName is the name of the first option for the subcommand
        when (subCommandName)
        {
            "user" -> {memberstats(event)}
            "server" -> {}
            else -> {errorMessage("Error: This Subcommand does not seem to exist.")}
        }
    }
```

As commands with their subcommands are in their own package (as for every subcommand a own class is used) in the `commands` package you need to import them into the `CommandHandler.kt` like this:

```kotlin
// Your command functions here:
import commands.stats.memberstats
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

# Python and Javascript

## Foreword

The Discord API doesnt allow for multiple programs accessing a discord bot account with the same token simultaneously. Therefor uses Fidelitas a Python and Javascript Integrater, which allows for sending an embed. This does limit the ability to interact with the Discord API but allows for accessing databases, other API's. The functionality will maybe increase further in the future, nut for now we have to work with these possibilities.

## Setup of .py or .js file and making it executable with kotlin

