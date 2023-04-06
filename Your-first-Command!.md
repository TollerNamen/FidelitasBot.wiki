## Forword

All of the following instructions to create a commandin the project are all for good practice and made to fit with the centralised EventListener. JDA is not really uniformly documented though, but instructions on how to use JDA with Java are on their main [JDA-GitHub](https://github.com/DV8FromTheWorld/JDA) page. Using Interaction can be found on the [JDA-Wiki](https://jda.wiki/using-jda/interactions/) both for Java and Kotlin this time and there also [JDA-Docs](https://ci.dv8tion.net/job/JDA5/javadoc/) like this one again only for Java. This project contains the dependency of the [MinnDevelopment/jda-ktx](https://github.com/MinnDevelopment/jda-ktx) JDA-Kotlin Interface if you want to make use of it. Overall commands are commonly made in this project with these following instructions:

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