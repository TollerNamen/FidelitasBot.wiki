# Kotlin-JDA

## Forword

The following instructions to create a command include good practices and made to fit with the centralised EventListener. Instructions on how to use JDA with Java is on their [GitHub](https://github.com/DV8FromTheWorld/JDA) main page and its wiki. Information on using Interactions can be found on the [JDA-Wiki](https://jda.wiki/using-jda/interactions/) for both Java and Kotlin (JDA is migrating GitHub-Wiki to jda.wiki). There are also [JDA-Docs](https://ci.dv8tion.net/job/JDA5/javadoc/) like this one, however they're only for Java. This project contains the dependencies of the [MinnDevelopment/jda-ktx JDA-Kotlin Interface](https://github.com/MinnDevelopment/jda-ktx) if you want to make use of it. Commands are commonly made in this project with the following instructions:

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

It is planned to built subcommands (like the `statistics` command using a string-option with choices) If you want to implement such command, feel free to create create a function like the statistics function:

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

The Discord API doesnt allow for multiple programs accessing a discord bot account with the same token simultaneously. Therefor uses Fidelitas a Python and Javascript Integrater, which allows for sending making a discord embed with a title and description and sending it to discord. This does limit the ability to interact with the Discord API but allows for accessing databases, other API's. The functionality will maybe increase further in the future, nut for now we have to work with these possibilities.

## Setup of .py or .js file and making it executable with kotlin

For the setup you need to follow all steps from above on how to add a command in kotin to the project. But first read through here, because we can actually skip a step! If you are done make your executable JS or python file in the `PythonAndJS` directory, this is where your python or JS code is. Then we need to do the following in your kotlin command file:

```kotlin
package commands

import net.dv8tion.jda.api.events.interaction.command.SlashCommandInteractionEvent
// import the integrate here
import pyAndJsIntegrater

fun pythonTest(event: SlashCommandInteractionEvent)
{
    // You need to enter the 'event' object, then your executable name and if you need, some arguments in the third parameter
    // This function executes your js or python file and retrives and sends the output of that file to Discord as a response
    pyAndJsIntegrater(event, "pythonTest.py", null)
    // For more Discord API interaction, you would need to execute kotlin code after the function here
}
```
### Automatic Command files construction shell script

`makeCmd.sh` shell script is now available. It creates your kotlin command class file automatically:

Make sure, it has permissions to execute:

```bash
./makeCmd.sh exampleCommand null ExampleCommand.py
```
First Argument: commandName, MUST begin with a lower case letter.

Second Argument: null (in kotlin and keyword for undefined value) are your program argument if you use one it must be in quotation marks like: `"programargument"`

Third Argument: ExampleCommand.py, Filename of your python or javascript file

### After that, let's have a look at your .js or .py file:

In the `PythonAndJS` directory, we have the `pythonTest.py` file with the following content:

```python
print("title: this is a test title, description: a test description")
```

Your file needs to output a string to the console like this: `title: YourTitleValue, description: YourDescriptionValue` This is needed, so that the kotlin function can parse the output and send it as an embed to discord.

## More Discord-API-Interaction

For more Discord-API-Interaction, we would need to go back to using kotlin for now. Don't worry if you are not a kotlin developer, as using JDA is pretty easy and basic and you won't need to add really much more, as you might have done all the complicated code in your trustworthy languages.